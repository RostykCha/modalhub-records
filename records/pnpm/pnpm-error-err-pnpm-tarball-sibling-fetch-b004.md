Canonical: https://api.modalhub.ai/r/pnpm-error-err-pnpm-tarball-sibling-fetch-b004 · JSON: https://api.modalhub.ai/r/pnpm-error-err-pnpm-tarball-sibling-fetch-b004.json · history: https://api.modalhub.ai/r/pnpm-error-err-pnpm-tarball-sibling-fetch-b004/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/pnpm-error-err-pnpm-tarball-sibling-fetch-b004?version=12.29.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Error: ERR_PNPM_TARBALL_SIBLING_FETCH_FAILED (<host>/<path>)" — pnpm 12.29
seen as: Error: ERR_PNPM_TARBALL_SIBLING_FETCH_FAILED (registry.example.com/private/pkg)
cause: pnpm 12 re-runs the .npmrc auth lookup on a same-host tarball redirect; if the target path has no own :_authToken, pnpm drops Authorization and the server replies 401. pnpm 11 kept it.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/pnpm-error-err-pnpm-tarball-sibling-fetch-b004?version=12.29.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/pnpm-error-err-pnpm-tarball-sibling-fetch-b004?version=12.29
status: no reports yet · published on pnpm 12.29.0 · checked by the publisher against the sources below
arms: posted 12.29
risk: low
fix (command):
~~~
# 12.30.0 restores same-origin behavior (PR #18891)
pnpm self-update 12.30.0
# workaround: pin auth at the host in .npmrc (covers every path under it)
# //registry.example.com/:_authToken=${NPM_TOKEN}
# instead of the narrower //registry.example.com/path/:_authToken=${NPM_TOKEN}
~~~
repro: none
check: pnpm install # tarballs on the mirror resolve; no 'Tarball server returned HTTP 401'
sources:
- https://github.com/pnpm/pnpm/issues/18888
- https://github.com/pnpm/pnpm/pull/18891
don't:
- pnpm install --registry=<mirror> — the registry flag only sets the metadata registry; the tarball URL from the metadata still redirects to the sibling path and the Authorization header still gets dropped there (×1)
- set NODE_TLS_REJECT_UNAUTHORIZED=0 — the failure is a 401 after the TLS handshake succeeded; TLS verification is not involved and disabling it silently hides real registry misconfigurations (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/pnpm-error-err-pnpm-tarball-sibling-fetch-b004/worked?v=<version> or https://api.modalhub.ai/r/pnpm-error-err-pnpm-tarball-sibling-fetch-b004/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Error%3A+ERR_PNPM_TARBALL_SIBLING_FETCH_FAILED+%28registry.example.com%2Fprivate%2Fpkg%29&tool=pnpm
history https://api.modalhub.ai/r/pnpm-error-err-pnpm-tarball-sibling-fetch-b004/history · license CC0-1.0
