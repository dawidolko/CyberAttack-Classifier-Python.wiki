# Getting Started

## Prerequisites

- Python 3.10 to 3.13 (`start.sh` and `start.bat` reject 3.14 and older than 3.10)
- Internet access on the first run to download the Kaggle dataset, unless `data/cybersecurity_attacks.csv` is already there
- Or Docker, for the containerised path

## Clone

```bash
git clone https://github.com/dawidolko/CyberAttack-Classifier-Python.git
cd CyberAttack-Classifier-Python
```

## One command

Linux / macOS:

```bash
chmod +x start.sh
./start.sh
```

Windows:

```bat
start.bat
```

The launcher finds a suitable Python, creates `venv/` (and deletes an existing one built with an unsupported version), installs `requirements.txt`, runs `python pipeline.py` and then `streamlit run app.py --server.headless true`. Open http://localhost:8501.

## Manual steps

```bash
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt

python download_data.py           # optional, pipeline.py downloads if needed
python pipeline.py                # EDA, training, evaluation -> results/, models/
streamlit run app.py              # dashboard on port 8501
```

## Docker

```bash
docker compose -f .tools/docker/docker-compose.yml up --build
docker compose -f .tools/docker/docker-compose.yml down
```

See [[Deployment]] for details.

## Outputs

After `pipeline.py`:

- `results/`: PNG plots (class distribution, missing values, distributions, correlation, mutual information, model comparison, confusion matrix, ROC curves, feature importance) and JSON files (`metrics.json`, `model_comparison.json`, `cv_scores.json`, `eda_summary.json`, `preprocessing_info.json`, `roc_data.json`, `feature_importance.json`, `artifacts.json`) plus `confusion_matrix.npy`
- `models/random_forest.joblib`

There are no tests or lint configuration in the repository.
