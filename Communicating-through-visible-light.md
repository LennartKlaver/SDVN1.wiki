The Shine platform communicates using light. In this article we will explain how this data is transferred and why. Although it may sound a bit simple the goal is to make concepts clear without complicated theory.
Modulation basics

In visible light communication, data is encoded in variations of light, so called modulation. The purpose of modulation is twofold: data needs to be represented by some kind of signal variation, and the modulation should provide information about how to decode the data.

The first part, data encoding, is easy to understand. Take On-Off-Keying as an example: switch a lamp on when you have a binary 1 and off when you have a 0. This is one of the simplest modulation schemes from a transmitter point of view, but for the receiver this is a rather hard modulation scheme to decode. To see this, we need to look how data is received.

The receiver consists of a photodiode which signals are amplified by an op-amp, and then fed into a 12-bits analog-to-digital converter. This ADC takes momentary samples of the light intensity, triggered by the microcontroller. What the program on the microcontroller sees is thus a partly representation of the physical signal, but it still is meaningless to the system. If we take On-Off-keying as our example, we need to know when to look at the samples, and then threshold the intensity to resolve the original binary data.

![](https://github.com/LennartKlaver/SDVN1/blob/master/Documentation/signal.png)

Signal after transmission. 	

![](https://github.com/LennartKlaver/SDVN1/blob/master/Documentation/signalnoise.png)

Signal is influenced by other light sources.

![](https://github.com/LennartKlaver/SDVN1/blob/master/Documentation/sampling.png)

Signal sampling.

The hard part of decoding On Off Keying is to make the timing accurate. Imagine that your data has a lot of zeros in it, then your receiver has to keep track of time to determine how many zeros there are. In a perfect system this would not be an issue, but unfortunate accurate timing is not so easy. One interrupt at the wrong moment can make your entire receiver unstable. Therefore, Shine uses a different kind of modulation.

![](https://github.com/LennartKlaver/SDVN1/blob/master/Documentation/PulsePositionModulation.png)

Modulation in Shine

Shine uses Pulse Position Modulation, a type of modulation that encodes timing information in the data. Instead of encoding data in signal levels we encode data in pulse time. Each bit is indicated by a high pulse (LED on) for a fixed defined period, and then followed by one or two periods low (LED off) depending on the bit value. This way, timing information is passed during the high period, and data during the low period. This assures stable timing, and even more important: no flickering during transmission.

 

to be continued..