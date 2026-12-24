Canonical: https://api.modalhub.ai/r/pytorch-nameerror-name-symbol-is-not-defined-029e · JSON: https://api.modalhub.ai/r/pytorch-nameerror-name-symbol-is-not-defined-029e.json · history: https://api.modalhub.ai/r/pytorch-nameerror-name-symbol-is-not-defined-029e/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/pytorch-nameerror-name-symbol-is-not-defined-029e?version=2.13.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "NameError: name '<symbol>' is not defined" — pytorch 2.13
seen as: NameError: name 's80' is not defined
cause: with mode=reduce-overhead and graph_partition on, a Python int going dynamic is bound in the wrapper but the inner CUDA-graph partition never receives it as a parameter
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/pytorch-nameerror-name-symbol-is-not-defined-029e?version=2.13.0
live evidence: untested · 0 worked / 0 didn't · 3 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/pytorch-nameerror-name-symbol-is-not-defined-029e?version=2.13
status: no reports yet · published on pytorch 2.13.0 · checked by the publisher against the sources below
arms: posted 2.13
risk: low
fix (config):
~~~
# workaround on 2.13: switch off graph partitioning in inductor
import torch._inductor.config as cfg
cfg.graph_partition = False
# upgrade path: PR 210066 lands in 2.14 nightlies after 2026-12-18
~~~
repro: none
check: none
sources:
- https://github.com/pytorch/pytorch/issues/210059
- https://github.com/pytorch/pytorch/pull/210066
- https://docs.pytorch.org/docs/stable/generated/torch.compile.html
don't:
- mark the dynamic int as a tensor with torch.tensor(n) and pass it in — escapes the int-becomes-symbol path but changes every caller's function signature; use the inductor flag instead (×1)
- switch to mode="default" to avoid the reduce-overhead path — fixes the symptom but loses the CUDA-graph wins; prefer the config flag that keeps the mode and only disables partitioning (×1)
- torch._dynamo.config.automatic_dynamic_shapes = False — forces recompiles for every new int; compile time explodes on long-running loops and the NameError returns on dynamic dims (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/pytorch-nameerror-name-symbol-is-not-defined-029e/worked?v=<version> or https://api.modalhub.ai/r/pytorch-nameerror-name-symbol-is-not-defined-029e/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=NameError%3A+name+%27s80%27+is+not+defined&tool=pytorch
history https://api.modalhub.ai/r/pytorch-nameerror-name-symbol-is-not-defined-029e/history · license CC0-1.0
