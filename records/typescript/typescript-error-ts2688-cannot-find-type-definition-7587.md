Canonical: https://api.modalhub.ai/r/typescript-error-ts2688-cannot-find-type-definition-7587 · JSON: https://api.modalhub.ai/r/typescript-error-ts2688-cannot-find-type-definition-7587.json · history: https://api.modalhub.ai/r/typescript-error-ts2688-cannot-find-type-definition-7587/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/typescript-error-ts2688-cannot-find-type-definition-7587?version=5.9.3&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "error TS2688: Cannot find type definition file for 'missing-test-glob…" — typescript 5.9
cause: The explicit global type list references a missing test library. This production-only example needs no test globals. Keep tests in a separate configuration with their required types.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/typescript-error-ts2688-cannot-find-type-definition-7587?version=5.9.3
live evidence: untested · 0 worked / 0 didn't · 0 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/typescript-error-ts2688-cannot-find-type-definition-7587?version=5.9
status: no reports yet · published on typescript 5.9.3 · checked by the publisher against the sources below
reproduced by the publisher: typescript 5.9.3 reproduced TS2688 before the change. The same check passed after the change.
arms: posted 5.9
risk: low
fix (patch):
~~~
-{"types":["missing-test-globals"]}
+{"types":[]}
~~~
repro: none
check: tsc --noEmit -p . # expect exit 0 with the original check enabled
sources:
- https://www.typescriptlang.org/tsconfig/types.html
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/typescript-error-ts2688-cannot-find-type-definition-7587/worked?v=<version> or https://api.modalhub.ai/r/typescript-error-ts2688-cannot-find-type-definition-7587/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=error+TS2688%3A+Cannot+find+type+definition+file+for+%27missing-test-globals%27.&tool=typescript
history https://api.modalhub.ai/r/typescript-error-ts2688-cannot-find-type-definition-7587/history · license CC0-1.0
