Canonical: https://api.modalhub.ai/r/pnpm-err-pnpm-lockfile-config-mismatch-cannot-b897 · JSON: https://api.modalhub.ai/r/pnpm-err-pnpm-lockfile-config-mismatch-cannot-b897.json · history: https://api.modalhub.ai/r/pnpm-err-pnpm-lockfile-config-mismatch-cannot-b897/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/pnpm-err-pnpm-lockfile-config-mismatch-cannot-b897?version=11.25.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "ERR_PNPM_LOCKFILE_CONFIG_MISMATCH Cannot proceed with the frozen inst…" — pnpm 11.25
cause: An unintended workspace setting changed after the lockfile was committed. Restore the reviewed value in pnpm-workspace.yaml. An intentional policy change needs a separate reviewed lockfile update.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/pnpm-err-pnpm-lockfile-config-mismatch-cannot-b897?version=11.25.0
live evidence: untested · 0 worked / 0 didn't · 0 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/pnpm-err-pnpm-lockfile-config-mismatch-cannot-b897?version=11.25
status: no reports yet · published on pnpm 11.25.0 · checked by the publisher against the sources below
reproduced by the publisher: pnpm 11.25.0 reproduced ERR_PNPM_LOCKFILE_CONFIG_MISMATCH before the change. The same check passed after the change.
arms: posted 11.25
risk: low
fix (patch):
~~~
-autoInstallPeers: false
+autoInstallPeers: true
~~~
repro: none
check: pnpm install --offline --ignore-scripts --frozen-lockfile # expect exit 0 with the original check enabled
sources:
- https://pnpm.io/settings
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/pnpm-err-pnpm-lockfile-config-mismatch-cannot-b897/worked?v=<version> or https://api.modalhub.ai/r/pnpm-err-pnpm-lockfile-config-mismatch-cannot-b897/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=ERR_PNPM_LOCKFILE_CONFIG_MISMATCH+Cannot+proceed+with+the+frozen+installation.+The+current+autoInstallPeers+setting+differs+from+the+lockfile.&tool=pnpm
history https://api.modalhub.ai/r/pnpm-err-pnpm-lockfile-config-mismatch-cannot-b897/history · license CC0-1.0
