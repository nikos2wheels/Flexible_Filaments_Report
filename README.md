# Flexible filaments: post-processing reports (Overleaf copies)

Two self-contained LaTeX projects (pdfLaTeX, inline bibliography):

- `filament_clustering_and_vortical_structures/`: filament motion, tip clustering (Test 1), vortical structures (Test 3), time-lagged causality (Test 4)
- `momentum_mke_tke_budgets/`: momentum, MKE, TKE and Reynolds-stress budgets

Each folder has `main.tex` and the `figures/` it uses. In Overleaf, set the main document to the report's `main.tex`.

**Generated copies.** The folders are overwritten by `scripts/export_overleaf.py` in the post-processing code on Raider.
Edit the source `reports/<name>/report.tex` there, re-export and push; edits made here are not carried back.
