# ESRGAN Image Super-Resolution Project

This project uses the ESRGAN (Enhanced Super-Resolution Generative Adversarial Network) architecture to upscale low-resolution images into sharper, higher-detail outputs. It is designed for research, testing, and practical image enhancement workflows.

## Overview

ESRGAN improves image quality by using a deep residual-in-residual dense block (RRDB) network and perceptual loss-based training. The model reconstructs fine textures and edges much better than simple interpolation and standard upscaling methods.

This repository contains:

- the MRD/ESRGAN network definition in `RRDBNet_arch.py`
- the main inference script in `test.py`
- sample low-resolution inputs in `LR/`
- result outputs written to `results/`
- model files stored in `models/`

## Project Structure

- `RRDBNet_arch.py` — ESRGAN network architecture
- `test.py` — main script to run super-resolution inference
- `net_interp.py` — interpolation demo for combining model weights
- `LR/` — input low-resolution images
- `results/` — generated high-resolution outputs
- `models/` — pretrained model weights
- `figures/` — sample images and project assets

## Requirements

- Python 3.8+
- PyTorch
- NumPy
- OpenCV
- Rasterio
- Matplotlib

Install the dependencies:

```bash
pip install torch numpy opencv-python rasterio matplotlib
```

## Setup

1. Clone this repository.
2. Place your low-resolution image(s) in the `LR/` folder.
3. Download the pretrained ESRGAN model weights and put them in the `models/` folder.
4. Run the project:

```bash
python test.py
```

## Output

The generated high-resolution results are saved in the `results/` folder.

## Notes

- Large model weights are not committed to GitHub by default to keep the repository lighter.
- Download the `.pth` model files separately and place them in `models/` before running inference.
- This project is based on the ESRGAN implementation and is intended for experimentation and image enhancement use cases.

## License

This project is provided for educational and research use. Please check the original project license and any model usage constraints before commercial deployment.
