# Data

Run `notebooks/02_build_dataset.ipynb` to create the files in this folder. It needs an internet connection.

| File | In Git | Contents |
|---|---|---|
| `target_ids.csv` | Yes | `targetid`, redshift and group of each spectrum used |
| `flujo.npy` | No | Flux of each spectrum, one spectrum per row |
| `z.npy` | No | Redshift of each spectrum |
| `longitud_onda.npy` | No | Wavelength grid shared by all spectra (3,600 to 9,824 Å) |

The `.npy` files are not stored in this repository because `flujo.npy` is about 500 MB, above GitHub's 100 MB file limit.

The spectra come from [DESI Data Release 1](https://data.desi.lbl.gov/doc/releases/dr1/), queried through Astro Data Lab and SPARCL. The queries are sorted by `random_id`, so each run selects the same objects as long as the DR1 catalog does not change.

`03_train_redshift_model.ipynb` also saves its test set predictions here as `z_pred_base.npy` (baseline model) and `z_pred_best.npy` (final model).
