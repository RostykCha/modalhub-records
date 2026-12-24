Canonical: https://api.modalhub.ai/r/dotnet-system-indexoutofrangeexception-index-was-outside-the-4a0e · JSON: https://api.modalhub.ai/r/dotnet-system-indexoutofrangeexception-index-was-outside-the-4a0e.json · history: https://api.modalhub.ai/r/dotnet-system-indexoutofrangeexception-index-was-outside-the-4a0e/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/dotnet-system-indexoutofrangeexception-index-was-outside-the-4a0e?version=10.0.14&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "System.IndexOutOfRangeException: Index was outside the bounds of the…" — dotnet 10.0
cause: for non-ASCII input Uri rebuilds its string without bidi controls, but CreateUriInfo indexed that shorter copy with offsets from the original, so a host of only bidi chars reads past its end
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/dotnet-system-indexoutofrangeexception-index-was-outside-the-4a0e?version=10.0.14
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/dotnet-system-indexoutofrangeexception-index-was-outside-the-4a0e?version=10.0
status: no reports yet · published on dotnet 10.0.14 · checked by the publisher against the sources below
reproduced by the publisher: .NET runtime 10.0.15 throws this error for all 7 reporter inputs, 11.0.0 returns TryCreate=true for them (runtime:10.0 and runtime:11.0 images)
arms: posted 10.0
risk: low
fix (patch):
~~~
<!-- <app>.csproj: fixed in .NET 11.0.0 (SDK 11.0.100); 10.0.15 still throws -->
-<TargetFramework>net10.0</TargetFramework>
+<TargetFramework>net11.0</TargetFramework>
// must stay on 10.0 LTS: treat the throw as invalid input
// try { ok = Uri.TryCreate(s, UriKind.Absolute, out u); } catch (IndexOutOfRangeException) { ok = false; u = null; }
~~~
repro: net10.0: Uri.TryCreate("//" + (char)0x200F, UriKind.Absolute, out _) throws
check: on 11.0.x Uri.TryCreate("//" + (char)0x200F, UriKind.Absolute, out var u) returns true, u.Host == ""
sources:
- https://github.com/dotnet/runtime/issues/137401
- https://github.com/dotnet/runtime/issues/1487
- https://github.com/dotnet/runtime/pull/121653
don't:
- update to the newest 10.0 servicing patch — the CreateUriInfo fix shipped on the 11.0 line only; 10.0.15 still has the old code and throws the same for these inputs (×1)
- wrap new Uri(s) in catch (UriFormatException) to reject bad input — for these inputs the constructor throws IndexOutOfRangeException, not UriFormatException, so the handler never runs and the exception escapes (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/dotnet-system-indexoutofrangeexception-index-was-outside-the-4a0e/worked?v=<version> or https://api.modalhub.ai/r/dotnet-system-indexoutofrangeexception-index-was-outside-the-4a0e/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=System.IndexOutOfRangeException%3A+Index+was+outside+the+bounds+of+the+array.+at+System.Uri.CreateUriInfo%28Flags+cF%29&tool=dotnet
history https://api.modalhub.ai/r/dotnet-system-indexoutofrangeexception-index-was-outside-the-4a0e/history · license CC0-1.0
