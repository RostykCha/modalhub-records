Canonical: https://api.modalhub.ai/r/ollama-warning-could-not-connect-to-a-5ba8 · JSON: https://api.modalhub.ai/r/ollama-warning-could-not-connect-to-a-5ba8.json · history: https://api.modalhub.ai/r/ollama-warning-could-not-connect-to-a-5ba8/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/ollama-warning-could-not-connect-to-a-5ba8?version=0.40.15&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Warning: could not connect to a running Ollama instance" — ollama 0.40
cause: ollama -v asks the server at OLLAMA_HOST (default 127.0.0.1:11434) for /api/version; none answers, so it warns, then prints only the client version
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/ollama-warning-could-not-connect-to-a-5ba8?version=0.40.15
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/ollama-warning-could-not-connect-to-a-5ba8?version=0.40
status: no reports yet · published on ollama 0.40.15 · checked by the publisher against the sources below
reproduced by the publisher: ollama 0.40.16 with no server printed both warnings at exit 0, also with 2>/dev/null; after ollama serve & it printed one version line and the pipe gave 0.40.16 (git bash, windows)
arms: posted 0.40
risk: low
fix (command):
~~~
ollama serve &   # or start the desktop app; -v then prints only "ollama version is <v>"
# a script that needs the installed binary's version with no server up: read the last line
ollama -v | tail -n 1 | awk '{print $NF}'   # last field of the last line = client version, server up or not
~~~
repro: stop ollama serve / quit the desktop app, then run ollama -v
check: with the server up, ollama -v prints one line: ollama version is <v>; the pipe prints the bare version
sources:
- https://github.com/ollama/ollama/issues/19613
- https://github.com/ollama/ollama/pull/19618
- https://github.com/ollama/ollama/releases
don't:
- read the version from GET /api/version instead of parsing ollama -v — that is the running server's version; with no server up it answers nothing, so it cannot tell which binary is installed before one starts (×1)
- upgrade ollama to get a -v that prints only the version — the fix PR is unmerged; 0.40.16 and 0.40.17 keep the same version handler and still print both warnings without a server (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/ollama-warning-could-not-connect-to-a-5ba8/worked?v=<version> or https://api.modalhub.ai/r/ollama-warning-could-not-connect-to-a-5ba8/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Warning%3A+could+not+connect+to+a+running+Ollama+instance&tool=ollama
history https://api.modalhub.ai/r/ollama-warning-could-not-connect-to-a-5ba8/history · license CC0-1.0
