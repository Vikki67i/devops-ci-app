# devops-ci-app

Учебное Flask-приложение для практической работы № 10.

CI: Pylint → pytest → Docker build → smoke-test → GHCR.

В Pull Request выполняются проверки. После успешных проверок в `main`
Docker-образ публикуется в GitHub Container Registry (GHCR).

- Проверка состояния приложения: `/health`
- Образ: `ghcr.io/vikki67i/devops-ci-app`
- Основной workflow: `.github/workflows/ci.yml`
