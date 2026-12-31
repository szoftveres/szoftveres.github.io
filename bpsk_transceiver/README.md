# 400 MHz - 6 GHz BPSK RF Transceiver

[[go back](../)]

A project using fundamental RF- and analog components (mixers, PLLs, IF amplifiers, etc..), and software within an STM32 microcontroller, to build a general coverage BPSK transceiver.

![sys](sys.jpg)

## Design

When building a basic, simple digital transceiver from scratch, usually three fundamental modulation methods are available: ASK, FSK and PSK. Of these three, ASK and FSK can be demodulated with non-coherent methods (i.e. slight carrier mismatch is allowed), however building an FSK modulator can make the transmitter overly complicated, and ASK has a disadvantage of the average transmitted power being the function of the modulated information (in theory, a data packet of all zeroes could result in the average transmitted RF power converging to zero). PSK has the disadvantage of requiring carrier coherence between the receiver and transmitter, however carrier synchronization is achievable using a [Costas-loop](https://en.wikipedia.org/wiki/Costas_loop) (in software, below). PSK uses a constant carrier level, and once synchronization is achieved betwen Rx and Tx, demodulation is a simple task.

Carrier synchronization can be done at any stage inside the receiver. However, because I wanted to make the receiver as simple as possible (single MAX2871 PLL for continuous tuning between 24 MHz - 6 GHz), and adding a secondary IF and secondary VCO for carrier synchronization would have made the receiver much more complicated, I chose the zero-IF architecture.

**[-->> RF board schematics <<--](schem.pdf)**

## Zero-IF receiver

A zero-IF receiver directly downconverts the RF signal to baseband I an Q signal paths (0° and 90°) using two RF mixers. A carrier mismatch between the transmitter and receiver manifests itself as a continuous phase rotation, which is preserved in the I and Q baseband signals. Luckily, an off-the-shelf RF downconverting mixer (ADL5380) is conveniently available, it can be connected easily to the MAX2871 PLL, and fits perfectly into the RF chain. Inside, it splits the LO signal (using polyphase filters) into I and Q components, and downconverts the RF signal into I and Q baseband paths.

![adl5380](adl5380.png)

One of the most common problem with zero-IF receivers is the necessity of DC coupling of the baseband signal all the way from the mixer to the ADC through high-gain IF stages, which turns a small mixer DC offset into a massive DC overload at the ADCs. [This very inspirational artcle](https://s53mv.s56g.net/archive/p024.pdf) describes a zero-IF receiver with AC-coupled IF stages and subsequent AC-coupled digitizer. The main idea is that as long as the received baseband I and Q signals have plenty of AC (and almost no DC) content (i.e. the transmitter uses [scrambling/whitening](https://en.wikipedia.org/wiki/Scrambler), [Manchester-coding](https://en.wikipedia.org/wiki/Manchester_code), etc.. to ensure AC content), AC coupling in the receiving IF stages is possible, assuming that the AC low cutoff frequency of the IF chain still lets the lowest frequencies of the baseband signal through.

![block_diagram](BPSK_Rx_block_diagram.png)

DSP code: [bpsk_transceiver.c](https://github.com/szoftveres/embedded_middleware/blob/main/deployments/dsp_stm32H7/Src/bpsk_transceiver.c)

The continuous phase rotation (caused by the carrier mismatch between the transmitter and receiver) is de-rotated in [STM32 software](https://github.com/szoftveres/embedded_middleware/blob/main/deployments/dsp_stm32H7/Src/bpsk_transceiver.c) using a complex multipler and a [Costas-loop](https://en.wikipedia.org/wiki/Costas_loop). A basic Costas-loop has two stable states, and is able to track slow phase rotation (using its NCO and complex multiplier) while not changing its state. State change happens due to an *abrupt* phase switch by 180° (BPSK symbol transition) that the NCO is unable to track. From the Costas loop perspective, the difference between a phase change due to BPSK modulation vs. phase change due to carrier phase rotation, is the slew rate. Consequently, the entire signal chain (e.g. preceding IF stages, ADC sample rate) must have sufficiently high cutoff frequency to allow abrupt changes.

Oscilloscope connected to the I and Q outputs of the IF amplifiers, showing continuously rotating phase (due to misaligned carrier), and abrupt 180° BPSK bit transitions (time domain, and X-Y mode):

![scope_yt](scope_yt.jpg)  ![scope_xy](scope_xy.jpg)

In this receiver, the ADC sampling rate is 160ksps and the Costas-loop has a phase angle resolution of 22.5° (1/16 of a full circle), consequently it can track up to +/- 10 kHz carrier offset; The MAX2871 PLL can be tuned in 10 kHz steps, so link can be established as long as the receiver is tuned to either of the adjacent frequencies (within 10 kHz) of a transmitter's mismatched carrier.

The IF amplifiers have 40 dB gain, and a bandwidth of 200 Hz to 160 kHz.

The integral of the Costas-loop NCO control signal is directly related to the phase angle rotation speed of the incoming carrier, hence it can be direclty used to calculate and display the Tx/Rx carrier offset, in absolute +/- Hz value.

Using 160 ksps ADCs, the theoretical maximum symbol rate is 80 kbaud, however the bottleneck is the signal processing throughput capability of the STM32 microcontroller. Therefore symbol rate is limited to 4 kbaud, which allows convenient oversampling and additional symbol matched filtering in the [receiver DSP code](https://github.com/szoftveres/embedded_middleware/blob/main/deployments/dsp_stm32H7/Src/bpsk_transceiver.c).

### Sensitivity and dynamic range

The on-board TRF37A73 LNA has at least +10 dB of gain up to 6 GHz, the ADL5380 mixer has a voltage conversion gain of +6 dB on average. The IF amplifiers have ~100 kHz bandwidth and +40 dB gain. Therefore, 100 kHz wide thermal noise (-124 dBm) results in -68 dBm (250 uVpp) noise signal at the ADC inputs. Full-scale voltage of the 16-bit ADCs is 2.5Vpp, meaning that the 250 uVpp noise level theoretically captures the first 2-3 LSB bits of the ADC.

Usually however the ADCs have less effective number of bits (ENOB) than 16, depending on the settings. Also, reception sensitivity is negatively affected by the low-frequency group delay distortion of the IF stages near the AC cutoff, as well as by the imperfect performance of the ADC residual DC offset removal blocks in the DSP code. Consequently, there's plenty of room for additional low-noise RF amplification before the receiver, to achieve theoretical maximum range.

Maximum (ADC clipping limited) RF power level at the receiver LNA input is approximately -44 dBm, this is still well tolerated by the LNA and the mixer. In practice, the DSP is still able to demodulate slightly distorted (+3 dB above ADC clipping) but strong signals. Usually an automatic gain control (AGC) is used in receivers for increased dynamic range, however I mainly rely on the dynamic range of the 16 bit ADCs, mostly for simplicity, and also for being able to obtain absolute RSSI readings. Being able to cover 1:100 distance ratio in free space requires 40 dB dynamic range from the receiver, this can be achieved with a 7-bit ENOB ADC.

## BPSK Transmitter

Instead of using a conventional RF mixer, a two-way RF switch (Qorvo QPC6324, operated by the MCU) selects between the in-phase and out-of-phase signal of a differential output of the main RF PLL (MAX2871 PLL). For good I/Q balance at the highest carrier frequencies, the differential pair RF PCB traces must be length-matched between the RF source and the RF switch.

This primitive BPSK modulation method was chosen because of its simplicity and availability of cheap parts, as well as due to general unavailability of broadband, low-power- or low LO level upconverting mixers (ADL5375 would be a good candidate, except for its 200mA supply requirment). 

![rfclose](rfclose.jpg)

## DSP Microcontroller

The design of the DSP/MCU board is covered [here](https://github.com/szoftveres/embedded_middleware/tree/main/deployments/dsp_stm32H7).

![dspboard](https://raw.githubusercontent.com/szoftveres/embedded_middleware/refs/heads/main/deployments/dsp_stm32H7/photo.jpg)

[[go back](../)]

