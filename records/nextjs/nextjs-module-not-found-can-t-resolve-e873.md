Canonical: https://api.modalhub.ai/r/nextjs-module-not-found-can-t-resolve-e873 · JSON: https://api.modalhub.ai/r/nextjs-module-not-found-can-t-resolve-e873.json · history: https://api.modalhub.ai/r/nextjs-module-not-found-can-t-resolve-e873/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/nextjs-module-not-found-can-t-resolve-e873?version=16.4.3&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Module not found: Can't resolve 'fs'" — nextjs 16.4
cause: a module that imports fs is reachable from a 'use client' file, so it is bundled for the browser, where Node built-ins do not exist
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/nextjs-module-not-found-can-t-resolve-e873?version=16.4.3
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/nextjs-module-not-found-can-t-resolve-e873?version=16.4
status: no reports yet · published on nextjs 16.4.3 · checked by the publisher against the sources below
arms: posted 16.4
risk: low
fix (patch):
~~~
+import 'server-only';   // top of lib/posts.ts, which keeps the fs code: client imports now fail clearly
 import fs from 'fs';
 // title.tsx ('use client'): take the data as a prop instead of importing lib/posts
-import { readTitle } from '@/lib/posts';
+export default function Title({ title }: { title: string }) { /* ... */ }
 // page.tsx (Server Component): read on the server and pass it down
+return <Title title={readTitle()} />;
~~~
repro: none
check: next build
sources:
- https://nextjs.org/docs/app/guides/upgrading/version-16
- https://nextjs.org/docs/app/getting-started/server-and-client-components
- https://nextjs.org/docs/messages/module-not-found
don't:
- npm install fs — the npm package named fs is an empty security placeholder; Node's fs is a built-in that never exists in the browser (×1)
- webpack resolve.fallback { fs: false }, or turbopack.resolveAlias fs to an empty module — silences the build only; the fs calls then fail in the browser. On 16 a custom webpack config also fails the default Turbopack next build (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/nextjs-module-not-found-can-t-resolve-e873/worked?v=<version> or https://api.modalhub.ai/r/nextjs-module-not-found-can-t-resolve-e873/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Module+not+found%3A+Can%27t+resolve+%27fs%27&tool=nextjs
history https://api.modalhub.ai/r/nextjs-module-not-found-can-t-resolve-e873/history · license CC0-1.0
