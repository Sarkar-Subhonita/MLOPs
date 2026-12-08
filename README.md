# Iris Classification API: MLOps Pipeline

A production-style ML service: a scikit-learn Random Forest trained on the Iris dataset, served with **FastAPI**, tracked with **MLflow**, packaged with **Docker**, tested and shipped by **GitHub Actions**, and deployed automatically to **AWS EC2**.

```
Code push → Tests → Docker build → Push to GHCR → Deploy to AWS EC2
```

## Features

- **REST API** with `/`, `/health` and `/predict` endpoints, plus auto-generated docs at `/docs`
- **Input validation** with Pydantic (non-positive measurements return HTTP 422)
- **MLflow integration**: loads the `champion` model from the MLflow Model Registry, with an automatic fallback to the bundled local model if MLflow is unreachable
- **Model quality gate**: training fails if test accuracy is below 90%
- **Multi-stage Docker build** that runs as a non-root user and includes a health check
- **CI/CD** with GitHub Actions: tests on every push and pull request, image publish to GHCR, and SSH deploy to EC2 on pushes to `main`

## Tech Stack

Python 3.11 · FastAPI · scikit-learn · MLflow · Docker · GitHub Actions · GHCR · AWS EC2

## Project Structure

```
.
├── main.py                  # FastAPI app (model loading, endpoints)
├── train.py                 # Training, quality gate, MLflow registration
├── tests/test_api.py        # API tests (use a fake model, no MLflow needed)
├── models/ and model/       # Trained model (local fallback)
├── Dockerfile               # Multi-stage image
├── docker-compose.yml       # API + MLflow server
├── requirements.txt
└── .github/workflows/ci-cd.yml
```

## API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Readiness check |
| GET | `/health` | Health status and model version |
| POST | `/predict` | Predict the Iris species |

Example request:

```bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"sepal_length": 5.1, "sepal_width": 3.5, "petal_length": 1.6, "petal_width": 0.5}'
```

Response:

```json
{"prediction": 0, "class_name": "setosa"}
```

## Run Locally

### With Docker

```bash
docker build -t iris-ml-api .
docker run -d --name iris-api -p 8000:8000 iris-ml-api
```

Open http://localhost:8000/docs.

### With Docker Compose (API + MLflow)

```bash
docker compose up --build
```

- API: http://localhost:8000
- MLflow UI: http://localhost:7001

### Without Docker

```bash
python -m venv mlops
# Windows PowerShell: .\mlops\Scripts\Activate.ps1
# macOS / Linux:      source mlops/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

## Training and Model Registry

Start an MLflow server, then train:

```bash
python -m mlflow server --backend-store-uri sqlite:///mlflow.db --host 127.0.0.1 --port 7001
python train.py
```

`train.py` logs parameters and metrics, enforces the 90% accuracy gate, registers the model as `iris-classifier`, and assigns it the `champion` alias. The API reads that alias at startup. Set `MLFLOW_TRACKING_URI` to point it at a different MLflow server.

> The bundled model was trained with scikit-learn 1.9.1, which is pinned in `requirements.txt`. Keep the versions in sync if you retrain.

## Tests

```bash
python -m pytest -v
```

The tests inject a fake model, so no MLflow server is required.

## CI/CD

Workflow: `.github/workflows/ci-cd.yml`

| Job | Runs on | What it does |
|---|---|---|
| `test` | push and PR to `main` | Installs dependencies and runs pytest |
| `build-and-publish` | after `test` | Builds the image; on push to `main`, publishes it to `ghcr.io/<owner>/<repo>` as `latest` and `sha-<short>` |
| `deploy` | push to `main` only | SSHs into EC2, pulls the latest image and restarts the container |

### Required GitHub Secrets

| Secret | Value |
|---|---|
| `EC2_HOST` | EC2 public IPv4 address |
| `EC2_USER` | SSH user (`ec2-user` on Amazon Linux) |
| `EC2_SSH_KEY` | Contents of the `.pem` private key |
| `GHCR_PULL_TOKEN` | GitHub PAT with `read:packages` scope |

## Deployment on AWS EC2

1. Launch an Amazon Linux 2023 `t3.micro` instance. Open port **22** (SSH) and **80** (HTTP) in the security group.
2. Install Docker on the instance:
   ```bash
   sudo dnf install -y docker
   sudo systemctl enable --now docker
   sudo usermod -aG docker ec2-user
   ```
3. Add the four secrets above to the GitHub repository.
4. Push to `main`. The pipeline deploys the container, mapping port 80 to the app's port 8000.
5. Visit `http://<EC2-public-ip>/docs`.

## Future Improvements

- HTTPS with a domain and a reverse proxy (Nginx/Caddy) or an Application Load Balancer
- Elastic IP so the address survives instance restarts
- Run MLflow on AWS with S3 artifact storage
- Replace SSH deploy with ECS/Fargate or App Runner
