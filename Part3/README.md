# Dynamical Quenching of Star Formation: Part 3

A simple 1D galaxy model investigating whether dynamical suppression of star formation can reproduce the observed quenched ridgeline in the stellar mass–central stellar surface density ($M_\star$–$\Sigma_1$) plane.

## Model

The model initializes a grid of 100 galaxies, spanning 10 stellar masses ($10^{10}$–$10^{12}\,M_\odot$) and 10 bulge effective radius scalings (0.25–4 times the fiducial mass–size relation). Each galaxy consists of a Sérsic stellar bulge, an exponential stellar disk, and a compact exponential gas disk.

Star formation follows the Kennicutt–Schmidt law only where the thermal Toomre parameter $Q<1$. The total gas mass evolves in a closed box using `scipy.integrate.solve_ivp`, assuming a fixed exponential gas scale length and gravitational potential. The quenching time, $t_q$, is defined as the time at which $Q\geq1$ across the modeled gas disk.

The quenching times are fitted as

$$\log_{10}t_q=c_0+c_1\log_{10}M_\star+c_2\log_{10}\Sigma_1,$$

with constant-$t_q$ ridgelines of slope $b=-c_1/c_2$, compared against the observed slope of approximately 0.58 from [Zhang et al. (2026)](https://arxiv.org/abs/2610.25446).

## Usage

Dependencies: Python 3, NumPy, SciPy, pandas, and Matplotlib. Jupyter is recommended for running the notebook.

```bash
pip install numpy scipy pandas matplotlib jupyter
```

Run the notebook cells defining `model_quenching_grid`, then execute:

```python
results, fit, initial_conditions = model_quenching_grid(
    n_mass=10, n_size=10, f_gas=0.1, Rgas=1., cs=1., plot=True
)
```

Here, `f_gas` is the initial gas-to-stellar mass ratio, `Rgas` is the gas scale length (kpc), and `cs` is the thermal sound speed (km/s).

## Outputs

- `results`: Initial and final galaxy properties, quenching times (Gyr), and regression predictions.
- `fit`: Regression coefficients, ridgeline slope, $R^2$, and RMS scatter (dex).
- `initial_conditions`: Initial properties of each galaxy model, including $\Sigma_1$ ($M_\odot\,\mathrm{pc}^{-2}$).
- Five diagnostic panels showing quenching-time contours, dependence on stellar mass and central density, comparison with observed ridgelines, and regression accuracy.

## Assumptions

This is a proof-of-concept model with no gas inflow, outflows, dark matter halo, or independently evolving radial annuli. It assumes a hard gas-only Toomre stability threshold and preserves the exponential gas profile throughout evolution.
