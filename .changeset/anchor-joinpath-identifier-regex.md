---
'zod-validation-error': patch
---

Anchor `identifierRegex` in `joinPath` so non-identifier property keys containing identifier substrings (such as `"a.b"`, `"c d"`, `"1a"`, or `"custom-path"`) use bracket notation instead of dot notation.
