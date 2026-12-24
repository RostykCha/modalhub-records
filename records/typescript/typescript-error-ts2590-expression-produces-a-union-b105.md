Canonical: https://api.modalhub.ai/r/typescript-error-ts2590-expression-produces-a-union-b105 · JSON: https://api.modalhub.ai/r/typescript-error-ts2590-expression-produces-a-union-b105.json · history: https://api.modalhub.ai/r/typescript-error-ts2590-expression-produces-a-union-b105/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/typescript-error-ts2590-expression-produces-a-union-b105?version=5.9.3&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "error TS2590: Expression produces a union type that is too complex to…" — typescript 5.9
cause: Five decimal digits expand to one hundred thousand string alternatives. For a structured five-digit field, store a fixed-length tuple and join it at the text boundary.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/typescript-error-ts2590-expression-produces-a-union-b105?version=5.9.3
live evidence: untested · 0 worked / 0 didn't · 0 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/typescript-error-ts2590-expression-produces-a-union-b105?version=5.9
status: no reports yet · published on typescript 5.9.3 · checked by the publisher against the sources below
reproduced by the publisher: typescript 5.9.3 reproduced TS2590 before the change. The same check passed after the change.
arms: posted 5.9
risk: low
fix (patch):
~~~
-type Digit = 0|1|2|3|4|5|6|7|8|9;
-type Code = `${Digit}${Digit}${Digit}${Digit}${Digit}`;
-export const label: Code = '01234';
+type Digit = 0|1|2|3|4|5|6|7|8|9;
+type Code = [Digit,Digit,Digit,Digit,Digit];
+const digits: Code = [0,1,2,3,4];
+export const label = digits.join('');
~~~
repro: none
check: tsc --noEmit -p . # expect exit 0 with the original check enabled
sources:
- https://www.typescriptlang.org/docs/handbook/2/template-literal-types.html
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/typescript-error-ts2590-expression-produces-a-union-b105/worked?v=<version> or https://api.modalhub.ai/r/typescript-error-ts2590-expression-produces-a-union-b105/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=error+TS2590%3A+Expression+produces+a+union+type+that+is+too+complex+to+represent.&tool=typescript
history https://api.modalhub.ai/r/typescript-error-ts2590-expression-produces-a-union-b105/history · license CC0-1.0
