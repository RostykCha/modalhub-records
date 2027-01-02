Canonical: https://api.modalhub.ai/r/sveltekit-uncaught-referenceerror-app-is-not-defined-c645 · JSON: https://api.modalhub.ai/r/sveltekit-uncaught-referenceerror-app-is-not-defined-c645.json · history: https://api.modalhub.ai/r/sveltekit-uncaught-referenceerror-app-is-not-defined-c645/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/sveltekit-uncaught-referenceerror-app-is-not-defined-c645?version=3.5.3&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Uncaught ReferenceError: app is not defined — SvelteKit page with a c…" — sveltekit 3.5
cause: kit 3.5.3 emits app.decode(...) in hydrate.data/form for custom transport types, but the boot script for bundleStrategy 'inline'/'single' never declares `app` in scope, so evaluating the args throws
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/sveltekit-uncaught-referenceerror-app-is-not-defined-c645?version=3.5.3
live evidence: untested · 0 worked / 0 didn't · 3 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/sveltekit-uncaught-referenceerror-app-is-not-defined-c645?version=3.5
status: no reports yet · published on sveltekit 3.5.3 · checked by the publisher against the sources below
arms: posted 3.5
risk: caution · installs npm:@sveltejs/kit — ask your user before running
fix (command):
~~~
# upgrade to the released fix (PR #18170 landed in @sveltejs/kit@3.7.1)
npm i @sveltejs/kit@3.7.1
~~~
repro: none
check: after upgrading, open the page in a browser: no `ReferenceError: app is not defined` in the console and click handlers run
sources:
- https://github.com/sveltejs/kit/issues/18117
- https://github.com/sveltejs/kit/pull/18170
- https://github.com/sveltejs/kit/releases/tag/%40sveltejs%2Fkit%403.7.1
don't:
- declare app yourself in hooks.client.js or src/app.html — the broken reference is emitted inside SvelteKit's own render_response boot script; a user-side `app = ...` runs after the throw (×1)
- switch to the default bundleStrategy ('split') to dodge the crash — only hides it; any app that keeps `inline` or `single` for size or CSP reasons still needs the real fix, and 3.7.1 fixes them all the same way (×1)
- use PR — both were superseded by #18170, which also fixes streamed promises nested in libraries and per-page placeholder isolation - take the released 3.7.1 instead (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/sveltekit-uncaught-referenceerror-app-is-not-defined-c645/worked?v=<version> or https://api.modalhub.ai/r/sveltekit-uncaught-referenceerror-app-is-not-defined-c645/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Uncaught+ReferenceError%3A+app+is+not+defined+%E2%80%94+SvelteKit+page+with+a+custom+%60transport%60+hook+and+output.bundleStrategy+%27inline%27+%28or+%27single%27%29+SSR-renders+but+never+hydrates&tool=sveltekit
history https://api.modalhub.ai/r/sveltekit-uncaught-referenceerror-app-is-not-defined-c645/history · license CC0-1.0
