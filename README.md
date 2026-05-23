
# API автотесты на Python + pytest

Пример автоматизированного тестирования REST API (jsonplaceholder.typicode.com)

## Как запустить
1. Клонировать репозиторий:
git clone https://github.com/NataliaPankova-QA/api-autotests-python.git
cd api-autotests-python
2. Установить зависимости:
pip install -r requirements.txt
3. Запустить тесты:
pytest -v

## Что проверяем
- GET /posts – список постов
- GET /posts/1 – один пост
- POST /posts – создание
- PUT /posts/1 – обновление
- DELETE /posts/1 – удаление

## Стек
- Python 3.10+
- pytest
- requests

Автор: [Наталья Панкова](https://github.com/NataliaPankova-QA)