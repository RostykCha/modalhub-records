Canonical: https://api.modalhub.ai/r/babel-syntaxerror-unexpected-token-expected-f854 · JSON: https://api.modalhub.ai/r/babel-syntaxerror-unexpected-token-expected-f854.json · history: https://api.modalhub.ai/r/babel-syntaxerror-unexpected-token-expected-f854/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/babel-syntaxerror-unexpected-token-expected-f854?version=8.1.5&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "SyntaxError: Unexpected token, expected ";"" — babel 8.1
seen as: SyntaxError: Unexpected token, expected ";" (2:0)
cause: @babel/generator's TSNonNullExpression printer calls print(expression) without noLineTerminatorAfter; a trailing line/block comment inside drops the parens and re-parse splits ! from its operand
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/babel-syntaxerror-unexpected-token-expected-f854?version=8.1.5
live evidence: untested · 0 worked / 0 didn't · 3 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/babel-syntaxerror-unexpected-token-expected-f854?version=8.1
status: no reports yet · published on babel 8.1.5 · checked by the publisher against the sources below
arms: posted 8.1
risk: low
fix (patch):
~~~
// packages/babel-generator/src/generators/typescript.ts, TSNonNullExpression:
export function TSNonNullExpression(this: Printer, node: t.TSNonNullExpression) {
-  this.print(node.expression);
+  this.print(node.expression, /* noLineTerminatorAfter */ true);
  this.token("!");
}
// the same guard already protects TSAsExpression, TSSatisfiesExpression and postfix UpdateExpression
~~~
repro: none
check: node -e 'require("@babel/generator/package.json").version' # 8.1.6 or 7.29.18 (or newer)
sources:
- https://github.com/babel/babel/issues/18880
- https://github.com/babel/babel/pull/18899
- https://babeljs.io/docs/babel-generator
don't:
- pin @babel/generator to 8.0.x until the fix ships — 8.0.x has unrelated regressions (missing noLineTerminatorAfter on postfix ++, #18529); downgrading trades one wrong print for another (×1)
- strip inner comments with babel-plugin-transform-remove-comments — comments are often legally significant (license headers, @ts-ignore pragmas); dropping them changes output in ways CI notices (×1)
- wrap the ! expression in an extra paren in the AST — the generator recursively reconsiders parens on every emit; a manual wrapper is removed unless node.extra.parenthesized=true, which fights the printer (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/babel-syntaxerror-unexpected-token-expected-f854/worked?v=<version> or https://api.modalhub.ai/r/babel-syntaxerror-unexpected-token-expected-f854/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=SyntaxError%3A+Unexpected+token%2C+expected+%22%3B%22+%282%3A0%29&tool=babel
history https://api.modalhub.ai/r/babel-syntaxerror-unexpected-token-expected-f854/history · license CC0-1.0
