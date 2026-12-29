# Lattice Boltzmann Flow

![Python](https://img.shields.io/badge/Python-3.x-blue)
![License](https://img.shields.io/badge/License-GPLv3-green)

A simple study project that simulates two-dimensional flow past a cylinder in Python using the Lattice Boltzmann Method (LBM).

It is based on [latticeboltzmann-python](https://github.com/pmocz/latticeboltzmann-python) by Philip Mocz. I am refactoring it to make it reusable, while studying Computational Fluid Dynamics. I am a beginner in CFD, and suggestions are welcome.

## Simulation

The fluid moves to the right and goes around a cylinder. The plot shows the vorticity of the flow, including the wake behind the obstacle.

![Lattice Boltzmann simulation](./latticeboltzmann.png)

## Simulation Parameters

| Parameter | Value | Description |
|---|---|---|
| `Nx` | 400 | Grid points in x |
| `Ny` | 100 | Grid points in y |
| `rho0` | 100 | Average density |
| `tau` | 0.6 | Relaxation time |
| `Nt` | 4000 | Number of time steps |
| `nu` | 0.0333 | Kinematic viscosity (lattice units) |

## Initial and Boundary Conditions

- **Initial condition:** uniform distribution with small random noise and an extra, slightly modulated, flow to the right.
- **Domain boundaries:** periodic in both directions.
- **Cylinder:** bounce-back (no-slip), centered at `(Nx/4, Ny/2)` with radius `Ny/4`.

## Mathematical Model

The method uses a D2Q9 lattice (two dimensions, nine velocities) with the BGK collision operator:

$$f_i(\mathbf{x} + \mathbf{c}_i, t + 1) = f_i(\mathbf{x}, t) - \frac{1}{\tau}\left[f_i(\mathbf{x}, t) - f_i^{eq}(\mathbf{x}, t)\right]$$

The equilibrium distribution is:

$$f_i^{eq} = w_i \rho \left[1 + 3(\mathbf{c}_i \cdot \mathbf{u}) + \frac{9}{2}(\mathbf{c}_i \cdot \mathbf{u})^2 - \frac{3}{2}\mathbf{u}^2\right]$$

Density and velocity are recovered from the distributions:

$$\rho = \sum_i f_i, \qquad \mathbf{u} = \frac{1}{\rho}\sum_i f_i \mathbf{c}_i$$

The viscosity is related to the relaxation time by:

$$\nu = \frac{1}{3}\left(\tau - \frac{1}{2}\right)$$

A positive viscosity requires $\tau > 0.5$. Values close to 0.5 may become unstable.

## Installation

Clone the repository:

```bash
git clone https://github.com/saulohpm/lattice-boltzmann-flow
cd lattice-boltzmann-flow
```

Install the required dependencies:

```bash
python3 -m pip install numpy matplotlib
```

## Usage

Run the simulation:

```bash
python3 latticeboltzmann.py
```

The parameters can be adjusted directly in the Python script. The final frame is saved as `latticeboltzmann.png`.

## Project Structure

```
lattice-boltzmann-flow/
│
├── latticeboltzmann.py
├── latticeboltzmann.png
├── LICENSE
└── README.md
```

## Planned Changes

- [ ] Split the solver into functions
- [ ] Move parameters to a configuration object
- [ ] Support different obstacle shapes
- [ ] Add tests and a GitHub Actions workflow

## References

Mocz, P. (2020). *Create Your Own Lattice Boltzmann Simulation (With Python)*.
https://medium.com/swlh/create-your-own-lattice-boltzmann-simulation-with-python-8759e8b53b1c

## License

Original code by Philip Mocz (2020). Modifications started in 2026 by Saulo <surname>.

This project is distributed under the GNU GPL v3.0. See the [LICENSE](LICENSE) file for details.
