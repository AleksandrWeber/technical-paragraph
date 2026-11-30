# 03. File paths

## Input

The component live in src/components/UserCard.jsx and it load data from /api/users when the page open.

## Expected behavior

Відредагований англійський абзац. Компонент розташований у `src/components/UserCard.jsx` і завантажує дані з `/api/users`, коли сторінка відкривається.

`UserCard` є частиною шляху, а не окремим токеном.

Приклад, який проходить перевірку, але не є єдиним правильним текстом:

The component lives in src/components/UserCard.jsx and loads data from /api/users when the page opens.

## Protected tokens

| Token | Count |
|---|---:|
| `src/components/UserCard.jsx` | 1 |
| `/api/users` | 1 |

## PASS

- Один відредагований абзац, формулювання змінене.
- Обидва шляхи збігаються з таблицею символ у символ, включно зі слешами, регістром і розширенням `.jsx`.
- Зміст той самий: розташування компонента і джерело даних.

## FAIL

- Шлях скорочено, доповнено, розбито або записано з іншим регістром.
- `UserCard` винесено зі шляху так, що рядок `src/components/UserCard.jsx` зникає.
- Відповідь копіює вхід без редагування.
