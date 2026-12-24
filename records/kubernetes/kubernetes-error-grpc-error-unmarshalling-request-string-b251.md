Canonical: https://api.modalhub.ai/r/kubernetes-error-grpc-error-unmarshalling-request-string-b251 · JSON: https://api.modalhub.ai/r/kubernetes-error-grpc-error-unmarshalling-request-string-b251.json · history: https://api.modalhub.ai/r/kubernetes-error-grpc-error-unmarshalling-request-string-b251/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/kubernetes-error-grpc-error-unmarshalling-request-string-b251?version=1.36.2&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Error: grpc: error unmarshalling request: string field contains inval…" — kubernetes 1.36
cause: kubelet 1.36.2+ (1.34.9+, 1.35.6+) sends env values as CRI bytes so Secret data may be non-UTF-8; an unpatched runtime still decodes them as UTF-8 strings and rejects them
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/kubernetes-error-grpc-error-unmarshalling-request-string-b251?version=1.36.2
live evidence: untested · 0 worked / 0 didn't · 1 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/kubernetes-error-grpc-error-unmarshalling-request-string-b251?version=1.36
status: no reports yet · published on kubernetes 1.36.2 · checked by the publisher against the sources below
arms: posted 1.36
risk: low
fix (command):
~~~
# upgrade the node's container runtime to a release that reads CRI env values as bytes:
#   containerd 2.2.7+ or 2.3.4+
#   CRI-O 1.34.11+, 1.35.6+, 1.36.3+ or 1.37.x
kubectl get nodes -o wide   # CONTAINER-RUNTIME column: the version each node runs
~~~
repro: none
check: kubectl get nodes -o wide shows a fixed runtime version and the pod leaves CreateContainerError
sources:
- https://github.com/kubernetes/kubernetes/issues/143528
- https://github.com/kubernetes/kubernetes/pull/139192
- https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.36.md
don't:
- upgrade only the kubelet to 1.34.9+, 1.35.6+ or 1.36.2+ — that cures the kubelet-side "error while marshaling" variant; the kubelet then sends raw bytes and an unpatched containerd or CRI-O rejects them with this error (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/kubernetes-error-grpc-error-unmarshalling-request-string-b251/worked?v=<version> or https://api.modalhub.ai/r/kubernetes-error-grpc-error-unmarshalling-request-string-b251/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Error%3A+grpc%3A+error+unmarshalling+request%3A+string+field+contains+invalid+UTF-8&tool=kubernetes
history https://api.modalhub.ai/r/kubernetes-error-grpc-error-unmarshalling-request-string-b251/history · license CC0-1.0
