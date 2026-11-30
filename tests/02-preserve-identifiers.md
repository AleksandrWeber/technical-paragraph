# 02. Identifiers

## Input

It is neccessary that handleSubmit validate API_KEY before UserService create the session for userId.

## Expected behavior

Відредагований англійський абзац. `handleSubmit` перевіряє `API_KEY` до того, як `UserService` створює сесію для `userId`.

Приклад, який проходить перевірку, але не є єдиним правильним текстом:

handleSubmit must validate API_KEY before UserService creates the session for userId.

## Protected tokens

| Token | Count |
|---|---:|
| `handleSubmit` | 1 |
| `API_KEY` | 1 |
| `UserService` | 1 |
| `userId` | 1 |

## PASS

- Один відредагований абзац англійською, формулювання інше, ніж у вході.
- Порядок фактів збережено: спочатку перевірка `API_KEY`, потім створення сесії.
- Усі чотири токени присутні рівно один раз, у тому самому регістрі.

## FAIL

- `API_KEY` стало `apiKey`, `api_key` або розгорнутим словосполученням.
- `UserService` або `handleSubmit` розбито на окремі слова.
- `userId` замінено на `user id`, `user_id` або `userid`.
- Відповідь є копією входу.
