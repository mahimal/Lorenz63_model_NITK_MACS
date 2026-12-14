# Lorenz 63 Attractor

A Jupyter notebook that simulates, visualises and analyses the **Lorenz 63 system**, the classic example of deterministic chaos introduced by Edward Lorenz in 1963.

## The model

The Lorenz system is a set of three coupled ordinary differential equations:

```
dx/dt = σ (y − x)
dy/dt = x (ρ − z) − y
dz/dt = x y − β z
```

With the classic parameters **σ = 10, ρ = 28, β = 8/3**, the solution never settles down and never repeats. Instead it traces out the butterfly-shaped *strange attractor*.

## What's in the notebook

| # | Section | Description |
|---|---------|-------------|
| 1 | Model definition | The Lorenz 63 equations and parameters |
| 2 | Integrators | A hand-written fixed-step RK4 solver, cross-checked against `scipy.integrate.solve_ivp` |
| 3 | 3D attractor | The butterfly attractor, coloured by time |
| 4 | 2D projections | x–y, x–z and y–z views |
| 5 | Time series | x(t), y(t) and z(t) |
| 6 | Butterfly effect | Two trajectories that start 10⁻⁸ apart and diverge exponentially |
| 7 | Fixed points and Lyapunov exponent | Fixed points, their eigenvalues, and an estimate of the largest Lyapunov exponent (≈ 0.90; published value ≈ 0.906) |
| 8 | Effect of ρ | How the dynamics change from a stable fixed point to chaos as ρ increases |
| 9 | Animation (optional) | A rotating 3D animation of the trajectory |

## Getting started

### Requirements

- Python 3.8 or later
- numpy
- scipy
- matplotlib
- Jupyter (Notebook or Lab)

### Installation

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
pip install numpy scipy matplotlib jupyter
```

### Run

```bash
jupyter notebook lorenz63_attractor.ipynb
```

Then run all cells (**Kernel → Restart & Run All**).

> **Tip:** The Lyapunov exponent cell takes about 10–20 seconds, and the animation cell takes a little longer. To skip the animation, set `MAKE_ANIMATION = False`.

## Customisation

You can change these values in the notebook:

- **Parameters:** `SIGMA`, `RHO` and `BETA` in Section 1
- **Initial condition:** `x0` in Section 2
- **Simulation length and step size:** `t1` and `dt` in Section 2
- **Saving the animation as a GIF:**
  ```python
  anim.save('lorenz.gif', writer='pillow', fps=30)
  ```

## Background

The system began as a simplified model of atmospheric convection. It showed that a deterministic system can be unpredictable over the long term, because tiny differences in initial conditions grow exponentially. This is the origin of the phrase *"the butterfly effect"*.

The largest Lyapunov exponent λ ≈ 0.9 means that errors grow roughly by a factor of *e* every 1/λ ≈ 1.1 time units. This sets a limit on how far ahead the system can be predicted.

## References

- Lorenz, E. N. (1963). *Deterministic Nonperiodic Flow*. Journal of the Atmospheric Sciences, 20(2), 130–141.
- Strogatz, S. H. (2015). *Nonlinear Dynamics and Chaos* (2nd ed.). CRC Press. Chapter 9.
- Sparrow, C. (1982). *The Lorenz Equations: Bifurcations, Chaos, and Strange Attractors*. Springer.

## License

This project is released under the MIT License. See [`LICENSE`](LICENSE) for details.
