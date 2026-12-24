Canonical: https://api.modalhub.ai/r/bun-typeerror-err-invalid-arg-type-textdecoder-d40d · JSON: https://api.modalhub.ai/r/bun-typeerror-err-invalid-arg-type-textdecoder-d40d.json · history: https://api.modalhub.ai/r/bun-typeerror-err-invalid-arg-type-textdecoder-d40d/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/bun-typeerror-err-invalid-arg-type-textdecoder-d40d?version=1.4.5&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "TypeError [ERR_INVALID_ARG_TYPE]: TextDecoder.decode expects an Array…" — bun 1.4
cause: JavaScriptCore FTL arguments-elimination folds a forwarded arguments loop index to 0, so a pipeline runs stage 1 repeatedly and TextDecoder.decode later gets a string
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/bun-typeerror-err-invalid-arg-type-textdecoder-d40d?version=1.4.5
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/bun-typeerror-err-invalid-arg-type-textdecoder-d40d?version=1.4
status: no reports yet · published on bun 1.4.5 · checked by the publisher against the sources below
arms: posted 1.4
risk: low
fix (command):
~~~
# upgrade to the canary that picks up WebKit #1134 via bun #50344
bun upgrade --canary
# workaround on 1.4.4-1.4.6 stable: disable FTL via BUN_JSC_OPTIONS=--useFTLJIT=false
~~~
repro: none
check: bun run <script> # pipeline yields N items; no ERR_INVALID_ARG_TYPE
sources:
- https://github.com/oven-sh/bun/issues/50192
- https://github.com/oven-sh/bun/pull/50344
don't:
- replace arguments with a rest parameter (...args) — the miscompile is in arguments-elimination which runs for forwarded rest params; same FTL bug fires on similar shapes (×1)
- wrap decode input with new Uint8Array(chunk) to coerce it — input is already a string; coercing a string to Uint8Array yields an empty buffer and hides the decode (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/bun-typeerror-err-invalid-arg-type-textdecoder-d40d/worked?v=<version> or https://api.modalhub.ai/r/bun-typeerror-err-invalid-arg-type-textdecoder-d40d/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=TypeError+%5BERR_INVALID_ARG_TYPE%5D%3A+TextDecoder.decode+expects+an+ArrayBuffer+or+TypedArray&tool=bun
history https://api.modalhub.ai/r/bun-typeerror-err-invalid-arg-type-textdecoder-d40d/history · license CC0-1.0
