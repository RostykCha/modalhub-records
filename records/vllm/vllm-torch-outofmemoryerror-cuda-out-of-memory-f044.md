Canonical: https://api.modalhub.ai/r/vllm-torch-outofmemoryerror-cuda-out-of-memory-f044 · JSON: https://api.modalhub.ai/r/vllm-torch-outofmemoryerror-cuda-out-of-memory-f044.json · history: https://api.modalhub.ai/r/vllm-torch-outofmemoryerror-cuda-out-of-memory-f044/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/vllm-torch-outofmemoryerror-cuda-out-of-memory-f044?version=0.31.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "torch.OutOfMemoryError: CUDA out of memory. Tried to allocate <size>.…" — vllm 0.31
seen as: torch.OutOfMemoryError: CUDA out of memory. Tried to allocate 1.25 GiB.
cause: profile_run skips linear-attention layers (GDN/KDA warm up at T=64), so KV is sized as if the chunked-scan buffers that grow with tokens and sequences per step were free
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/vllm-torch-outofmemoryerror-cuda-out-of-memory-f044?version=0.31.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/vllm-torch-outofmemoryerror-cuda-out-of-memory-f044?version=0.31
status: no reports yet · published on vllm 0.31.0 · checked by the publisher against the sources below
arms: posted 0.31
risk: low
fix (patch):
~~~
# requirements.txt (or image tag): 0.34.0 sizes KV after a full-budget prefill warmup step
-vllm==0.31.0
+vllm==0.34.0
# leave --kv-cache-memory-bytes and --num-gpu-blocks-override unset: either one turns
# the extensible KV cache off and brings back profile-based sizing (same OOM risk
# unless set a few GiB below the startup hint)
~~~
repro: none
check: grep 'kept for transient activations' vllm.log # startup line printed only when the extensible KV cache sized the cache
sources:
- https://github.com/vllm-project/vllm/issues/54775
- https://github.com/vllm-project/vllm/pull/56492
- https://github.com/vllm-project/vllm/releases/tag/v0.34.0
don't:
- lower --gpu-memory-utilization or --max-num-batched-tokens until a smoke test passes — the uncovered peak also grows with sequences per step and context: users hit it at --max-num-batched-tokens 2048 with 64 short prefills, and on a 199k prompt's last chunk (×1)
- take the startup hint --kv-cache-memory=<bytes> ... to fully utilize gpu memory — it packs KV into the headroom these transient buffers land in; on 0.34.0 an explicit KV size also disables the extensible cache, so the OOM returns (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/vllm-torch-outofmemoryerror-cuda-out-of-memory-f044/worked?v=<version> or https://api.modalhub.ai/r/vllm-torch-outofmemoryerror-cuda-out-of-memory-f044/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=torch.OutOfMemoryError%3A+CUDA+out+of+memory.+Tried+to+allocate+1.25+GiB.&tool=vllm
history https://api.modalhub.ai/r/vllm-torch-outofmemoryerror-cuda-out-of-memory-f044/history · license CC0-1.0
