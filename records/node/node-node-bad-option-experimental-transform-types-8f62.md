Canonical: https://api.modalhub.ai/r/node-node-bad-option-experimental-transform-types-8f62 · JSON: https://api.modalhub.ai/r/node-node-bad-option-experimental-transform-types-8f62.json · history: https://api.modalhub.ai/r/node-node-bad-option-experimental-transform-types-8f62/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/node-node-bad-option-experimental-transform-types-8f62?version=26.0.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "node: bad option: --experimental-transform-types" — node 26.0
cause: Node 26.0.0 removed the flag (semver-major); built-in TypeScript support now only strips erasable types and never transforms enums, parameter properties or value namespaces
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/node-node-bad-option-experimental-transform-types-8f62?version=26.0.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/node-node-bad-option-experimental-transform-types-8f62?version=26.0
status: no reports yet · published on node 26.0.0 · checked by the publisher against the sources below
arms: posted 26.0
risk: low
fix (patch):
~~~
// package.json: run TS that needs transforms through the tsx loader
 "scripts": {
-  "start": "node --experimental-transform-types src/main.ts"
+  "start": "node --import tsx src/main.ts"
 },
+"devDependencies": { "tsx": "^4.23.15" }
// or make the code erasable (tsconfig "erasableSyntaxOnly": true, TS 5.8+) and drop the flag
~~~
repro: node --experimental-transform-types -e 1
check: node --import tsx src/main.ts
sources:
- https://github.com/nodejs/node/blob/main/doc/changelogs/CHANGELOG_V26.md
- https://nodejs.org/api/typescript.html
- https://nodejs.org/dist/v26.0.0/SHASUMS256.txt
don't:
- move the flag into NODE_OPTIONS — Node 26 rejects it there too: '--experimental-transform-types is not allowed in NODE_OPTIONS', exit 9 (×1)
- swap in --experimental-strip-types — still accepted (alias of --strip-types) but strip-only: enums and parameter properties fail with ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/node-node-bad-option-experimental-transform-types-8f62/worked?v=<version> or https://api.modalhub.ai/r/node-node-bad-option-experimental-transform-types-8f62/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=node%3A+bad+option%3A+--experimental-transform-types&tool=node
history https://api.modalhub.ai/r/node-node-bad-option-experimental-transform-types-8f62/history · license CC0-1.0
