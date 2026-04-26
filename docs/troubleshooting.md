# Troubleshooting

Список частых проблем при запуске учебных проектов и способы решения.

## 1) `python` не распознан как команда

### Симптом

```text
python : Имя "python" не распознано...
```

### Решение

1. Установить Python 3.11+.
2. Добавить Python в `PATH` или использовать полный путь:

```powershell
& "C:\Users\lands\AppData\Local\Programs\Python\Python312\python.exe" --version
```

---

## 2) Git: `fatal: detected dubious ownership`

### Симптом

```text
fatal: detected dubious ownership in repository
```

### Решение

```powershell
git config --global --add safe.directory "C:/Users/lands/Desktop/учебные проекты"
```

---

## 3) API тесты возвращают `502`

### Симптом

- Все API-тесты падают со статусом 502.

### Причина

- Локальные запросы идут через прокси.

### Решение

Перед запуском тестов:

```powershell
$env:NO_PROXY="127.0.0.1,localhost"
pytest -v
```

---

## 4) UI тесты: `ERR_CONNECTION_REFUSED`

### Симптом

- Playwright не может открыть `http://127.0.0.1:5500`.

### Решение

1. Запустить локальный сервер:

```powershell
python -m http.server 5500 -d app
```

2. Или использовать режим запуска без сервера (поддержан в тестах), где открывается локальный `index.html`.

---

## 5) Playwright браузер не установлен

### Симптом

- Тесты падают с ошибкой отсутствия браузера.

### Решение

```powershell
playwright install chromium
```

---

## 6) `ModuleNotFoundError` при запуске тестов

### Причина

- Не активировано виртуальное окружение или не установлены зависимости.

### Решение

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
pytest -v
```

