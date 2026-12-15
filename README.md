# Wolf 359: Synthetic M-Dwarf Transit Detection

This repository contains a consolidated Jupyter Notebook demonstrating a synthetic exoplanet-transit analysis workflow.

## Included workflow

- Define an illustrative M-dwarf and Earth-sized transiting planet.
- Generate synthetic photometry with a transit signal, rotational spot modulation, correlated noise, flares and white noise.
- Detrend the synthetic light curve and apply a simple quality mask.
- Search for a periodic transit signal using Astropy's Box Least Squares (BLS).
- Phase-fold the light curve using the best BLS period.
- Generate the synthetic transit shape with the `batman` package.

## Important data note

The notebook uses **synthetic data**, not observed TESS photometry of Wolf 359. The injected planet is a simulation input and is not a confirmed detection. The numerical stellar and planetary parameters are illustrative.

## Scope and limitations

This version demonstrates synthetic light-curve generation, detrending, BLS period searching, phase folding and BATMAN transit modelling. It does **not** implement an MCMC sampler, perform posterior sampling, or report MCMC-derived parameter estimates. `emcee` is therefore not listed as a dependency.

## Files

- `wolf_359_synthetic_transit_analysis.ipynb` — consolidated notebook.
- `requirements.txt` — Python dependencies.
- `.gitignore` — common local/Jupyter files to exclude from version control.

## Run locally

1. Install Python 3.10 or later.
2. Create and activate a virtual environment (recommended).
3. Install dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Start Jupyter:

   ```bash
   jupyter lab
   ```

5. Open `wolf_359_synthetic_transit_analysis.ipynb` and run the cells from top to bottom.

## Reproducibility

The notebook uses a fixed NumPy random seed (`12345`) so the synthetic noise and flare generation are reproducible, subject to library-version differences.

## Contribution and attribution

Before making this repository public, review the source notebook's authorship and contribution information and ensure that any code, teaching materials, or datasets you did not independently create are appropriately acknowledged and that you have permission to redistribute them.
