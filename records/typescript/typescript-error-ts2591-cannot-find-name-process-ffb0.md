Canonical: https://api.modalhub.ai/r/typescript-error-ts2591-cannot-find-name-process-ffb0 · JSON: https://api.modalhub.ai/r/typescript-error-ts2591-cannot-find-name-process-ffb0.json · history: https://api.modalhub.ai/r/typescript-error-ts2591-cannot-find-name-process-ffb0/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/typescript-error-ts2591-cannot-find-name-process-ffb0?version=6.0.2&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "error TS2591: Cannot find name 'process'. Do you need to install type…" — typescript 6.0
cause: TS 6.0 made compilerOptions.types default to [] (5.9 loaded every node_modules/@types package), so an installed @types/node is no longer loaded automatically
version check: TypeScript 6 can report TS2591 for process even with @types/node installed. For a Node project, tsc --showConfig -p tsconfig.json shows the effective configuration. If types is absent or excludes node, Node globals are no longer included automatically.
upstream: https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/typescript-error-ts2591-cannot-find-name-process-ffb0?version=6.0.2
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/typescript-error-ts2591-cannot-find-name-process-ffb0?version=6.0
status: no reports yet · published on typescript 6.0.2 · checked by the publisher against the sources below
arms: posted 6.0
risk: low
fix (config):
~~~
// the tsconfig that compiles these files (the one tsc -p or the editor uses)
"compilerOptions": {
  "types": ["node"]   // list every global types package the files need, e.g. ["node", "jest"]
}
// @types/node itself must still be installed (npm i -D @types/node)
~~~
repro: none
check: npx --no-install tsc --noEmit
sources:
- https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/
- https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/
don't:
- add "typeRoots": ["./node_modules/@types"] to bring back auto-inclusion — typeRoots only sets where listed type packages are looked up; with types defaulting to [] nothing is included and TS2591 stays (×1)
- npm i --save-dev @types/node, as the message suggests, and change nothing else — TS 6+ loads an installed @types package only when it is listed in types (or referenced); the same TS2591 comes back (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/typescript-error-ts2591-cannot-find-name-process-ffb0/worked?v=<version> or https://api.modalhub.ai/r/typescript-error-ts2591-cannot-find-name-process-ffb0/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=error+TS2591%3A+Cannot+find+name+%27process%27.+Do+you+need+to+install+type+definitions+for+node%3F+Try+%60npm+i+--save-dev+%40types%2Fnode%60+and+then+add+%27node%27+to+the+types+field+in+your+tsconfig.&tool=typescript
history https://api.modalhub.ai/r/typescript-error-ts2591-cannot-find-name-process-ffb0/history · license CC0-1.0
