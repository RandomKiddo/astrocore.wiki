# Linear Algebra

___

## Table of Contents

- [Linear Algebra](#linear-algebra)
  - [Table of Contents](#table-of-contents)
  - [About](#about)
  - [Current Implemented Methods](#current-implemented-methods)
  - [Importing](#importing)
  - [Command Line Usage](#command-line-usage)
  - [Usage](#usage)

___


## About

This code is for linear algebra functions on astrophysical systems (but can also be used generally).

The code is original but based off of multiple pseudo-algorithms and mathematical formulae.

`Copyright © 2025 RandomKiddo`
___

## Current Implemented Methods

**LU Decomposition (Doolittle's Method)**:

Decomposition of the square matrix $A$ into two matrices of the same size, a lower triangular matrix named $L$ and a upper triangular matrix named $U$, such that $A=LU$. 

The upper matrix is calculated such that,
```math
\forall j
```
```math
i = 0\rightarrow U_{ij}=A_{ij}
```
```math
i>0\rightarrow U_{ij}=A_{ij}-\sum_{k=0}^{i-1} L_{ik}U_{kj},
```
and the lower matrix,
```math
\forall i
```
```math
j = 0\rightarrow L_{ij}=\frac{A_{ij}}{U_{jj}}
```
```math
j>0\rightarrow L_{ij}=\frac{A_{ij} - \sum_{k=0}^{j-1} L_{ik} U_{kj}}{U_{jj}}
```

Both matrices are initially set to be zero matrices. For more information, see [GeeksForGeeks](https://www.geeksforgeeks.org/dsa/doolittle-algorithm-lu-decomposition/).

___

## Importing

Importing the subpackage can be done (if installed through PyPI or equiv.):
```py
from astrocore import linalg
```
or 
```py
from astrocore.linalg import *
```
___

## Usage

This subpackage can only be used in Python directly (due to the difficulties of representing matrices in the command line). You can define whatever matrices and variables you need and solve:
```py
from astrocore.linalg import lu_decomposition

# Driver code from GeeksForGeeks.
mat = [[2, -1, -2],
       [-4, 6, 3],
       [-4, -2, 8]]

lu_decomposition(mat, n=3)
```

___


[Back to Top](#linear-algbera)

<sub>This page was last edited on `09.16.2025`</sub>