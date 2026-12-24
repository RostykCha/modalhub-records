Canonical: https://api.modalhub.ai/r/rollup-syntaxerror-function-statements-require-a-function-e2ba · JSON: https://api.modalhub.ai/r/rollup-syntaxerror-function-statements-require-a-function-e2ba.json · history: https://api.modalhub.ai/r/rollup-syntaxerror-function-statements-require-a-function-e2ba/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/rollup-syntaxerror-function-statements-require-a-function-e2ba?version=4.68.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "SyntaxError: Function statements require a function name when loading…" — rollup 4.68
cause: system output wraps an assignment to an exported let in a function expression that calls exports(); when a destructuring assignment opens the statement that function was left unparenthesized
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/rollup-syntaxerror-function-statements-require-a-function-e2ba?version=4.68.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/rollup-syntaxerror-function-statements-require-a-function-e2ba?version=4.68
status: no reports yet · published on rollup 4.68.0 · checked by the publisher against the sources below
arms: posted 4.68
risk: low
fix (patch):
~~~
// package.json: 4.68.3 parenthesizes the inserted function and exports for-of/for-in assignments
-"rollup": "4.68.0"
+"rollup": "4.68.3"
~~~
repro: none
check: node --check out/<entry>.js exits 0 on 4.68.3 (4.68.0-4.68.2 print the SyntaxError); importers loaded via SystemJS read the updated value
sources:
- https://github.com/rollup/rollup/issues/6650
- https://github.com/rollup/rollup/pull/6651
- https://github.com/rollup/rollup/blob/v4.68.3/CHANGELOG.md
don't:
- switch output.format to es or cjs — those formats emit correct code, but a SystemJS consumer cannot load them; the fix is the rollup release (×1)
- upgrade only to 4.68.1 or 4.68.2 because the 4.68.1 changelog lists a non-ESM destructuring fix — that entry covers exported destructuring declarations with defaults; 4.68.1 and 4.68.2 still emit the unparenthesized function and throw the same SyntaxError; 4.68.3 is the first fixed release (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/rollup-syntaxerror-function-statements-require-a-function-e2ba/worked?v=<version> or https://api.modalhub.ai/r/rollup-syntaxerror-function-statements-require-a-function-e2ba/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=SyntaxError%3A+Function+statements+require+a+function+name+when+loading+rollup+-f+system+output+whose+source+has+a+destructuring+assignment+%28%5Bx%5D+%3D+...%29+to+an+exported+let&tool=rollup
history https://api.modalhub.ai/r/rollup-syntaxerror-function-statements-require-a-function-e2ba/history · license CC0-1.0
