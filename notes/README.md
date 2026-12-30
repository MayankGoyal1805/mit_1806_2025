# 18.06 notebooks

The numbers follow the order of the topics in the [Spring 2025 lectures](../README.md#lecture-material-and-summaries).
Each notebook exists twice, with the same number:

* [`python/`](python): the Python translation (NumPy, SciPy, SymPy, Matplotlib), saved with its outputs.
* [`julia/`](julia): the original Julia notebook, renamed (in 38 and 50, a link to another notebook was updated to its new name). 17 of them were updated to run on Julia 1.12; see [below](#running-the-julia-notebooks).

The lecture ranges are approximate; a few notebooks cover topics from other semesters.

## Elimination, matrix multiplication and inverses (lectures 1–7)

| # | Notebook | About | Python | Julia |
|---|---|---|---|---|
| 01 | Matrix-mult-perspectives | Five ways to look at a matrix product | [Python](python/01-Matrix-mult-perspectives.ipynb) | [Julia](julia/01-Matrix-mult-perspectives.ipynb) |
| 02 | Gaussian-elimination | Elimination step by step, with pictures of larger matrices | [Python](python/02-Gaussian-elimination.ipynb) | [Julia](julia/02-Gaussian-elimination.ipynb) |
| 03 | Gaussian Elimination Live | Live classroom demo of elimination | [Python](python/03-Gaussian%20Elimination%20Live.ipynb) | [Julia](julia/03-Gaussian%20Elimination%20Live.ipynb) |
| 04 | Gaussian Elimination | Elimination and L, U on small matrices | [Python](python/04-Gaussian%20Elimination.ipynb) | [Julia](julia/04-Gaussian%20Elimination.ipynb) |
| 05 | Machine-Learning-with-Gaussian-elimination | Recovering weights by elimination vs. by training | [Python](python/05-Machine-Learning-with-Gaussian-elimination.ipynb) | [Julia](julia/05-Machine-Learning-with-Gaussian-elimination.ipynb) |
| 06 | Elimination-matrices | Elimination steps written as matrices | [Python](python/06-Elimination-matrices.ipynb) | [Julia](julia/06-Elimination-matrices.ipynb) |
| 07 | Lower-Triangular-and-Elimination | Symbolic elimination matrices and their products | [Python](python/07-Lower-Triangular-and-Elimination.ipynb) | [Julia](julia/07-Lower-Triangular-and-Elimination.ipynb) |
| 08 | Inverses-LU-intro | Inverses and a first look at LU | [Python](python/08-Inverses-LU-intro.ipynb) | [Julia](julia/08-Inverses-LU-intro.ipynb) |
| 09 | Gauss-Jordan | Inverse by Gauss–Jordan | [Python](python/09-Gauss-Jordan.ipynb) | [Julia](julia/09-Gauss-Jordan.ipynb) |
| 10 | LU-for-real | LU in practice, back-substitution, permutations | [Python](python/10-LU-for-real.ipynb) | [Julia](julia/10-LU-for-real.ipynb) |
| 11 | Complexity | Measured cost of LU: n³ vs. n² | [Python](python/11-Complexity.ipynb) | [Julia](julia/11-Complexity.ipynb) |
| 12 | Singular | What happens with singular matrices | [Python](python/12-Singular.ipynb) | [Julia](julia/12-Singular.ipynb) |

## Transposes, graphs and Newton's method (lectures 8–10, extra topics)

| # | Notebook | About | Python | Julia |
|---|---|---|---|---|
| 13 | Transposes | Transposes, symmetric matrices, LDLᵀ, Cholesky | [Python](python/13-Transposes.ipynb) | [Julia](julia/13-Transposes.ipynb) |
| 14 | Graphs-Networks | Incidence matrices, loops, Kirchhoff's laws | [Python](python/14-Graphs-Networks.ipynb) | [Julia](julia/14-Graphs-Networks.ipynb) |
| 15 | Newton-Thomson-example | Charges on a circle, solved with Newton's method | [Python](python/15-Newton-Thomson-example.ipynb) | [Julia](julia/15-Newton-Thomson-example.ipynb) |
| 16 | Multidimensional-Newton | Newton's method in many variables, nonlinear circuits | [Python](python/16-Multidimensional-Newton.ipynb) | [Julia](julia/16-Multidimensional-Newton.ipynb) |

## Projections, least squares and orthogonality (lectures 10–14)

| # | Notebook | About | Python | Julia |
|---|---|---|---|---|
| 17 | Projections | Projection onto a line and onto a column space | [Python](python/17-Projections.ipynb) | [Julia](julia/17-Projections.ipynb) |
| 18 | Least-Square Fitting | Least-square fits, polynomials, overfitting | [Python](python/18-Least-Square%20Fitting.ipynb) | [Julia](julia/18-Least-Square%20Fitting.ipynb) |
| 19 | Global-warming-regression | Linear fit to global temperature data | [Python](python/19-Global-warming-regression.ipynb) | [Julia](julia/19-Global-warming-regression.ipynb) |
| 20 | Gram-Schmidt | Gram–Schmidt and QR | [Python](python/20-Gram-Schmidt.ipynb) | [Julia](julia/20-Gram-Schmidt.ipynb) |
| 21 | QR Factorization Examples | Short QR examples | [Python](python/21-QR%20Factorization%20Examples%20in%20Python.ipynb) | [Julia](julia/21-QR%20Factorization%20Examples%20in%20Julia.ipynb) |
| 22 | QR | Full and reduced QR, solving with QR | [Python](python/22-QR%20in%20Python.ipynb) | [Julia](julia/22-QR%20in%20Julia.ipynb) |
| 23 | Orthogonal-Polynomials | Legendre polynomials by Gram–Schmidt | [Python](python/23-Orthogonal-Polynomials.ipynb) | [Julia](julia/23-Orthogonal-Polynomials.ipynb) |
| 24 | Sine-series | Fourier sine series as an orthogonal basis | [Python](python/24-Sine-series.ipynb) | [Julia](julia/24-Sine-series.ipynb) |
| 25 | Demo-Mar18 | Matrix calculus: derivatives of A² and A⁻¹ | [Python](python/25-Demo-Mar18.ipynb) | [Julia](julia/25-Demo-Mar18.ipynb) |

## Determinants and linear transformations (lectures 15–19)

| # | Notebook | About | Python | Julia |
|---|---|---|---|---|
| 26 | Determinants | Properties and formulas of determinants | [Python](python/26-Determinants.ipynb) | [Julia](julia/26-Determinants.ipynb) |
| 27 | Linear Transformations | Matrices of linear transformations, Kronecker products | [Python](python/27-Linear%20Transformations.ipynb) | [Julia](julia/27-Linear%20Transformations.ipynb) |

## Eigenvalues, diagonalization and their applications (lectures 20–24)

| # | Notebook | About | Python | Julia |
|---|---|---|---|---|
| 28 | Eigenvalue-Intro | Eigenvalues and eigenvectors, first look | [Python](python/28-Eigenvalue-Intro.ipynb) | [Julia](julia/28-Eigenvalue-Intro.ipynb) |
| 29 | Eigenvalue-Polynomials | Characteristic polynomials, companion matrices, cost | [Python](python/29-Eigenvalue-Polynomials.ipynb) | [Julia](julia/29-Eigenvalue-Polynomials.ipynb) |
| 30 | Action of a matrix and eigenvectors | Interactive picture of A acting on vectors | [Python](python/30-Action%20of%20a%20matrix%20and%20eigenvectors.ipynb) | [Julia](julia/30-Action%20of%20a%20matrix%20and%20eigenvectors.ipynb) |
| 31 | Diagonalization | Diagonalization, similar matrices, trace and determinant | [Python](python/31-Diagonalization.ipynb) | [Julia](julia/31-Diagonalization.ipynb) |
| 32 | Fibonacci | Fibonacci numbers and matrix powers | [Python](python/32-Fibonacci.ipynb) | [Julia](julia/32-Fibonacci.ipynb) |
| 33 | Markov | Markov matrices and steady states | [Python](python/33-Markov.ipynb) | [Julia](julia/33-Markov.ipynb) |
| 34 | Chutes-and-Ladders | The board game as a Markov matrix | [Python](python/34-Chutes-and-Ladders.ipynb) | [Julia](julia/34-Chutes-and-Ladders.ipynb) |
| 35 | Perron-Frobenius | Positive matrices and their largest eigenvalue | [Python](python/35-Perron-Frobenius.ipynb) | [Julia](julia/35-Perron-Frobenius.ipynb) |
| 36 | Complex-Eigenvalues | Complex eigenvalues of real matrices | [Python](python/36-Complex-Eigenvalues.ipynb) | [Julia](julia/36-Complex-Eigenvalues.ipynb) |
| 37 | ODEs | Systems of ODEs, springs and damping | [Python](python/37-ODEs.ipynb) | [Julia](julia/37-ODEs.ipynb) |
| 38 | Matrix-Exponentials | The matrix exponential | [Python](python/38-Matrix-Exponentials.ipynb) | [Julia](julia/38-Matrix-Exponentials.ipynb) |

## SVD, compression and PCA (lectures 25–29)

| # | Notebook | About | Python | Julia |
|---|---|---|---|---|
| 39 | SVD-intro | SVD: geometry, images and flags | [Python](python/39-SVD-intro.ipynb) | [Julia](julia/39-SVD-intro.ipynb) |
| 40 | SVD | Computing the SVD, image compression | [Python](python/40-SVD.ipynb) | [Julia](julia/40-SVD.ipynb) |
| 41 | SVD-eigenproblem | SVD from the eigenproblem of AᵀA | [Python](python/41-SVD-eigenproblem.ipynb) | [Julia](julia/41-SVD-eigenproblem.ipynb) |
| 42 | rank-r and full svds | Thin, full and rank-r SVD | [Python](python/42-rank-r%20and%20full%20svds.ipynb) | [Julia](julia/42-rank-r%20and%20full%20svds.ipynb) |
| 43 | Compressing an Image with the svd | Compressing photographs | [Python](python/43-Compressing%20an%20Image%20with%20the%20svd.ipynb) | [Julia](julia/43-Compressing%20an%20Image%20with%20the%20svd.ipynb) |
| 44 | Handwriting-classification-SVD | Classifying handwritten digits | [Python](python/44-Handwriting-classification-SVD.ipynb) | [Julia](julia/44-Handwriting-classification-SVD.ipynb) |
| 45 | Sample Variance division by n-1 | Why the sample variance divides by n−1 | [Python](python/45-Sample%20Variance%20division%20by%20n-1.ipynb) | [Julia](julia/45-Sample%20Variance%20division%20by%20n-1.ipynb) |
| 46 | Statistics-and-PCA | Variance, covariance, correlation, PCA | [Python](python/46-Statistics-and-PCA.ipynb) | [Julia](julia/46-Statistics-and-PCA.ipynb) |

## Circulant matrices and the Fourier basis (lectures 30–36)

| # | Notebook | About | Python | Julia |
|---|---|---|---|---|
| 47 | Circulant-Matrices | Circulant matrices, DFT and FFT | [Python](python/47-Circulant-Matrices.ipynb) | [Julia](julia/47-Circulant-Matrices.ipynb) |

## Numerical linear algebra (extra topics)

| # | Notebook | About | Python | Julia |
|---|---|---|---|---|
| 48 | Conditioning | Condition numbers and error growth | [Python](python/48-Conditioning.ipynb) | [Julia](julia/48-Conditioning.ipynb) |
| 49 | Power-Method | Power method and shift-and-invert | [Python](python/49-Power-Method.ipynb) | [Julia](julia/49-Power-Method.ipynb) |
| 50 | Dense-and-Sparse | Dense vs. sparse solvers, iterative methods | [Python](python/50-Dense-and-Sparse.ipynb) | [Julia](julia/50-Dense-and-Sparse.ipynb) |

## Running the Python notebooks

They run unchanged on [Google Colab](https://colab.research.google.com). Elsewhere, install:

```
pip install numpy scipy sympy matplotlib ipywidgets networkx pillow threadpoolctl jax torch
```

`jax` is needed only for 15 and 16, `torch` only for 05. Notebooks 39, 40, 43 and 44 download images or the MNIST digits.

## Running the Julia notebooks

All 50 run on Julia 1.12.

* 33 needed no changes: 02–04, 09–12, 14, 15, 17–25, 29–34, 36–38, 42 and 46–50.
* 17 were written for older versions (mostly Julia 0.5–0.6, from 2017–18) and have been updated and re-run: 01, 05–08, 13, 16, 26–28, 35, 39–41 and 43–45. The changes are small:
  * functions that Julia has since moved or renamed: `using LinearAlgebra` and `using Statistics` where needed, `eye` → `Matrix(1.0I, n, n)`, `linspace` → `range`, `eig` → `eigen`, `chol` → `cholesky`, `lufact` → `lu`, `round(x, 2)` → `round(x, digits=2)`
  * newer versions of packages: Flux (05), SymPy (07, 27), JuMP (35), and MLDatasets for the MNIST digits (44)
  * picture links that no longer worked (39, 40, 43)
  * two small mistakes at the end of 40: the column ranges `5:-1:1`, and `n(n-1)/2` without a `*`
* To install the packages used by those 17: `using Pkg; Pkg.add(["IJulia", "PyPlot", "Interact", "WebIO", "Plots", "PlotlyBase", "PlotlyKaleido", "Symbolics", "SymPy", "Images", "ImageMagick", "FileIO", "Flux", "MLDatasets", "ForwardDiff", "JuMP", "Ipopt"])`
* The cells that raise an error on purpose are in 01, 03, 08, 13, 18 and 22.

## About the translation

* Python counts from 0, so indices in the code are one less than in the Julia version and in the lectures.
* Random matrices use a fixed seed, so the numbers differ from those in the Julia notebooks but are the same on every run.
* `np.linalg.svd` returns Vᵀ (not V), and NumPy does not sort eigenvalues; the text says so where it matters.
* A few cells raise an error on purpose, as in the originals (in 01, 03, 08, 18 and 22).
* Small mistakes in the originals were corrected in the Python version only: the second frequency in 37 (√3, not √2), an index in 14, the vector Aᵀb and the plot titles in 18, and the sin/cos order in the code of 27.
* [`eigshow.jl`](eigshow.jl), an OpenGL desktop demo, was not translated.
