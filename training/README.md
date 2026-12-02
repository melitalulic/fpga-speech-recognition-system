

# CNN Model Training

This directory contains the scripts and files used to develop and train the CNN model for speech command recognition.

## Model Architecture

The model uses MFCC features as input, with an input shape of `(40, 101, 1)`. It consists of two convolutional blocks followed by a fully connected output layer.

| Layer | Configuration | Output Shape |
|---|---|---|
| Input | MFCC features | `(40, 101, 1)` |
| Conv2D | 12 filters, 3×3 kernel, stride 2 | `(20, 51, 12)` |
| BatchNormalization + ReLU | — | `(20, 51, 12)` |
| MaxPooling2D | 2×2 | `(10, 25, 12)` |
| Conv2D | 18 filters, 3×3 kernel, stride 1 | `(10, 25, 18)` |
| BatchNormalization + ReLU | — | `(10, 25, 18)` |
| MaxPooling2D | 2×5 | `(5, 5, 18)` |
| Flatten | — | `(450)` |
| Dropout | Rate 0.2 | `(450)` |
| Dense | 7 output units | `(7)` |

The model has **5,359 parameters**, of which 5,299 are trainable and 60 are non-trainable.

## Training Configuration

| Parameter | Value |
|---|---|
| Dataset | Google Speech Commands v0.02 |
| Number of classes | 7 |
| Number of epochs | 15 |
| Batch size | 32 |
| Optimizer | Adam |
| Learning rate | 0.001 |
| Loss function | Sparse Categorical Crossentropy |
| Train / validation / test split | 80% / 10% / 10% |

### Audio Preprocessing

Audio samples are processed at a sampling rate of 16 kHz. MFCC features are extracted using the following parameters:

| Parameter | Value |
|---|---|
| Number of MFCC coefficients | 40 |
| Number of Mel filters | 40 |
| FFT window size | 400 |
| Hop length | 160 |

### Data Augmentation

Background noise and time shifting are used to increase training data variability and improve the model's robustness.

Silence samples are also generated during training. Each batch contains 24 samples from the training dataset and 8 generated silence samples.

## Output Classes

The model recognizes seven classes:

- `silence`
- `unknown`
- `yes`
- `no`
- `on`
- `off`
- `stop`

