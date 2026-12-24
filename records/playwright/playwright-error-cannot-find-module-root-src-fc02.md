Canonical: https://api.modalhub.ai/r/playwright-error-cannot-find-module-root-src-fc02 · JSON: https://api.modalhub.ai/r/playwright-error-cannot-find-module-root-src-fc02.json · history: https://api.modalhub.ai/r/playwright-error-cannot-find-module-root-src-fc02/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/playwright-error-cannot-find-module-root-src-fc02?version=1.65.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Error: Cannot find module '<root>/src/<file>' imported from <root>/sr…" — playwright 1.65
cause: Playwright hands # specifiers to Node, whose resolver takes the first valid array target and never tries the rest, so an extensionless first entry points at a file that does not exist
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/playwright-error-cannot-find-module-root-src-fc02?version=1.65.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/playwright-error-cannot-find-module-root-src-fc02?version=1.65
status: no reports yet · published on playwright 1.65.0 · checked by the publisher against the sources below
arms: posted 1.65
risk: low
fix (patch):
~~~
// package.json: one target that names the .ts source (tsconfig "paths" keep priority)
-"imports": { "#/*": ["./src/*", "./src/*.ts", "./src/*/index.ts"] }
+"imports": { "#/*": "./src/*.ts" }
// or keep the array with the .ts entry first: ["./src/*.ts", "./src/*/index.ts", "./src/*"]
// barrels (#/utils -> src/utils/index.ts) still miss: import #/utils/index until 1.66
~~~
repro: none
check: npx --no-install playwright test --list # lists the tests instead of Error: No tests found
sources:
- https://github.com/microsoft/playwright/issues/43966
- https://github.com/microsoft/playwright/pull/44010
- https://github.com/nodejs/node/blob/main/doc/changelogs/CHANGELOG_V24.md
don't:
- run on Node 22 to match CI — worse: Node below 24.14 rejects any '#/' key with ERR_INVALID_MODULE_SPECIFIER, fix or no fix; 22 never got the change, and Bun 1.4.4 rejects '#/' keys too (×1)
- upgrade @playwright/test to 1.65.0 — same failure; resolving imports with TypeScript semantics was merged on 2026-11-12 and is unreleased, first in 1.66 (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/playwright-error-cannot-find-module-root-src-fc02/worked?v=<version> or https://api.modalhub.ai/r/playwright-error-cannot-find-module-root-src-fc02/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Error%3A+Cannot+find+module+%27%3Croot%3E%2Fsrc%2F%3Cfile%3E%27+imported+from+%3Croot%3E%2Fsrc%2Ftests%2F%3Ctest%3E.ts%3B+the+import+is+a+package.json+%22imports%22+alias+%28%23%2F%3Cfile%3E%29+that+tsc+and+vitest+resolve&tool=playwright
history https://api.modalhub.ai/r/playwright-error-cannot-find-module-root-src-fc02/history · license CC0-1.0
