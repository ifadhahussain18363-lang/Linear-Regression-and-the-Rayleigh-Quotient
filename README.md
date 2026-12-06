<div align="center">

# Linear Regression & The Rayleigh Quotient

### A Numerical Linear Algebra and Machine Learning Project

**Exploring regression algorithms, eigenvalue methods, dimensionality reduction, and spectral graph partitioning**

</div>

---

## 📌 Project Overview

This project explores important concepts from **Linear Algebra, Numerical Methods, and Machine Learning** through two complementary parts.

- **Part A – Linear Regression:** Implements and compares different approaches to solving a linear regression problem using the Auto MPG dataset.
- **Part B – The Rayleigh Quotient and Its Applications:** Studies eigenvalue approximation methods and demonstrates their applications in Principal Component Analysis (PCA), Fisher's Linear Discriminant Analysis (LDA), and spectral graph partitioning using the Wine dataset.

The project combines mathematical theory, manual numerical implementations, experimental comparisons, and visualizations to understand how these methods work in practice.

## 🎯 Project Objectives

- Understand and implement linear regression using numerical linear algebra.
- Compare Normal Equations, QR Decomposition, and Batch Gradient Descent.
- Investigate numerical stability and the condition number of a design matrix.
- Study the properties and optimization interpretation of the Rayleigh quotient.
- Implement Power Iteration and Rayleigh Quotient Iteration.
- Understand PCA as a Rayleigh quotient maximization problem.
- Apply Fisher's LDA using within-class and between-class scatter matrices.
- Explore spectral graph partitioning through the graph Laplacian and Fiedler vector.

## 🧩 Project Structure

```text
Linear-Regression-and-the-Rayleigh-Quotient/
│
├── Part_A.ipynb
├── Part_B.ipynb
├── report.pdf
├── report.tex
├── requirements.txt
├── README.md
│
└── figures/
    ├── a_feature_correlation_heatmap.png
    ├── a_predicted_vs_actual.png
    ├── a_residuals_vs_predicted.png
    ├── b1_quadratic_accuracy.png
    ├── b1_rayleigh_histogram.png
    ├── b2_eigenvalue_convergence.png
    ├── b3_pca_projection.png
    ├── b4_pca_vs_lda.png
    ├── b5_spectral_partition.png
    └── part_b_results.json
```

## 🅰️ Part A – Linear Regression

### Dataset

Part A uses the **Auto MPG dataset**, accessed through Seaborn. The dataset contains information about automobiles, including:

- Cylinders
- Displacement
- Horsepower
- Weight
- Acceleration
- Model year
- Origin
- Miles per gallon (MPG)

The data is cleaned by removing rows with missing horsepower values. The car name column is removed, and the origin feature is converted into dummy variables.

### Main Tasks

**1. Data Preprocessing and Exploration**
- Load and inspect the Auto MPG dataset.
- Handle missing values.
- Encode categorical features using dummy variables.
- Examine feature correlations using a heatmap.
- Split the data into training and testing sets.
- Standardize features using training-set statistics.

**2. Normal Equations**
- Formulate the normal equation:

  \[
  \theta = (X^T X)^{-1}X^T y
  \]

- Solve the system using `numpy.linalg.solve`.
- Examine the condition numbers of \(X\) and \(X^T X\).

**3. QR Decomposition**
- Implement Modified Gram-Schmidt manually.
- Construct the orthogonal matrix \(Q\) and upper triangular matrix \(R\).
- Check orthogonality and reconstruction accuracy.
- Calculate regression coefficients using QR decomposition.

**4. Batch Gradient Descent**
- Implement the cost function and batch gradient descent.
- Experiment with different learning rates.
- Analyze cost reduction during training.
- Investigate the theoretical learning-rate stability boundary using the Hessian matrix.

**5. Model Comparison and Evaluation**

Compare the following approaches:
- Normal Equations
- QR Decomposition
- Batch Gradient Descent
- Scikit-learn Linear Regression

Evaluate model predictions using:
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- R-squared (\(R^2\))

Additional analysis includes residual plots, residual orthogonality, coefficient comparisons, execution-time comparisons, and feature correlations.

## 🅱️ Part B – The Rayleigh Quotient and Its Applications

### Dataset

Part B uses the **Wine dataset** from Scikit-learn. It contains 13 numerical features describing wine samples.

The features are standardized before applying the numerical methods. A random seed of 42 is used for reproducibility.

### B1. Properties of the Rayleigh Quotient

Study the Rayleigh quotient:

\[
R(A,x)=\frac{x^T A x}{x^T x}
\]

- Investigate its relationship with the eigenvalues of a symmetric matrix.
- Verify that the quotient lies between the minimum and maximum eigenvalues.
- Examine its behavior under perturbations.
- Derive the gradient and show that its stationary directions correspond to eigenvectors.

### B2. Power Iteration and Rayleigh Quotient Iteration

Implement two numerical methods for eigenvalue approximation:

- **Power Iteration:** Approximates a dominant eigenvalue and its corresponding eigenvector.
- **Rayleigh Quotient Iteration (RQI):** Uses an updated Rayleigh quotient as a shift to improve eigenvector and eigenvalue approximations.

Compare convergence behavior and approximation accuracy.

### B3. Principal Component Analysis (PCA)

Explore PCA through the Rayleigh quotient.

- Interpret projected variance as a Rayleigh quotient.
- Find principal components using a manual deflation approach.
- Examine dimensionality reduction through projection.
- Compare the manually calculated components with Scikit-learn PCA.

### B4. Fisher's Linear Discriminant Analysis (LDA)

Investigate Fisher's LDA as a generalized eigenvalue problem.

- Calculate within-class scatter and between-class scatter matrices.
- Apply Cholesky factorization to transform the problem into a symmetric eigenproblem.
- Calculate discriminant directions using numerical linear algebra.
- Compare the manual implementation with Scikit-learn LDA.

### B5. Spectral Graph Partitioning

Explore how eigenvectors of a graph Laplacian can be used to divide data into groups.

- Construct a manually implemented k-nearest-neighbor graph.
- Calculate the graph Laplacian.
- Approximate the Fiedler vector using projected power iteration.
- Partition the graph using the sign of the Fiedler vector.
- Evaluate the partition using class labels after constructing the graph and calculating the split.

The graph construction and partitioning process does not use target labels; labels are used afterward to evaluate the resulting split.

## 🛠️ Technologies and Libraries

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical_Computing-013243?logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Data_Visualization-4c72b0)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine_Learning-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| NumPy | Matrix operations and numerical computation |
| Pandas | Dataset handling and preprocessing |
| Matplotlib | Plotting and visualization |
| Seaborn | Statistical visualization and correlation heatmaps |
| Scikit-learn | Dataset loading and comparison with established implementations |
| Jupyter Notebook | Interactive development and experimentation |

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd Linear-Regression-and-the-Rayleigh-Quotient
```

### 2. Create a Virtual Environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Part_A.ipynb` or `Part_B.ipynb` and run the cells in order.

> **Note:** Part A loads the Auto MPG dataset through `seaborn.load_dataset("mpg")`, so an internet connection may be required when the dataset is not already cached.

## 📊 Visualizations

The `figures/` directory contains plots generated during the project, including:

- Feature correlation heatmaps
- Actual vs. predicted MPG
- Residual analysis
- Rayleigh quotient distribution and quadratic accuracy
- Eigenvalue convergence
- PCA projection
- PCA vs. LDA comparison
- Spectral graph partitioning

These figures support the numerical experiments and the accompanying report.

## 📄 Project Report

The repository includes:

- `report.pdf` – The compiled project report.
- `report.tex` – The LaTeX source used to prepare the report.

If Tectonic is installed, the report can be compiled using:

```bash
tectonic report.tex
```

## 👥 Contributors

- **Ifadha Hussain**
- **Murtaza Hassan**

## 📚 Learning Outcomes

Through this project, we explore how mathematical concepts from linear algebra can be translated into practical numerical algorithms. We also examine the strengths, limitations, convergence behavior, and applications of different computational approaches.

---

<div align="center">

**Linear Algebra • Numerical Methods • Machine Learning**

</div>
