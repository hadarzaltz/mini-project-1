# MiniProject 1: From Data Generation to Scientific Analysis

Neuroscience Data Analysis with Python. Q1 simulates and analyzes neural spike trains; Q2 explores a laptop price dataset.

## Contents

| File | What it is |
|---|---|
| `Q1_neural_spikes.ipynb` | Q1: spike-train models of Regular, Irregular and Bursting neurons (5 s), their comparison, validation checks and extra realizations |
| `Q2_laptop_analysis.ipynb` | Q2: laptop data audit, cleaning, three analytical questions, outliers and a short report |
| `laptop-price-dataset.csv` | The dataset provided for Q2, unmodified |
| `figures/` | All figures saved by the two notebooks |
| `AI_USAGE.md` | How AI was used and how the results were checked |
| `requirements.txt` | Python packages needed to run the notebooks |

## Main results

- **Q1:** the three neurons have the same long-run rate (about 10 Hz), so the mean rate alone cannot tell them apart. The CV of the ISI (about 0.05, 1 and 2.3 to 2.6 for regular, irregular and bursting) and the Fano factor (about 0, 1 and 4) can. Validation checks confirm the code implements the intended models (ISIs of at least 2 ms, CV tracks the chosen SD, 1 ms bursts give single spikes, the same seed gives the same result).
- **Q2:** 1275 laptop listings. RAM and price rise together (Pearson r = 0.74, Spearman ρ = 0.76) with a wide spread at each RAM size. The most expensive laptops are high-end gaming laptops and workstations. Among Ultrabooks there is no sign of an Apple price premium in this dataset (median price ratio 0.94). The 28 price outliers were kept, and results barely change without them.

## How to run

```
python -m venv .venv
.venv\Scripts\activate          # Windows (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
jupyter notebook
```

Open each notebook from this folder and choose **Restart & Run All**. Tested with Python 3.13, NumPy 2.5.3, pandas 3.0.5 and Matplotlib 3.11.2.

- Keep `laptop-price-dataset.csv` next to the notebooks, with exactly that name (Q2 only; Q1 uses no data file).
- Figures are saved to `figures/` next to the notebooks, so start Jupyter from this folder.

## Reproducibility

- **Q1:** every random draw comes from a fixed seed (42 for the main run, 7 and 123 for the extra realizations, 0 to 19 for the checks), with a separate NumPy `SeedSequence` stream for each neuron. A different NumPy version could in principle give slightly different random numbers.
- **Q2:** random numbers are used only for the sample of rows shown in Part B and the sideways nudge in some plots (seed 42). The CSV is never modified: the new columns (`OS`, `Storage type`, `Drive1_GB`, `Drive2_GB`) exist only in the notebook and are rebuilt on every run.
