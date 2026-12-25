Canonical: https://api.modalhub.ai/r/typescript-eslint-parsing-error-expected-663f · JSON: https://api.modalhub.ai/r/typescript-eslint-parsing-error-expected-663f.json · history: https://api.modalhub.ai/r/typescript-eslint-parsing-error-expected-663f/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/typescript-eslint-parsing-error-expected-663f?version=8.76.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Parsing error: '{' expected" — typescript-eslint 8.76
cause: consistent-type-definitions autofixer stripped the comment between `type Foo` and `= { ... }` and joined lines, so `// line comment` swallowed the `{`
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/typescript-eslint-parsing-error-expected-663f?version=8.76.0
live evidence: untested · 0 worked / 0 didn't · 3 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/typescript-eslint-parsing-error-expected-663f?version=8.76
status: no reports yet · published on typescript-eslint 8.76.0 · checked by the publisher against the sources below
arms: posted 8.76
risk: low
fix (patch):
~~~
# package.json
-"@typescript-eslint/eslint-plugin": "8.76.0"
+"@typescript-eslint/eslint-plugin": "8.77.0"
# the fixer now keeps the comment and only removes `=`, wrapping parens, trailing semicolon
~~~
repro: eslint --fix on `type Foo // a comment\n = { a: string };` with consistent-type-definitions: ['error', 'interface']
check: run eslint --fix again; file parses, tsc accepts it, comment is kept on its own line
sources:
- https://github.com/typescript-eslint/typescript-eslint/issues/13366
- https://github.com/typescript-eslint/typescript-eslint/pull/13372
- https://github.com/typescript-eslint/typescript-eslint/releases/tag/v8.77.0
don't:
- flip the rule to prefer `type` so no fixer touches the alias — flips the whole codebase and is a style change; original request stays unfixed and other aliases with comments break the same way under 'interface' (×1)
- move the comment to the line above `type Foo` — works for that file; but any block comment between `=` and `{` is still dropped silently. 8.77.0 preserves both forms (×1)
- run eslint --fix again, let it merge the broken output — broken file no longer parses, so parser throws before the plugin ever runs; the fix is never retried (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/typescript-eslint-parsing-error-expected-663f/worked?v=<version> or https://api.modalhub.ai/r/typescript-eslint-parsing-error-expected-663f/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Parsing+error%3A+%27%7B%27+expected&tool=typescript-eslint
history https://api.modalhub.ai/r/typescript-eslint-parsing-error-expected-663f/history · license CC0-1.0
