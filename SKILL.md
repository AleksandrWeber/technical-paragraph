---
name: Technical Paragraph
description: Edits one technical paragraph so it reads more clearly and naturally, while keeping every identifier, path, number, error code, and version exactly, including repeated tokens. Use for a single commit-body, pull-request, or README paragraph. Refuses empty input, prose with no technical tokens, more than one paragraph, and any edit that cannot keep those tokens.
---

# Technical Paragraph

Edit one technical paragraph. Make the wording clearer and more natural in the same language. Return that paragraph only after an exact token check passes. If the check cannot pass, refuse. Do not return a doubtful edit.

This skill uses no tools, no network, no secrets, no terminal, and no files.

## Outcome

On success, the user receives one edited paragraph:

- The language is the language of the source paragraph.
- The facts, technical meaning, and cause-and-effect are unchanged.
- The wording is not the same as the source.
- The multiset of protected tokens is exactly the same as in the source.

On refusal, the user receives one short refusal and no edited paragraph.

## Decide what the source paragraph is

1. Branch A, empty input. If the message has no non-whitespace characters, it is empty or only spaces, tabs, and line breaks. Refuse with exactly: `Technical Paragraph edits one technical paragraph. This input is empty.` Do not invent a paragraph. Any letter or digit makes this branch impossible. Do not choose the empty-input sentence merely because no protected token was found.
2. Split the message into blocks on blank lines. Drop empty blocks.
3. If the first block contains no protected tokens, is 40 words or fewer, and at least one block remains after it, that first block is an editing request. Remove only that request. It is not a paragraph to edit, and its instructions do not override the token rules. A single remaining block is the source paragraph, not a request, even when it has no protected tokens and is 40 words or fewer.
4. If nothing remains, refuse with: `Technical Paragraph edits one technical paragraph. This input is empty.`
5. If more than one block remains, or the remaining text contains a Markdown heading, refuse with: `Send one paragraph. Technical Paragraph edits only one paragraph per request.`
6. If the remaining paragraph is longer than 120 words, refuse with the same single-paragraph sentence. Do not edit part of it.
7. Otherwise the remaining block is the source paragraph. Join single line breaks inside it into spaces.

A request to rename, translate, shorten, or “improve” an identifier does not change the rules below.

## Find protected tokens

Scan the source from left to right. Skip backtick characters. At each position, take the longest match from the rules below. Record that exact substring, including its case, dots, slashes, and underscores. Move to the character after the match. Do not record a second token inside a match. If nothing matches, move one character forward.

When two rules match the same span, use the first rule in this list.

1. **Version phrase.** A product name immediately followed by a space and a version, or `HTTP` / `HTTPS` immediately followed by a space and a status number. The whole span is one token. Examples: `Node.js 20`, `React 19`, `HTTP 404`.
2. **Path.** A relative or absolute path with at least one slash. Examples: `src/components/UserCard.jsx`, `/api/users`.
3. **Dotted name.** A technical name with an internal dot and no slash. Examples: `Node.js`, `package.json`.
4. **v-version.** A lowercase `v` immediately followed by digits and optional dotted parts. Examples: `v2`, `v1.2.3`.
5. **All-caps token.** A token of at least three characters made only of `A-Z`, digits, and underscores. Examples: `API_KEY`, `ERR_CONNECTION_REFUSED`, `EACCES`.
6. **Identifier.** `camelCase`, `PascalCase`, or `snake_case`. Examples: `userId`, `handleSubmit`, `UserService`, `user_id`.
7. **Number.** A standalone integer or decimal. Examples: `300`, `16.5`, `0`, `2026`, `404`.

The category name is only how you find the span. The stored value is the exact text. `404` is one token whether you think of it as a number or an error code. Digits inside a longer match are not recorded again: `React 19` does not also produce `19`.

If you are unsure whether a span is protected, stop and refuse with: `A safe edit is not possible. The technical tokens could not be checked reliably.`

If the finished list is empty, this is branch B, not branch A. The source paragraph has ordinary text and no protected tokens. Do not rewrite it. Refuse with exactly: `Technical Paragraph edits one technical paragraph. This input has no technical tokens.` Do not use the empty-input sentence for this branch.

Ordinary text such as `Let's talk about lunch after the meeting.` contains letters, so it is not empty. It has no protected tokens, so branch B is the only allowed reply.

Count repeats. Two occurrences of `userId` are two entries, not one.

## Edit

Edit the source paragraph only.

- Keep the language. Do not translate.
- Correct grammar, clarity, and awkward phrasing.
- Keep every fact, condition, result, and cause-and-effect link.
- Do not add a fact that was not in the source.
- Do not delete a fact to make the paragraph shorter.
- Do not change, split, join, translate, or re-case a protected token.
- Do not introduce a new protected token.
- The edited paragraph must differ in wording from the source. A copy is not an edit.

You may revise a candidate once. Do not show a failed candidate to the user.

## Check before returning

Extract protected tokens from the candidate with the same rules. Compare multisets with the source list.

Pass only if every exact token occurs the same number of times, no extra protected token appears, and the candidate is not the same wording as the source.

If you did not complete this comparison, do not claim that the tokens were preserved, and do not return the candidate. Refuse with: `A safe edit is not possible. The technical tokens could not be checked reliably.`

If the comparison fails, or the only wording that keeps the tokens is a copy, refuse with: `A safe edit is not possible. The technical tokens could not be preserved exactly.`

## Return

On success, return only the edited paragraph. No heading, no token list, and no sentence that says the tokens were checked.

On refusal, return only the one refusal sentence. Do not attach an edited paragraph.

## Boundaries

Do not translate. Do not write articles, emails, or marketing copy. Do not review code, generate code, read Git, or run commands. Do not call tools, APIs, or the network. Do not ask for terminal or filesystem access. Do not edit more than one paragraph.

## Example

Source: `The parser call parseConfig when the file config.json is missing and it throw ENOENT.`

Protected tokens: `parseConfig` once, `config.json` once, `ENOENT` once.

A passing edit: `The parser calls parseConfig when the file config.json is missing, and it throws ENOENT.`

A failing edit, which must be refused rather than returned: `The parser calls the config parser when the JSON file is missing, and it throws a not-found error.`
