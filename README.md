# Technical Paragraph

**Clearer technical writing. Same technical details.**

Technical Paragraph is an AI agent skill that improves the clarity, grammar, and readability of technical paragraphs without changing protected technical tokens or the original meaning.

It is designed for developers who need to make technical explanations easier to read while keeping important implementation details intact.

## Agensi Listing

[View Technical Paragraph on Agensi](https://www.agensi.io/skills/technical-paragraph)

## What It Does

- Rewrites one technical paragraph in clearer, more natural language.
- Corrects grammar and improves readability.
- Preserves the original language.
- Keeps protected technical tokens exactly as they appear in the input.
- Preserves the number of occurrences of each protected token.
- Refuses to return an edit when exact token preservation cannot be verified.

## Protected Technical Tokens

The skill is designed to preserve details such as:

- Identifiers and function names: `userId`, `handleSubmit`
- File paths: `src/components/UserCard.jsx`
- Versions: `React 19`, `Node.js 20`
- HTTP status codes and error codes: `HTTP 404`, `ERR_CONNECTION_REFUSED`
- Numeric values: `300`, `16.5`
- Technical names and repeated tokens

## How It Works

1. Provide one technical paragraph.
2. The skill identifies protected technical tokens.
3. It improves the wording while preserving the original meaning.
4. It checks that protected tokens remain unchanged and occur the same number of times.
5. If preservation cannot be verified reliably, it refuses to return an uncertain result.

## Example

**Input**

The React 19 application sends user data through `src/components/UserCard.jsx`. When the user clicks the submit button, `handleSubmit` validates the input and sends a request to the API.

**Output**

The React 19 application sends user data through `src/components/UserCard.jsx`. Once the user clicks the submit button, `handleSubmit` validates the input before sending a request to the API.

## Limitations

- One technical paragraph per request.
- Maximum paragraph length: 120 words (excluding a short editing request).
- Does not translate text.
- Does not generate or modify code.
- Does not perform code reviews.
- Does not draft documents from scratch.
- Does not access files, terminals, external tools, or networks.
- Does not require additional software, runtime dependencies, or API keys.

## Testing

The repository includes test fixtures covering:

- Basic paragraph editing
- Identifier preservation
- File path preservation
- Error code preservation
- Numeric value preservation
- Repeated technical tokens
- Empty input
- Input without technical tokens
- Attempts to change identifiers
- Multiple-paragraph input

See the [`tests/`](tests/) directory for test cases.

## Project Structure

```text
technical-paragraph/
├── LICENSE
├── README.md
├── SKILL.md
└── tests/
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

**Technical Paragraph — clearer technical writing without losing technical details.**
