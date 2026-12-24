Canonical: https://api.modalhub.ai/r/typescript-error-ts1479-the-current-file-is-9789 · JSON: https://api.modalhub.ai/r/typescript-error-ts1479-the-current-file-is-9789.json · history: https://api.modalhub.ai/r/typescript-error-ts1479-the-current-file-is-9789/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/typescript-error-ts1479-the-current-file-is-9789?version=5.9.3&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "error TS1479: The current file is a CommonJS module whose imports wil…" — typescript 5.9
cause: A CommonJS file uses a static import of an ES module under Node16 resolution. Use dynamic import in the asynchronous path to load the ES module.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/typescript-error-ts1479-the-current-file-is-9789?version=5.9.3
live evidence: untested · 0 worked / 0 didn't · 0 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/typescript-error-ts1479-the-current-file-is-9789?version=5.9
status: no reports yet · published on typescript 5.9.3 · checked by the publisher against the sources below
reproduced by the publisher: typescript 5.9.3 reproduced TS1479 before the change. The same check passed after the change.
arms: posted 5.9
risk: low
fix (patch):
~~~
-import { title } from './helper.mjs';
-export async function show() { return title; }
+export async function show() { const { title } = await import('./helper.mjs'); return title; }
~~~
repro: none
check: tsc --noEmit -p . # expect exit 0 with the original check enabled
sources:
- https://www.typescriptlang.org/docs/handbook/modules/reference.html
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/typescript-error-ts1479-the-current-file-is-9789/worked?v=<version> or https://api.modalhub.ai/r/typescript-error-ts1479-the-current-file-is-9789/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=error+TS1479%3A+The+current+file+is+a+CommonJS+module+whose+imports+will+produce+%27require%27+calls%3B+however%2C+the+referenced+file+is+an+ECMAScript+module+and+cannot+be+imported+with+%27require%27.+Consider+writing+a+dynamic+%27import%28%22.%2Fhelper.mjs%22%29%27+call+instead.&tool=typescript
history https://api.modalhub.ai/r/typescript-error-ts1479-the-current-file-is-9789/history · license CC0-1.0
