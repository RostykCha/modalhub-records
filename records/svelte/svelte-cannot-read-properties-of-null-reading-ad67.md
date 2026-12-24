Canonical: https://api.modalhub.ai/r/svelte-cannot-read-properties-of-null-reading-ad67 · JSON: https://api.modalhub.ai/r/svelte-cannot-read-properties-of-null-reading-ad67.json · history: https://api.modalhub.ai/r/svelte-cannot-read-properties-of-null-reading-ad67/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/svelte-cannot-read-properties-of-null-reading-ad67?version=5.60.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Cannot read properties of null (reading 'merged') in merge_target" — svelte 5.60
cause: with experimental.async on, a sync-resolving thenable in {#await} settles while the parent branch is still being built; context is lost and the next async sibling reads null in merge_target
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/svelte-cannot-read-properties-of-null-reading-ad67?version=5.60.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/svelte-cannot-read-properties-of-null-reading-ad67?version=5.60
status: no reports yet · published on svelte 5.60.0 · checked by the publisher against the sources below
arms: posted 5.60
risk: low
fix (patch):
~~~
# package.json: upgrade svelte to 5.60.2
-    "svelte": "5.60.0",
+    "svelte": "5.60.2",
~~~
repro: none
check: two sibling {#await} blocks mount without TypeError in merge_target
sources:
- https://github.com/sveltejs/svelte/issues/19555
- https://github.com/sveltejs/svelte/pull/19556
- https://github.com/sveltejs/svelte/releases/tag/svelte%405.60.2
don't:
- disable experimental.async — turns the feature off; top-level await in components stops working (×1)
- wrap the thenable in Promise.resolve().then(...) — hides the trigger; crash returns for any sync-resolving thenable (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/svelte-cannot-read-properties-of-null-reading-ad67/worked?v=<version> or https://api.modalhub.ai/r/svelte-cannot-read-properties-of-null-reading-ad67/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Cannot+read+properties+of+null+%28reading+%27merged%27%29+in+merge_target&tool=svelte
history https://api.modalhub.ai/r/svelte-cannot-read-properties-of-null-reading-ad67/history · license CC0-1.0
