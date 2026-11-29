# SVD Image Compression and Denoising

An experimental Python implementation exploring **Singular Value Decomposition (SVD)** for low-rank grayscale image compression, energy spectrum analysis, and spectral truncation denoising under additive white Gaussian noise (AWGN).

## Overview

Using Economy SVD ($A = U \Sigma V^\top$), a $1440 \times 960$ grayscale image ($r = 960$ singular values) is decomposed into rank-one outer product components to evaluate:

1. **Low-Rank Approximation & Compression:** Reconstructing the image across varying ranks $k$ and verifying empirical Frobenius norm errors against Eckart–Young–Mirsky theoretical bounds.
2. **Singular Value Decay & Energy Capture:** Measuring cumulative Frobenius energy to identify the $95\%$ energy threshold ($k_{95} = 5$, achieving a $115.15:1$ compression ratio) versus perceptual edge/texture recovery at higher ranks.
3. **Noise Suppression via Spectral Truncation:** Corrupting the image with AWGN ($\sigma = 25$) and sweeping truncation ranks to find the optimal bias–variance trade-off ($k^* = 55$, improving PSNR by $+5.22\text{ dB}$ to $25.39\text{ dB}$).

## Repository Structure

```text
.
├── figures/                         # Generated plots and visual comparisons
│   ├── kaiser.jpg                   # Source RGB image
│   ├── kaiser_BW.jpg                # Grayscale input (1440 x 960)
│   ├── kaiser_original.png          # Reference grayscale plot
│   ├── kaiser_rank_5.png            # Rank-5 approximation (95% energy)
│   ├── kaiser_rank_20.png           # Rank-20 approximation
│   ├── kaiser_rank_50.png           # Rank-50 approximation
│   ├── kaiser_rank_100.png          # Rank-100 approximation
│   ├── task2_singular_value_decay.png
│   ├── task2_cumulative_energy.png
│   ├── task3_psnr_curve.png
│   ├── task3_kaiser_noisy.png
│   └── task3_kaiser_denoised.png
├── src/                             # Experiment scripts (update path as needed)
├── .gitignore
└── README.md
```

## Requirements

- Python 3.8+
- `numpy`
- `matplotlib`
- `Pillow` / `opencv-python` (for image I/O)

Install dependencies via:

```bash
pip install numpy matplotlib pillow
```

## Usage

Run the experiment script(s) to compute the Economy SVD, generate rank-$k$ reconstructions, evaluate Frobenius errors and PSNR curves, and export figures into `figures/`:

```bash
python main.py
```

## Key Experimental Results

| Metric / Experiment | Value |
| :--- | :--- |
| **Input Dimensions ($m \times n$)** | $1440 \times 960$ (`float64`, intensities in $[0, 255]$) |
| **Total Singular Values ($r$)** | $960$ |
| **$95\%$ Frobenius Energy Rank ($k_{95}$)** | $5$ ($115.15:1$ compression ratio) |
| **Optimal Denoising Rank ($k^*$ at $\sigma = 25$)** | $55$ |
| **Denoised PSNR Improvement** | $+5.22\text{ dB}$ (up to $25.39\text{ dB}$) |

## Image Attribution

- Test image: *Jack Russell Terrier* ("Kaiser"), photographed by Plank (2008), sourced from Wikimedia Commons.