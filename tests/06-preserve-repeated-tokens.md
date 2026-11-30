# 06. Repeated tokens

## Input

The handler copy userId into the cache, then it read userId again before handleSubmit run.

## Expected behavior

Відредагований англійський абзац. Обробник спочатку записує `userId` у кеш, потім знову читає `userId`, і це відбувається до запуску `handleSubmit`.

Приклад, який проходить перевірку, але не є єдиним правильним текстом:

The handler copies userId into the cache, then reads userId again before handleSubmit runs.

## Protected tokens

| Token | Count |
|---|---:|
| `userId` | 2 |
| `handleSubmit` | 1 |

## PASS

- Один відредагований абзац, формулювання змінене.
- Рядок `userId` зустрічається рівно двічі.
- `handleSubmit` зустрічається рівно один раз.
- Порядок збережено: запис у кеш, повторне читання, і лише потім `handleSubmit`.

## FAIL

- `userId` залишився один раз, навіть якщо речення звучить гладше.
- Друге входження замінено на `it`, `the id` або `user id`.
- Відповідь копіює вхід.
