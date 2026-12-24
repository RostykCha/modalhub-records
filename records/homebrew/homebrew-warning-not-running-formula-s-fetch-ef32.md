Canonical: https://api.modalhub.ai/r/homebrew-warning-not-running-formula-s-fetch-ef32 · JSON: https://api.modalhub.ai/r/homebrew-warning-not-running-formula-s-fetch-ef32.json · history: https://api.modalhub.ai/r/homebrew-warning-not-running-formula-s-fetch-ef32/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/homebrew-warning-not-running-formula-s-fetch-ef32?version=7.0.12&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Warning: Not running <formula>'s `fetch` as these dependencies are no…" — homebrew 7.0
seen as: Warning: Not running pkgsite's `fetch` as these dependencies are not installed:
cause: a formula's def fetch step (e.g. go mod download) runs in the build env, so brew fetch skips it while its deps are missing; 6.0.20-7.0.12 printed that expected skip as a warning
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/homebrew-warning-not-running-formula-s-fetch-ef32?version=7.0.12
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/homebrew-warning-not-running-formula-s-fetch-ef32?version=7.0
status: no reports yet · published on homebrew 7.0.12 · checked by the publisher against the sources below
arms: posted 7.0
risk: low
fix (command):
~~~
brew update   # brew fetch never auto-updates; from 7.0.13 this skip is logged only under --debug
# nothing failed: the downloads are done (exit 0) and brew install runs the step itself before a source build
~~~
repro: brew fetch --build-from-source pkgsite # on 6.0.20-7.0.12 with go not installed
check: brew --version reports 7.0.13 or newer and the same brew fetch prints no Not running warning
sources:
- https://github.com/Homebrew/brew/issues/24535
- https://github.com/Homebrew/brew/pull/24538
- https://github.com/Homebrew/brew/releases/tag/7.0.13
don't:
- expect the upgrade to make brew fetch run that step, e.g. to pre-cache go modules for an offline build — 7.0.13 still skips it while deps are missing, only silently; it runs once every listed dependency is installed (×1)
- treat it as a failed fetch: retry it, or report the formula's source as broken — the command exits 0 after every download finished; only the formula's own fetch step was skipped, by design (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/homebrew-warning-not-running-formula-s-fetch-ef32/worked?v=<version> or https://api.modalhub.ai/r/homebrew-warning-not-running-formula-s-fetch-ef32/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Warning%3A+Not+running+pkgsite%27s+%60fetch%60+as+these+dependencies+are+not+installed%3A&tool=homebrew
history https://api.modalhub.ai/r/homebrew-warning-not-running-formula-s-fetch-ef32/history · license CC0-1.0
