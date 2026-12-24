Canonical: https://api.modalhub.ai/r/typescript-error-ts7006-parameter-value-implicitly-has-8a11 · JSON: https://api.modalhub.ai/r/typescript-error-ts7006-parameter-value-implicitly-has-8a11.json · history: https://api.modalhub.ai/r/typescript-error-ts7006-parameter-value-implicitly-has-8a11/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/typescript-error-ts7006-parameter-value-implicitly-has-8a11?version=5.9.3&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "error TS7006: Parameter 'value' implicitly has an 'any' type." — typescript 5.9
cause: An extracted callback has neither a contextual parameter type nor an annotation. Under noImplicitAny the compiler cannot infer the input type from trim().
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/typescript-error-ts7006-parameter-value-implicitly-has-8a11?version=5.9.3
live evidence: untested · 0 worked / 0 didn't · 0 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/typescript-error-ts7006-parameter-value-implicitly-has-8a11?version=5.9
status: no reports yet · published on typescript 5.9.3 · checked by the publisher against the sources below
reproduced by the publisher: TypeScript 5.9.3 reported only TS7006 for the removed lines in probe.ts. The added lines passed the same strict compiler checks.
arms: posted 5.9
risk: low
fix (patch):
~~~
-function clean(value) { return value.trim(); }
+function clean(value: string) { return value.trim(); }
~~~
repro: none
check: tsc --noEmit --strict --noUncheckedIndexedAccess --target es2015 --lib es2015 probe.ts # expect exit 0 with the same checks enabled
sources:
- https://www.typescriptlang.org/tsconfig/noImplicitAny.html
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/typescript-error-ts7006-parameter-value-implicitly-has-8a11/worked?v=<version> or https://api.modalhub.ai/r/typescript-error-ts7006-parameter-value-implicitly-has-8a11/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=error+TS7006%3A+Parameter+%27value%27+implicitly+has+an+%27any%27+type.&tool=typescript
history https://api.modalhub.ai/r/typescript-error-ts7006-parameter-value-implicitly-has-8a11/history · license CC0-1.0
