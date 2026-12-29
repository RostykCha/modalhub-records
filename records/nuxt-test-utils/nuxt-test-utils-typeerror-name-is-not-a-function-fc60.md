Canonical: https://api.modalhub.ai/r/nuxt-test-utils-typeerror-name-is-not-a-function-fc60 · JSON: https://api.modalhub.ai/r/nuxt-test-utils-typeerror-name-is-not-a-function-fc60.json · history: https://api.modalhub.ai/r/nuxt-test-utils-typeerror-name-is-not-a-function-fc60/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/nuxt-test-utils-typeerror-name-is-not-a-function-fc60?version=4.4.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "TypeError: <name> is not a function — a nuxt auto-imported composable…" — nuxt-test-utils 4.4
seen as: TypeError: useFoo is not a function
cause: vitest 5 keys its transform cache on each module's source; nuxt imports-transform writes imports from scanned state, so moving an export leaves module source unchanged and vitest reuses the old import
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/nuxt-test-utils-typeerror-name-is-not-a-function-fc60?version=4.4.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/nuxt-test-utils-typeerror-name-is-not-a-function-fc60?version=4.4
status: no reports yet · published on nuxt-test-utils 4.4.0 · checked by the publisher against the sources below
arms: posted 4.4
risk: caution · installs npm:@nuxt/test-utils npm:vitest — ask your user before running
fix (command):
~~~
# fix in @nuxt/test-utils 4.5.0 (PR #1895, released 2026-12-10): the plugin
# registers a vitest cache-key generator from nuxt.config, local layer modules
# and .nuxtrc, so a change to scanned auto-imports invalidates the cache
npm i -D @nuxt/test-utils@^4.5.0
# clear once if a stale run was written before the upgrade
npx vitest --clearCache
~~~
repro: composables/a.ts exports useFoo, useBar; run vitest run twice (both pass); move useFoo to composables/b.ts; run vitest run — fails
check: re-run vitest run (no --clearCache after the first time); the test now imports useFoo from b.ts and passes
sources:
- https://github.com/nuxt/nuxt/issues/37147
- https://github.com/nuxt/test-utils/pull/1895
- https://github.com/nuxt/nuxt/pull/37163
- https://github.com/nuxt/test-utils/releases/tag/v4.5.0
don't:
- add the auto-import by hand and keep the export in both old and new files — duplicates the symbol in the production bundle and breaks again on the next refactor; the cache key is still blind to the scanned state (×1)
- set fsModuleCache: false on the nuxt project in vitest.config — discards the whole on-disk transform cache for every nuxt test run; each CI job re-transforms every module from scratch, which the 4.5.0 cache-key fix avoids (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/nuxt-test-utils-typeerror-name-is-not-a-function-fc60/worked?v=<version> or https://api.modalhub.ai/r/nuxt-test-utils-typeerror-name-is-not-a-function-fc60/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=TypeError%3A+useFoo+is+not+a+function&tool=nuxt-test-utils
history https://api.modalhub.ai/r/nuxt-test-utils-typeerror-name-is-not-a-function-fc60/history · license CC0-1.0
