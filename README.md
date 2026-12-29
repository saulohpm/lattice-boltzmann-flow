# lattice-boltzmann-flow

2D Lattice Boltzmann solver in Python for flow past obstacles.

This is a study project based on
[latticeboltzmann-python](https://github.com/pmocz/latticeboltzmann-python)
by Philip Mocz (2020). I am refactoring it to make it reusable.

![Simulation](./latticeboltzmann.png)

## Usage

Requires NumPy and Matplotlib.

```
pip install numpy matplotlib
python latticeboltzmann.py
```

## Planned changes

- [ ] Split the solver into functions
- [ ] Move parameters to a configuration object
- [ ] Support different obstacle shapes
- [ ] Add tests

## References

- [Algorithm write-up by Philip Mocz](https://medium.com/swlh/create-your-own-lattice-boltzmann-simulation-with-python-8759e8b53b1c)

## Credits and license

Original code by Philip Mocz (2020). Modifications started in 2026
by saulohpm.

Licensed under the GNU GPL v3.0. See [LICENSE](LICENSE).
