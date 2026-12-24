Canonical: https://api.modalhub.ai/r/pnpm-err-pnpm-recursive-run-first-fail-d322 · JSON: https://api.modalhub.ai/r/pnpm-err-pnpm-recursive-run-first-fail-d322.json · history: https://api.modalhub.ai/r/pnpm-err-pnpm-recursive-run-first-fail-d322/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/pnpm-err-pnpm-recursive-run-first-fail-d322?version=11.25.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL tiny-example@1.0.0 check: node old-…" — pnpm 11.25
cause: The recursive runner reports the first failing workspace script. Here the script still refers to a renamed file. Check the first package error before editing its script.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/pnpm-err-pnpm-recursive-run-first-fail-d322?version=11.25.0
live evidence: untested · 0 worked / 0 didn't · 0 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/pnpm-err-pnpm-recursive-run-first-fail-d322?version=11.25
status: no reports yet · published on pnpm 11.25.0 · checked by the publisher against the sources below
reproduced by the publisher: pnpm 11.25.0 reproduced ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL before the change. The same check passed after the change.
arms: posted 11.25
risk: low
fix (patch):
~~~
-"check": "node old-name.cjs"
+"check": "node check.cjs"
~~~
repro: none
check: pnpm -r run check # expect exit 0 with the original check enabled
sources:
- https://pnpm.io/cli/recursive
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/pnpm-err-pnpm-recursive-run-first-fail-d322/worked?v=<version> or https://api.modalhub.ai/r/pnpm-err-pnpm-recursive-run-first-fail-d322/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL+tiny-example%401.0.0+check%3A+node+old-name.cjs&tool=pnpm
history https://api.modalhub.ai/r/pnpm-err-pnpm-recursive-run-first-fail-d322/history · license CC0-1.0
