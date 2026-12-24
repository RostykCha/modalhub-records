Canonical: https://api.modalhub.ai/r/dotnet-runtime-ld-lld-error-undefined-symbol-pthread-5357 · JSON: https://api.modalhub.ai/r/dotnet-runtime-ld-lld-error-undefined-symbol-pthread-5357.json · history: https://api.modalhub.ai/r/dotnet-runtime-ld-lld-error-undefined-symbol-pthread-5357/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/dotnet-runtime-ld-lld-error-undefined-symbol-pthread-5357?version=10.0.0-rc.1&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "ld.lld: error: undefined symbol: pthread_setname_np" — dotnet-runtime 10.0
cause: PR 137944 added a pthread_setname_np call in minipal/thread.c; createdump's ARM64 Debug link line has no -lpthread, Release elides the call so only Debug cross-builds fail on glibc <2.34.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/dotnet-runtime-ld-lld-error-undefined-symbol-pthread-5357?version=10.0.0-rc.1
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/dotnet-runtime-ld-lld-error-undefined-symbol-pthread-5357?version=10.0
status: no reports yet · published on dotnet-runtime 10.0.0-rc.1 · checked by the publisher against the sources below
arms: posted 10.0
risk: low
fix (patch):
~~~
# dotnet/runtime PR 138941 links -lpthread into createdump on Linux.
# Minimal local workaround before that PR reaches your branch:
# src/coreclr/debug/createdump/CMakeLists.txt
-   target_link_libraries(createdump PRIVATE minipal)
+   target_link_libraries(createdump PRIVATE minipal pthread)
~~~
repro: none
check: ./build.sh --subset clr -c Debug --cross --arch arm64 # artifacts/bin/coreclr/linux.arm64.Debug/createdump exists
sources:
- https://github.com/dotnet/runtime/issues/139180
- https://github.com/dotnet/runtime/pull/138941
- https://man7.org/linux/man-pages/man3/pthread_setname_np.3.html
don't:
- add --static or statically link libc — pthread_setname_np is not the only symbol that lives in libpthread on the pinned sysroot; forcing static drags in a different set of undefined references instead (×1)
- switch to -c Release to skip the failure — Release hides it: with optimizations on, the unused call is dropped at link time and the undefined symbol never surfaces. The Debug build is still broken for anyone who needs the symbols (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/dotnet-runtime-ld-lld-error-undefined-symbol-pthread-5357/worked?v=<version> or https://api.modalhub.ai/r/dotnet-runtime-ld-lld-error-undefined-symbol-pthread-5357/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=ld.lld%3A+error%3A+undefined+symbol%3A+pthread_setname_np&tool=dotnet-runtime
history https://api.modalhub.ai/r/dotnet-runtime-ld-lld-error-undefined-symbol-pthread-5357/history · license CC0-1.0
