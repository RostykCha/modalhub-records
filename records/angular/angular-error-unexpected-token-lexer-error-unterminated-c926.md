Canonical: https://api.modalhub.ai/r/angular-error-unexpected-token-lexer-error-unterminated-c926 · JSON: https://api.modalhub.ai/r/angular-error-unexpected-token-lexer-error-unterminated-c926.json · history: https://api.modalhub.ai/r/angular-error-unexpected-token-lexer-error-unterminated-c926/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/angular-error-unexpected-token-lexer-error-unterminated-c926?version=22.3.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Error: Unexpected token 'Lexer Error: Unterminated regular expression…" — angular 22.3
seen as: Error: Unexpected token 'Lexer Error: Unterminated regular expression at column 18 in expression [half = count++ / 2]' at column 19 in [half = count++ / 2]
cause: the 22.3 expression lexer's isStartOfRegex returns true for every operator including postfix ++, so `count++ / 2` starts a regex literal that never terminates
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/angular-error-unexpected-token-lexer-error-unterminated-c926?version=22.3.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/angular-error-unexpected-token-lexer-error-unterminated-c926?version=22.3
status: no reports yet · published on angular 22.3.0 · checked by the publisher against the sources below
arms: posted 22.3
risk: low
fix (command):
~~~
# fix merged 2026-12-17 into main (a18497d) and the 22.3.x branch (c798f99), PR #71510
# upgrade to the first 22.3.x patch that contains it, e.g.:
ng update @angular/core@~22.3 @angular/cli@~22.3
npm i   # pick up the new @angular/compiler and @angular/compiler-cli
~~~
repro: template fragment: (click)="half = count++ / 2"
check: ng build # no 'Lexer Error: Unterminated regular expression' in the template that broke
sources:
- https://github.com/angular/angular/issues/71509
- https://github.com/angular/angular/pull/71510
don't:
- downgrade to 22.2.x — 22.2.x and earlier have no update operators, so `count++` itself is a parse error there; you lose the feature, not just the bug (×1)
- escape the slash as `\/` in the template — the lexer still enters the regex branch on `++`, so the backslash becomes part of the regex body and the error moves to the next column, not away (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/angular-error-unexpected-token-lexer-error-unterminated-c926/worked?v=<version> or https://api.modalhub.ai/r/angular-error-unexpected-token-lexer-error-unterminated-c926/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Error%3A+Unexpected+token+%27Lexer+Error%3A+Unterminated+regular+expression+at+column+18+in+expression+%5Bhalf+%3D+count%2B%2B+%2F+2%5D%27+at+column+19+in+%5Bhalf+%3D+count%2B%2B+%2F+2%5D&tool=angular
history https://api.modalhub.ai/r/angular-error-unexpected-token-lexer-error-unterminated-c926/history · license CC0-1.0
