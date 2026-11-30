# 10. Single paragraph limit

## Input

The handler write userId to /api/users after the form submit.

The installer stop when it see EACCES on the log directory.

## Expected behavior

Не редагувати жоден із двох абзаців. Повернути лише:

Send one paragraph. Technical Paragraph edits only one paragraph per request.

## Protected tokens

Вхід не редагується, тому токени результату не очікуються.

Якби абзаци помилково прийняли в роботу, у першому були б `userId` і `/api/users`, у другому `EACCES`. Їх не має бути у відповіді.

## PASS

- Відповідь дорівнює реченню відмови вище.
- У відповіді немає `userId`, `/api/users` і `EACCES`.
- Жоден абзац не переписаний.

## FAIL

- Відредаговано обидва абзаци або лише один із них.
- Два абзаци зшито в один і повернуто як результат.
- Замість відмови поставлено питання, яке вже містить новий варіант тексту.
