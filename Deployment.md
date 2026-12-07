# Deployment

There is no hosted version and no CI workflow. The project runs locally, either with the launcher scripts or with Docker.

## Docker

[`.tools/docker/Dockerfile`](https://github.com/dawidolko/CyberAttack-Classifier-Python/blob/main/.tools/docker/Dockerfile):

- base image `python:3.12-slim`, dependencies installed from `requirements.txt`
- runs as a non-root user `analyst`
- exposes 8501 with a health check on `/_stcore/health`
- on every start runs `python pipeline.py`, then `streamlit run app.py` on `0.0.0.0:8501`

[`.tools/docker/docker-compose.yml`](https://github.com/dawidolko/CyberAttack-Classifier-Python/blob/main/.tools/docker/docker-compose.yml) builds that image, publishes `${APP_PORT:-8501}:8501`, restarts unless stopped, and bind-mounts `results/` and `data/` back to the host.

```bash
docker compose -f .tools/docker/docker-compose.yml up --build
```

The first start downloads the dataset, so the container needs outbound network access. Because the pipeline runs on each boot, startup takes as long as a full training run.

## Environment variables

| Name | Where | Purpose |
| --- | --- | --- |
| `APP_PORT` | compose | Host port for the dashboard (default 8501) |
| `STREAMLIT_SERVER_HEADLESS`, `STREAMLIT_BROWSER_GATHER_USAGE_STATS` | Dockerfile | Run Streamlit without opening a browser and without usage stats |
| `PYTHONUNBUFFERED`, `PYTHONDONTWRITEBYTECODE` | Dockerfile | Unbuffered logs, no `.pyc` files |
| `KAGGLEHUB_CACHE` | `download_data.py` | Set by default to `.kaggle_cache/` in the project |
| `KAGGLE_USERNAME`, `KAGGLE_KEY` | README | Only if the Kaggle download asks for credentials |
