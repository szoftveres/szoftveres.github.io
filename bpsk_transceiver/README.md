# 400 MHz - 6 GHz BPSK RF Transceiver

[[go back](../)]

A project using fundamental RF- and analog components (mixers, PLLs, IF amplifiers, etc..), and software within an STM32 microcontroller, to build a general coverage BPSK transceiver.

![sys](sys.jpg)

## Design

When building a basic, simple digital transceiver from scratch, usually three fundamental modulation methods are available: ASK, FSK and PSK. Of these three, PSK is the simplest from hardware perspective; transmitting PSK only requires transmitting in- and out pf phase of the RF signal, which can be done with an RF swith - for all other cases, at least a suitable broadband upconverting mixer is needed. PSK requires carrier synchronization between the receiver and transmitter, this can be done using a [Costas-loop](https://en.wikipedia.org/wiki/Costas_loop) (in software, below).

Because I wanted to make the hardware architecture of the receiver as simple as possible (single MAX2871 PLL for continuous tuning between 24 MHz - 6 GHz), I chose the zero-IF architecture.

[![schem_thumb](schem_thumb.png)](schem.pdf)

## Zero-IF receiver

A zero-IF receiver directly downconverts the RF signal to complex baseband I an Q signal paths (0° and 90°) using two RF mixers. A carrier mismatch between the transmitter and receiver manifests itself as a continuous phase rotation. Luckily, an off-the-shelf RF downconverting mixer (ADL5380) is conveniently available; inside, it splits the LO signal (using polyphase filters) into I and Q components, and downconverts the RF signal into I and Q baseband paths.

![adl5380](adl5380.png)

One of the most common problem with zero-IF receivers is the theoretical necessity of DC coupling of the baseband signal all the way from the mixer to the ADC through high-gain IF stages. A high-gain baseband DC amplifier can turn a small mixer DC offset into a massive DC overload at the ADCs. However, if there's plenty of digital symbol (and subsequently phase) transition in the tranmsitted signal, the received baseband I and Q signals will have sufficient AC content (as [this very inspirational artcle](https://s53mv.s56g.net/archive/p024.pdf) describes) to be able to pass through a high-gain, but AC coupled baseband amplifier. This AC content can be added by the transmitter using e.g. [scrambling/whitening](https://en.wikipedia.org/wiki/Scrambler) or [Manchester-coding](https://en.wikipedia.org/wiki/Manchester_code)

![block_diagram](BPSK_Rx_block_diagram.png)

DSP code: [bpsk_transceiver.c](https://github.com/szoftveres/embedded_middleware/blob/main/deployments/dsp_stm32H7/Src/bpsk_transceiver.c)

Continuous baseband phase rotation (caused by mismatched carrier between the transmitter and receiver) is de-rotated in [STM32 software](https://github.com/szoftveres/embedded_middleware/blob/main/deployments/dsp_stm32H7/Src/bpsk_transceiver.c) using a [Costas-loop](https://en.wikipedia.org/wiki/Costas_loop). A Costas-loop is able to track slow phase rotation (using its NCO and complex multiplier), and changes state when an *abrupt* 180° phase switch (BPSK symbol transition) happens. The difference between a phase change due to BPSK modulation vs. phase change due to carrier phase rotation, is the slew rate. Consequently, the entire signal chain (e.g. preceding IF stages, ADC sample rate) must support sufficiently high baseband frequency content.

Oscilloscope picture (time domain, and X-Y mode) showing phase rotation and abrupt 180° BPSK bit transitions. The probes are connected to the I and Q outputs if the IF amplifiers:

![scope_yt](scope_yt.jpg)  ![scope_xy](scope_xy.jpg)

In this receiver, the ADC sampling rate is 160ksps and the Costas-loop has a phase angle resolution of 22.5° (1/16 of a full circle), consequently it can track up to +/- 10 kHz carrier offset; The MAX2871 PLL can be tuned in 10 kHz steps, so radio link can be established as long as the receiver is tuned to either of the adjacent frequencies (within 10 kHz) of a transmitter's mismatched carrier.

The IF amplifiers have 40 dB gain, and a pass-band between 200 Hz and 100 kHz.

Using 160 ksps ADCs, the theoretical maximum symbol rate is 80 kbaud, however the bottleneck is the signal processing throughput capability of the STM32 microcontroller. Therefore symbol rate is limited to 4 kbaud, which allows convenient oversampling and additional symbol matched filtering in the [receiver DSP code](https://github.com/szoftveres/embedded_middleware/blob/main/deployments/dsp_stm32H7/Src/bpsk_transceiver.c).

### Sensitivity and dynamic range

The on-board TRF37A73 LNA has at least +10 dB of gain up to 6 GHz, the ADL5380 mixer has a voltage conversion gain of +6 dB on average. The IF amplifiers have ~100 kHz bandwidth and +40 dB gain. Therefore, 100 kHz wide thermal noise (-124 dBm) results in -68 dBm (250 uVpp) noise signal at the ADC inputs. Full-scale voltage of the 16-bit ADCs is 2.5Vpp, meaning that the 250 uVpp noise level theoretically captures the first 2-3 LSB bits of the ADC.

Usually however the ADCs have less effective number of bits (ENOB) than 16, depending on the settings. Also, reception sensitivity is negatively affected by the low-frequency group delay distortion of the IF stages near the AC cutoff, as well as by the imperfect performance of the ADC residual DC offset removal blocks in the DSP code. Consequently, there's plenty of room for additional low-noise RF amplification before the receiver, to achieve theoretical maximum range.

Maximum (ADC clipping limited) RF power level at the receiver LNA input is approximately -44 dBm, this is still well tolerated by the LNA and the mixer. In practice, the DSP is still able to demodulate slightly distorted (+3 dB above ADC clipping) but strong signals. Usually an automatic gain control (AGC) is used in receivers for increased dynamic range, however I mainly rely on the dynamic range of the 16 bit ADCs, mostly for simplicity, and also for being able to obtain absolute RSSI readings. Being able to cover 1:100 distance ratio in free space requires 40 dB dynamic range from the receiver, this can be achieved with a 7-bit ENOB ADC.

### FM and FSK

The integral of the Costas-loop NCO control signal (accumulated phase rotation of the baseband signal) over a fixed time is directly proportional to the carrier offset (up to +/- 10 kHz), so sampling this information at a high enough rate can be used to demodulate FM or FSK, as well as to generally calculate (and display) carrier offset, to help tuning.

The Costas-loop runs at 160 ksps, so accumulating the VCO tuning (+1 or -1) values for 16 steps results in a 4-bit, 10 ksps audio, which is sufficient for voice. Similarly, this accumulated value can be used to decode digital data.

## BPSK Transmitter

The modulator is a two-way RF switch (Qorvo QPC6324, operated by the MCU) which selects either the in-phase or the out-of-phase signal output of the main RF PLL (MAX2871 PLL), and puts it on the Tx port. For good I/Q balance at the highest carrier frequencies, the differential pair RF PCB traces must be length-matched between the RF source and the RF switch.

This primitive BPSK modulation method was chosen for simplicity as well as perfect fit for purpose. The STM32H7 microcontroller only has one DAC, which precludes any I/Q baseband signal to be generated. 

![rfclose](rfclose.jpg)

## DSP Microcontroller

The design of the DSP/MCU board is covered [here](https://github.com/szoftveres/embedded_middleware/tree/main/deployments/dsp_stm32H7).

![dspboard](https://raw.githubusercontent.com/szoftveres/embedded_middleware/refs/heads/main/deployments/dsp_stm32H7/photo.jpg)

[[go back](../)]

