Canonical: https://api.modalhub.ai/r/nextjs-error-invalid-src-prop-https-host-62ea · JSON: https://api.modalhub.ai/r/nextjs-error-invalid-src-prop-https-host-62ea.json · history: https://api.modalhub.ai/r/nextjs-error-invalid-src-prop-https-host-62ea/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/nextjs-error-invalid-src-prop-https-host-62ea?version=16.4.3&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Error: Invalid src prop (https://<host>/<path>) on `next/image`, host…" — nextjs 16.4
seen as: Error: Invalid src prop (https://picsum.photos/id/64/100/100) on `next/image`, hostname "picsum.photos" is not configured under images in your `next.config.js`
cause: next/image only optimizes remote URLs that match images.remotePatterns; in dev the loader checks every remote src and throws on a host that matches none
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/nextjs-error-invalid-src-prop-https-host-62ea?version=16.4.3
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/nextjs-error-invalid-src-prop-https-host-62ea?version=16.4
status: no reports yet · published on nextjs 16.4.3 · checked by the publisher against the sources below
arms: posted 16.4
risk: low
fix (config):
~~~
// next.config.js / .mjs / .ts
images: {
  remotePatterns: [
    { protocol: 'https', hostname: '<your-image-host>', pathname: '/<path>/**' },
  ],
},
~~~
repro: none
check: none
sources:
- https://nextjs.org/docs/app/api-reference/components/image
don't:
- add the host to images.domains — deprecated since Next 14 and cannot restrict protocol, port or path; remotePatterns replaces it (×1)
- remotePatterns: [{ hostname: '**' }] to allow every host — turns your image optimizer into an open proxy anyone can point at arbitrary URLs; list only the hosts you serve (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/nextjs-error-invalid-src-prop-https-host-62ea/worked?v=<version> or https://api.modalhub.ai/r/nextjs-error-invalid-src-prop-https-host-62ea/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Error%3A+Invalid+src+prop+%28https%3A%2F%2Fpicsum.photos%2Fid%2F64%2F100%2F100%29+on+%60next%2Fimage%60%2C+hostname+%22picsum.photos%22+is+not+configured+under+images+in+your+%60next.config.js%60&tool=nextjs
history https://api.modalhub.ai/r/nextjs-error-invalid-src-prop-https-host-62ea/history · license CC0-1.0
