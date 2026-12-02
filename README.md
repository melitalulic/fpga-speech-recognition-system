# Smart Home System with Speech Command Recognition on FPGA

This project was developed as an **undergraduate thesis** at the University of Rijeka, Faculty of Engineering.

The project presents a smart home simulation that uses speech recognition to control selected home functions. A Convolutional Neural Network (CNN) is implemented on the PYNQ-Z2 FPGA platform to recognize predefined voice commands. The recognized commands are used to simulate smart home actions, such as turning lights on and off.

## Overview

The system uses a Keyword Spotting (KWS) approach to recognize spoken commands. Audio signals are processed and converted into Mel-Frequency Cepstral Coefficients (MFCC), which serve as input to the CNN model.

The model classifies the input into one of seven classes. Based on the recognized command, the system performs the corresponding smart home action.

## Project Structure

The project is organized into several directories, each containing files for a specific part of the system:

- `PYNQ` – Contains the files needed to run the system on the PYNQ-Z2 board, as well as scripts for system evaluation.
- `else` – Contains additional scripts used during development and testing.
- `evaluations` – Contains files used to evaluate the trained CNN model.
- `training` – Contains the scripts and files used to develop and train the CNN model.
- `final_hls` – Contains the High-Level Synthesis (HLS) project used to generate the hardware implementation of the CNN model.

For more information about the files and how to use them, see the README file in each directory.

### Dataset Setup

Before running certain scripts, download the **Google Speech Commands Dataset v2.0.0**, extract it, and place it in the `data` directory.

## Features

- Speech command recognition
- Audio signal preprocessing
- MFCC feature extraction
- CNN-based command classification
- FPGA-based neural network inference
- Smart home simulation with LED-based light control

## Supported Commands

| Command | Function |
|---|---|
| `ON` | Turn on the LEDs |
| `OFF` | Turn off the LEDs |
| `YES` | Simulate air conditioner control |
| `NO` | Simulate air conditioner control |
| `STOP` | Stop the system |
| `SILENCE` | Silence detection |
| `UNKNOWN` | Unknown command detection |

## System Architecture

The system uses both the Processing System (PS) and Programmable Logic (PL) of the PYNQ-Z2 board.

**Processing System (PS):**
- Audio acquisition
- Audio preprocessing
- MFCC feature extraction
- Data transfer to the FPGA

**Programmable Logic (PL):**
- CNN model implementation
- Neural network inference
- Voice command classification

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy / SciPy
- hls4ml
- AMD Vitis HLS
- AMD Vivado
- PYNQ

## Hardware

- PYNQ-Z2 development board
- Microphone

## Model and Evaluation

The CNN model contains **5,359 parameters** and uses MFCC features with an input shape of **40 × 101**.

| Metric | Result |
|---|---:|
| Classification accuracy | 65.7% |
| Total system latency | ~229.25 ms |
| Number of parameters | 5,359 |

## Undergraduate Thesis

This project was developed as an undergraduate thesis at the University of Rijeka, Faculty of Engineering.

**Thesis:** [Smart Home System with Speech Command Recognition on an FPGA Platform](https://urn.nsk.hr/urn:nbn:hr:190:936715)
