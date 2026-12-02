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
| Samples per batch | 24 training samples + 8 generated silence samples |
| Optimizer | Adam |
| Learning rate | 0.001 |
| Loss function | Sparse Categorical Crossentropy |
| Train / validation / test split | 80% / 10% / 10% |

### Training Procedure

The model is trained for **15 epochs**, with each epoch representing one pass through the training dataset. Audio samples are processed in batches of 32.

A custom `SpeechCommandsDataGenerator`, based on `tf.keras.utils.Sequence`, is used to retrieve, organize, and preprocess the audio samples. Its `__getitem__` method loads the audio data and performs the required preprocessing when a batch is requested.

Each batch consists of:
- **24 audio samples** retrieved from the training dataset.
- **8 generated silence samples** representing the `silence` class.

This approach ensures that silence samples are included throughout training without requiring them to be stored as regular audio files in the training dataset.

## Audio Preprocessing

Audio samples are processed at a sampling rate of 16 kHz. MFCC features are extracted using the following parameters:

| Parameter | Value |
|---|---|
| Sampling rate | 16 kHz |
| Number of MFCC coefficients | 40 |
| Number of Mel filters | 40 |
| FFT window size | 400 |
| Hop length | 160 |
| Frequency range | 20–4000 Hz |
| Number of frames | 101 |

### Data Augmentation

Background noise and time shifting are used to increase training data variability and improve the model's robustness.

Silence samples are generated during training and included in each batch, as described above.

## Output Classes

The model recognizes seven classes:

- `silence`
- `unknown`
- `yes`
- `no`
- `on`
- `off`
- `stop`
