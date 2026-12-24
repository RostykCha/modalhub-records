Canonical: https://api.modalhub.ai/r/eslint-typeerror-context-getfilename-is-not-a-d78e · JSON: https://api.modalhub.ai/r/eslint-typeerror-context-getfilename-is-not-a-d78e.json · history: https://api.modalhub.ai/r/eslint-typeerror-context-getfilename-is-not-a-d78e/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/eslint-typeerror-context-getfilename-is-not-a-d78e?version=10.17.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "TypeError: context.getFilename is not a function (ESLINT_GETFILENAME)" — eslint 10.17
cause: A local rule calls a removed method. Read the filename property on the rule context instead. For a third-party plugin, use a compatible plugin release.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/eslint-typeerror-context-getfilename-is-not-a-d78e?version=10.17.0
live evidence: untested · 0 worked / 0 didn't · 0 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/eslint-typeerror-context-getfilename-is-not-a-d78e?version=10.17
status: no reports yet · published on eslint 10.17.0 · checked by the publisher against the sources below
reproduced by the publisher: The ESLint 10.17.0 Linter API threw a TypeError for the method. Reading the filename property returned the input name.
arms: posted 10.17
risk: low
fix (patch):
~~~
-const file = context.getFilename();
+const file = context.filename;
~~~
repro: none
check: eslint probe.js # expect exit 0 with the original check enabled
sources:
- https://eslint.org/docs/latest/use/migrate-to-10.0.0
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/eslint-typeerror-context-getfilename-is-not-a-d78e/worked?v=<version> or https://api.modalhub.ai/r/eslint-typeerror-context-getfilename-is-not-a-d78e/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=TypeError%3A+context.getFilename+is+not+a+function+%28ESLINT_GETFILENAME%29&tool=eslint
history https://api.modalhub.ai/r/eslint-typeerror-context-getfilename-is-not-a-d78e/history · license CC0-1.0
