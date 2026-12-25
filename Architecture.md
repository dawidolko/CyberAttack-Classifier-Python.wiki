# Architecture

## Files

```text
CyberAttack-Classifier-Python/
├── download_data.py     kagglehub download into data/, cache in .kaggle_cache/
├── pipeline.py          load, EDA, preprocess, train, evaluate, save artefacts
├── app.py               Streamlit dashboard reading results/
├── start.sh, start.bat  launchers
├── requirements.txt
├── data/                dataset CSV (downloaded, git-ignored)
├── results/, models/    generated, git-ignored
├── img/                 dashboard preview and logo
├── docs/                pipeline diagram (SVG) and course report (DOCX, Polish)
├── description.md       project description (Polish)
└── .tools/docker/       Dockerfile and compose file
```

## Pipeline stages (`pipeline.py`)

1. **load_data** calls `ensure_dataset()` from `download_data.py` and reads the CSV with pandas.
2. **run_eda** writes six plot groups and a mutual information ranking (`mutual_info_classif`, seed 42) to `results/`, summarised in `eda_summary.json`.
3. **preprocess**:
   - drops `Timestamp`, source and destination IPs, `Payload Data`, `User Information`, `Device Information`, `Geo-location Data`, `Proxy Information`, `Firewall Logs`, `IDS/IPS Alerts`
   - turns `Malware Indicators` and `Alerts/Warnings` into 0/1 presence flags
   - label-encodes the target and every remaining text column
   - standard-scales `Source Port`, `Destination Port`, `Packet Length`, `Anomaly Scores`
   - splits 80/20, stratified, `random_state=42`
4. **train_models** fits Random Forest (`n_estimators=200`, `max_depth=20`, `min_samples_split=5`, `min_samples_leaf=2`, `class_weight="balanced"`), Gradient Boosting (`n_estimators=100`, `max_depth=5`, `learning_rate=0.1`) and k-NN (`n_neighbors=7`), each scored with 5-fold `cross_val_score` on the training set; the Random Forest is saved with joblib.
5. **evaluate** computes test metrics, the classification report, confusion matrices, one-vs-rest ROC curves and feature importances for the Random Forest.

## Data flow

```mermaid
flowchart LR
    K[Kaggle dataset] -->|kagglehub| D[data/cybersecurity_attacks.csv]
    D --> P[pipeline.py]
    P --> E[EDA plots + eda_summary.json]
    P --> T[RF, GB, k-NN training]
    T --> M[models/random_forest.joblib]
    T --> R[results/*.json, *.png, confusion_matrix.npy]
    E --> R
    R --> A[app.py Streamlit :8501]
```

The dashboard does not train anything. It reads the files in `results/` and shows a warning in a tab when they are missing.

![Pipeline diagram: Kaggle download, exploratory analysis, preprocessing, an 80/20 stratified split, training of Random Forest with Gradient Boosting and k-NN comparison models, evaluation, and artifact export to the Streamlit dashboard](https://raw.githubusercontent.com/dawidolko/CyberAttack-Classifier-Python/main/docs/diagrams/pipeline.svg)
