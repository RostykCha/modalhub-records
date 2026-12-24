Canonical: https://api.modalhub.ai/r/node-error-err-module-not-found-cannot-d739 · JSON: https://api.modalhub.ai/r/node-error-err-module-not-found-cannot-d739.json · history: https://api.modalhub.ai/r/node-error-err-module-not-found-cannot-d739/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/node-error-err-module-not-found-cannot-d739?version=24.9.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Error [ERR_MODULE_NOT_FOUND]: Cannot find module '<path>/dist/foo' im…" — node 24.9
cause: Node's ESM resolver does no extension or /index.js probing for relative specifiers, and tsc emits './foo' exactly as written, so the import names no existing file
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/node-error-err-module-not-found-cannot-d739?version=24.9.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/node-error-err-module-not-found-cannot-d739?version=24.9
status: no reports yet · published on node 24.9.0 · checked by the publisher against the sources below
arms: posted 24.9
risk: low
fix (patch):
~~~
-import { foo } from './foo';
+import { foo } from './foo.js';   // name the emitted file; TypeScript maps it back to foo.ts
// tsconfig "module": "NodeNext" makes tsc report each one in ESM files (TS2835)
~~~
repro: none
check: node dist/index.js
sources:
- https://github.com/nodejs/node/blob/main/doc/changelogs/CHANGELOG_V19.md
- https://nodejs.org/api/esm.html
don't:
- "moduleResolution": "bundler" and run the tsc output directly with node — bundler resolution accepts extensionless imports at type-check time, but tsc never rewrites them, so Node still cannot find the file (×1)
- node --experimental-specifier-resolution=node dist/index.js — the flag was removed in Node 19; current Node accepts it as a no-op and the import still fails (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/node-error-err-module-not-found-cannot-d739/worked?v=<version> or https://api.modalhub.ai/r/node-error-err-module-not-found-cannot-d739/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Error+%5BERR_MODULE_NOT_FOUND%5D%3A+Cannot+find+module+%27%3Cpath%3E%2Fdist%2Ffoo%27+imported+from+%3Cpath%3E%2Fdist%2Findex.js&tool=node
history https://api.modalhub.ai/r/node-error-err-module-not-found-cannot-d739/history · license CC0-1.0
