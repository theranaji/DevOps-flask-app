# Flask App DevOps Pipeline

## Overview
Complete CI/CD pipeline for Flask application with Docker containerization and Kubernetes deployment.

## Architecture
- **Application**: Flask web app
- **CI/CD**: GitHub Actions
- **Containerization**: Docker
- **Orchestration**: Kubernetes
- **Monitoring**: Health checks and logging

## Pipeline Stages
1. **Test**: Code validation and dependency installation
2. **Build**: Docker image creation and container testing
3. **Deploy**: Kubernetes deployment with monitoring

## Local Development
```bash
pip install -r requirements.txt
python app.py
```

## Docker
```bash
docker build -t flask-app .
docker run -p 3000:3000 flask-app
```

## Kubernetes Deployment
```bash
kubectl apply -f k8s/
```

## Monitoring
- Health checks via HTTP endpoints
- Container liveness probes
- Basic monitoring deployment

## Features
- Multi-stage pipeline
- Automated testing
- Container health checks
- Load balancer service
- Monitoring setup