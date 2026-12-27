# 400 MHz - 6 GHz BPSK RF Transceiver

[[go back](../)]

A project using fundamental RF- and analog components (mixers, PLLs, IF amplifiers, etc..), and software within an STM32 microcontroller, to build a general coverage BPSK transceiver.

![sys](sys.jpg)

**[-->> RF board schematics <<--](schem.pdf)**

## Design

When building a digital transceiver from scratch and aiming for simplicity, usually three fundamental modulation methods are available to choose from: ASK, FSK and PSK. Of these three, ASK and FSK can be demodulated with non-coherent methods (i.e. slight carrier mismatch is allowed), however FSK is somewhat complicated to demodulate, and ASK has a disadvantage of the average carrier level being half of the peak (and strongly depends on the modulation content), imposing extra requirements on the RF design. PSK has the disadvantage of requiring carrier coherence between Rx and Tx sides, however carrier synchronization is achievable using a [Costas-loop](https://en.wikipedia.org/wiki/Costas_loop) (in software, below). Carrier level of PSK is constant, and once synchronization is achieved betwen Rx and Tx, demodulation is a simple task.

Carrier synchronization can be done at any stage inside the receiver. However, because I wanted to use a single PLL for tuning (Analog Devices MAX2871, continuous coverage from 24 MHz - 6 GHz), and adding a secondary IF and secondary VCO LO for carrier synchronization would have made the receiver much more complicated, I went with the zero-IF architecture.

## Zero-IF receiver

A zero-IF receiver is a direct-conversion type, but it downconverts the RF via two simultaneous paths (I and Q, or 0° and 90°). A carrier mismatch between the transmitter and receiver manifests itself as a continuous phase rotation, which is preserved in the I and Q baseband signals. These two paths needs to be amplified separately, then fed to the two simultaneously running ADCs of the microcontroller.

Luckily, an off-the-shelf RF downconverting mixer (ADL5380) is conveniently available, it can be connected easily to the MAX2871 PLL, and it fits perfectly into the RF chain. Inside, it splits the LO signal (using polyphase filters) into I and Q omponents, and downconverts the RF signal into I and Q baseband paths.

![adl5380](adl5380.png)

One of the most common problem with zero-IF receivers is the necessity of DC coupling of the baseband signal all the way from the mixer to the ADC through high-gain IF stages, which turns a small mixer DC offset into a massive DC overload at the ADCs. [This very inspirational artcle](https://s53mv.s56g.net/archive/p024.pdf) describes a zero-IF receiver that has AC-coupled IF stages and subsequent AC-coupled digitizer. The main idea is that as long as the transmitter makes sure that the received baseband I and Q signals have plenty of AC (and almost no DC) content (by [scrambling/whitening](https://en.wikipedia.org/wiki/Scrambler), [Manchester-coding](https://en.wikipedia.org/wiki/Manchester_code), etc..), AC coupling in the receiving IF stages is possible, assuming that the lowest frequencies of the baseband signal are kept well above the AC low cutoff frequency of the IF chain.

![block_diagram](BPSK_Rx_block_diagram.png)

The continuous phase rotation (caused by the carrier mismatch between the transmitter and receiver) is de-rotated in [STM32 software](https://github.com/szoftveres/embedded_middleware/blob/main/deployments/dsp_stm32H7/Src/bpsk_transceiver.c) using a complex multipler and a [Costas-loop](https://en.wikipedia.org/wiki/Costas_loop). A basic Costas-loop has two stable states, and is able to track slow phase rotation (using its NCO and complex multiplier) while not changing its state. State change happens due to an *abrupt* phase switch by 180° (BPSK symbol transition) that the NCO is unable to track. In other words, the difference between a phase change due to BPSK modulation vs. phase change due to carrier phase rotation, is the slew rate. Consequently, the entire signal chain (e.g. preceding IF stages, ADC sample rate) must have sufficiently broad bandwidth to allow abrupt changes.

DSP code: [bpsk_transceiver.c](https://github.com/szoftveres/embedded_middleware/blob/main/deployments/dsp_stm32H7/Src/bpsk_transceiver.c)

Time domain- and XY oscilloscope capture of baseband I and Q waveforms, showing continuously rotating phase (due to misaligned carrier), and abrupt BPSK bit transitions:

![scope_yt](scope_yt.jpg)  ![scope_xy](scope_xy.jpg)

In this receiver, the ADC sampling rate is 160ksps and the Costas-loop has a phase angle resolution of 22.5° (1/16 of a full circle), consequently it can track up to +/- 10 kHz carrier offset; The MAX2871 PLL can be tuned in 10 kHz steps, so link can be established as long as the receiver is tuned to either of the adjacent frequencies (within 10 kHz) of a transmitter's mismatched carrier.

The IF stages have a low cutoff frequency of ~200 Hz and a max. bandwidth of 1 MHz, which is more than enough to cause state change in the Costas-loop. The total analog IF AC gain is ~40 dB.

The integral of the Costas-loop NCO control signal is directly related to the phase angle rotation speed of the incoming carrier, hence it can be direclty used to calculate and display the Tx/Rx carrier offset, in absolute +/- Hz value.

Symbol rate is set to 2 kbaud, which allows convenient oversampling and matched filtering in the [receiver DSP code](https://github.com/szoftveres/embedded_middleware/blob/main/deployments/dsp_stm32H7/Src/bpsk_transceiver.c); theoretical limit (using 160 ksps ADCs) is 80 kbaud, however this data rate comes at the expense of reduced link budget.

## BPSK Transmitter

Instead of using a conventional RF mixer, a two-way RF switch (Qorvo QPC6324, operated by the MCU) selects between the in-phase and out-of-phase signal of a differential output of the main RF PLL (MAX2871 PLL). For good I/Q balance at the highest carrier frequencies, the differential pair RF PCB traces must be length-matched between the RF source and the RF switch.

This primitive BPSK modulation method was chosen because of its simplicity and availability of cheap parts, as well as due to general unavailability of broadband, low-power- or low LO level upconverting mixers (ADL5375 would be a good candidate, except for its 200mA supply requirment). 

![rfclose](rfclose.jpg)

## DSP Microcontroller

The design of the DSP/MCU board is covered [here](https://github.com/szoftveres/embedded_middleware/tree/main/deployments/dsp_stm32H7).

![dspboard](https://raw.githubusercontent.com/szoftveres/embedded_middleware/refs/heads/main/deployments/dsp_stm32H7/photo.jpg)

[[go back](../)]

