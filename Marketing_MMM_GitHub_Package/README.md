# Marketing Mix Modeling using Bayesian Methods

This project analyzes the effectiveness of seven advertising channels for a hypothetical company using a **Bayesian Media Mix Model (MMM)**. The goal is to estimate the contribution of each marketing channel to revenue while accounting for **carryover effects, uncertainty, and multi-channel interactions**.

## Key Objectives
- Model advertising impact on weekly revenue
- Capture lagged marketing effects via **adstock transformation**
- Estimate posterior distributions for channel contributions
- Evaluate uncertainty and model stability using MCMC diagnostics

## Methodology
- Bayesian regression using **PyMC**
- **Adstock transformation** for carryover effects
- Posterior convergence checks (R-hat, ESS)
- Credible interval interpretation

## Results Summary
- Stable model convergence (**R-hat ≈ 1.0** across parameters)
- Channel effects show uncertainty — mixed credible intervals
- Suggests diversified spend and continued measurement

## Libraries Used
- Python
- PyMC
- ArviZ
- pandas, numpy

## Repository Structure
```
notebooks/  -> Jupyter notebook with full model
reports/    -> Final analysis PDF
data/       -> Dataset placeholder (not included here)
```

## Future Work
- Add seasonality and trends
- Test saturation & non-linear adstock
- Expand dataset for greater inference strength

## Files
- `notebooks/*.ipynb` – modeling notebook
- `reports/*.pdf` – final project summary
