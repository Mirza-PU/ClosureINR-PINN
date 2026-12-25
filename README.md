# ClosureINR-PINN

Continuous closure-invariant neural fields and exact Bessel-$I_0$ de-biasing for Very Long Baseline Interferometry (VLBI).

This repository contains the PyTorch code, five-seed evaluation logs, and plotting scripts accompanying the paper *"ClosureINR-PINN: Continuous Closure-Invariant Neural Fields and Exact Bessel-$I_0$ De-Biasing for Very Long Baseline Interferometry."*

## Overview

The codebase reproduces and benchmarks two components from Event Horizon Telescope (EHT) Paper IV (2019, *ApJL*, 875, L4, `doi:10.3847/2041-8213/ab0e85`) without labeled training data or precomputed GRMHD dictionaries:

1. **Closure-only imaging (Appendix C.1):** A low-frequency Fourier-feature coordinate neural field (`n_freqs=3`) constrained directly by the van Cittert–Zernike forward operator, gain-invariant closure phases ($\chi^2_{\mathrm{CP}}$) and log closure amplitudes ($\chi^2_{\log\mathrm{CA}}$), exact total-flux conservation, and analytic autograd TV/TSV regularization. Benchmarked over five seeds (`42–46`) against a matched discrete $64\times 64$ pixel grid with finite-difference TV/TSV.
2. **Ring-diameter de-biasing (Appendix G):** An exact exponentially scaled Bessel-$I_0$ inverse solver that fits the full radial profile rather than a single noisy peak, evaluated across beam widths ($\alpha = 5\text{--}25\,\mu\mathrm{as}$) and thermal noise levels ($0.5\%\text{--}5.0\%$).

## Key Results (5-seed medians, CUDA)

- **Closure fit:** `ClosureINR-PINN` clears the Paper IV Top Set threshold ($\chi^2 < 2.0$) on all four synthetic morphologies (Ring, Crescent, Disk, Double Gaussian), whereas the discrete $64\times 64$ grid fails $\chi^2_{\log\mathrm{CA}} < 2.0$ on three of four models.
- **Noise sweep ($\alpha = 20.0\,\mu\mathrm{as}$, $d_{\mathrm{true}} = 44.00\,\mu\mathrm{as}$):** The exact Bessel-$I_0$ PINN keeps the median absolute diameter error between $0.0041\,\mu\mathrm{as}$ and $0.0407\,\mu\mathrm{as}$, reducing error by $56.5\times$ to $224.2\times$ relative to the leading-order analytical correction.

## Requirements

- Python 3.9+
- PyTorch (CUDA recommended)
- NumPy
- Matplotlib

## Author

Mirza Mudassar Hussain  
Institute of Mathematics, University of the Punjab, Lahore 54590, Pakistan  
ORCID: `0009-0002-1897-5458` | Email: `mudasser.mh@gmail.com`
