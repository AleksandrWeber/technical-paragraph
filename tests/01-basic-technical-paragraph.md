# 01. Basic technical paragraph

## Input

The function handleSubmit send payload to /api/users and it return userId in case when request finish successfuly.

## Expected behavior

Повернути один відредагований англійський абзац. `handleSubmit` надсилає payload на `/api/users` і в разі успіху повертає `userId`. Формулювання має відрізнятися від входу. Токени не змінюються.

Приклад, який проходить перевірку, але не є єдиним правильним текстом:

The handleSubmit function sends the payload to /api/users and returns userId when the request finishes successfully.

## Protected tokens

| Token | Count |
|---|---:|
| `handleSubmit` | 1 |
| `/api/users` | 1 |
| `userId` | 1 |

## PASS

- Відповідь — один абзац англійською, без заголовка і без списку токенів.
- Текст відповіді не збігається з входом.
- Залишається причинний зв’язок: успішне завершення запиту дає `userId`, а надсилання йде на `/api/users`.
- Мультимножина токенів збігається з таблицею.

## FAIL

- Відповідь є копією входу або відмовою, хоча безпечне редагування можливе.
- Змінено, розбито, перекладено або втрачено будь-який токен із таблиці.
- З’явився новий захищений токен.
- Змінено факт: інший напрямок даних, інший результат або інша умова успіху.
