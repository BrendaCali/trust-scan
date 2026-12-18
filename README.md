# TRUST-SCAN

**Uncertainty-aware inpainting and adaptive rescan for AFM / PFM / KPFM / HAADF-STEM images.**
Machine Learning for Microscopy Hackathon 3 (Dec 15-17, 2026), challenge **1.27 "Trust the Fill"**.

Fill missing pixels in scanning-probe and electron-microscopy images, give a calibrated per-pixel uncertainty, and use that uncertainty to decide which scan lines to measure again.

> Work in progress. See [PROYECTO.md](PROYECTO.md) for the full project definition (in Spanish).

## Modules (`src/`)
| Module | Role |
|---|---|
| `data.py` | Loads the challenge datasets through the official scoring client |
| `masks.py` | Synthetic masks of the six missing-data types |
| `evaluate.py` | Local versions of the server metrics |
| `fillers.py` | Classical inpainting methods |
| `bench_fillers.py` | Compares fillers on synthetic holes |

## Run
```bash
python -m venv .venv
.venv/Scripts/pip install numpy scipy scikit-image matplotlib gradio_client scikit-learn
cd src
python fetch_data.py        # downloads the masked data from the scoring server
python bench_fillers.py     # compares the classical fillers
```

## Credits
- Challenge, data and scoring server: Aditya Raghavan and the Kalinin Group, University of Tennessee, Knoxville ([2026_ML_for_Microscopy](https://github.com/KalininGroup/2026_ML_for_Microscopy)). `vendor/` holds the official files, MIT licensed.
- Released under the MIT license.
