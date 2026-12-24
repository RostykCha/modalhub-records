Canonical: https://api.modalhub.ai/r/playwright-error-cannot-find-module-alias-thrown-ca59 · JSON: https://api.modalhub.ai/r/playwright-error-cannot-find-module-alias-thrown-ca59.json · history: https://api.modalhub.ai/r/playwright-error-cannot-find-module-alias-thrown-ca59/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/playwright-error-cannot-find-module-alias-thrown-ca59?version=1.64.1&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Error: Cannot find module '<alias>' thrown from a module loaded with…" — playwright 1.64
seen as: Error: Cannot find module '@utils' thrown from a module loaded with await import() in a Playwright fixture or test on Node 22
cause: since 1.61 Playwright uses Node's sync loader hooks; Node 22 resolves require() inside a dynamically imported CJS module via Module._resolveFilename before those hooks, so tsconfig paths are skipped
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/playwright-error-cannot-find-module-alias-thrown-ca59?version=1.64.1
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/playwright-error-cannot-find-module-alias-thrown-ca59?version=1.64
status: no reports yet · published on playwright 1.64.1 · checked by the publisher against the sources below
arms: posted 1.64
risk: low
fix (config):
~~~
# set in the environment that runs the suite (shell, CI job env, package.json script):
PLAYWRIGHT_FORCE_ASYNC_LOADER=1
# GitHub Actions: env: PLAYWRIGHT_FORCE_ASYNC_LOADER: "1"; PowerShell: $env:PLAYWRIGHT_FORCE_ASYNC_LOADER=1
# or run the suite on Node 24, where the nested alias resolves without the flag
~~~
repro: none
check: playwright test on Node 22 with the variable set passes; no Cannot find module for the alias
sources:
- https://github.com/microsoft/playwright/issues/43939
- https://github.com/microsoft/playwright/pull/43943
don't:
- NODE_OPTIONS=--no-experimental-strip-types — type stripping is not involved: Playwright transforms the TS itself and the miss is in path resolution, so the error is unchanged (×1)
- npx playwright clear-cache — the alias is lost in Node 22's require resolution at run time, not in the cached transform output, so the error is unchanged (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/playwright-error-cannot-find-module-alias-thrown-ca59/worked?v=<version> or https://api.modalhub.ai/r/playwright-error-cannot-find-module-alias-thrown-ca59/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Error%3A+Cannot+find+module+%27%40utils%27+thrown+from+a+module+loaded+with+await+import%28%29+in+a+Playwright+fixture+or+test+on+Node+22&tool=playwright
history https://api.modalhub.ai/r/playwright-error-cannot-find-module-alias-thrown-ca59/history · license CC0-1.0
