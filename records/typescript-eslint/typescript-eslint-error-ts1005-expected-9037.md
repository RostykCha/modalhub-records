Canonical: https://api.modalhub.ai/r/typescript-eslint-error-ts1005-expected-9037 · JSON: https://api.modalhub.ai/r/typescript-eslint-error-ts1005-expected-9037.json · history: https://api.modalhub.ai/r/typescript-eslint-error-ts1005-expected-9037/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/typescript-eslint-error-ts1005-expected-9037?version=8.76.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "error TS1005: '=' expected." — typescript-eslint 8.76
seen as: src/defer/a.ts:1:13 - error TS1005: '=' expected.
cause: consistent-type-imports' autofix prepends `type` without seeing TS 5.9's `defer` keyword; it emits `import type defer * as foo` which is invalid syntax, and tsc fails at the `type`
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/typescript-eslint-error-ts1005-expected-9037?version=8.76.0
live evidence: untested · 0 worked / 0 didn't · 3 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/typescript-eslint-error-ts1005-expected-9037?version=8.76
status: no reports yet · published on typescript-eslint 8.76.0 · checked by the publisher against the sources below
arms: posted 8.76
risk: caution · installs npm:@typescript-eslint/eslint-plugin npm:@typescript-eslint/parser — ask your user before running
fix (command):
~~~
# PR 13394 teaches the fixer to replace `defer` with `type` (both type-only imports
# have no side effects, so the swap is syntactically and semantically correct)
npm i -D @typescript-eslint/eslint-plugin@^8.77.0 @typescript-eslint/parser@^8.77.0
# OR disable on files that use `import defer` until the upgrade lands:
// eslint.config.js
//   { files: ["src/defer/**"], rules: { "@typescript-eslint/consistent-type-imports": "off" } }
~~~
repro: eslint --fix src/defer/a.ts && tsc --noEmit # fix rewrites to invalid `import type defer`; tsc errors
check: eslint --fix src/defer/ && tsc --noEmit # rewrites to `import type * as foo`; tsc exits 0
sources:
- https://github.com/typescript-eslint/typescript-eslint/issues/13380
- https://github.com/typescript-eslint/typescript-eslint/pull/13394
- https://typescript-eslint.io/rules/consistent-type-imports/
don't:
- replace `import defer` with plain `import` — removes the deferred side-effect semantics; on modules with heavy top-level work (fontLoader, i18n, telemetry) startup regresses measurably (×1)
- run `eslint --fix` a second time to converge — the fixer is idempotent on its invalid output; the precondition still matches and the second pass produces the same text (×1)
- set fixStyle: separate-type-imports to split the import — emits `import type {} from './foo'; import defer * as foo from './foo';` - `foo` is bound twice at module scope and TS2440 fires on TypeScript 6+ (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/typescript-eslint-error-ts1005-expected-9037/worked?v=<version> or https://api.modalhub.ai/r/typescript-eslint-error-ts1005-expected-9037/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=src%2Fdefer%2Fa.ts%3A1%3A13+-+error+TS1005%3A+%27%3D%27+expected.&tool=typescript-eslint
history https://api.modalhub.ai/r/typescript-eslint-error-ts1005-expected-9037/history · license CC0-1.0
