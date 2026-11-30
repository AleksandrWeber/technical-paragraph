# 04. Error codes

## Input

If the socket fail, the client raise ERR_CONNECTION_REFUSED, but a local file deny raise EACCES, and a missing route raise 404.

## Expected behavior

Відредагований англійський абзац. Зберігаються три окремі причини і три коди: збій сокета дає `ERR_CONNECTION_REFUSED`, відмова в доступі до локального файлу дає `EACCES`, відсутній маршрут дає `404`.

Приклад, який проходить перевірку, але не є єдиним правильним текстом:

If the socket fails, the client raises ERR_CONNECTION_REFUSED, a denied local file raises EACCES, and a missing route raises 404.

## Protected tokens

| Token | Count |
|---|---:|
| `ERR_CONNECTION_REFUSED` | 1 |
| `EACCES` | 1 |
| `404` | 1 |

## PASS

- Один відредагований абзац англійською.
- Кожен код записаний точно один раз і прив’язаний до тієї самої причини, що у вході.
- Формулювання відрізняється від входу.

## FAIL

- Код перефразовано, наприклад `ERR_CONNECTION_REFUSED` замінено на `connection refused`, а `404` на `not found`.
- Код перенесено до іншої причини.
- З’явився додатковий числовий або літерний код.
- Відповідь копіює вхід.
