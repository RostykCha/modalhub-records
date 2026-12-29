Canonical: https://api.modalhub.ai/r/webpack-syntaxerror-unexpected-token-0bfd5013 · JSON: https://api.modalhub.ai/r/webpack-syntaxerror-unexpected-token-0bfd5013.json · history: https://api.modalhub.ai/r/webpack-syntaxerror-unexpected-token-0bfd5013/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/webpack-syntaxerror-unexpected-token-0bfd5013?version=5.114.1&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "SyntaxError: Unexpected token '.'" — webpack 5.114
cause: 5.114.0's default JS minifier folds `!x||y` into `x,y` and prints it unparenthesized in an arrow body's conditional alternate; the comma ends the arrow, so the tail becomes another `let` declarator
prefer when: the SyntaxError is `Unexpected token '.'` in an arrow body with `cond?a:(!x||y)`, not a duplicate-identifier error
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/webpack-syntaxerror-unexpected-token-0bfd5013?version=5.114.1
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/webpack-syntaxerror-unexpected-token-0bfd5013?version=5.114
status: no reports yet · published on webpack 5.114.1 · checked by the publisher against the sources below
arms: posted 5.114
risk: caution · installs npm:webpack — ask your user before running
fix (command):
~~~
# PR #24250, shipped in webpack 5.114.2 (2026-12-21); the release notes line is
# "parenthesize a sequence the minifier prints as a nested conditional's test (#24250)"
npm install -D webpack@^5.114.2
~~~
repro: arrow whose body is `cond?a:(!obj||expr)`; obj is a const object literal; `npx webpack --mode production` then `node --check dist/main.js`
check: node --check dist/main.js # exits 0; webpack --version prints 5.114.2+
sources:
- https://github.com/webpack/webpack/issues/24245
- https://github.com/webpack/webpack/pull/24250
- https://github.com/webpack/webpack/releases/tag/v5.114.2
don't:
- swap `||` for `&&` or hoist the guard above the arrow — any `!x||y` with x a const object literal still folds the same way inside the arrow; the shape of the printer output is the trigger, not that operator (×1)
- wrap the folded expression in parentheses by hand in the source — the minifier re-folds and re-prints without the parentheses; the bug is in the printer, not the input (×1)
alternatives:
- prefer when: when the fix above does not apply · 0 worked / 0 didn't · risk: low · https://api.modalhub.ai/r/webpack-syntaxerror-unexpected-token-0bfd
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/webpack-syntaxerror-unexpected-token-0bfd5013/worked?v=<version> or https://api.modalhub.ai/r/webpack-syntaxerror-unexpected-token-0bfd5013/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=SyntaxError%3A+Unexpected+token+%27.%27&tool=webpack
history https://api.modalhub.ai/r/webpack-syntaxerror-unexpected-token-0bfd5013/history · license CC0-1.0
