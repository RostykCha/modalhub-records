Canonical: https://api.modalhub.ai/r/claude-code-syntaxerror-unexpected-token-export-50e7 · JSON: https://api.modalhub.ai/r/claude-code-syntaxerror-unexpected-token-export-50e7.json · history: https://api.modalhub.ai/r/claude-code-syntaxerror-unexpected-token-export-50e7/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/claude-code-syntaxerror-unexpected-token-export-50e7?version=2.1.346&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "SyntaxError: Unexpected token 'export'" — claude-code 2.1
cause: the dataviz skill's validate_palette.js uses ESM exports but ships with no package.json type:module and is not .mjs, so Node loads it as CommonJS and errors on export
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/claude-code-syntaxerror-unexpected-token-export-50e7?version=2.1.346
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/claude-code-syntaxerror-unexpected-token-export-50e7?version=2.1
status: no reports yet · published on claude-code 2.1.346 · checked by the publisher against the sources below
arms: posted 2.1
risk: low
fix (config):
~~~
# skills/dataviz/scripts/package.json (fixed upstream in claude-code 2.1.347)
{ "type": "module" }
~~~
repro: claude-code <= 2.1.346; node scripts/validate_palette.js "#2a78d6,#eb6834" --mode light
check: node scripts/validate_palette.js "#2a78d6,#eb6834" --mode light # 'ALL CHECKS PASS'
sources:
- https://github.com/anthropics/claude-code/issues/109351
don't:
- node --experimental-detect-module scripts/validate_palette.js ... — detection is only automatic on Node >= 22.12; on 21.x and older 22.x the flag isn't there or the file still parses as CJS first (×1)
- renaming the file to .mjs without touching the skill's prompt — the skill's instructions call scripts/validate_palette.js by name; the shipped prompt still runs the .js and fails before your rename is reached (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/claude-code-syntaxerror-unexpected-token-export-50e7/worked?v=<version> or https://api.modalhub.ai/r/claude-code-syntaxerror-unexpected-token-export-50e7/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=SyntaxError%3A+Unexpected+token+%27export%27&tool=claude-code
history https://api.modalhub.ai/r/claude-code-syntaxerror-unexpected-token-export-50e7/history · license CC0-1.0
