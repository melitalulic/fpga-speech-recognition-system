# PYNQ

This directory contains the files needed to run the speech recognition system on the PYNQ-Z2 board, as well as scripts for system evaluation.

## Requirements

The following hardware and software are required:

- **Board:** PYNQ-Z2 (AMD Zynq-7020)
- **PYNQ version:** 3.1.1
- **Python version:** 3.10.4
- **SD card:** Minimum 8 GB

### PYNQ Setup

1. Download the **PYNQ-Z2 v3.1.1 SD card image** from the [official PYNQ website](https://www.pynq.io/boards.html).
2. Write the image to a microSD card.
3. Insert the microSD card into the PYNQ-Z2 board.
4. Set the boot mode to SD card and power on the board.
5. Connect to the board and open Jupyter Notebook.

For detailed setup instructions, see the [PYNQ-Z2 Setup Guide](https://pynq.readthedocs.io/en/v3.1/getting_started/pynq_z2_setup.html).

## Files

| File | Description |
|---|---|
| `final_main.ipynb` | Main Jupyter Notebook used to run the speech recognition system. |
| `final.bit` | FPGA bitstream used to configure the programmable logic. |
| `final.hwh` | Hardware description file associated with the bitstream. |
| `eval_latency.ipynb` | Notebook used to evaluate system latency. |
| `eval_precision.ipynb` | Notebook used to evaluate system precision. |
| `static_eval_prec.ipynb` | Notebook for precision evaluation using the dataset. |

## Audio Processing and MFCC Extraction

The system records audio through the PYNQ-Z2 audio codec using a microphone. The input audio is sampled at 48 kHz and resampled to 16 kHz before feature extraction.

MFCC features are extracted using the following steps:

1. Audio signal preprocessing and normalization.
2. Short-Time Fourier Transform (STFT) to obtain the frequency spectrum.
3. Mel filter bank application to convert the spectrum into Mel frequency bands.
4. Logarithmic scaling of the Mel spectrogram.
5. Discrete Cosine Transform (DCT) to obtain MFCC features.

The system uses 40 Mel filter banks and extracts 40 MFCC coefficients over 101 frames. The resulting feature matrix has a shape of **40 × 101**.

## Model Configuration

| Parameter | Value |
|---|---|
| Target commands | `yes`, `no`, `on`, `off`, `stop` |
| Output classes | 7 |
| MFCC coefficients | 40 |
| Mel filter banks | 40 |
| Number of frames | 101 |
| Input shape | 40 × 101 |
| Audio input sample rate | 48 kHz |
| Model sample rate | 16 kHz |
| FFT size | 400 |
| Hop length | 160 samples |
| Audio window | 1 second |
| Processing step | 0.1 seconds |

The seven output classes are `silence`, `unknown`, `yes`, `no`, `on`, `off` and `stop`.

## System Evaluation

The evaluation notebooks use audio files stored in the `test_audio` directory. The evaluation scripts process the audio files, compare predicted labels with their actual labels and calculate classification metrics. The evaluation results include classification metrics, confusion matrices and latency measurements.

## Test Dataset

The `static_eval_prec.ipynb` notebook uses a test dataset stored in the `test_audio` directory.

Before running the evaluation, download the **Google Speech Commands Dataset v2.0.0** and extract the required test audio files into `test_audio`.

The directory should have the following structure:

```text
PYNQ/
├── final_main.ipynb
├── final.bit
├── final.hwh
└── test_audio/
    ├── silence/
    ├── unknown/
    ├── yes/
    ├── no/
    ├── on/
    ├── off/
    └── stop/
