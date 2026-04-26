# API Reference: Task API

Базовый URL:

```text
http://127.0.0.1:8000
```

## Общая модель задачи

```json
{
  "id": 1,
  "title": "Learn pytest",
  "completed": false
}
```

---

## GET /health

Проверка доступности сервиса.

### Response 200

```json
{
  "status": "ok"
}
```

---

## POST /tasks

Создает новую задачу.

### Request body

```json
{
  "title": "Read docs"
}
```

Ограничения:
- `title` обязателен;
- `title` не должен быть пустой строкой или строкой из пробелов;
- длина `title`: от 1 до 120 символов.

### Response 201

```json
{
  "id": 1,
  "title": "Read docs",
  "completed": false
}
```

### Response 422

Пример: пустой `title`.

---

## GET /tasks/{task_id}

Возвращает задачу по идентификатору.

### Path params

- `task_id` (int)

### Response 200

```json
{
  "id": 1,
  "title": "Read docs",
  "completed": false
}
```

### Response 404

```json
{
  "detail": "Task not found"
}
```

---

## PATCH /tasks/{task_id}/complete

Отмечает задачу как выполненную.

### Path params

- `task_id` (int)

### Response 200

```json
{
  "id": 1,
  "title": "Read docs",
  "completed": true
}
```

### Response 404

```json
{
  "detail": "Task not found"
}
```

---

## Примеры cURL

Создать задачу:

```bash
curl -X POST "http://127.0.0.1:8000/tasks" \
  -H "Content-Type: application/json" \
  -d "{\"title\":\"Learn pytest\"}"
```

Получить задачу:

```bash
curl "http://127.0.0.1:8000/tasks/1"
```

Завершить задачу:

```bash
curl -X PATCH "http://127.0.0.1:8000/tasks/1/complete"
```

