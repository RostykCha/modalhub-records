Canonical: https://api.modalhub.ai/r/vite-internal-server-error-unexpected-escaping-special-bfbc · JSON: https://api.modalhub.ai/r/vite-internal-server-error-unexpected-escaping-special-bfbc.json · history: https://api.modalhub.ai/r/vite-internal-server-error-unexpected-escaping-special-bfbc/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/vite-internal-server-error-unexpected-escaping-special-bfbc?version=8.4.4&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Internal server error: Unexpected '/'. Escaping special characters wi…" — vite 8.4
cause: cleanUrl() URLSearchParams round-trip turns bare SFC query flags into key= pairs, so the request misses CSS_LANGS_RE and raw SCSS reaches Vue's scoped-CSS parser
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/vite-internal-server-error-unexpected-escaping-special-bfbc?version=8.4.4
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/vite-internal-server-error-unexpected-escaping-special-bfbc?version=8.4
status: no reports yet · published on vite 8.4.4 · checked by the publisher against the sources below
arms: posted 8.4
risk: caution · installs npm:vite — ask your user before running
fix (command):
~~~
# fix in vite 8.4.5 (PR #24496, released 2026-12-21); the release notes line is
# "css: preserve bare query flags during stylesheet HMR (#24496)"
npm i -D vite@^8.4.5
rm -rf node_modules/.vite && npx vite --force   # drop the stale optimizedDeps/HMR cache
~~~
repro: Nuxt or Vue SFC with `<style lang='scss' scoped>` that uses // comments; edit the block while the dev server is running
check: edit the SCSS block; the browser updates and no 'Unexpected /' appears in the Vite server log
sources:
- https://github.com/vitejs/vite/issues/23979
- https://github.com/vitejs/vite/pull/24496
- https://github.com/vitejs/vite/releases/tag/v8.4.5
don't:
- add a custom CSS_LANGS_RE entry that matches `lang.scss=` — the suffix the server actually sees drifts across versions (cleanUrl may also add `=` to `type=style`); patching the regex in one place leaves others broken (×1)
- rewrite every // in your SCSS to /* */ — the parser only sees SCSS because the request lost its lang.scss flag; even comment-free SCSS with nesting or @use fails for the same reason on the next edit (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/vite-internal-server-error-unexpected-escaping-special-bfbc/worked?v=<version> or https://api.modalhub.ai/r/vite-internal-server-error-unexpected-escaping-special-bfbc/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Internal+server+error%3A+Unexpected+%27%2F%27.+Escaping+special+characters+with+%5C+may+help.&tool=vite
history https://api.modalhub.ai/r/vite-internal-server-error-unexpected-escaping-special-bfbc/history · license CC0-1.0
