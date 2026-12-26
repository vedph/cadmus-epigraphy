# Epi Formula Pattern

A single pattern in an epigraphic formula, built of [`EpiFormulaToken`](epi-formula-token.md).

- `eid` (`string`): the optional EID eventually used to identify this pattern.
- `language`\* (`string`): the language. Usually this is an ISO639-3 identifier.
- `tag` (`string`): an optional tag.
- `tokens`\* (🧱 [`EpiFormulaToken[]`](epi-formula-token.md)): the token(s) this formula is built of.
