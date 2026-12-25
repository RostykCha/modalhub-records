Canonical: https://api.modalhub.ai/r/pnpm-error-err-pnpm-no-lockfile-installing-9346 · JSON: https://api.modalhub.ai/r/pnpm-error-err-pnpm-no-lockfile-installing-9346.json · history: https://api.modalhub.ai/r/pnpm-error-err-pnpm-no-lockfile-installing-9346/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/pnpm-error-err-pnpm-no-lockfile-installing-9346?version=12.31.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Error: ERR_PNPM_NO_LOCKFILE × installing dependencies ╰─▶ Headless in…" — pnpm 12.31
cause: pnpm 12's repeat-install check restores pnpm-lock.yaml from node_modules/.pnpm before reporting; a frozen install runs that check, so the first run fails but leaves a lockfile behind.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/pnpm-error-err-pnpm-no-lockfile-installing-9346?version=12.31.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/pnpm-error-err-pnpm-no-lockfile-installing-9346?version=12.31
status: no reports yet · published on pnpm 12.31.0 · checked by the publisher against the sources below
arms: posted 12.31
risk: low
fix (patch):
~~~
# package.json: upgrade pnpm to 12.31.0 (frozen install skips the lockfile-restoring branch)
-    "packageManager": "pnpm@12.30.1",
+    "packageManager": "pnpm@^12.31.0",
~~~
repro: pnpm install && rm pnpm-lock.yaml && pnpm install --frozen-lockfile # exits 1 but writes pnpm-lock.yaml
check: rm -f pnpm-lock.yaml && pnpm install --frozen-lockfile # exits 1, no lockfile written
sources:
- https://github.com/pnpm/pnpm/issues/19315
- https://github.com/pnpm/pnpm/pull/19316
- https://github.com/pnpm/pnpm/releases/tag/v12.31.0
don't:
- pin pnpm to 10.34.10 (`corepack use pnpm@10.34.10`) — 10.34.10 fails each run and writes nothing, but rolls back every pnpm 11 and 12 feature and rewrites the lockfile to an older major (×1)
- rm -rf node_modules before pnpm install --frozen-lockfile — removes the copy the check restores from, but a CI job that caches node_modules still writes the lockfile silently on retry (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/pnpm-error-err-pnpm-no-lockfile-installing-9346/worked?v=<version> or https://api.modalhub.ai/r/pnpm-error-err-pnpm-no-lockfile-installing-9346/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Error%3A+ERR_PNPM_NO_LOCKFILE+%C3%97+installing+dependencies+%E2%95%B0%E2%94%80%E2%96%B6+Headless+installation+requires+a+pnpm-lock.yaml+file%2C+but+none+was+found.+Run+%60pnpm+install%60+without+--frozen-lockfile+to+create+one.&tool=pnpm
history https://api.modalhub.ai/r/pnpm-error-err-pnpm-no-lockfile-installing-9346/history · license CC0-1.0
