# Error Correction Using GNU Radio

This project is an implementation of **Low-Density Parity-Check (LDPC) codes** in GNU Radio to evaluate their effectiveness in error correction over noisy communication channels.

## Overview

The system uses **Binary Phase Shift Keying (BPSK)** modulation to transmit data values ranging from 0-255.

The transmission process works as follows:

- Data is packed into 8-bit bytes
- Bits are mapped to signal values of [-1, 1]
- These values represent 180° phase shifts used in BPSK modulation
- Additive Gaussian noise is introduced to simulate channel interference and data corruption
- A noise slider allows for real-time adjustment of channel noise levels
- A BER (Bit Error Rate) plot is included to visualize transmission accuracy

The project compares transmission performance with and without LDPC error correction under varying noise conditions.

---

## Results

With a noise amplitude of 0.5, the LDPC implementation significantly improves transmission reliability compared to the unencoded signal.

![Demo Image 1](assets/demo1.png)

As the noise amplitude approaches 0.7, the LDPC decoder begins to experience noticeable transmission errors. However, these errors are still small compared to the raw values (an error rate of approximately 10<sup>-4</sup>, compared to 10<sup>-0.5</sup> without LDPC correction.)

![Demo Image 2](assets/demo2.png)

---

## BER Comparison

The figure below shows the Bit Error Rate comparison between encoded and unencoded transmission.

![Demo GIF](assets/demo.gif)

---

## GNU Radio Flowgraph

Below is the GNU Radio flowgraph for this project.

![Flowgraph](assets/flowgraph.png)



:)
