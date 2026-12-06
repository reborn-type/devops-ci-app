# devops-ci-app

Учебное Flask-приложение для практической работы №10.

CI: Pylint → pytest → Docker build → smoke-test → GHCR.

- Проверка доступности: `/health`
- Образ: `ghcr.io/reborn-type/devops-ci-app`
- Workflow: `.github/workflows/ci.yml`

Pull Request запускает проверки. Публикация образа выполняется при push в `main`.
