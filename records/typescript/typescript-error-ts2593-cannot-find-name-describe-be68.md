Canonical: https://api.modalhub.ai/r/typescript-error-ts2593-cannot-find-name-describe-be68 · JSON: https://api.modalhub.ai/r/typescript-error-ts2593-cannot-find-name-describe-be68.json · history: https://api.modalhub.ai/r/typescript-error-ts2593-cannot-find-name-describe-be68/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/typescript-error-ts2593-cannot-find-name-describe-be68?version=6.0.3&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "error TS2593: Cannot find name 'describe'. Do you need to install typ…" — typescript 6.0
cause: test globals come from ambient type packages that are not loaded: TS 6.0 made compilerOptions.types default to [] (no @types auto-include), or the runner's types are not installed
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/typescript-error-ts2593-cannot-find-name-describe-be68?version=6.0.3
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/typescript-error-ts2593-cannot-find-name-describe-be68?version=6.0
status: no reports yet · published on typescript 6.0.3 · checked by the publisher against the sources below
arms: posted 6.0
risk: low
fix (config):
~~~
// tsconfig whose "include" covers the test files; install the package first if missing
"compilerOptions": {
  "types": ["jest"]          // Jest: npm i -D @types/jest
}
// Vitest with test.globals: true -> "types": ["vitest/globals"]
// or import { describe, it, expect } from 'vitest' / '@jest/globals' in each test file
~~~
repro: none
check: npx --no-install tsc --noEmit
sources:
- https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/
- https://vitest.dev/config/globals
don't:
- add "types": ["jest"] to tsconfig.app.json while another tsconfig compiles the tests — types applies per program; only the tsconfig whose include covers *.test.ts (the one tsc -p or the editor uses) matters (×1)
- install @types/jest and change nothing else (TypeScript 6+) — TS 6.0+ no longer loads node_modules/@types automatically; the package must be listed in types (or "types": ["*"]) (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/typescript-error-ts2593-cannot-find-name-describe-be68/worked?v=<version> or https://api.modalhub.ai/r/typescript-error-ts2593-cannot-find-name-describe-be68/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=error+TS2593%3A+Cannot+find+name+%27describe%27.+Do+you+need+to+install+type+definitions+for+a+test+runner%3F+Try+%60npm+i+--save-dev+%40types%2Fjest%60+or+%60npm+i+--save-dev+%40types%2Fmocha%60+and+then+add+%27jest%27+or+%27mocha%27+to+the+types+field+in+your+tsconfig.&tool=typescript
history https://api.modalhub.ai/r/typescript-error-ts2593-cannot-find-name-describe-be68/history · license CC0-1.0
