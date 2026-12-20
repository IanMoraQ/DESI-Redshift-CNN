# DESI-Redshift-CNN

A 1D convolutional neural network that estimates the redshift (*z*) of stars, galaxies and quasars directly from their optical spectra, using public data from the Dark Energy Spectroscopic Instrument (DESI) Data Release 1.

**Test results:** MAE = 0.269 · R² = 0.865 · mean normalized error = 11.7%

![Predicted vs. true redshift on the test set](images/predicted_vs_true.png)

*Predicted redshift against DESI redshift for the 789 test spectra, using the final model. The red line marks a perfect prediction.*

## The problem

Redshift shifts the spectral lines of an object toward longer wavelengths, and measuring it is key to studying the expansion of the Universe. DESI's own pipeline, Redrock, fits spectral templates to each spectrum. This project explores whether a small neural network can learn the mapping from spectrum to redshift without templates.

## Data

- **Source:** DESI DR1, queried with Astro Data Lab and SPARCL
- **Sample:** 8,000 objects in three redshift groups (4,000 with z < 1.5, 3,000 with 1.5 ≤ z < 3 and 1,000 with z ≥ 3), with no redshift warnings (`zwarn = 0`) and no fiber problems (`coadd_fiberstatus = 0`)
- **Spectra:** only the primary spectrum of each object is kept, which leaves 7,881 spectra with 7,781 flux values each
- **Wavelength range:** 3,600 to 9,824 Å
- **Redshift range:** −0.002 to 6.14

The queries are sorted by a fixed random column, so every run selects the same objects. The `targetid` of each spectrum is saved in [`data/target_ids.csv`](data/target_ids.csv).

## Method

1. **Preprocessing:** each spectrum is standardized to zero mean and unit variance, so the model focuses on the shape of the spectrum and its lines instead of brightness.
2. **Split:** 10% of the spectra are held out for testing, and 10% of the rest are used for validation (about 81 / 9 / 10). The random seed is fixed, so both models are evaluated on the same test set.
3. **Model:** two `Conv1D` layers (32 and 64 filters) with max pooling between them, global average pooling, and dense layers. The loss is the mean squared error. The final model has about 20,000 trainable parameters.
4. **Tuning:** `GridSearchCV` with 3-fold cross-validation over batch size (16, 32) and dense layer width (32, 64).

## Results

| Model | MAE | R² | Mean normalized error |
|---|---|---|---|
| Baseline (batch 16, 32 dense units, 25 epochs) | 0.300 | 0.857 | 14.7% |
| **Final (batch 32, 64 dense units, 30 epochs)** | **0.269** | **0.865** | **11.7%** |

The normalized error is |z_pred − z_true| / (1 + z_true), averaged over the test set.

## Limitations

- Errors are larger at high redshift, where there are fewer training examples.
- More complex published models report normalized errors of 2.8% to 4.8% on DESI data ([Zhong et al., 2024](https://doi.org/10.1093/mnras/stae1461)).

## Repository contents

| Path | Description |
|---|---|
| `notebooks/01_explore_desi_catalog.ipynb` | Explores the DESI DR1 catalog and plots a sample spectrum |
| `notebooks/02_build_dataset.ipynb` | Queries the catalog, downloads the spectra and builds the dataset |
| `notebooks/03_train_redshift_model.ipynb` | Preprocessing, training, tuning and evaluation |
| `data/` | `target_ids.csv` and the generated arrays (see [`data/README.md`](data/README.md)) |
| `models/` | Trained baseline and final models (`.keras`) |
| `images/` | Figures used in this README |
| `docs/project_report.pdf` | Project report |
| `docs/project_slides.pdf` | Project slides |

The notebooks, report and slides are in Spanish.

## Reproducing the results

Tested with Python 3.13.

```bash
git clone https://github.com/IanMoraQ/DESI-Redshift-CNN.git
cd DESI-Redshift-CNN
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS / Linux
pip install -r requirements.txt
jupyter notebook
```

Run the notebooks in order. `02_build_dataset.ipynb` needs an internet connection and creates the data files, which are not stored in the repository because `flujo.npy` is about 500 MB. `03_train_redshift_model.ipynb` takes about an hour on a CPU, mostly for the grid search.

## Built with

Python · TensorFlow/Keras · scikit-learn · SciKeras · NumPy · pandas · Matplotlib · Astro Data Lab · SPARCL

## Author

**Ian Mora**, Physics student at Universidad de Guanajuato · [GitHub](https://github.com/IanMoraQ)

Final project for a Machine Learning course taught by Dr. Luis Carlos Padierna García (January to June 2026).

## License

The code in this repository is released under the [MIT License](LICENSE). The spectra belong to DESI Data Release 1, and the slides include figures from third parties (DESI, ESO, NOIRLab), which keep their original terms.
