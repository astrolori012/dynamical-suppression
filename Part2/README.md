# Part 2: Observational comparison of dynamical suppression

This notebook (`Part2_condensed.ipynb`) investigates whether dynamical suppression of star formation is evident in nearby early-type galaxies (ETGs), using nearby spiral, starburst, and star-forming disk galaxies as comparison samples.

## Data and sources

| Sample | Source | Catalog file |
| --- | --- | --- |
| ATLAS3D ETGs with molecular gas (56 galaxies) | [Davis et al. (2014)](https://ui.adsabs.harvard.edu/abs/2014MNRAS.444.3427D/abstract) | `A3Dsfrt2.txt` |
| Normal spirals (61 galaxies) | [Kennicutt (1998), Table 1](https://arxiv.org/abs/astro-ph/9712213) | `Kennicutt_1998_Table1_normal_spirals.csv` |
| Circumnuclear starbursts (36 galaxies) | [Kennicutt (1998), Table 2](https://arxiv.org/abs/astro-ph/9712213) | `Kennicutt_1998_Table2_starbursts.csv` |
| HERACLES star-forming disks (30 galaxies) | [Leroy et al. (2013), Tables 1 and 2](https://ui.adsabs.harvard.edu/abs/2013AJ....146...19L/abstract) | `Leroy2013_Table2_with_R25.csv` |

## Methods

- Compare observed gas and SFR surface densities with the Kennicutt–Schmidt (KS) relation, normalized to a Kroupa IMF.
- Calculate the suppression factor $f_{\rm sup}=\Sigma_{\rm SFR,KS}/\Sigma_{\rm SFR,obs}$ and a global thermal Toomre parameter $Q_{\rm therm}=\kappa c_s/(\pi G\Sigma_{\rm gas})$, adopting $c_s=1$ km/s.
- Estimate the epicyclic frequency from catalog orbital times (assuming flat rotation curves) or, for the HERACLES sample, fitted rotation curves evaluated at $0.75r_{25}$.

## Main findings and limitations

Star formation suppression generally increases with estimated $Q_{\rm therm}$ among ETGs, qualitatively consistent with dynamical suppression. However, the relationship exhibits substantial scatter, and many galaxies cluster around the KS relation ($f_{\rm sup}\simeq1$). These estimates use spatially averaged measurements and do not resolve local gravitational stability.

## Usage

Requires Python, Jupyter, NumPy, pandas, Matplotlib, Astropy, and SciPy. Set `DATA_DIR = Path(".")` (or the path to the catalog files) before the catalog-loading cell, then run the notebook. The `LEPstyle.mplstyle` file is optional.
