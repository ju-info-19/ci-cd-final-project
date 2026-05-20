# ci-cd-final-project - Emotion Detector

## Nom du projet
**ci-cd-final-project**

## Description
Application web d'analyse des émotions basée sur l'IA, capable de détecter les émotions (joie, tristesse, colère, surprise, peur, dégoût) à partir de texte saisi par l'utilisateur.

## Technologies
- Backend: Python / Flask
- Frontend: HTML/CSS/JS
- Tests: nose
- Linting: flake8
- CI/CD: GitHub Actions
- Containerisation: Docker / Buildah
- Orchestration: OpenShift / Tekton
- Stockage: PersistentVolumeClaim (1Gi)

## Installation
```bash
git clone https://github.com/ju-info-19/ci-cd-final-project.git
cd ci-cd-final-project
pip install -r requirements.txt
python app.py