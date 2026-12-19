# ANP–TFF Process Studio (v4.5.3)

An offline, single-file web utility for planning, analyzing, and troubleshooting lab-scale Tangential Flow Filtration (TFF) workflows for amorphous nanoparticles (ANPs).

## Features

1. **Theoretical Planning**
   - Mass/volume balance across pre-concentration, constant-volume diafiltration (DF), and final concentration.
   - Membrane area vs. filtration time comparison, minimum working volume checks, pump/retentate flow balance (`LMM` or `mL/min`), `TMP` / `ΔP` calculations, and ideal solvent washout estimates.
2. **Experimental Analysis**
   - Record observed batch measurements (volumes, analyte concentrations, permeate, active time, DF hold/wash, DLS size/PDI, residual solvent).
   - Compare observed results against a fixed imported theoretical plan and save/compare trials locally or via JSON/CSV export.
3. **Optimization & Troubleshooting**
   - Log time-series performance data with stage-baseline comparability checks and configurable fouling/restriction alerts.
   - Analyze total-recycle TMP excursion studies for flux plateaus.

## Usage

- **Local / Offline:** Download and open `index.html` directly in any modern browser. All data stays in your browser (`localStorage`), with CSV and JSON backup/export built in.
- **GitHub Pages:** Enable **Settings → Pages → Deploy from a branch** on the repository root to host it as a live web app.

## Disclaimer

For research planning and data analysis only. Not a validated process simulator, solvent clearance assay, or operating safety approval. Always verify membrane compatibility and equipment pressure limits against manufacturer documentation.
