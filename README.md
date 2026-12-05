# Linear Algebra Project: Part A and Part B

This repository contains the Part A notebook and the completed Part B study of the Rayleigh quotient, PCA, Fisher's LDA, and spectral graph partitioning.

## Setup

Python 3.10 or newer is recommended.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## Run Part B

Open `Part_B.ipynb` with Jupyter and run all cells from top to bottom. The notebook uses `sklearn.datasets.load_wine()`, sets `np.random.seed(42)`, implements the requested algorithms with NumPy array operations and linear solves, and saves labeled figures under `figures/` for the report. Built-in eigensolvers and scikit-learn estimators appear only in separate verification/comparison cells.

```powershell
jupyter notebook Part_B.ipynb
```

## Report

The LaTeX source is `report.tex`. With Tectonic installed, build it with:

```powershell
tectonic report.tex
```

The PDF and source figures are kept in the repository; temporary LaTeX files are ignored by Git.
