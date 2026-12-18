<<<<<<< HEAD
# PAAD distant-metastasis figures

This repository contains one notebook, [`PAAD_final_figures.ipynb`](PAAD_final_figures.ipynb). It recreates the model comparison graphs, test confusion matrices, neural-network training-cost curves, and SHAP/LIME examples. 

## Data

The repository already includes the two MSK-MET 2021 input files in `data/`:

- `data_clinical_sample.txt`
- `data_mutations.txt`

The notebook reads them from `./data/`. Their original source is the [MSK-MET study on cBioPortal](https://www.cbioportal.org/study?id=msk_met_2021), also available through [Zenodo](https://zenodo.org/records/5801902). People who download or clone this repository do not need a separate data download.

## Run

Download the repository ZIP from GitHub or clone it, then open a terminal in the extracted repository folder. The notebook was checked with Python 3.13.3:

```bash
python -m pip install -r requirements.txt
jupyter notebook PAAD_final_figures.ipynb
```

Run all cells from top to bottom. The notebook displays its figures and comparison table; it does not write additional result files.
=======
# PAAD-sta370final
>>>>>>> 90fadbf1ff7fd44ffa4dfa0f95040373eebb6289
