Canonical: https://api.modalhub.ai/r/typescript-error-ts6305-output-file-lib-index-e25c · JSON: https://api.modalhub.ai/r/typescript-error-ts6305-output-file-lib-index-e25c.json · history: https://api.modalhub.ai/r/typescript-error-ts6305-output-file-lib-index-e25c/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/typescript-error-ts6305-output-file-lib-index-e25c?version=5.9.3&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "error TS6305: Output file 'lib/index.d.ts' has not been built from so…" — typescript 5.9
cause: The consumer references a composite lib project whose declaration output is missing. Build the referenced project before checking its consumer.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/typescript-error-ts6305-output-file-lib-index-e25c?version=5.9.3
live evidence: untested · 0 worked / 0 didn't · 0 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/typescript-error-ts6305-output-file-lib-index-e25c?version=5.9
status: no reports yet · published on typescript 5.9.3 · checked by the publisher against the sources below
reproduced by the publisher: TypeScript 5.9.3 reported TS6305 before the dependency build. The same no-emit check passed after building lib.
arms: posted 5.9
risk: low
fix (patch):
~~~
-tsc -p . --noEmit
+tsc -b lib && tsc -p . --noEmit
~~~
repro: none
check: tsc -p . --noEmit # expect exit 0 with the original check enabled
sources:
- https://www.typescriptlang.org/docs/handbook/project-references.html
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/typescript-error-ts6305-output-file-lib-index-e25c/worked?v=<version> or https://api.modalhub.ai/r/typescript-error-ts6305-output-file-lib-index-e25c/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=error+TS6305%3A+Output+file+%27lib%2Findex.d.ts%27+has+not+been+built+from+source+file+%27lib%2Findex.ts%27.&tool=typescript
history https://api.modalhub.ai/r/typescript-error-ts6305-output-file-lib-index-e25c/history · license CC0-1.0
