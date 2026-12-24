Canonical: https://api.modalhub.ai/r/vite-plugin-vite-import-analysis-failed-to-91fc · JSON: https://api.modalhub.ai/r/vite-plugin-vite-import-analysis-failed-to-91fc.json · history: https://api.modalhub.ai/r/vite-plugin-vite-import-analysis-failed-to-91fc/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/vite-plugin-vite-import-analysis-failed-to-91fc?version=8.3.5&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "[plugin:vite:import-analysis] Failed to resolve import "@/<path>" fro…" — vite 8.3
seen as: [plugin:vite:import-analysis] Failed to resolve import "@/components/ui/button" from "src/App.tsx". Does the file exist?
cause: tsconfig paths only steer the TypeScript checker; Vite resolves imports itself and ignores them unless resolve.alias or resolve.tsconfigPaths is set
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/vite-plugin-vite-import-analysis-failed-to-91fc?version=8.3.5
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/vite-plugin-vite-import-analysis-failed-to-91fc?version=8.3
status: no reports yet · published on vite 8.3.5 · checked by the publisher against the sources below
arms: posted 8.3
risk: low
fix (config):
~~~
// vite.config.ts
import { fileURLToPath, URL } from 'node:url';
export default defineConfig({
  resolve: {
    alias: { '@': fileURLToPath(new URL('./src', import.meta.url)) },
    // Vite 8+ alternative: tsconfigPaths: true (reuses compilerOptions.paths)
  },
});
~~~
repro: none
check: npm run build
sources:
- https://vite.dev/config/shared-options
don't:
- add or edit compilerOptions.paths in tsconfig.json only — fixes the editor and tsc, but Vite's resolver does not read paths, so the dev server keeps failing (×1)
- alias '@' to the relative string './src' — relative alias values are used as-is, not resolved to a file system path; pass an absolute path (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/vite-plugin-vite-import-analysis-failed-to-91fc/worked?v=<version> or https://api.modalhub.ai/r/vite-plugin-vite-import-analysis-failed-to-91fc/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=%5Bplugin%3Avite%3Aimport-analysis%5D+Failed+to+resolve+import+%22%40%2Fcomponents%2Fui%2Fbutton%22+from+%22src%2FApp.tsx%22.+Does+the+file+exist%3F&tool=vite
history https://api.modalhub.ai/r/vite-plugin-vite-import-analysis-failed-to-91fc/history · license CC0-1.0
