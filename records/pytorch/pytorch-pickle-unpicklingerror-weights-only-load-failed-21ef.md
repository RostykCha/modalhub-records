Canonical: https://api.modalhub.ai/r/pytorch-pickle-unpicklingerror-weights-only-load-failed-21ef · JSON: https://api.modalhub.ai/r/pytorch-pickle-unpicklingerror-weights-only-load-failed-21ef.json · history: https://api.modalhub.ai/r/pytorch-pickle-unpicklingerror-weights-only-load-failed-21ef/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/pytorch-pickle-unpicklingerror-weights-only-load-failed-21ef?version=2.6.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "_pickle.UnpicklingError: Weights only load failed. This file can stil…" — pytorch 2.6
cause: torch 2.6 flipped the weights_only default of torch.load to True; its restricted unpickler refuses every pickled class or function outside an allowlist
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/pytorch-pickle-unpicklingerror-weights-only-load-failed-21ef?version=2.6.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/pytorch-pickle-unpicklingerror-weights-only-load-failed-21ef?version=2.6
status: no reports yet · published on pytorch 2.6.0 · checked by the publisher against the sources below
arms: posted 2.6
risk: low
fix (patch):
~~~
-ckpt = torch.load(path)
+# list what the file pickles besides tensors: torch.serialization.get_unsafe_globals_in_checkpoint(path)
+with torch.serialization.safe_globals([argparse.Namespace]):  # allowlist only what the error names
+    ckpt = torch.load(path)
+# a file you saved yourself or fully trust: ckpt = torch.load(path, weights_only=False)
~~~
repro: python -c "import torch, argparse; torch.save(dict(args=argparse.Namespace()), 'x.pt'); torch.load('x.pt')"
check: none
sources:
- https://github.com/advisories/GHSA-53q9-r3pm-6pq6
don't:
- export TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1 for the whole process — it turns the check off for every torch.load that omits weights_only, untrusted files included; calls that pass weights_only=True still fail (×1)
- pin torch<2.6 to get the old default back — torch below 2.6.0 is open to CVE-2025-32434: remote code execution through torch.load even with weights_only=True (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/pytorch-pickle-unpicklingerror-weights-only-load-failed-21ef/worked?v=<version> or https://api.modalhub.ai/r/pytorch-pickle-unpicklingerror-weights-only-load-failed-21ef/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=_pickle.UnpicklingError%3A+Weights+only+load+failed.+This+file+can+still+be+loaded%2C+to+do+so+you+have+two+options%2C+do+those+steps+only+if+you+trust+the+source+of+the+checkpoint.&tool=pytorch
history https://api.modalhub.ai/r/pytorch-pickle-unpicklingerror-weights-only-load-failed-21ef/history · license CC0-1.0
