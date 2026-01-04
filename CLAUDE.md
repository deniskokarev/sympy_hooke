# Hooke's law physics lab work

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Python project named "hook_law" that appears to be in early development stages. The project structure includes directories for data and models, suggesting it may involve data science or machine learning work.

## Development Environment

**Python Version**: Python 3.13

**Virtual Environment**: The project uses a virtual environment located in `.venv/`

To activate the virtual environment:
```bash
source .venv/bin/activate
```

To install dependencies:
```bash
pip install -r requirements.txt
```

## Project Structure

```
hook_law/
├── data/          # Directory for datasets and data files
├── models/        # Directory for trained models or model definitions
├── sample.ipynb   # Sample Jupyter notebook for experimentation
├── requirements.txt
└── README.md
```

## Working with Notebooks

The project includes Jupyter notebooks for development and experimentation. To run notebooks:

```bash
jupyter notebook
```

Or use PyCharm's built-in notebook support if working in that IDE.

## Important Notes

- The project is currently in initial setup phase with empty README and requirements files
- No Python source files exist yet outside of the sample notebook
- No test framework is currently configured

# Hooke's law

The law says that `Fs = kx`, where k is a constant factor characteristic of the spring (i.e., its stiffness),
and x is small compared to the total possible deformation of the spring. `x` is an offset from the middle position,
which could be positive or negative. The sign of `Fs` depends on it.

The notebook uses Latex formula display and SymPi symbolic equations' solver.

Formulas given in SymPi with Latex output.

## Lab

The lab begins with kinematics equation, using Hooke's law and Newton `F=ma` law. Where `a` is a derivative of velocity `v`
over time and velocity is a derivative of coordinate `l` over time.

## Friction

The system of the spring and mass located horizontally on a surface with a small, but a non-zero friction coefficient `mu`.

## Layout

The first notebook cell describes with a problem and 2 laws. Next goes a simple diagram either in ASCII or in SVG.

The next step is a differential equation of the second order. Rely on SimPy so solve the equation into an exponential solution
and proceed to a trigonometric solution using Euler formula.

Output the derived trigonometric formula for horizontal mass `m` movement on the spring with stiffness `k` on the surface
with friction coefficient `mu` with initial offset `x`. Make it in the form of `x = f(t)`
