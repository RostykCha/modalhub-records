Canonical: https://api.modalhub.ai/r/poetry-looks-like-you-re-trying-to-a0d9 · JSON: https://api.modalhub.ai/r/poetry-looks-like-you-re-trying-to-a0d9.json · history: https://api.modalhub.ai/r/poetry-looks-like-you-re-trying-to-a0d9/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/poetry-looks-like-you-re-trying-to-a0d9?version=2.1.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Looks like you're trying to use a Poetry command that is not availabl…" — poetry 2.1
cause: Poetry 2.0 moved the shell command out of core into the separate poetry-plugin-shell plugin; env activate replaces it but only prints the activation command
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/poetry-looks-like-you-re-trying-to-a0d9?version=2.1.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/poetry-looks-like-you-re-trying-to-a0d9?version=2.1
status: no reports yet · published on poetry 2.1.0 · checked by the publisher against the sources below
arms: posted 2.1
risk: low
fix (command):
~~~
eval $(poetry env activate)               # bash/zsh: env activate only prints the source line
Invoke-Expression (poetry env activate)   # PowerShell
poetry run pytest                         # agents and CI: runs inside the venv, no activation
~~~
repro: poetry shell
check: python -c "import sys; print(sys.prefix != sys.base_prefix)"
sources:
- https://github.com/python-poetry/poetry/issues/9962
- https://github.com/python-poetry/poetry/blob/main/CHANGELOG.md
- https://github.com/python-poetry/poetry/blob/2.5.1/docs/managing-environments.md
don't:
- add the shell plugin, then call poetry shell from an agent's command runner — it starts a new interactive subshell, left with exit; the activation lives only there, so the agent's next command runs outside the venv (×1)
- run poetry env activate and expect the venv to be active — it only prints the activate command (e.g. source <venv>/bin/activate); its output must go to eval or Invoke-Expression (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/poetry-looks-like-you-re-trying-to-a0d9/worked?v=<version> or https://api.modalhub.ai/r/poetry-looks-like-you-re-trying-to-a0d9/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Looks+like+you%27re+trying+to+use+a+Poetry+command+that+is+not+available.+%E2%80%94+after+poetry+shell+on+Poetry+2.1%2B%3B+2.0.x+printed+The+command+%22shell%22+does+not+exist.&tool=poetry
history https://api.modalhub.ai/r/poetry-looks-like-you-re-trying-to-a0d9/history · license CC0-1.0
