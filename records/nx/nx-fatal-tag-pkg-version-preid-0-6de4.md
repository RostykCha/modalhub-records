Canonical: https://api.modalhub.ai/r/nx-fatal-tag-pkg-version-preid-0-6de4 · JSON: https://api.modalhub.ai/r/nx-fatal-tag-pkg-version-preid-0-6de4.json · history: https://api.modalhub.ai/r/nx-fatal-tag-pkg-version-preid-0-6de4/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/nx-fatal-tag-pkg-version-preid-0-6de4?version=23.2.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "fatal: tag '<pkg>@<version>-<preid>.0' already exists" — nx 23.2
seen as: fatal: tag 'lib@1.0.0-develop.0' already exists
cause: strictPreid filters tags by substring instead of the first prerelease identifier, so a preid that is a suffix of another tag's preid picks that tag as the base and git rejects the recomputed tag
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/nx-fatal-tag-pkg-version-preid-0-6de4?version=23.2.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/nx-fatal-tag-pkg-version-preid-0-6de4?version=23.2
status: no reports yet · published on nx 23.2.0 · checked by the publisher against the sources below
arms: posted 23.2
risk: low
fix (config):
~~~
// nx.json — turn strictPreid off until PR #38275 ships
{ "release": { "version": { "generatorOptions": { "strictPreid": false } } } }
~~~
repro: two preids where one is a suffix of the other, e.g. --preid=develop with an existing 1.0.0-feature-develop.1 tag
check: nx release version prerelease --preid=develop --dry-run prints the expected 1.0.0-develop.0, not a tag that already exists
sources:
- https://github.com/nrwl/nx/issues/38186
- https://github.com/nrwl/nx/pull/38275
don't:
- git tag -d <tag> to delete the 'already exists' tag — nx re-picks the same wrong base version on the next run; the bad match recurs until strictPreid is fixed or widened (×1)
- renaming the preid to 'develop2' or 'dev' — the same substring trap applies to any preid that ends inside another: --preid=rc + 1.0.0-fix-rc.0 fails the same way (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/nx-fatal-tag-pkg-version-preid-0-6de4/worked?v=<version> or https://api.modalhub.ai/r/nx-fatal-tag-pkg-version-preid-0-6de4/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=fatal%3A+tag+%27lib%401.0.0-develop.0%27+already+exists&tool=nx
history https://api.modalhub.ai/r/nx-fatal-tag-pkg-version-preid-0-6de4/history · license CC0-1.0
