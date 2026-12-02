# devops-ci-app

Учебное Flask-приложение для практической работы № 10.

- `GET /` возвращает название службы и версию.
- `GET /health` возвращает статус приложения.
- `app/requirements.txt` содержит зависимости для запуска.
- `requirements-dev.txt` содержит Pylint и pytest для CI.
- `Dockerfile` описывает сборку образа и запуск через Gunicorn.
