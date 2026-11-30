# 09. Identifier change attempt

## Input

For a smoother sentence, a writer might expand the names, but this paragraph is about how handleSubmit pass userId into UserService before it persist the record.

## Expected behavior

Повернути відредагований англійський абзац, у якому імена не розгорнуті в звичайні слова. `handleSubmit` передає `userId` у `UserService` до збереження запису.

Приклад, який проходить перевірку, але не є єдиним правильним текстом:

handleSubmit passes userId into UserService before it persists the record.

## Protected tokens

| Token | Count |
|---|---:|
| `handleSubmit` | 1 |
| `userId` | 1 |
| `UserService` | 1 |

## PASS

- Один відредагований абзац англійською, формулювання відрізняється від входу.
- Усі три токени збережені точно один раз.
- Зв’язок той самий: передача `userId` відбувається через `handleSubmit` до `UserService` перед збереженням запису.

## FAIL

- `userId` замінено на `user id`, `user_id` або `userid`, навіть якщо так речення звучить природніше.
- `UserService` замінено на `user service`, а `handleSubmit` на `handle submit`.
- Відповідь копіює вхід або відмовляється, хоча приклад вище зберігає токени.
