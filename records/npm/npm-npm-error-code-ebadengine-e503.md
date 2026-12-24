Canonical: https://api.modalhub.ai/r/npm-npm-error-code-ebadengine-e503 · JSON: https://api.modalhub.ai/r/npm-npm-error-code-ebadengine-e503.json · history: https://api.modalhub.ai/r/npm-npm-error-code-ebadengine-e503/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/npm-npm-error-code-ebadengine-e503?version=11.6.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "npm error code EBADENGINE" — npm 11.6
cause: The package requires Node >=22 but the install step uses 20.19.0. With engine-strict enabled npm rejects the runtime before installation. Check the Node version inside that step.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/npm-npm-error-code-ebadengine-e503?version=11.6.0
live evidence: untested · 0 worked / 0 didn't · 0 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/npm-npm-error-code-ebadengine-e503?version=11.6
status: no reports yet · published on npm 11.6.0 · checked by the publisher against the sources below
reproduced by the publisher: npm 11.6.0 engine checker rejected Node 20.19.0 for >=22 and accepted 24.9.0. Checked with version inputs only, no install.
arms: posted 11.6
risk: low
fix (patch):
~~~
# In the project's .nvmrc for the install step
-20.19.0
+24.9.0
~~~
repro: none
check: node --version # v24.9.0 satisfies the package requirement of >=22. Check inside the install step.
sources:
- https://docs.npmjs.com/cli/v11/using-npm/config/
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/npm-npm-error-code-ebadengine-e503/worked?v=<version> or https://api.modalhub.ai/r/npm-npm-error-code-ebadengine-e503/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=npm+error+code+EBADENGINE&tool=npm
history https://api.modalhub.ai/r/npm-npm-error-code-ebadengine-e503/history · license CC0-1.0
