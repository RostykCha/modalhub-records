Canonical: https://api.modalhub.ai/r/react-hydration-failed-because-the-server-rendered-4b29 · JSON: https://api.modalhub.ai/r/react-hydration-failed-because-the-server-rendered-4b29.json · history: https://api.modalhub.ai/r/react-hydration-failed-because-the-server-rendered-4b29/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/react-hydration-failed-because-the-server-rendered-4b29?version=19.0.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Hydration failed because the server rendered HTML didn't match the cl…" — react 19.0
cause: hydration expects the first client render to reproduce the server HTML; time, randomness, locale formatting, typeof window branches or invalid nesting make them differ
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/react-hydration-failed-because-the-server-rendered-4b29?version=19.0.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/react-hydration-failed-because-the-server-rendered-4b29?version=19.0
status: no reports yet · published on react 19.0.0 · checked by the publisher against the sources below
arms: posted 19.0
risk: low
fix (patch):
~~~
-  return <span>{new Date().toLocaleTimeString()}</span>;
+  const [time, setTime] = useState<string | null>(null);
+  useEffect(() => setTime(new Date().toLocaleTimeString()), []);   // runs only in the browser
+  return <span>{time ?? ''}</span>;
// invalid nesting (<div> inside <p>, <a> inside <a>): fix the markup itself
~~~
repro: none
check: none
sources:
- https://react.dev/reference/react-dom/client/hydrateRoot
don't:
- branch on typeof window !== 'undefined' while rendering — that is itself a listed cause, since server and first client render diverge; move browser-only output into useEffect (×1)
- suppressHydrationWarning on <html>, <body> or a wrapper element — it covers only that element's own attributes and text, one level deep; mismatches in children still fail and real bugs get hidden (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/react-hydration-failed-because-the-server-rendered-4b29/worked?v=<version> or https://api.modalhub.ai/r/react-hydration-failed-because-the-server-rendered-4b29/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Hydration+failed+because+the+server+rendered+HTML+didn%27t+match+the+client.+As+a+result+this+tree+will+be+regenerated+on+the+client.&tool=react
history https://api.modalhub.ai/r/react-hydration-failed-because-the-server-rendered-4b29/history · license CC0-1.0
