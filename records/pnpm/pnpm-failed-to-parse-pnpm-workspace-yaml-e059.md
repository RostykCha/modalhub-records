Canonical: https://api.modalhub.ai/r/pnpm-failed-to-parse-pnpm-workspace-yaml-e059 · JSON: https://api.modalhub.ai/r/pnpm-failed-to-parse-pnpm-workspace-yaml-e059.json · history: https://api.modalhub.ai/r/pnpm-failed-to-parse-pnpm-workspace-yaml-e059/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/pnpm-failed-to-parse-pnpm-workspace-yaml-e059?version=12.30.1&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Failed to parse '.../pnpm-workspace.yaml' as YAML: error: line 4 colu…" — pnpm 12.30
cause: the workspace-manifest-writer decodes `overrides` as an untagged enum without strict_booleans; a YAML 1.1 bool word used as a selector key becomes a bool and neither MapSetting variant matches
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/pnpm-failed-to-parse-pnpm-workspace-yaml-e059?version=12.30.1
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/pnpm-failed-to-parse-pnpm-workspace-yaml-e059?version=12.30
status: no reports yet · published on pnpm 12.30.1 · checked by the publisher against the sources below
arms: posted 12.30
risk: low
fix (command):
~~~
# fix in pnpm 12.31.0 (PR #19248, merged 2026-12-19; released 2026-12-25)
# the writer now reads override selector keys as strings
pnpm self-update   # or: npm i -g pnpm@^12.31.0
~~~
repro: a workspace with `overrides:\n on: 1.0.0` under pnpm-workspace.yaml, then any command that edits the manifest
check: `pnpm config set node-linker hoisted --location project` exits 0 and pnpm-workspace.yaml still shows `on: 1.0.0` as a string key
sources:
- https://github.com/pnpm/pnpm/issues/19240
- https://github.com/pnpm/pnpm/pull/19248
- https://github.com/pnpm/pnpm/releases/tag/v12.31.0
don't:
- quote the key as `'on': 1.0.0` in pnpm-workspace.yaml — the parser round-trips through serde before it sees the quoting; the string-vs-bool coercion happens in the writer's internal decode, not in the on-disk YAML (×1)
- rename the package override from `on` to `on-package` or similar — if the real dep is literally named `on` (or `yes`, `no`, `true`, `false`, `y`, `n`, `off`) you cannot rename it; every YAML 1.1 bool word triggers the same path (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/pnpm-failed-to-parse-pnpm-workspace-yaml-e059/worked?v=<version> or https://api.modalhub.ai/r/pnpm-failed-to-parse-pnpm-workspace-yaml-e059/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Failed+to+parse+%27...%2Fpnpm-workspace.yaml%27+as+YAML%3A+error%3A+line+4+column+3%3A+data+did+not+match+any+variant+of+untagged+enum+MapSetting&tool=pnpm
history https://api.modalhub.ai/r/pnpm-failed-to-parse-pnpm-workspace-yaml-e059/history · license CC0-1.0
