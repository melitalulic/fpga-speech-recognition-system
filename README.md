# Smart Home System with Speech Command Recognition on FPGA

This project was developed as an **undergraduate thesis** at the University of Rijeka, Faculty of Engineering.

The project presents a smart home simulation using speech recognition to control selected functions. A lightweight Convolutional Neural Network (CNN) is implemented on the PYNQ-Z2 FPGA platform to recognize predefined voice commands. The main goal was to develop a speech recognition model, convert it into a hardware implementation and evaluate its performance on an FPGA platform.

## Overview

The system uses a Keyword Spotting (KWS) approach to recognize spoken commands. Audio signals are acquired through a microphone, preprocessed and converted into Mel-Frequency Cepstral Coefficients (MFCC), which serve as input to the CNN model.

The model classifies the input into one of seven classes. Based on the recognized command, the system performs the corresponding action in a smart home simulation.

## Project Structure

The project is organized into several directories, each containing files for a specific part of the system:

- `PYNQ` – Contains the files needed to run the system on the PYNQ-Z2 board, as well as scripts for system evaluation.
- `else` – Contains additional scripts used during development and testing.
- `evaluations` – Contains files used to evaluate the trained CNN model.
- `training` – Contains the scripts and files used to develop and train the CNN model.
- `final_hls` – Contains the High-Level Synthesis (HLS) project used to generate the hardware implementation of the CNN model.

For more information about the files and how to use them, see the README file in each directory.

### Dataset Setup

Before running `train_model.py` in the `training` directory, download the **Google Speech Commands Dataset v0.02**, extract it, and place it in the `data` directory, because of the dataset path.

## Features

- Speech command recognition
- Audio signal preprocessing
- MFCC feature extraction
- CNN-based command classification
- FPGA-based neural network inference
- Smart home simulation using LEDs

## Supported Commands

| Command | Function |
|---|---|
| `ON` | Turns on all four LEDs |
| `OFF` | Turns off all four LEDs |
| `YES` | Starts RGB LED blinking |
| `NO` | Stops RGB LED blinking |
| `STOP` | Stops the system |
| `SILENCE` | Detects silence |
| `UNKNOWN` | Detects unrecognized commands |

## CNN Model Architecture

A lightweight CNN model was developed for speech command recognition. It consists of two convolutional blocks followed by a fully connected output layer.

The model uses MFCC features with an input shape of **40 × 101 × 1** and has the following architecture:

| Layer | Configuration |
|---|---|
| Input | 40 × 101 × 1 |
| Conv2D | 12 filters, 3 × 3 kernel, stride 2 |
| BatchNormalization + ReLU | — |
| MaxPooling2D | 2 × 2 |
| Conv2D | 18 filters, 3 × 3 kernel, stride 1 |
| BatchNormalization + ReLU | — |
| MaxPooling2D | 2 × 5 |
| Flatten | — |
| Dropout | 0.2 |
| Dense | 7 output units |

**Model parameters:**

| Parameter | Value |
|---|---:|
| Total parameters | 5,359 |
| Trainable parameters | 5,299 |
| Non-trainable parameters | 60 |
| Number of output classes | 7 |

## System Architecture

The system uses both the Processing System (PS) and Programmable Logic (PL) of the PYNQ-Z2 board.

**Processing System (PS):**
- Audio acquisition through the microphone and audio codec
- Audio preprocessing and resampling
- MFCC feature extraction
- Data transfer to the FPGA using DMA
- Processing of classification results

**Programmable Logic (PL):**
- CNN model implementation
- Neural network inference
- Output generation for command classification

The CNN model was converted into a hardware implementation using **hls4ml** and the **Vitis HLS** backend, then integrated into the PYNQ-Z2 platform.

## Evaluation Results

The system was evaluated in terms of classification performance, processing latency and FPGA resource utilization.

### Classification Performance

The Keras model and FPGA implementation were evaluated in real-time using the same microphone and evaluation setup. This comparison was used to assess the impact of the FPGA implementation and differences in audio preprocessing on classification performance.

| Metric | Keras Model | FPGA System | Difference |
|---|---:|---:|---:|
| Accuracy | 77.9% | 65.7% | −12.2 pp |
| Precision | 80.2% | 82.8% | +2.6 pp |
| Recall | 77.9% | 65.7% | −12.2 pp |
| F1-score | 77.3% | 67.7% | −9.6 pp |

The FPGA implementation achieved an accuracy of **65.7%**, compared to **77.9%** for the original Keras model. The decrease in accuracy was mainly associated with differences in audio acquisition and preprocessing, as well as the challenges of real-time operation on the FPGA platform.

Although the FPGA system achieved lower accuracy and recall, its precision increased by 2.6 percentage points.

### Static Evaluation

The FPGA system was also evaluated using a prepared test dataset from Google Speech Commands v0.02.

| Metric | Result |
|---|---:|
| Accuracy | 87.5% |
| Precision | 74.4% |
| Recall | 82.2% |
| F1-score | 77.1% |

The static evaluation achieved higher accuracy than the real-time evaluation. This demonstrates the influence of audio acquisition, signal positioning and environmental noise on speech recognition performance.

### System Latency

The average response time was measured from audio acquisition to the execution of the corresponding command.

| Processing Stage | Average Latency |
|---|---:|
| Audio acquisition and preprocessing | 204.63 ms |
| MFCC feature extraction | 19.01 ms |
| FPGA inference and DMA transfer | 4.56 ms |
| Output processing and command execution | 1.05 ms |
| **Total system latency** | **229.25 ms** |

The CNN inference and DMA transfer on the FPGA take only **4.56 ms**, while most of the total processing time is spent on audio acquisition and preprocessing.

### FPGA Resource Utilization

The hardware implementation was evaluated using the resource utilization report generated by AMD Vivado.

| Resource | Used | Available | Utilization |
|---|---:|---:|---:|
| LUT | 36,532 | 53,200 | 68.67% |
| FF | 63,780 | 106,400 | 59.94% |
| BRAM | 67.5 | 140 | 48.21% |
| DSP | 36 | 220 | 16.36% |

The implementation fits within the available resources of the PYNQ-Z2 FPGA.

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy / SciPy
- hls4ml
- AMD Vitis HLS
- AMD Vivado
- PYNQ

## Hardware

- PYNQ-Z2 development board (Zynq-7020)
- Microphone
- Onboard audio codec
- LEDs

## Undergraduate Thesis

This project was developed as an undergraduate thesis at the University of Rijeka, Faculty of Engineering.

**Thesis:** [Smart Home System with Speech Command Recognition on an FPGA Platform](https://urn.nsk.hr/urn:nbn:hr:190:936715)

