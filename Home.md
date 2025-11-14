# Astrocore

Generalized core numerical algorithms originally intended for astrophysical purposes.

![GitHub License](https://img.shields.io/github/license/RandomKiddo/astrocore)

___

## Installing

Installing is recommended through PyPI:
```sh
pip install astrocore
```
or (depending on setups), may be installed through something like:
```sh
python3 -m pip install -U astrocore
```

Alternatively, one can clone the repository to get access to the direct source code.

Clone the repository using HTTPS:
```sh
git clone https://github.com/RandomKiddo/astrocore.git
```

or clone the repository using SSH:
```sh
git clone git@github.com:RandomKiddo/astrocore.git
```

> [!IMPORTANT]
> If installing through cloning, it is likely you will need to add the location of the `.py` files, that are part of the package
> into your path using the `sys` module. Alternatively, you may need to navigate or copy the code into your current working directory.
> This can get convoluted, so using a package manager, like Venv or PyPI is recommended.

Then, importing can be done simply by
```py
import astrocore
```

Subpackages can be imported using
```py
from astrocore import linalg
```
or
```py
from astrocore.inversion import newton_raphson
```
___

## Additions

1. [Inversion](https://github.com/RandomKiddo/astrocore/wiki/Inversion/)
2. [Linear Algebra](https://github.com/RandomKiddo/astrocore/wiki/Linear-Algebra/)
2. [Monte Carlo](https://github.com/RandomKiddo/astrocore/wiki/Monte-Carlo/)

___

[Back to Top](#astrocore)

<sub>This page was last edited on `11.14.2025`</sub>
