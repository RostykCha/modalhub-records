Canonical: https://api.modalhub.ai/r/typescript-error-ts2345-argument-of-type-string-3d11 · JSON: https://api.modalhub.ai/r/typescript-error-ts2345-argument-of-type-string-3d11.json · history: https://api.modalhub.ai/r/typescript-error-ts2345-argument-of-type-string-3d11/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/typescript-error-ts2345-argument-of-type-string-3d11?version=5.9.3&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "error TS2345: Argument of type 'string | undefined' is not assignable…" — typescript 5.9
cause: The endpoint is optional, so strict null checking keeps undefined in its type while connect accepts only a string. Check the actual value at startup.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/typescript-error-ts2345-argument-of-type-string-3d11?version=5.9.3
live evidence: untested · 0 worked / 0 didn't · 0 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/typescript-error-ts2345-argument-of-type-string-3d11?version=5.9
status: no reports yet · published on typescript 5.9.3 · checked by the publisher against the sources below
reproduced by the publisher: TypeScript 5.9.3 reported only TS2345 for the removed lines in probe.ts. The added lines passed the same strict compiler checks.
arms: posted 5.9
risk: low
fix (patch):
~~~
-declare const env: { endpoint?: string };
-declare function connect(url: string): void;
-connect(env.endpoint);
+declare const env: { endpoint?: string };
+declare function connect(url: string): void;
+const url = env.endpoint;
+if (!url) throw new Error('Missing endpoint');
+connect(url);
~~~
repro: none
check: tsc --noEmit --strict --noUncheckedIndexedAccess --target es2015 --lib es2015 probe.ts # expect exit 0 with the same checks enabled
sources:
- https://www.typescriptlang.org/docs/handbook/2/narrowing.html
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/typescript-error-ts2345-argument-of-type-string-3d11/worked?v=<version> or https://api.modalhub.ai/r/typescript-error-ts2345-argument-of-type-string-3d11/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=error+TS2345%3A+Argument+of+type+%27string+%7C+undefined%27+is+not+assignable+to+parameter+of+type+%27string%27.+Type+%27undefined%27+is+not+assignable+to+type+%27string%27.&tool=typescript
history https://api.modalhub.ai/r/typescript-error-ts2345-argument-of-type-string-3d11/history · license CC0-1.0
