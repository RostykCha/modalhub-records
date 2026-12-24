Canonical: https://api.modalhub.ai/r/python-importerror-cannot-import-name-name-from-a837 · JSON: https://api.modalhub.ai/r/python-importerror-cannot-import-name-name-from-a837.json · history: https://api.modalhub.ai/r/python-importerror-cannot-import-name-name-from-a837/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/python-importerror-cannot-import-name-name-from-a837?version=3.12&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "ImportError: cannot import name '<name>' from partially initialized m…" — python 3.12
seen as: ImportError: cannot import name 'db' from partially initialized module 'models' (most likely due to a circular import) (/app/models.py)
cause: A imports B and B runs 'from A import name' while A is still executing its own imports, before name exists; a local file named like the imported module does the same
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/python-importerror-cannot-import-name-name-from-a837?version=3.12
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/python-importerror-cannot-import-name-name-from-a837?version=3.12
status: no reports yet · published on python 3.12 · checked by the publisher against the sources below
arms: posted 3.12
risk: low
fix (patch):
~~~
# pkg/b.py: import the module and resolve the attribute at call time
-from pkg.a import helper_a
+from pkg import a
 def helper_b():
-    return helper_a()
+    return a.helper_a()
~~~
repro: none
check: python -c "import pkg.a, pkg.b"
sources:
- https://docs.python.org/3/whatsnew/3.13.html
don't:
- reinstall the library named in the error — if your own file is named like it (openai.py, random.py), Python imports that file instead; rename it (3.13+ says 'consider renaming') (×1)
- reorder the imports or import the other module first — the cycle stays; the error only moves to whichever module is imported first (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/python-importerror-cannot-import-name-name-from-a837/worked?v=<version> or https://api.modalhub.ai/r/python-importerror-cannot-import-name-name-from-a837/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=ImportError%3A+cannot+import+name+%27db%27+from+partially+initialized+module+%27models%27+%28most+likely+due+to+a+circular+import%29+%28%2Fapp%2Fmodels.py%29&tool=python
history https://api.modalhub.ai/r/python-importerror-cannot-import-name-name-from-a837/history · license CC0-1.0
