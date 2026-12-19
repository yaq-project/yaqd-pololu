# yaqd-pololu

[![PyPI](https://img.shields.io/pypi/v/yaqd-pololu)](https://pypi.org/project/yaqd-pololu)
[![Conda](https://img.shields.io/conda/vn/conda-forge/yaqd-pololu)](https://anaconda.org/conda-forge/yaqd-pololu)
[![yaq](https://img.shields.io/badge/framework-yaq-orange)](https://yaq.fyi/)
[![black](https://img.shields.io/badge/code--style-black-black)](https://black.readthedocs.io/)
[![ver](https://img.shields.io/badge/calver-YYYY.0M.MICRO-blue)](https://calver.org/)
[![log](https://img.shields.io/badge/change-log-informational)](https://github.com/yaq-project/yaqd-pololu/-/blob/main/CHANGELOG.md)

Daemons for Pololu motor controllers.

This package contains the following daemon(s):

- https://yaq.fyi/daemons/pololu-ticcmd

Maintainers:

- Dan Kohler

## pololu-ticcmd

A general purpose daemon that works well for linear stages and rotational stages, where the relationship between the stepper position and the units of motion are linearly related.

To get this daemon working, first use the Pololu GUI or ticcmd interface to optimize motor parameters like acceleration, maximum velocity, current profile, and how homing switches work (if used).  Then adjust the few daemon config parameters and you are ready to go.
