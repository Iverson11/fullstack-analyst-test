# Задача 3.1 — REST API: регистрация пользователя

## Анализ интерфейса

По скриншотам форма регистрации содержит:
- **First Name** — имя пользователя
- **Last Name** — фамилия пользователя
- **UserName** — логин (уникальный идентификатор)
- **Password** — пароль (с возможностью показать/скрыть)
- **reCAPTCHA** — подтверждение «I'm not a robot»
- Кнопки: **Register** и **Back to Login**

Выявленные сценарии ошибок (из скриншотов):
1. Слабый пароль: «Password must have at least one non alphanumeric character, one digit ('0'-'9'), one uppercase ('A'-'Z'), one lowercase ('a'-'z'), one special character and Password must be eight characters or longer»
2. Пользователь уже существует: «User exists»
3. reCAPTCHA не пройдена: «Please verify reCaptcha to register!»
4. Успешная регистрация: алерт «Register Successfully»

---

## Описание метода

### POST /api/v1/auth/register

Создаёт нового пользователя. Вызывается фронтендом при нажатии кнопки «Register».

---

### Входные параметры (Request Body, Content-Type: application/json)

| Параметр | Тип | Обязательный | Ограничения |
|---|---|---|---|
| `firstName` | string | Да | 1–50 символов, только буквы (включая кириллицу) и дефис |
| `lastName` | string | Да | 1–50 символов, только буквы (включая кириллицу) и дефис |
| `userName` | string | Да | 3–30 символов, латинские буквы, цифры, символы `_` и `.`; без пробелов; уникален |
| `password` | string | Да | Минимум 8 символов; должен содержать: цифру, заглавную букву, строчную букву, спецсимвол (`!@#$%^&*` и т.д.); без пробелов |
| `recaptchaToken` | string | Да | Токен, полученный от Google reCAPTCHA v2 |

---

### Выходные параметры — успешный ответ (HTTP 201 Created)

| Параметр | Тип | Обязательный | Описание |
|---|---|---|---|
| `userId` | string (UUID) | Да | Уникальный идентификатор созданного пользователя |
| `userName` | string | Да | Логин зарегистрированного пользователя |
| `message` | string | Да | Текст подтверждения: «Register Successfully» |
| `createdAt` | string (ISO 8601) | Да | Дата и время создания пользователя |

---

### Выходные параметры — ответ с ошибкой

| Параметр | Тип | Обязательный | Описание |
|---|---|---|---|
| `error` | string | Да | Машинный код ошибки (см. таблицу ошибок) |
| `message` | string | Да | Текст ошибки для отображения пользователю |
| `details` | object | Нет | Детализация ошибки (например, список некорректных полей) |
| `details.fields` | array of string | Нет | Имена полей, не прошедших валидацию |

---

### Коды ответов и описание ошибок

| HTTP код | error | message | Причина |
|---|---|---|---|
| 201 | — | Register Successfully | Пользователь успешно создан |
| 400 | `VALIDATION_ERROR` | Validation failed | Не заполнены обязательные поля или нарушены ограничения формата |
| 400 | `WEAK_PASSWORD` | Password must have at least one non alphanumeric character, one digit ('0'-'9'), one uppercase ('A'-'Z'), one lowercase ('a'-'z'), one special character and Password must be eight characters or longer | Пароль не соответствует требованиям сложности |
| 400 | `CAPTCHA_FAILED` | Please verify reCaptcha to register! | Токен reCAPTCHA не передан или не прошёл верификацию на стороне сервера |
| 409 | `USER_EXISTS` | User exists | Пользователь с таким `userName` уже зарегистрирован |
| 500 | `INTERNAL_ERROR` | Something went wrong. Please try again later | Внутренняя ошибка сервера |

> **Важно:** коды 400 и 409 — клиентские ошибки (проблема на стороне запроса). Код 500 — серверная ошибка.

---

### Пример запроса

```http
POST /api/v1/auth/register
Content-Type: application/json

{
  "firstName": "Ivan",
  "lastName": "Ivanov",
  "userName": "ivan",
  "password": "P@ssw0rd!2024",
  "recaptchaToken": "03AGdBq26Lx...xQkZ"
}
```

---

### Пример успешного ответа (HTTP 201)

```json
{
  "userId": "a3f1c2d4-8e91-4b30-bc12-0f9a7e3d5c11",
  "userName": "ivan",
  "message": "Register Successfully",
  "createdAt": "2024-11-15T14:32:00Z"
}
```

---

### Пример ответа с ошибкой — слабый пароль (HTTP 400)

```json
{
  "error": "WEAK_PASSWORD",
  "message": "Password must have at least one non alphanumeric character, one digit ('0'-'9'), one uppercase ('A'-'Z'), one lowercase ('a'-'z'), one special character and Password must be eight characters or longer",
  "details": {
    "fields": ["password"]
  }
}
```

### Пример ответа с ошибкой — пользователь существует (HTTP 409)

```json
{
  "error": "USER_EXISTS",
  "message": "User exists",
  "details": {
    "fields": ["userName"]
  }
}
```

### Пример ответа с ошибкой — reCAPTCHA не пройдена (HTTP 400)

```json
{
  "error": "CAPTCHA_FAILED",
  "message": "Please verify reCaptcha to register!"
}
```
