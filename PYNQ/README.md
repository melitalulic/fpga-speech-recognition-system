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
