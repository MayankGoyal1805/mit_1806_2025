# Notebooks for Strang's OCW 18.06 lectures

Python notebooks by Juan H. Klopper that follow Gilbert Strang's older recorded course,
[MIT OpenCourseWare 18.06](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/), and not the Spring 2025 lectures in the rest of this repository.

Source: <https://github.com/juanklopper/MIT_OCW_Linear_Algebra_18_06>

## Order

| # | Contents |
|---|---|
| 01–03 | Introduction to Python, SymPy and matrices |
| 04–17 | Unit I: Ax = b and the four subspaces (lectures I_01–I_14) |
| 18–28 | Unit II: least squares, determinants and eigenvalues (lectures II_01–II_11) |
| 29–38 | Unit III: positive definite matrices and applications (lectures III_01–III_10) |

Files 01–14 keep their original names. The rest had no leading number: `I_12_Matrix_spaces` is now `15_Lecture_I_12_Matrix_spaces`, and so on.

## Changes from the source

All notebooks were run again on a current Python (3.13, NumPy 2.4, SciPy 1.16, SymPy 1.14). Only what no longer worked was changed:

* all from 07 on: `IPython.core.display` → `IPython.display`
* 12: defines the matrix `A` that two cells use (it was missing)
* 20: `Line.png` → `Line.PNG`, the real file name
* 21, 33: `sympy.mpmath` → `mpmath`
* 28: two notes, because SymPy now scales numerical eigenvectors differently
* 31: `scipy.linspace`/`meshgrid` → NumPy, and the current way to create 3D axes
* 36–38: the removed `scipy.linalg.pinv2` → `pinv`, or dropped where unused

## Licence

Each notebook states that it is under [CC BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/) (attribution, non-commercial use). The source repository itself has no licence file.
