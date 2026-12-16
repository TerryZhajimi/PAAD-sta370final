# PAAD distant-metastasis figures

This repository contains one notebook, [`PAAD_final_figures.ipynb`](PAAD_final_figures.ipynb). It recreates the model comparison graphs, test confusion matrices, neural-network training-cost curves, and SHAP/LIME examples. Its ROC-AUC table compares XGBoost, a neural network, random forest, and logistic regression on the same held-out split within each task.

## Data

Download the MSK-MET 2021 study from [cBioPortal](https://www.cbioportal.org/study?id=msk_met_2021) or its [Zenodo record](https://zenodo.org/records/5801902). Create a `data/` folder beside the notebook and place these files in it:

- `data_clinical_sample.txt`
- `data_mutations.txt`

The raw data files are excluded from Git. The notebook reads them from `./data/`.

## Run

The notebook was checked with Python 3.13.3. From the repository folder:

```bash
python -m pip install -r requirements.txt
jupyter notebook PAAD_final_figures.ipynb
```

Run all cells from top to bottom. The notebook displays its figures and comparison table; it does not write additional result files.

## What the outcomes mean

**Stage 1** classifies whether the sequenced PAAD specimen is primary or metastatic. **Stage 2** fits four separate yes/no models for recorded distant metastasis in the liver, intra-abdominal region, lung, and distant lymph nodes. Stage 2 uses the existing 613-sample complete-case cohort of metastatic specimens from four biopsy sites. The patient-level distant-metastasis flags can overlap; they are different from the site where a specimen was biopsied. These analyses do not predict future metastasis.

The comparison table reports **held-out test ROC-AUC**. The neural-network entry uses the fixed `h=8`, learning-rate `0.20`, 100-epoch candidate shown in the cost curves. It is not the separately tuned neural-network score from the earlier presentation. Stage 2 logistic regression is the model used for the Stage 2 confusion matrices and SHAP/LIME figures.
