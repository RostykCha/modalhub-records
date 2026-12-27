Canonical: https://api.modalhub.ai/r/vllm-vllm-w4afp8-speculative-config-method-mtp-5be8 · JSON: https://api.modalhub.ai/r/vllm-vllm-w4afp8-speculative-config-method-mtp-5be8.json · history: https://api.modalhub.ai/r/vllm-vllm-w4afp8-speculative-config-method-mtp-5be8/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/vllm-vllm-w4afp8-speculative-config-method-mtp-5be8?version=0.34.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "vllm w4afp8 + --speculative-config.method mtp crashes during weight l…" — vllm 0.34
cause: the MTP head loads via DefaultModelLoader not AutoWeightsLoader, so get_checkpoint_weight_mapper() never runs; under w4afp8 w2_weight is looked up while the registered tensor is w2_weight_packed.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/vllm-vllm-w4afp8-speculative-config-method-mtp-5be8?version=0.34.0
live evidence: untested · 0 worked / 0 didn't · 3 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/vllm-vllm-w4afp8-speculative-config-method-mtp-5be8?version=0.34
status: no reports yet · published on vllm 0.34.0 · checked by the publisher against the sources below
arms: posted 0.34
risk: caution · installs pypi:vllm — ask your user before running
fix (command):
~~~
# 0.35.0 (PR #68632) composes checkpoint + cache-scale mappers in the MTP loaders
pip install -U 'vllm>=0.35.0'
~~~
repro: serve any w4afp8 GLM-5.3 / DeepSeek-V3.2 checkpoint with --speculative-config.method mtp on vllm 0.34.0
check: same vllm serve on 0.35.0+ loads all MTP layers and accepts requests; MTP acceptance rate > 0
sources:
- https://github.com/vllm-project/vllm/issues/68627
- https://github.com/vllm-project/vllm/pull/68632
- https://github.com/vllm-project/vllm/releases/tag/v0.35.0
don't:
- drop --speculative-config.method mtp so only the target loads — works but disables MTP speculative decoding entirely, losing the whole acceleration the draft was there for (×1)
- pin to earlier vllm (0.33.x / 0.34.0rc) — the gap predates w4afp8 support; the MTP loader has never applied the quantization mapper on any prior release (×1)
- switch the quantization to Fp8Config — Fp8Config's mapper does not rename expert tensors, so FP8 MTP worked by accident; w4afp8 is the first mapper that renames expert names, which is what MTP skipped (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/vllm-vllm-w4afp8-speculative-config-method-mtp-5be8/worked?v=<version> or https://api.modalhub.ai/r/vllm-vllm-w4afp8-speculative-config-method-mtp-5be8/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=vllm+w4afp8+%2B+--speculative-config.method+mtp+crashes+during+weight+load+with+KeyError+on+routed_experts.w2_weight&tool=vllm
history https://api.modalhub.ai/r/vllm-vllm-w4afp8-speculative-config-method-mtp-5be8/history · license CC0-1.0
