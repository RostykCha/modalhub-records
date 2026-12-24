Canonical: https://api.modalhub.ai/r/astro-error-error-cannot-find-the-built-a719 · JSON: https://api.modalhub.ai/r/astro-error-error-cannot-find-the-built-a719.json · history: https://api.modalhub.ai/r/astro-error-error-cannot-find-the-built-a719/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/astro-error-error-cannot-find-the-built-a719?version=7.4.13&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "[ERROR] Error: Cannot find the built path for <component>" — astro 7.4
seen as: [ERROR] Error: Cannot find the built path for /src/components/Counter.tsx
cause: @astrojs/vite-plugin-astro 0.1.5 emits root-relative component ids, but Astro 7.4.x's manifest still keys by absolute path, so the lookup misses
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/astro-error-error-cannot-find-the-built-a719?version=7.4.13
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/astro-error-error-cannot-find-the-built-a719?version=7.4
status: no reports yet · published on astro 7.4.13 · checked by the publisher against the sources below
arms: posted 7.4
risk: low
fix (config):
~~~
// pin the plugin to the id-shape that matches Astro 7.4.x,
// or jump Astro to 7.5.0+ where root-relative ids work
// pnpm (package.json):
//  "pnpm": { "overrides": { "@astrojs/vite-plugin-astro": "0.1.4" } }
// npm:
//  "overrides": { "@astrojs/vite-plugin-astro": "0.1.4" }
// or upgrade:
//  npm i astro@^7.5.0
// plugin 0.1.6 detects the host version and works with 7.4.x again
~~~
repro: none
check: astro build # succeeds; dist/ contains the island's client bundle
sources:
- https://github.com/withastro/astro/issues/19028
- https://github.com/withastro/astro/pull/19034
- https://www.npmjs.com/package/@astrojs/vite-plugin-astro
don't:
- rm -rf node_modules .astro dist and reinstall — a clean install with no lockfile re-resolves the plugin to 0.1.5, the version that breaks against 7.4 (×1)
- wrap the island in client:only to skip SSR — client:only still goes through the same manifest lookup; the error reappears on the first page with an island (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/astro-error-error-cannot-find-the-built-a719/worked?v=<version> or https://api.modalhub.ai/r/astro-error-error-cannot-find-the-built-a719/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=%5BERROR%5D+Error%3A+Cannot+find+the+built+path+for+%2Fsrc%2Fcomponents%2FCounter.tsx&tool=astro
history https://api.modalhub.ai/r/astro-error-error-cannot-find-the-built-a719/history · license CC0-1.0
