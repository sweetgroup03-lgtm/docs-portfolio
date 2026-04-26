# User Guide: Как запустить учебные проекты

## 1. Требования

- Windows 10/11
- Python 3.11+
- Git
- Интернет для установки зависимостей

Проверка:

```powershell
python --version
git --version
```

Если `python` не найден, используйте полный путь:

```powershell
& "C:\Users\lands\AppData\Local\Programs\Python\Python312\python.exe" --version
```

## 2. Структура проектов

- `project_1_unit_pytest` — unit-тесты на pytest
- `project_2_api_pytest` — API-тесты для FastAPI
- `project_3_ui_playwright` — UI-тесты формы на Playwright

## 3. Project 1: Unit Tests

```powershell
cd project_1_unit_pytest
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
pytest -v
```

Ожидаемый результат: все тесты `PASSED`.

## 4. Project 2: API Tests

### 4.1 Установка

```powershell
cd project_2_api_pytest
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 4.2 Запуск API

```powershell
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

### 4.3 Запуск тестов в другом терминале

```powershell
cd project_2_api_pytest
.venv\Scripts\Activate.ps1
$env:NO_PROXY="127.0.0.1,localhost"
pytest -v
```

Ожидаемый результат: все тесты `PASSED`.

## 5. Project 3: UI Tests

### 5.1 Установка

```powershell
cd project_3_ui_playwright
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
playwright install chromium
```

### 5.2 Запуск тестов

```powershell
cd project_3_ui_playwright
.venv\Scripts\Activate.ps1
pytest -v
```

Примечание: тесты поддерживают запуск без локального сервера, открывая `app/index.html` напрямую.

## 6. Критерии готовности

- Все зависимости установлены без ошибок.
- Все тестовые наборы выполняются успешно.
- Результаты воспроизводимы на чистом окружении.

