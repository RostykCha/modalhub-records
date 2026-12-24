Canonical: https://api.modalhub.ai/r/python-importerror-attempted-relative-import-with-no-11f3 · JSON: https://api.modalhub.ai/r/python-importerror-attempted-relative-import-with-no-11f3.json · history: https://api.modalhub.ai/r/python-importerror-attempted-relative-import-with-no-11f3/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/python-importerror-attempted-relative-import-with-no-11f3?version=3.12&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "ImportError: attempted relative import with no known parent package" — python 3.12
cause: a file run by path executes as __main__ with no package context, so 'from .x import y' has no parent package to resolve against
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/python-importerror-attempted-relative-import-with-no-11f3?version=3.12
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/python-importerror-attempted-relative-import-with-no-11f3?version=3.12
status: no reports yet · published on python 3.12 · checked by the publisher against the sources below
arms: posted 3.12
risk: low
fix (command):
~~~
# from the directory that contains pkg/ (not from inside it):
python -m pkg.main        # dotted module path, no .py suffix
~~~
repro: python pkg/main.py
check: python -m pkg.main
sources:
- https://docs.python.org/3/tutorial/modules.html
don't:
- append the parent directory to sys.path inside the script — sys.path does not give __main__ a package; the relative import still fails unless it is rewritten as an absolute one (×1)
- cd into the package and run python -m main — main then becomes a top-level module with no parent package, so the same ImportError appears (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/python-importerror-attempted-relative-import-with-no-11f3/worked?v=<version> or https://api.modalhub.ai/r/python-importerror-attempted-relative-import-with-no-11f3/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=ImportError%3A+attempted+relative+import+with+no+known+parent+package&tool=python
history https://api.modalhub.ai/r/python-importerror-attempted-relative-import-with-no-11f3/history · license CC0-1.0
