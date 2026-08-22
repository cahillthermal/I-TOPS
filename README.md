# I-TOPS: Immersion thermo-optic phase spectroscopy

**I-TOPS** is a Python library and solver suite for bidirectional frequency-domain thermal transport modeling, beam deflection integrals, signal processing, and material property parameter estimation
---

## 📋 Features

- **Multi-layer Thermal Transport Solver**: Solves thermal wave propagation across layered media (bulk liquid/transparent upper layer, thin-film interfaces, and substrate stack) using Hankel/spatial frequency transfer matrix methods.
- **Photothermal Deflection Modeling**: Computes complex beam deflection angle $\theta$ caused by laser-induced thermo-optic gradient ($\frac{dn}{dT}$) in transparent media using Gauss-Legendre quadrature integration.
- **Fast Parameter Fitting**:
  - **Substrate Analysis**: Rapid determination of substrate/film thermal conductivity ($\lambda$) via root-finding (Brent's method).
  - **Transparent Media Analysis**: Simultaneous fitting of thermal conductivity ($\lambda_{up}$) and thermo-optic coefficient ($\frac{dn}{dT}$) with 95% confidence intervals via bounded non-linear least squares.
- **Instrument Signal Corrections**: Features complex phase and amplitude leakage correction for lock-in amplifier measurements.
- **Steady-State Heating Estimation**: Integrates zero-frequency response to compute steady-state thermal rise under pump/probe laser irradiation.

---

## 📁 Repository Structure

| File | Description |
| --- | --- |
| [`itops_core.py`](itops_core.py) | Core physics module containing BiFDTR thermal model ([`bifdtr_bo_temp()`](itops_core.py:15)), probe deflection calculation ([`theta_dndT_model()`](itops_core.py:108)), steady-state heat solver ([`ss_heat()`](itops_core.py:159)), complex signal leakage correction ([`datacorrection_complex_leaking()`](itops_core.py:185)), and dataset reader ([`get_data_out_in_ratio_f_vsum()`](itops_core.py:200)). |
| [`Main_transparent.py`](Main_transparent.py) | Main executable script for analyzing transparent materials/liquids. Fits $\lambda_{up}$ and $\frac{dn}{dT}$ from frequency-domain in-phase, out-of-phase, or phase-ratio signals. |
| [`Main_substrate.py`](Main_substrate.py) | Main executable script for amplitude-based thermal property extraction of substrate or film layers using Brent's method. |

---

## ⚙️ Requirements & Installation

### Prerequisites

Ensure you have Python 3.8+ installed along with the required dependencies:

```bash
pip install numpy scipy matplotlib
```

### Dependencies
- [`numpy`](itops_core.py:8) — Array operations and vectorization
- [`scipy`](itops_core.py:9) — Numerical integration (`quad`, `polynomial.legendre`), root-finding (`root_scalar`), least-squares optimization (`least_squares`), and statistical distributions
- [`matplotlib`](Main_substrate.py:13) — Plotting and visualization of fitted results

---

## 🚀 Quick Start & Usage

### 1. Analyzing Transparent Materials / Liquids

To fit the thermal conductivity ($\lambda$) and thermo-optic coefficient ($\frac{dn}{dT}$) of a transparent upper medium (e.g., PDMS, liquids):

```bash
python Main_transparent.py
```

This script will:
1. Load experimental frequency-sweep lock-in data (`Vin`, `Vout`, `f`, `V_SUM`).
2. Apply complex phase and amplitude instrument leakage corrections.
3. Perform non-linear least-squares fitting using [`scipy.optimize.least_squares`](Main_transparent.py:178).
4. Output fitted parameters with 95% confidence intervals and save diagnostic plots (`fitting_result.png`).

### 2. Substrate / Thin Film Thermal Conductivity Fitting

To measure target substrate or film thermal properties using single/multi-frequency amplitude data:

```bash
python Main_substrate.py
```

This script will:
1. Process lock-in amplitude signals and optical setup constants.
2. Utilize Brent's method via [`scipy.optimize.root_scalar`](Main_substrate.py:111) to isolate target thermal conductivity within milliseconds.
3. Save amplitude sensitivity curves to `fitting_result_amp.png`.

### 3. Using as a Library

You can import [`itops_core`](itops_core.py) directly into custom data processing pipelines:

```python
import numpy as np
import itops_core

# Compute complex deflection angle theta across modulation frequencies
freqs = np.logspace(2, 6, 50)
theta = itops_core.theta_dndT_model(
    dndT=-3.86e-4,
    freq=freqs,
    lambda_down=[91.0, 91.0, 91.0],
    C_down=[3.95e6, 3.95e6, 3.95e6],
    h_down=[70e-9, 1e-9, 250e-9],
    eta_down=[1.0, 1.0, 1.0],
    lambda_up=0.23,
    C_up=1.7e6,
    h_up=0.8e-3,
    eta_up=1.0,
    r_rms=12.8e-6,
    C_probe=0.65,
    A_pump=0.005,
    xoffset=13.5e-6
)
```

---
