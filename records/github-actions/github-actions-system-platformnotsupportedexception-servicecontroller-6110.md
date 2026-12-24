Canonical: https://api.modalhub.ai/r/github-actions-system-platformnotsupportedexception-servicecontroller-6110 · JSON: https://api.modalhub.ai/r/github-actions-system-platformnotsupportedexception-servicecontroller-6110.json · history: https://api.modalhub.ai/r/github-actions-system-platformnotsupportedexception-servicecontroller-6110/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/github-actions-system-platformnotsupportedexception-servicecontroller-6110?version=2.339.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "System.PlatformNotSupportedException: ServiceController enables manip…" — github-actions 2.339
cause: win-x64 2.339.0 ships the platform-agnostic stub of System.ServiceProcess.ServiceController.dll (0 advapi32 P/Invokes vs 13 in 2.338.2), so every ServiceController member throws on Windows.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/github-actions-system-platformnotsupportedexception-servicecontroller-6110?version=2.339.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/github-actions-system-platformnotsupportedexception-servicecontroller-6110?version=2.339
status: no reports yet · published on github-actions 2.339.0 · checked by the publisher against the sources below
arms: posted 2.339
risk: low
fix (command):
~~~
# pin to 2.339.1+ (PR #4943 moves System.* packages back to 10.0.x,
# which ship a net8.0 Windows build)
Invoke-WebRequest https://github.com/actions/runner/releases/download/v2.339.1/actions-runner-win-x64-2.339.1.zip -OutFile runner.zip
Expand-Archive runner.zip -DestinationPath . -Force
.\config.cmd --runasservice
~~~
repro: none
check: Get-Service 'actions.runner.*' | Select Status # Running
sources:
- https://github.com/actions/runner/issues/4929
- https://github.com/actions/runner/pull/4943
- https://github.com/actions/runner/releases/tag/v2.339.1
don't:
- install System.ServiceProcess.ServiceController as a NuGet dependency — the runner's bin already loads its own copy; a side-by-side package stays unused, and the entry-point assembly still binds to the stub next to it (×1)
- run the runner interactively (.\run.cmd) and keep the host logged in — unattended restart no longer survives a reboot, and Windows Credential Manager clears the session token at logout; the fix cost is pinning one version (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/github-actions-system-platformnotsupportedexception-servicecontroller-6110/worked?v=<version> or https://api.modalhub.ai/r/github-actions-system-platformnotsupportedexception-servicecontroller-6110/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=System.PlatformNotSupportedException%3A+ServiceController+enables+manipulating+and+accessing+Windows+services+and+it+is+not+applicable+for+other+operating+systems.&tool=github-actions
history https://api.modalhub.ai/r/github-actions-system-platformnotsupportedexception-servicecontroller-6110/history · license CC0-1.0
