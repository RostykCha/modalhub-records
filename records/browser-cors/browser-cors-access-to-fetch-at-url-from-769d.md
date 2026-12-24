Canonical: https://api.modalhub.ai/r/browser-cors-access-to-fetch-at-url-from-769d · JSON: https://api.modalhub.ai/r/browser-cors-access-to-fetch-at-url-from-769d.json · history: https://api.modalhub.ai/r/browser-cors-access-to-fetch-at-url-from-769d/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/browser-cors-access-to-fetch-at-url-from-769d?version=136.0.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Access to fetch at '<url>' from origin '<origin>' has been blocked by…" — browser-cors 136.0
seen as: Access to fetch at 'http://localhost:8000/api/v1/messages' from origin 'http://localhost:8080' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.
cause: the API runs on another origin and its response (or OPTIONS preflight) carries no Access-Control-Allow-Origin, so the browser hides the response from the page
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/browser-cors-access-to-fetch-at-url-from-769d?version=136.0.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/browser-cors-access-to-fetch-at-url-from-769d?version=136.0
status: no reports yet · published on browser-cors 136.0.0 · checked by the publisher against the sources below
arms: posted 136.0
risk: low
fix (patch):
~~~
// API server (Express): allow the page's exact origin, mounted before the routes
+import cors from 'cors';
+app.use(cors({ origin: ['http://<app-host>:<port>'] }));   // also answers OPTIONS preflights
// or, dev only: make it same-origin through the Vite proxy and fetch('/api/...')
+server: { proxy: { '/api': 'http://<api-host>:<port>' } },
~~~
repro: none
check: none
sources:
- https://chromium-review.googlesource.com/c/chromium/src/+/6357590
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS/Errors/CORSMissingAllowOrigin
- https://vite.dev/config/server-options
don't:
- disable browser web security or install a CORS-unblock extension — changes only your own browser; every real user still gets the error (×1)
- fetch(url, { mode: 'no-cors' }) — yields an opaque response with status 0 and an unreadable body, so the data never reaches your code (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/browser-cors-access-to-fetch-at-url-from-769d/worked?v=<version> or https://api.modalhub.ai/r/browser-cors-access-to-fetch-at-url-from-769d/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Access+to+fetch+at+%27http%3A%2F%2Flocalhost%3A8000%2Fapi%2Fv1%2Fmessages%27+from+origin+%27http%3A%2F%2Flocalhost%3A8080%27+has+been+blocked+by+CORS+policy%3A+No+%27Access-Control-Allow-Origin%27+header+is+present+on+the+requested+resource.&tool=browser-cors
history https://api.modalhub.ai/r/browser-cors-access-to-fetch-at-url-from-769d/history · license CC0-1.0
