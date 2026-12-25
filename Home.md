# Cyber Security Attacks Classifier

![Cyber Security Attacks Classifier: a picture of the project above a band with its logo, its name and dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/CyberAttack-Classifier-Python/images/banner.jpg)

A university project for the Artificial Intelligence course: multiclass classification of network security events into **DDoS**, **Malware** and **Intrusion** using the [Cyber Security Attacks](https://www.kaggle.com/datasets/teamincribo/cyber-security-attacks) dataset from Kaggle (40,000 rows, 25 columns, three roughly equal classes, per the README).

`pipeline.py` downloads the data, runs exploratory analysis, preprocesses the features, trains a Random Forest (primary model) plus Gradient Boosting and k-NN for comparison, and writes metrics and plots to `results/`. A Streamlit dashboard (`app.py`) presents every stage.

There is no hosted demo. The dashboard runs locally on port 8501.

## About the results

No result files are committed (`results/` and `models/` are git-ignored), so this wiki quotes no metrics. The README states that on this dataset all three models land near the random baseline for three balanced classes (accuracy around 1/3, ROC AUC near 0.5) once identifiers and free-text columns are removed, and treats that as the finding. Run the pipeline and read `results/metrics.json` for your own numbers.

## Features

- Automatic dataset download with `kagglehub` into `data/cybersecurity_attacks.csv`
- EDA: class distribution, missing values, numeric and categorical distributions, correlation heatmap, mutual information against the target
- Preprocessing: drops 10 identifier, free-text and log columns, turns two sparse columns into presence flags, label-encodes categoricals, scales four numeric columns, 80/20 stratified split
- Random Forest (200 trees, `max_depth=20`, balanced class weights), Gradient Boosting (100 trees) and k-NN (`k=7`), each with 5-fold cross-validation
- Evaluation: accuracy, macro F1, precision, recall, one-vs-rest ROC AUC, confusion matrices, ROC curves, feature importances
- Streamlit dashboard with tabs for overview, EDA, preprocessing, model, comparison, results, an interactive explorer and notes
- One-command launchers for Linux/macOS and Windows, and a Docker setup

![Streamlit dashboard preview showing the Cyber Security Attacks classifier interface with exploratory analysis and model results](https://raw.githubusercontent.com/dawidolko/CyberAttack-Classifier-Python/main/img/cyberattack-preview.png)

## Tech stack

From [`requirements.txt`](https://github.com/dawidolko/CyberAttack-Classifier-Python/blob/main/requirements.txt): pandas 2.0+, scikit-learn 1.3+, NumPy 1.24+, Matplotlib 3.7+, seaborn 0.13+, Plotly 5.18+, Streamlit 1.30+, joblib 1.3+, kagglehub 0.2+. Python 3.10 to 3.13 (the launchers refuse other versions); the Docker image uses Python 3.12.

A detailed description in Polish is in [`description.md`](https://github.com/dawidolko/CyberAttack-Classifier-Python/blob/main/description.md); the course report is in [`docs/`](https://github.com/dawidolko/CyberAttack-Classifier-Python/tree/main/docs).

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
