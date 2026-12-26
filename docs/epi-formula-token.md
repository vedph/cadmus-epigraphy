# Epi Formula Token

A single token inside an epigraphic formula. This can be a literal value (or values), or a placeholder, and in both cases it can be optional or required in the context of the formula. It usually has one or more linguistic tags, and may include an optional free text note.

- `tags`\* (`string[]`): the linguistic tags for this token. Usually these tags are hierarchically sorted.
- `values`\* (`string[]`): one or more alternative values for this token. When the token is a placeholder, there will be just a single value.
- `isOptional` (`boolean`): true if this token is optional in the context of its formula.
- `isPlaceholder` (`boolean`): true if this token is a placeholder. In this case its value represents the placeholder name (an arbitrary identifier).
- `note` (`string`): an optional note.
