# 400 MHz - 6 GHz BPSK RF Transceiver

[[go back](../)]

## Introduction

Many digital transceivers are readily available as a single-chip solution, usually made for one or more popular frequency bands. However these platforms don't give an opportunity to make tweaks and changes to their inner workings, so consequently cannot be used for experimentation, or for trying out different concepts. This project tries to fill that gap, and also provides a very broad radio frequency coverage, giving opportunity to make experiments (with license, or at low power on ISM bands, complying with local rules) on frequencies up to 6 GHz. It makes use of fundamental RF- and analog components (mixers, PLL, IF amplifiers, etc..), and DSP software within an STM32 microcontroller.

![sys](sys.jpg)

## Design

When building a basic, simple digital transceiver from scratch, usually three fundamental modulation methods are available: ASK, FSK and PSK. Of these three, PSK is the simplest from hardware perspective; transmitting PSK only requires transmitting in- and out pf phase of the RF signal, which can be done with an RF swith - for all other cases, *at least* a suitable broadband upconverting mixer is necessary. Receiving PSK requires carrier synchronization between the receiver and transmitter, this can be done using a [Costas-loop](https://en.wikipedia.org/wiki/Costas_loop) (in software, below).

Because I wanted to make the hardware architecture of the receiver as simple as possible (single MAX2871 PLL for continuous tuning between 24 MHz - 6 GHz), I chose the zero-IF architecture.

[![schem_thumb](schem_thumb.png)](schem.pdf)

## Zero-IF receiver

A zero-IF receiver directly downconverts the RF signal to complex baseband I an Q signal paths (0° and 90°) using two RF mixers. A carrier mismatch between the transmitter and receiver manifests itself as a continuous phase rotation. Luckily, an off-the-shelf RF downconverting mixer (ADL5380) is available; inside, it splits the LO in quadrature over a broad frequency range (using polyphase filters), and downconverts the RF signal into I and Q baseband paths.

![adl5380](adl5380.png)

One of the most common problem with zero-IF receivers is the theoretical necessity of DC coupling of the baseband signal all the way from the mixer to the ADC through high-gain IF stages. A high-gain baseband DC amplifier can turn a small mixer DC offset into a massive DC overload at the ADCs. However, if there's plenty of digital symbol (and subsequently phase) transition in the tranmsitted signal, the received baseband I and Q signals will have sufficient AC content (as [this very inspirational artcle](https://s53mv.s56g.net/archive/p024.pdf) describes) to be able to pass through a high-gain, but AC coupled baseband amplifier. This AC content can be added by the transmitter using e.g. [scrambling/whitening](https://en.wikipedia.org/wiki/Scrambler) or [Manchester-coding](https://en.wikipedia.org/wiki/Manchester_code)

Receiver block diagram:

[![block_diagram](BPSK_Rx_block_diagram.png)](BPSK_Rx_block_diagram.png)

DSP code: [bpsk_transceiver.c](https://github.com/szoftveres/embedded_middleware/blob/main/deployments/dsp_stm32H7/Src/bpsk_transceiver.c)

Continuous baseband phase rotation (caused by mismatched carrier between the transmitter and receiver) is de-rotated in [STM32 software](https://github.com/szoftveres/embedded_middleware/blob/main/deployments/dsp_stm32H7/Src/bpsk_transceiver.c) using a [Costas-loop](https://en.wikipedia.org/wiki/Costas_loop). A Costas-loop is able to track slow phase rotation (using its NCO and complex multiplier), and changes state when an *abrupt* 180° phase switch (BPSK symbol transition) happens. The difference between a phase change due to BPSK modulation vs. phase change due to carrier phase rotation, is the slew rate. Therefore, robust symbol transition detection requires broadband IF stages (MCP6292 10 MHz opamps) and high ADC sample.

Oscilloscope picture (time domain, and X-Y mode) showing phase rotation and abrupt 180° BPSK bit transitions. The probes are connected to the I and Q outputs if the IF amplifiers:

![scope_yt](scope_yt.jpg)  ![scope_xy](scope_xy.jpg)

In this receiver, the ADC sampling rate is 160ksps and the Costas-loop has a phase angle resolution of 22.5° (1/16 of a full circle), consequently it can track up to +/- 10 kHz carrier offset; The MAX2871 PLL can be tuned in 10 kHz steps, so digital radio link can be established as long as the receiver is tuned to either of the adjacent frequencies (within 10 kHz) of a transmitter's mismatched carrier.

The IF amplifiers have 40 dB gain, and a pass-band between 200 Hz and 100 kHz.

Using 160 ksps ADCs, the theoretical maximum symbol rate is 80 kbaud, however the bottleneck is the signal processing throughput capability of the STM32 microcontroller. Therefore symbol rate is limited to 4 kbaud, which allows convenient oversampling and matched filtering of the symbols in the [receiver DSP code](https://github.com/szoftveres/embedded_middleware/blob/main/deployments/dsp_stm32H7/Src/bpsk_transceiver.c).

### Sensitivity and dynamic range

The on-board TRF37A73 LNA has at least +10 dB of gain up to 6 GHz, the ADL5380 mixer has a voltage conversion gain of +6 dB on average. The IF amplifiers have ~100 kHz bandwidth and +40 dB gain. Therefore, 100 kHz wide thermal noise (-124 dBm) results in -68 dBm (250 uVpp) noise signal at the ADC inputs. Full-scale voltage of the 16-bit ADCs is 2.5Vpp, meaning that the 250 uVpp noise level theoretically captures the first 2-3 LSB bits of the ADC.

Usually however the ADCs have less effective number of bits (ENOB) than 16, depending on the settings. Also, reception sensitivity is negatively affected by the low-frequency group delay distortion of the IF stages near the AC cutoff, as well as by the imperfect performance of the ADC residual DC offset removal blocks in the DSP code. Consequently, there's plenty of room for additional low-noise RF amplification before the receiver, to achieve theoretical maximum range.

Maximum (ADC clipping limited) RF power level at the receiver LNA input is approximately -44 dBm, this is still well tolerated by the LNA and the mixer. In practice, the DSP is still able to demodulate slightly distorted (+3 dB above ADC clipping) but strong signals. Usually an automatic gain control (AGC) is used in receivers for increased dynamic range, however I mainly rely on the dynamic range of the 16 bit ADCs, mostly for simplicity, and also for being able to obtain absolute RSSI readings. Being able to cover 1:100 distance ratio in free space requires 40 dB dynamic range from the receiver, this can be achieved with a 7-bit ENOB ADC.

### FM and FSK demodulation

Integrating the NCO control signal over a fixed time period results in the carrier offset (the Costas-loop can track to +/- 10 kHz). The Costas-loop runs at 160 ksps, so accumulating the VCO tuning (+1 or -1) for 16 steps (essentially decimating by 16) results in 10 ksps 4-bit resolution audio, which is sufficient for voice, and can be directly sent to a DAC. Similarly, setting the integration time to the FSK symbol time, and accumulating the phase rotation within this time window results in a positive or negative number, which can be used to decode binary FSK data, at any bit rate, up to 80 kbaud/s. 

## BPSK Transmitter

The modulator is a two-way RF switch (Qorvo QPC6324, operated by the MCU) which selects either the in-phase or the out-of-phase signal output of the main RF PLL (MAX2871 PLL), and puts it on the Tx port. For good I/Q balance at the highest carrier frequencies, the differential pair RF PCB traces must be length-matched between the RF source and the RF switch.

This primitive BPSK modulation method was chosen for simplicity as well as because its perfect fit for purpose. The main MCU only has one DAC, which precludes any I/Q baseband signal to be generated.

Without further amplification, the output power is less than 1 mW (0 dBm). 

![rfclose](rfclose.jpg)

## DSP Microcontroller

To accurately capture the phase of the baseband signal, sampling and A/D conversion of the I and Q channels must happen at the exact same time. The STM32H line microcontrollers feature a *dual simultaneous mode*, which can be enabled on ADC1 and ADC2; in this configuration, triggering ADC1 starts a conversion on both channels. 

The design of the DSP/MCU board is covered [here](https://github.com/szoftveres/embedded_middleware/tree/main/deployments/dsp_stm32H7).

![dspboard](https://raw.githubusercontent.com/szoftveres/embedded_middleware/refs/heads/main/deployments/dsp_stm32H7/photo.jpg)

[[go back](../)]

