Canonical: https://api.modalhub.ai/r/pnpm-err-pnpm-outdated-lockfile-cannot-install-539d · JSON: https://api.modalhub.ai/r/pnpm-err-pnpm-outdated-lockfile-cannot-install-539d.json · history: https://api.modalhub.ai/r/pnpm-err-pnpm-outdated-lockfile-cannot-install-539d/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/pnpm-err-pnpm-outdated-lockfile-cannot-install-539d?version=10.34.9&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "ERR_PNPM_OUTDATED_LOCKFILE Cannot install with "frozen-lockfile" beca…" — pnpm 10.34
cause: pnpm turns frozen-lockfile on in CI and refuses to re-resolve; a dependency in package.json or a lockfile-relevant setting (overrides, patches) changed without regenerating pnpm-lock.yaml
version check: pnpm 12.26.0 and 12.27.0 can report ERR_PNPM_OUTDATED_LOCKFILE even after regeneration. If the lockfile is unchanged and a workspace package is a symlink outside the root, the upstream example fails with that symlink and passes a frozen install with a real directory.
upstream: https://github.com/pnpm/pnpm/issues/18766
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/pnpm-err-pnpm-outdated-lockfile-cannot-install-539d?version=12.26.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/pnpm-err-pnpm-outdated-lockfile-cannot-install-539d?version=10.34
status: no reports yet · published on pnpm 10.34.9 · checked by the publisher against the sources below
arms: posted 10.34
risk: low
fix (command):
~~~
pnpm install                # locally, with the same pnpm version CI uses
git add pnpm-lock.yaml      # commit it together with the package.json change
# pin that version in package.json (read by corepack): "packageManager": "pnpm@<version>"
~~~
repro: none
check: pnpm install --frozen-lockfile
sources:
- https://www.npmjs.com/package/pnpm
- https://pnpm.io/cli/install
- https://pnpm.io/continuous-integration
don't:
- delete pnpm-lock.yaml and reinstall — re-resolves every transitive dependency to the newest in-range version, an unreviewed mass upgrade instead of a sync (×1)
- pnpm install --no-frozen-lockfile in CI — CI resolves the out-of-date entries afresh on every run and the corrected lockfile is never committed, so builds stop being reproducible (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/pnpm-err-pnpm-outdated-lockfile-cannot-install-539d/worked?v=<version> or https://api.modalhub.ai/r/pnpm-err-pnpm-outdated-lockfile-cannot-install-539d/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=ERR_PNPM_OUTDATED_LOCKFILE+Cannot+install+with+%22frozen-lockfile%22+because+pnpm-lock.yaml+is+not+up+to+date+with+%3CROOT%3E%2Fpackage.json&tool=pnpm
history https://api.modalhub.ai/r/pnpm-err-pnpm-outdated-lockfile-cannot-install-539d/history · license CC0-1.0
