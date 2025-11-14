# Monte Carlo

___

## Table of Contents

- [Monte Carlo](#monte-carlo)
  - [Table of Contents](#table-of-contents)
  - [About](#about)
  - [Current Implemented Methods](#current-implemented-methods)
  - [Importing](#importing)
  - [Command Line Usage](#command-line-usage)
  - [Usage](#usage)

___


## About

This code is for Monte Carlo numerical methods.

The code is original but based off of multiple pseudo-algorithms and mathematical formulae.

`Copyright © 2025 RandomKiddo`
___

## Current Implemented Methods

**Area (Definite Integral Approximation)**:

The *naive* Monte Carlo approach. Approximating the definite integral
```math
I = \int{\Omega} f(\mathbf{x})\ d\mathbf{x},
```
via sub-sampling points uniformly on $\Omega$ $N$-times, such that
```math
\mathbf{x}_1,\cdots,\mathbf{x}_N \in \Omega,
```
and we can approximate the integral,
```math
I \approx Q(N) \equiv \frac{V}{N} \sum_{i=1}^N f(\mathbf{x}_i),
```
where
```math
V = \int_{\Omega} d\mathbf{x}.
```
It can be shown that 
```math
\lim_{N \rightarrow \infty} Q(N) = I.
```
___

## Importing

Importing the subpackage can be done (if installed through PyPI or equiv.):
```py
from astrocore import montecarlo
```
or 
```py
from astrocore.montecarlo import *
```
___

## Usage

This subpackage can only be used in Python directly (due to the difficulties of representing matrices in the command line). You can define whatever matrices and variables you need and solve:
```py
from astrocore.montecarlo import area

# Driver code
def f(x: float) -> float:
    return x**3 - x

area(f, 0.0, 1.0)
```

___


[Back to Top](#monte-carlo)

<sub>This page was last edited on `11.14.2025`</sub>