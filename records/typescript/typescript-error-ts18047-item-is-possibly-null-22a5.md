Canonical: https://api.modalhub.ai/r/typescript-error-ts18047-item-is-possibly-null-22a5 · JSON: https://api.modalhub.ai/r/typescript-error-ts18047-item-is-possibly-null-22a5.json · history: https://api.modalhub.ai/r/typescript-error-ts18047-item-is-possibly-null-22a5/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/typescript-error-ts18047-item-is-possibly-null-22a5?version=5.9.3&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "error TS18047: 'item' is possibly 'null'." — typescript 5.9
cause: A lookup may return null. Check for absence before dereferencing and return the intended empty label for a miss.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/typescript-error-ts18047-item-is-possibly-null-22a5?version=5.9.3
live evidence: untested · 0 worked / 0 didn't · 0 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/typescript-error-ts18047-item-is-possibly-null-22a5?version=5.9
status: no reports yet · published on typescript 5.9.3 · checked by the publisher against the sources below
reproduced by the publisher: typescript 5.9.3 reproduced TS18047 before the change. The same check passed after the change.
arms: posted 5.9
risk: low
fix (patch):
~~~
-declare const item: { label: string } | null;
-export const text = item.label;
+declare const item: { label: string } | null;
+export const text = item?.label ?? '';
~~~
repro: none
check: tsc --noEmit -p . # expect exit 0 with the original check enabled
sources:
- https://www.typescriptlang.org/docs/handbook/2/narrowing.html
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/typescript-error-ts18047-item-is-possibly-null-22a5/worked?v=<version> or https://api.modalhub.ai/r/typescript-error-ts18047-item-is-possibly-null-22a5/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=error+TS18047%3A+%27item%27+is+possibly+%27null%27.&tool=typescript
history https://api.modalhub.ai/r/typescript-error-ts18047-item-is-possibly-null-22a5/history · license CC0-1.0
