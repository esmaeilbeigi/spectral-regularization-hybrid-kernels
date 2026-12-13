# spectral-regularization-hybrid-kernels
# Controlled Experiments for Hybrid Gaussian–Matérn Kernels

Code accompanying the paper:

**Spectral Regularization via Adaptive Hybrid Kernels: Theory and Controlled Benchmarks in Classical and Deep Kernel Learning**

This repository contains the controlled experiments used in the paper.  
All experiments are provided as self-contained Google Colab notebooks.

## Contents

| Notebook | Description |
|----------|-------------|
| `gpr_controlled_experiment_colab.ipynb` | Controlled Gaussian Process Regression experiments (smooth and low-regularity targets) |
| `ksvm_controlled_experiment_colab.ipynb` | Nested cross-validation for Kernel SVM (Iris, Wine, Breast Cancer, collinear stress test) |
| `kpca_controlled_experiment_colab.ipynb` | Kernel PCA: spectral analysis + downstream classification task |
| `dkl_controlled_experiment_colab.ipynb` | Deep Kernel Learning on the Buchwald–Hartwig dataset (GPU recommended) |

## Convention

All notebooks use the hybrid kernel

\[
K_\alpha = (1-\alpha)\,K_{\mathrm{RBF}} + \alpha\,K_{\mathrm{Matérn}}
\]

where \(\alpha = 0\) corresponds to the pure Gaussian (RBF) kernel.

## How to run

1. Open any notebook in [Google Colab](https://colab.research.google.com/).
2. Run the cells **in order**.
3. Each run writes CSV files, figures, `run_info.txt` (and additional diagnostics) to an output folder and downloads a zip archive.

### Quick vs full runs

Most notebooks provide:
- a **fast** preset (for quick testing),
- a **full** preset (matching the settings reported in the paper).

For the DKL notebook a GPU runtime is strongly recommended  
(Runtime → Change runtime type → GPU).

## Design principles of the experiments

- Equal tuning budgets for all methods
- Nested validation / repeated splits
- Explicit reporting of condition numbers and solver diagnostics
- All results are reported (no selective reporting)

## Citation

If you use this code, please cite the paper:

```bibtex
@article{Esmaeilbeigi2026HybridKernels,
  title   = {Spectral Regularization via Adaptive Hybrid Kernels: Theory and Controlled Benchmarks in Classical and Deep Kernel Learning},
  author  = {Esmaeilbeigi, Mohsen and Moazami, Davoud and Kiaei, Seyed Faridoddin},
  journal = {Engineering Applications of Artificial Intelligence},
  year    = {2026},
  note    = {Under review / to appear}
}
