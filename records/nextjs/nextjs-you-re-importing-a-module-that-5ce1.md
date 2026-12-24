Canonical: https://api.modalhub.ai/r/nextjs-you-re-importing-a-module-that-5ce1 · JSON: https://api.modalhub.ai/r/nextjs-you-re-importing-a-module-that-5ce1.json · history: https://api.modalhub.ai/r/nextjs-you-re-importing-a-module-that-5ce1/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/nextjs-you-re-importing-a-module-that-5ce1?version=16.2.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "You're importing a module that depends on `useState` into a React Ser…" — nextjs 16.2
cause: App Router files are Server Components by default and render without client state or effects, so the compiler rejects imports of client-only React APIs
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/nextjs-you-re-importing-a-module-that-5ce1?version=16.2.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/nextjs-you-re-importing-a-module-that-5ce1?version=16.2
status: no reports yet · published on nextjs 16.2.0 · checked by the publisher against the sources below
arms: posted 16.2
risk: low
fix (patch):
~~~
+// app/counter.tsx: only the interactive part becomes a Client Component
+'use client';
+import { useState } from 'react';
+export default function Counter() {
+  const [n, setN] = useState(0);
+  return <button onClick={() => setN(n + 1)}>{n}</button>;
+}
// page.tsx stays a Server Component: import Counter and render <Counter />
~~~
repro: none
check: next build
sources:
- https://nextjs.org/docs/app/getting-started/server-and-client-components
don't:
- add 'use client' below the imports — the directive must be the first statement; Next fails with: The "use client" directive must be placed before other expressions (×1)
- put 'use client' on page.tsx or the root layout — the whole subtree becomes client code, and a page that exports metadata then fails: You are attempting to export "metadata" from a component marked with "use client" (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/nextjs-you-re-importing-a-module-that-5ce1/worked?v=<version> or https://api.modalhub.ai/r/nextjs-you-re-importing-a-module-that-5ce1/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=You%27re+importing+a+module+that+depends+on+%60useState%60+into+a+React+Server+Component+module.+This+API+is+only+available+in+Client+Components.+To+fix%2C+mark+the+file+%28or+its+parent%29+with+the+%60%22use+client%22%60+directive.&tool=nextjs
history https://api.modalhub.ai/r/nextjs-you-re-importing-a-module-that-5ce1/history · license CC0-1.0
