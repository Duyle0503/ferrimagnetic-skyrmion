# Supplemental data and code

**Exchange-limited barrier and inertial crossing for skyrmion creation and annihilation in ferrimagnets**  
Bao-Duy Le

[Download the data and code (ZIP)](https://github.com/Duyle0503/ferrimagnetic-skyrmion/raw/refs/heads/main/PRB_Supplemental_Data_Code.zip)

Extract the archive and follow the commands in its README.md to regenerate Figures 1–3 and Tables S2–S3 from the saved data. These analysis steps run on a CPU.

## Files cited in the Supplemental Material

| Reference | Path inside the archive |
| --- | --- |
| Figure 2 and Table S2 | `data/selection.csv` and `data/selection_negB.csv` for the four negative fields |
| Table S3 | `data/chi_vs_a.csv` |
| `fsky.melnikov_kappa` | Function `melnikov_kappa(delta)` in `code/fsky.py` |

The archive also contains the minimum-energy path, spin configurations, aggregate event counts, rates, and analysis scripts. The empirical simulation-to-Langer rate ratio is distinct from the Mel'nikov–Meshkov factor implemented in the code; no reported number uses that function.

## Changes

- **2026-12:** corrected the normalization of `melnikov_kappa` (prefactor 1/(2π) instead of 1/π; the first version returned the square of the factor) and the corresponding expression in the Supplemental Material. Table captions in the Supplemental Material now give the paths of the files in this repository. No reported number, table or figure changes.
