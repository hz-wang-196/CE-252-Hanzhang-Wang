# RUC Equity Simulation (CE 252)

This script runs a simple reduced-form simulation of equity impacts under
revenue-neutral road-usage charging (RUC). It uses the California add-on
from NHTS 2017 (preprocessed into `nhts17_add.csv`) to construct daily VMT
for each income–location–need group.

## What the code does
- Loads person-level daily VMT and survey weights.
- Defines a “HighNeed” group within each income–location cell.
- Applies an isoelastic VMT response to a per-mile tax.
- Solves for a revenue-neutral rate under different quota/credit designs.
- Computes two equity metrics:
  - Rural–Urban gap (low-income, Normal)
  - HighNeed–Normal gap (within low-income)
- Generates several plots to visualize policy effects.

## How to run
Just execute:

(Requires Python 3, NumPy, Pandas, Matplotlib, SciPy.)

Make sure the file `nhts17_add.csv` is in the same directory.

## Output figures
All figures are saved to the `figures/` folder:

- `bar_gap_ru.png` — Rural–Urban gap across policy scenarios  
- `bar_gap_hn.png` — HighNeed–Normal gap  
- `scatter_equity_vs_equity.png` — Equity–equity plot (RU vs HN)  
- `scatter_policy_cloud.png` — Policy cloud from random (q, c) draws  
- `pareto_frontier_abs_gap.png` — VMT–equity frontier in (|Gap_RU|, VMT reduction)

## Main scenarios included
1. No RUC  
2. Flat RUC  
3. Rural 50-mile allowance  
4. Low-income \$30/month credit  
5. Combo (allowance + credit)  
6. Optimal rural quota \(q^\*\)  
7. Optimal high-need credit \(c^\*\)

The script first computes \(q^\*\) and \(c^\*\), then evaluates all scenarios
under revenue neutrality and plots the results.

## Notes
- A common elasticity is assumed for simplicity.
- VMT reduction is descriptive (no congestion or route choice model).
