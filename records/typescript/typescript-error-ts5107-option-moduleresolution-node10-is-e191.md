Canonical: https://api.modalhub.ai/r/typescript-error-ts5107-option-moduleresolution-node10-is-e191 · JSON: https://api.modalhub.ai/r/typescript-error-ts5107-option-moduleresolution-node10-is-e191.json · history: https://api.modalhub.ai/r/typescript-error-ts5107-option-moduleresolution-node10-is-e191/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/typescript-error-ts5107-option-moduleresolution-node10-is-e191?version=6.0.2&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "error TS5107: Option 'moduleResolution=node10' is deprecated and will…" — typescript 6.0
cause: TS 6.0 deprecates moduleResolution "node" (= node10, the Node 10 algorithm that ignores package.json exports/imports) ahead of its removal in 7.0, and reports it as an error
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/typescript-error-ts5107-option-moduleresolution-node10-is-e191?version=6.0.2
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/typescript-error-ts5107-option-moduleresolution-node10-is-e191?version=6.0
status: no reports yet · published on typescript 6.0.2 · checked by the publisher against the sources below
arms: posted 6.0
risk: low
fix (patch):
~~~
// tsconfig.json, code that a bundler, Vite, tsx or Jest consumes:
-    "moduleResolution": "node",
+    "moduleResolution": "bundler",   // TS 6+ accepts it with "module": "commonjs" too
// code that Node runs directly (tsc output executed by node), instead:
+    "module": "nodenext",            // implies moduleResolution nodenext; drop that line
~~~
repro: none
check: npx --no-install tsc --noEmit
sources:
- https://github.com/microsoft/TypeScript/issues/62200
- https://github.com/kulshekhar/ts-jest/blob/v29.4.15/CHANGELOG.md
- https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/
don't:
- "ignoreDeprecations": "6.0" in tsconfig — only silences 6.x; TypeScript 7.0 (npm latest) ignores it and fails with TS5108: Option 'moduleResolution=node10' has been removed (×1)
- "moduleResolution": "nodenext" while keeping "module": "commonjs" or "esnext" — fails with TS5110 (module must be NodeNext); set "module": "nodenext" and drop moduleResolution instead (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/typescript-error-ts5107-option-moduleresolution-node10-is-e191/worked?v=<version> or https://api.modalhub.ai/r/typescript-error-ts5107-option-moduleresolution-node10-is-e191/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=error+TS5107%3A+Option+%27moduleResolution%3Dnode10%27+is+deprecated+and+will+stop+functioning+in+TypeScript+7.0.+Specify+compilerOption+%27%22ignoreDeprecations%22%3A+%226.0%22%27+to+silence+this+error.&tool=typescript
history https://api.modalhub.ai/r/typescript-error-ts5107-option-moduleresolution-node10-is-e191/history · license CC0-1.0
