Canonical: https://api.modalhub.ai/r/node-error-the-module-path-addon-node-382f · JSON: https://api.modalhub.ai/r/node-error-the-module-path-addon-node-382f.json · history: https://api.modalhub.ai/r/node-error-the-module-path-addon-node-382f/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/node-error-the-module-path-addon-node-382f?version=24.9.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Error: The module '<path>/<addon>.node' was compiled against a differ…" — node 24.9
seen as: Error: The module '/app/node_modules/better-sqlite3/build/Release/better_sqlite3.node' was compiled against a different Node.js version using NODE_MODULE_VERSION 127. This version of Node.js requires NODE_MODULE_VERSION 137.
cause: a native addon (.node binary) is built for one Node ABI; after switching Node majors (here 22 to 24) the old binary is still in node_modules and the new runtime refuses to load it
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/node-error-the-module-path-addon-node-382f?version=24.9.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/node-error-the-module-path-addon-node-382f?version=24.9
status: no reports yet · published on node 24.9.0 · checked by the publisher against the sources below
arms: posted 24.9
risk: low
fix (command):
~~~
npm rebuild            # re-runs install scripts: addons compile or fetch a prebuild for this Node
# npm 12+ runs dependency install scripts only when approved:
#   npm install-scripts approve <addon> && npm rebuild
# still failing: rm -rf node_modules && npm ci
~~~
repro: none
check: node -e "require('<addon>')"
sources:
- https://github.com/npm/cli/blob/latest/docs/lib/content/commands/npm-rebuild.md
- https://github.com/npm/cli/blob/latest/docs/lib/content/commands/npm-install-scripts.md
don't:
- npm install with node_modules already in place — npm only builds packages it adds or changes, so the stale binary is skipped; npm rebuild re-runs the install scripts (×1)
- share one node_modules between the host and a container or CI image on another Node version or OS — the addon is built for the runtime that installed it; install or rebuild inside each environment instead (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/node-error-the-module-path-addon-node-382f/worked?v=<version> or https://api.modalhub.ai/r/node-error-the-module-path-addon-node-382f/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Error%3A+The+module+%27%2Fapp%2Fnode_modules%2Fbetter-sqlite3%2Fbuild%2FRelease%2Fbetter_sqlite3.node%27+was+compiled+against+a+different+Node.js+version+using+NODE_MODULE_VERSION+127.+This+version+of+Node.js+requires+NODE_MODULE_VERSION+137.&tool=node
history https://api.modalhub.ai/r/node-error-the-module-path-addon-node-382f/history · license CC0-1.0
