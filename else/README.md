# Else

This directory contains additional scripts used during the development and testing of the speech recognition system. The scripts cover MFCC feature extraction, comparison of preprocessing implementations and preparation of audio data for training and evaluation.

## Files

| File | Description |
|---|---|
| `create_tb_data.py` | Generates testbench input features and CNN predictions using synthetic audio signals. The generated data is used for testing the FPGA implementation. |
| `dataset_train_data.py` | Prepares the test dataset from the Google Speech Commands Dataset. It organizes audio samples into the seven output classes, including unknown commands and silence samples generated from background noise. |
| `test_MFCC.py` | Tests and compares NumPy/SciPy and TensorFlow implementations of MFCC extraction. It calculates error metrics and similarity measures to evaluate the differences between the two implementations. |

## MFCC Feature Extraction

The MFCC extraction process includes the following steps:

1. Short-Time Fourier Transform (STFT) to obtain the frequency spectrum.
2. Mel filter bank application to convert the spectrum into Mel frequency bands.
3. Logarithmic scaling of the Mel spectrogram.
4. Discrete Cosine Transform (DCT) to obtain MFCC coefficients.

The implementation uses the following parameters:

| Parameter | Value |
|---|---|
| Sample rate | 16 kHz |
| Number of MFCC coefficients | 40 |
| Number of Mel filter banks | 40 |
| FFT size | 400 |
| Hop length | 160 samples |
| Frequency range | 20–4000 Hz |
| Number of frames | 101 |

The resulting MFCC feature matrix has a shape of **40 × 101**.
