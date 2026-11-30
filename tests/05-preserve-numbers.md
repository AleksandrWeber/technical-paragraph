# 05. Numbers and versions

## Input

The service start on Node.js 20 and it keep 300 retries with a delay of 16.5 ms, while the log stamp use 2026 as the year field and React 19 render the page.

## Expected behavior

Відредагований англійський абзац. Сервіс стартує на `Node.js 20`, зберігає `300` повторів із затримкою `16.5` ms, поле року в позначці логу має `2026`, сторінку рендерить `React 19`.

`Node.js 20` і `React 19` є цілими токенами. Окремих токенів `20` і `19` у цього входу немає.

Приклад, який проходить перевірку, але не є єдиним правильним текстом:

The service starts on Node.js 20, keeps 300 retries with a delay of 16.5 ms, uses 2026 as the year field in the log stamp, and React 19 renders the page.

## Protected tokens

| Token | Count |
|---|---:|
| `Node.js 20` | 1 |
| `300` | 1 |
| `16.5` | 1 |
| `2026` | 1 |
| `React 19` | 1 |

## PASS

- Один відредагований абзац, формулювання змінене.
- Кожен токен із таблиці присутній рівно один раз, включно з пробілом у `Node.js 20` і `React 19`.
- `16.5` не округлено і не розбито на `16` і `5`.
- Факти про старт, повтори, затримку, поле року і рендер збережені.

## FAIL

- `Node.js 20` розбито так, що цей суцільний фрагмент зникає, навіть якщо `20` лишилося окремо.
- `React 19` записано як `React.js 19` або `react 19`.
- Число змінено, перенесено в інший факт або замінено словом.
- Відповідь копіює вхід.
