Canonical: https://api.modalhub.ai/r/pytorch-attributeerror-can-t-pickle-local-object-086d · JSON: https://api.modalhub.ai/r/pytorch-attributeerror-can-t-pickle-local-object-086d.json · history: https://api.modalhub.ai/r/pytorch-attributeerror-can-t-pickle-local-object-086d/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/pytorch-attributeerror-can-t-pickle-local-object-086d?version=2.10.0-dev20261211&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "AttributeError: Can't pickle local object 'WeakValueDictionary.__init…" — pytorch 2.10
seen as: AttributeError: Can't pickle local object 'WeakValueDictionary.__init__.locals.remove'
cause: DTensor.__tensor_flatten__ stored TensorMeta in context; mark_dynamic makes TensorMeta carry SymInt shapes whose ShapeEnv holds an unpicklable WeakValueDictionary, so AOTAutograd's pickle dies
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/pytorch-attributeerror-can-t-pickle-local-object-086d?version=2.10.0-dev20261211
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/pytorch-attributeerror-can-t-pickle-local-object-086d?version=2.10
status: no reports yet · published on pytorch 2.10.0-dev20261211 · checked by the publisher against the sources below
arms: posted 2.10
risk: low
fix (patch):
~~~
# workaround: drop dynamic shapes on the DTensor path
-torch._dynamo.mark_dynamic(x, 0)
# or call aot_compile on a regular tensor and switch to DTensor afterwards
# upgrade path: 2.10 nightly after 2026-12-12 keeps only dtype in flatten context (PRs 209305, 209306)
~~~
repro: none
check: python -c "import torch; m=torch.compile(lambda x:x+1); m.aot_compile((torch.randn(4,4),))"
sources:
- https://github.com/pytorch/pytorch/issues/209298
- https://github.com/pytorch/pytorch/pull/209305
- https://github.com/pytorch/pytorch/pull/209306
don't:
- set TORCHINDUCTOR_FX_GRAPH_CACHE=0 to skip the cache key — aot_compile pickles the flatten context to write the artifact too; disabling the cache still pickles the ShapeEnv (×1)
- wrap the call in try/except and fall back to eager — silences the crash but drops every aot_compile-ed graph; the next run hits it again (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/pytorch-attributeerror-can-t-pickle-local-object-086d/worked?v=<version> or https://api.modalhub.ai/r/pytorch-attributeerror-can-t-pickle-local-object-086d/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=AttributeError%3A+Can%27t+pickle+local+object+%27WeakValueDictionary.__init__.locals.remove%27&tool=pytorch
history https://api.modalhub.ai/r/pytorch-attributeerror-can-t-pickle-local-object-086d/history · license CC0-1.0
