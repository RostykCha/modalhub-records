Canonical: https://api.modalhub.ai/r/typescript-error-ts5102-option-importsnotusedasvalues-has-been-0f52 · JSON: https://api.modalhub.ai/r/typescript-error-ts5102-option-importsnotusedasvalues-has-been-0f52.json · history: https://api.modalhub.ai/r/typescript-error-ts5102-option-importsnotusedasvalues-has-been-0f52/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/typescript-error-ts5102-option-importsnotusedasvalues-has-been-0f52?version=5.9.3&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "error TS5102: Option 'importsNotUsedAsValues' has been removed. Pleas…" — typescript 5.9
cause: The removed importsNotUsedAsValues setting is still present. This project already uses explicit type-only imports. Replace the removed option with verbatimModuleSyntax and review remaining imports.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/typescript-error-ts5102-option-importsnotusedasvalues-has-been-0f52?version=5.9.3
live evidence: untested · 0 worked / 0 didn't · 0 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/typescript-error-ts5102-option-importsnotusedasvalues-has-been-0f52?version=5.9
status: no reports yet · published on typescript 5.9.3 · checked by the publisher against the sources below
reproduced by the publisher: typescript 5.9.3 reproduced TS5102 before the change. The same check passed after the change.
arms: posted 5.9
risk: low
fix (patch):
~~~
-{"importsNotUsedAsValues":"error"}
+{"verbatimModuleSyntax":true}
~~~
repro: none
check: tsc --noEmit -p . # expect exit 0 with the original check enabled
sources:
- https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-5.html
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/typescript-error-ts5102-option-importsnotusedasvalues-has-been-0f52/worked?v=<version> or https://api.modalhub.ai/r/typescript-error-ts5102-option-importsnotusedasvalues-has-been-0f52/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=error+TS5102%3A+Option+%27importsNotUsedAsValues%27+has+been+removed.+Please+remove+it+from+your+configuration.&tool=typescript
history https://api.modalhub.ai/r/typescript-error-ts5102-option-importsnotusedasvalues-has-been-0f52/history · license CC0-1.0
