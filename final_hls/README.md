# Final HLS

This directory contains the High-Level Synthesis (HLS) project used to convert the trained CNN model into a hardware implementation for the PYNQ-Z2 FPGA platform. The model was converted using **hls4ml** with the **Vitis** backend.

## Fixed-Point Precision

Fixed-point arithmetic was used instead of floating-point arithmetic to reduce hardware resource usage while maintaining sufficient numerical precision.

The HLS implementation uses `ap_fixed<W,I>`, where `W` represents the total bit width and `I` represents the number of integer bits, including the sign bit.

The following precision settings were used:

| CNN component | Fixed-point precision |
|---|---|
| Input layer | `ap_fixed<20,10>` |
| Convolutional layer weights, biases and outputs | `ap_fixed<18,8>` |
| Convolutional layer accumulators | `ap_fixed<26,12>` |
| Output layer weights and biases | `ap_fixed<18,8>` |
| Output layer accumulator | `ap_fixed<26,12>` |
| Output layer result | `ap_fixed<24,12>` |

The base precision is `ap_fixed<20,10>`, providing 20 bits in total, with 10 integer bits and 10 fractional bits.

## HLS Configuration

| Parameter | Value |
|---|---|
| Conversion tool | hls4ml |
| Backend | Vitis |
| FPGA device | `xc7z020clg400-1` |
| Clock period | 20 ns |
| Clock frequency | 50 MHz |
| Data interface | `io_stream` |

#### Clock Configuration Note

During development, the clock frequency was set to 50 MHz (20 ns clock period).
Later I discovered that this clock configuration was causing issues with the PYNQ-Z2 audio codec and audio resampling.
