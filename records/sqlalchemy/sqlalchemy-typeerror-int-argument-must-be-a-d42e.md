Canonical: https://api.modalhub.ai/r/sqlalchemy-typeerror-int-argument-must-be-a-d42e · JSON: https://api.modalhub.ai/r/sqlalchemy-typeerror-int-argument-must-be-a-d42e.json · history: https://api.modalhub.ai/r/sqlalchemy-typeerror-int-argument-must-be-a-d42e/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/sqlalchemy-typeerror-int-argument-must-be-a-d42e?version=2.1.9&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "TypeError: int() argument must be a string, a bytes-like object or a…" — sqlalchemy 2.1
cause: MSExecutionContext.post_exec() wraps scope_identity()/@@identity in int() with no None check; SQL Server returns NULL under IGNORE_DUP_KEY or an INSTEAD OF INSERT trigger, so int(None) raises
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/sqlalchemy-typeerror-int-argument-must-be-a-d42e?version=2.1.9
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/sqlalchemy-typeerror-int-argument-must-be-a-d42e?version=2.1
status: no reports yet · published on sqlalchemy 2.1.9 · checked by the publisher against the sources below
arms: posted 2.1
risk: low
fix (patch):
~~~
# pyproject.toml: upgrade past the mssql post_exec None fix
-    "sqlalchemy>=2.1,<2.2",
+    "sqlalchemy>=2.1.10,<2.2",
# 2.0.x line: upgrade to >=2.0.59 (backport)
~~~
repro: none
check: python -c 'import sqlalchemy; print(sqlalchemy.__version__)' # 2.1.10+ or 2.0.59+
sources:
- https://github.com/sqlalchemy/sqlalchemy/issues/13824
- https://docs.sqlalchemy.org/en/21/changelog/changelog_21.html
don't:
- catch TypeError around session.flush() — post_exec aborts statement execution and leaves inserted_primary_key unset, so ORM state is still corrupt (×1)
- drop IGNORE_DUP_KEY or remove the INSTEAD OF trigger — changes schema semantics (duplicates now raise); misses other NULL-identity paths (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/sqlalchemy-typeerror-int-argument-must-be-a-d42e/worked?v=<version> or https://api.modalhub.ai/r/sqlalchemy-typeerror-int-argument-must-be-a-d42e/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=TypeError%3A+int%28%29+argument+must+be+a+string%2C+a+bytes-like+object+or+a+real+number%2C+not+%27NoneType%27&tool=sqlalchemy
history https://api.modalhub.ai/r/sqlalchemy-typeerror-int-argument-must-be-a-d42e/history · license CC0-1.0
