# Trivago MSI Case Study: Media Mix Model and Booking Propensity

Two independent tasks. Each is a self-contained notebook that runs top to bottom.

| Task | Notebook | Input data |
|---|---|---|
| 1. Media mix model and budget recommendation | `media_mix_model.ipynb` | `MMM_input_data.csv` (comma-separated) |
| 2. Booking propensity model | `booking_propensity.ipynb` | `propensity_modelling_input_data.csv` (semicolon-separated) |

## Run it

```bash
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab        # or open the notebooks in VS Code; run all cells
```

Run the notebooks from this folder: the CSVs are read with relative paths.

## Reproducibility

- **Seeds:** the MMM uses `SEED = 42` for prior predictive, NUTS sampling, posterior predictive and the optimiser's random starts. The propensity notebook uses `random_state=42` for the CV folds and the gradient-boosting model.
- **Verified:** both notebooks were re-run end to end from a clean kernel. The diagnostics, ROI table and scenario table matched the saved outputs exactly (same divergence count, RMSE/MAPE and uplifts).
- **Runtime:** MMM about 30 s (4 chains x 2000 draws), propensity about 10 s, on a laptop.
- **Caveat:** PyMC/NUTS results are exactly reproducible only for the same library versions and platform. Across versions expect small differences in the third decimal.

## What each notebook does

**MMM.** EDA, then a Bayesian model on revenue per channel (Brand, SEA, Display):
channel revenue = shared seasonal index x (baseline + beta x Hill saturation of scaled spend).
It covers prior predictive checks, convergence diagnostics, posterior predictive fit, average and marginal ROI with 90% intervals, response curves, and a constrained budget optimiser over several shift caps.

**Propensity.** Data-quality checks, parsing of session times, features (clickouts, log duration, zero-duration flag, hour of day), stratified 5-fold CV against two baselines (base rate, simple rule), logistic regression vs shallow gradient boosting, calibration and decile lift, and two threshold tiers (CRM top 10%, on-site top 35%) with confusion matrices.

## Known limitations (see the deck for the full discussion)

- MMM: 12 monthly points per channel. The Brand fit is weak (MAPE about 48%), and the sampler reports some divergences. Probabilities such as P(gain > 0) hold only conditional on the model.
- Propensity: duration and final clickout count are only known at session end, so the model scores a completed session. Live scoring needs event-level features.
