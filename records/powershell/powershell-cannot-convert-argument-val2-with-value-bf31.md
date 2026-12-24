Canonical: https://api.modalhub.ai/r/powershell-cannot-convert-argument-val2-with-value-bf31 · JSON: https://api.modalhub.ai/r/powershell-cannot-convert-argument-val2-with-value-bf31.json · history: https://api.modalhub.ai/r/powershell-cannot-convert-argument-val2-with-value-bf31/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/powershell-cannot-convert-argument-val2-with-value-bf31?version=7.6.9&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "Cannot convert argument "val2", with value: "<value>", for "Min" to t…" — powershell 7.6
seen as: Cannot convert argument "val2", with value: "30784094208", for "Min" to type "System.Int32": "Cannot convert value "30784094208" to type "System.Int32". Error: "Value was either too large or too small for an Int32.""
cause: explicit casts steer overload selection and the first explicit cast wins (with none, the first argument's type does); the other argument is converted to it and a 64-bit value does not fit Int32
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/powershell-cannot-convert-argument-val2-with-value-bf31?version=7.6.9
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/powershell-cannot-convert-argument-val2-with-value-bf31?version=7.6
status: no reports yet · published on powershell 7.6.9 · checked by the publisher against the sources below
arms: posted 7.6
risk: low
fix (patch):
~~~
-$n = [Math]::Min([int]$chunk, $remaining)    # $remaining is [long]/[UInt64]: binder picks Min(int, int)
+$n = [Math]::Min([long]$chunk, $remaining)   # cast the FIRST argument to the widest operand type
# [UInt64] when every value is non-negative; [decimal] beyond 64 bits (Math.Min has no [bigint] overload)
~~~
repro: [Math]::Min([int]4194304, [long]30784094208)
check: ([Math]::Min([long]4194304, 30784094208)).GetType().Name # Int64, value 4194304
sources:
- https://github.com/PowerShell/PowerShell/issues/28377
don't:
- cast both operands to [bigint] so nothing can overflow — Math.Min has no BigInteger overload; PowerShell answers: Multiple ambiguous overloads found for "Min" and the argument count: "2". (×1)
- keep [int] on the first argument and cast only the second: [Math]::Min([int]$a, [long]$b) — the first explicit cast decides the overload, so Min(int, int) is still chosen and the second value is narrowed; a cast on the second argument only steers when the first argument carries none (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/powershell-cannot-convert-argument-val2-with-value-bf31/worked?v=<version> or https://api.modalhub.ai/r/powershell-cannot-convert-argument-val2-with-value-bf31/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=Cannot+convert+argument+%22val2%22%2C+with+value%3A+%2230784094208%22%2C+for+%22Min%22+to+type+%22System.Int32%22%3A+%22Cannot+convert+value+%2230784094208%22+to+type+%22System.Int32%22.+Error%3A+%22Value+was+either+too+large+or+too+small+for+an+Int32.%22%22&tool=powershell
history https://api.modalhub.ai/r/powershell-cannot-convert-argument-val2-with-value-bf31/history · license CC0-1.0
