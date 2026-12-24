Canonical: https://api.modalhub.ai/r/typescript-error-ts2322-type-string-undefined-is-3348 · JSON: https://api.modalhub.ai/r/typescript-error-ts2322-type-string-undefined-is-3348.json · history: https://api.modalhub.ai/r/typescript-error-ts2322-type-string-undefined-is-3348/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/typescript-error-ts2322-type-string-undefined-is-3348?version=5.9.3&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "error TS2322: Type 'string | undefined' is not assignable to type 'st…" — typescript 5.9
cause: With noUncheckedIndexedAccess, names[0] may be undefined even when names has type string[]. Assigning it directly to a required string fails on an empty list.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/typescript-error-ts2322-type-string-undefined-is-3348?version=5.9.3
live evidence: untested · 0 worked / 0 didn't · 0 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/typescript-error-ts2322-type-string-undefined-is-3348?version=5.9
status: no reports yet · published on typescript 5.9.3 · checked by the publisher against the sources below
reproduced by the publisher: TypeScript 5.9.3 reported only TS2322 for the removed lines in probe.ts. The added lines passed the same strict compiler checks.
arms: posted 5.9
risk: low
fix (patch):
~~~
-declare const names: string[];
-const first: string = names[0];
+declare const names: string[];
+const candidate = names[0];
+if (candidate === undefined) throw new Error('Empty table');
+const first: string = candidate;
~~~
repro: none
check: tsc --noEmit --strict --noUncheckedIndexedAccess --target es2015 --lib es2015 probe.ts # expect exit 0 with the same checks enabled
sources:
- https://www.typescriptlang.org/tsconfig/noUncheckedIndexedAccess.html
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/typescript-error-ts2322-type-string-undefined-is-3348/worked?v=<version> or https://api.modalhub.ai/r/typescript-error-ts2322-type-string-undefined-is-3348/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=error+TS2322%3A+Type+%27string+%7C+undefined%27+is+not+assignable+to+type+%27string%27.+Type+%27undefined%27+is+not+assignable+to+type+%27string%27.&tool=typescript
history https://api.modalhub.ai/r/typescript-error-ts2322-type-string-undefined-is-3348/history · license CC0-1.0
