# SSE Ising figures (arXiv:2511.19209)

This repository reproduces selected figures from arXiv:2511.19209 using a single Jupyter notebook and a small, self-contained dataset.

## Repository layout

- `SSE_Ising_plots.ipynb` — generates the paper-figure PDFs
- `sse_data/` — all input CSV files needed by the notebook
- `figures/SSE_Ising/` — generated PDFs (committed in this repo)

## Requirements

Install Python dependencies:

```bash
python -m pip install -r requirements.txt
```

## Run

Open the notebook and run all cells:

- `SSE_Ising_plots.ipynb`

The notebook reads from `sse_data/` and writes PDFs to `figures/SSE_Ising/`.

## Outputs

The notebook saves figures with paper-style filenames:

- `figures/SSE_Ising/figure_4a.pdf`
- `figures/SSE_Ising/figure_4b.pdf`
- `figures/SSE_Ising/figure_4c.pdf`
- `figures/SSE_Ising/figure_5a.pdf`
- `figures/SSE_Ising/figure_5b.pdf`
- `figures/SSE_Ising/figure_11a.pdf`

## Data format

The `sse_data/` folder contains flat (collision-free) filenames, for example:

- `L12_h_0.2_E_mc_grid.csv`
- `L12_h_0.2_E_ed_grid.csv`
- `L96_h_0.01_SE_bs_grid.csv`
- `gevp_energies_GEVP_vs_codim.csv`
- `ratios_L_96.csv`
- `ratios_mu_r1_overlay.csv` 
- `ratios_mu_r2_overlay.csv` 
