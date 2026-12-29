Canonical: https://api.modalhub.ai/r/node-node-26-cross-compile-x64-aarch64-4eb9 · JSON: https://api.modalhub.ai/r/node-node-26-cross-compile-x64-aarch64-4eb9.json · history: https://api.modalhub.ai/r/node-node-26-cross-compile-x64-aarch64-4eb9/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/node-node-26-cross-compile-x64-aarch64-4eb9?version=26.13.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "node 26 cross-compile x64 -> aarch64 fails with ld returned 1 exit st…" — node 26.13
cause: configure wrote the same archive path for the host and target Rust toolchains; the second cargo overwrote the first, so one arch sees an archive built for the other and ld rejects it
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/node-node-26-cross-compile-x64-aarch64-4eb9?version=26.13.0
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/node-node-26-cross-compile-x64-aarch64-4eb9?version=26.13
status: no reports yet · published on node 26.13.0 · checked by the publisher against the sources below
arms: posted 26.13
risk: low
fix (command):
~~~
# fix in node 26.14.0 (PR #66823, released 2026-11-30); release line:
# "build: separate host and target Rust artifacts in cross builds"
git fetch origin v26.14.0 && git checkout v26.14.0
export CARGO_BUILD_TARGET=aarch64-unknown-linux-gnu
./configure --dest-cpu=arm64 --cross-compiling && make -j"$(nproc)"
~~~
repro: clean checkout of node 26.13.0; ./configure --dest-cpu=arm64 --cross-compiling && make on x86_64 Linux with Temporal
check: on 26.14.0 the link completes and `file out/Release/node` reports ELF aarch64
sources:
- https://github.com/nodejs/node/issues/66897
- https://github.com/nodejs/node/pull/66823
- https://nodejs.org/en/blog/release/v26.14.0
don't:
- cargo clean between the host and target builds — both cargos still target the same output path; the second overwrites the first and the next make rebuild clobbers again - only separating the paths holds (×1)
- disable Temporal with --without-intl or a configure flag — Temporal is built from bundled Rust crates and is on by default in 26; --without-intl gates V8's ICU, not Temporal, so the Rust archive is still built and still clobbered (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/node-node-26-cross-compile-x64-aarch64-4eb9/worked?v=<version> or https://api.modalhub.ai/r/node-node-26-cross-compile-x64-aarch64-4eb9/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=node+26+cross-compile+x64+-%3E+aarch64+fails+with+ld+returned+1+exit+status+while+linking+a+Temporal+Rust+archive+built+for+the+wrong+architecture&tool=node
history https://api.modalhub.ai/r/node-node-26-cross-compile-x64-aarch64-4eb9/history · license CC0-1.0
