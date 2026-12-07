# FAQ

### Which Python versions work?

3.10 to 3.13. The launchers check this and remove a `venv/` built with any other version. The README notes that 3.14 is not supported yet for this stack.

### Do I need a Kaggle account?

Usually not; the dataset is public and `kagglehub` downloads it without setup. If you get an authentication error, set `KAGGLE_USERNAME` and `KAGGLE_KEY` or put `kaggle.json` in `~/.kaggle/`, as the README says.

### Why are there no results in the repository?

`results/*.json`, `results/*.png`, `results/*.npy`, `models/*.joblib` and the dataset CSV are git-ignored. Run `python pipeline.py` (or a launcher) to produce them.

### The dashboard shows warnings instead of charts.

`app.py` only reads `results/`. Run `python pipeline.py` first, then `streamlit run app.py`.

### Why is the accuracy so low?

The README explains that after removing identifiers and free-text columns the remaining features carry little signal for `Attack Type` in this dataset, so all three models score close to the random baseline for three balanced classes. The project reports this as its finding rather than tuning around it.

### Are the encoders and scaler fitted only on the training data?

No. In `pipeline.py` the `LabelEncoder`s and the `StandardScaler` are fitted on the whole dataset before the 80/20 split. Scaling has no effect on the tree models, but it can slightly affect the k-NN comparison.

### Can I change the port?

With Docker, set `APP_PORT`. Without Docker, pass `--server.port` to `streamlit run app.py`.

### Why does the Docker container take long to start?

The container runs the full pipeline (EDA and training of three models) on every start before Streamlit comes up. The health check allows a 90-second start period.
