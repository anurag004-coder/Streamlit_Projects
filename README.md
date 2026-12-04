# Legacy Streamlit Prototypes (`Streamlit_Projects`)

Early single-app prototype repository containing a Streamlit diabetes risk prediction interface backed by a pickled Scikit-Learn model.

> **Status / Archival Notice:** Superseded by [`cardio-pulse-diagnostics`](https://github.com/anurag004-coder/cardio-pulse-diagnostics) (zero-leakage 6-model benchmark with PCA, SHAP, LIME, and reproducible `run_pipeline.py`). Consider archiving this repository after review: training code is absent (`trained_model.sav` only), `pandas` is missing from `requirements.txt`, and model loading uses unverified `pickle`.

## Contents (one-line per app)

| File | Summary | Status / Note |
|---|---|---|
| [`app.py`](./app.py) | Streamlit UI for PIMA Diabetes risk scoring over 8 numeric clinical inputs via `trained_model.sav`. | Prototype only; relies on pickled Scikit-Learn `1.6.1` artifact without bundled training script or evaluation split. |
| [`trained_model.sav`](./trained_model.sav) | Pre-serialized Scikit-Learn binary classifier (`27.6 KB`). | Legacy pickle artifact; load only from trusted commits. |
| [`requirements.txt`](./requirements.txt) | Minimal dependencies (`streamlit`, `numpy`, `scikit-learn==1.6.1`). | Missing `pandas` import used on line 5 of `app.py`. |
