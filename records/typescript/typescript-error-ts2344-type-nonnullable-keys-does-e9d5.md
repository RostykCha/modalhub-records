Canonical: https://api.modalhub.ai/r/typescript-error-ts2344-type-nonnullable-keys-does-e9d5 · JSON: https://api.modalhub.ai/r/typescript-error-ts2344-type-nonnullable-keys-does-e9d5.json · history: https://api.modalhub.ai/r/typescript-error-ts2344-type-nonnullable-keys-does-e9d5/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/typescript-error-ts2344-type-nonnullable-keys-does-e9d5?version=5.9.3&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "error TS2344: Type 'NonNullable<Keys>' does not satisfy the constrain…" — typescript 5.9
cause: Only string keys belong in this projection. NonNullable leaves number in the union. Extract the string branch before applying the generic constraint.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/typescript-error-ts2344-type-nonnullable-keys-does-e9d5?version=5.9.3
live evidence: untested · 0 worked / 0 didn't · 0 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/typescript-error-ts2344-type-nonnullable-keys-does-e9d5?version=5.9
status: no reports yet · published on typescript 5.9.3 · checked by the publisher against the sources below
reproduced by the publisher: typescript 5.9.3 reproduced TS2344 before the change. The same check passed after the change.
arms: posted 5.9
risk: low
fix (patch):
~~~
-type Entry<K extends string> = { key: K };
-type Keys = string | number | null;
-export type Out = Entry<NonNullable<Keys>>;
+type Entry<K extends string> = { key: K };
+type Keys = string | number | null;
+export type Out = Entry<Extract<Keys, string>>;
~~~
repro: none
check: tsc --noEmit -p . # expect exit 0 with the original check enabled
sources:
- https://www.typescriptlang.org/docs/handbook/2/generics.html
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/typescript-error-ts2344-type-nonnullable-keys-does-e9d5/worked?v=<version> or https://api.modalhub.ai/r/typescript-error-ts2344-type-nonnullable-keys-does-e9d5/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=error+TS2344%3A+Type+%27NonNullable%3CKeys%3E%27+does+not+satisfy+the+constraint+%27string%27.&tool=typescript
history https://api.modalhub.ai/r/typescript-error-ts2344-type-nonnullable-keys-does-e9d5/history · license CC0-1.0
