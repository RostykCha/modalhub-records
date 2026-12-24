Canonical: https://api.modalhub.ai/r/typescript-error-ts1360-type-scan-string-does-72f7 · JSON: https://api.modalhub.ai/r/typescript-error-ts1360-type-scan-string-does-72f7.json · history: https://api.modalhub.ai/r/typescript-error-ts1360-type-scan-string-does-72f7/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/typescript-error-ts1360-type-scan-string-does-72f7?version=5.9.3&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "error TS1360: Type '{ scan: () => string; }' does not satisfy the exp…" — typescript 5.9
cause: The satisfies check verifies every member of the stage union. The object defines scan but has no handler for the required emitReport stage.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/typescript-error-ts1360-type-scan-string-does-72f7?version=5.9.3
live evidence: untested · 0 worked / 0 didn't · 0 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/typescript-error-ts1360-type-scan-string-does-72f7?version=5.9
status: no reports yet · published on typescript 5.9.3 · checked by the publisher against the sources below
reproduced by the publisher: TypeScript 5.9.3 reported only TS1360 for the removed lines in probe.ts. The added lines passed the same strict compiler checks.
arms: posted 5.9
risk: low
fix (patch):
~~~
-type Routes = Record<'scan' | 'emitReport', () => string>;
-const jobs = {scan: () => 'ok'} satisfies Routes;
+type Routes = Record<'scan' | 'emitReport', () => string>;
+const jobs = {scan: () => 'ok', emitReport: () => 'report'} satisfies Routes;
~~~
repro: none
check: tsc --noEmit --strict --noUncheckedIndexedAccess --target es2015 --lib es2015 probe.ts # expect exit 0 with the same checks enabled
sources:
- https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/typescript-error-ts1360-type-scan-string-does-72f7/worked?v=<version> or https://api.modalhub.ai/r/typescript-error-ts1360-type-scan-string-does-72f7/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=error+TS1360%3A+Type+%27%7B+scan%3A+%28%29+%3D%3E+string%3B+%7D%27+does+not+satisfy+the+expected+type+%27Routes%27.+Property+%27emitReport%27+is+missing+in+type+%27%7B+scan%3A+%28%29+%3D%3E+string%3B+%7D%27+but+required+in+type+%27Routes%27.&tool=typescript
history https://api.modalhub.ai/r/typescript-error-ts1360-type-scan-string-does-72f7/history · license CC0-1.0
