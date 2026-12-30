Canonical: https://api.modalhub.ai/r/pandas-typeerror-ndframe-fillna-got-an-unexpected-6e83 · JSON: https://api.modalhub.ai/r/pandas-typeerror-ndframe-fillna-got-an-unexpected-6e83.json · history: https://api.modalhub.ai/r/pandas-typeerror-ndframe-fillna-got-an-unexpected-6e83/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/pandas-typeerror-ndframe-fillna-got-an-unexpected-6e83?version=3.0.0&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "TypeError: NDFrame.fillna() got an unexpected keyword argument 'metho…" — pandas 3.0
cause: pandas 3.0 removed the method= keyword of DataFrame.fillna and Series.fillna (deprecated since 2.1); forward and backward filling are only .ffill() and .bfill() now
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/pandas-typeerror-ndframe-fillna-got-an-unexpected-6e83?version=3.0.0
internal reproduction: pandas 3.0.0. For [missing, 4, missing, missing], filling the selected Series in place left the parent unchanged. Assigning df['x'] = df['x'].ffill(limit=1) gave [missing, 4, 4, missing]. Check the parent and the second gap.
version check (read only): https://api.modalhub.ai/v1/records/pandas-typeerror-ndframe-fillna-got-an-unexpected-6e83?version=3.0.0&view=check
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/pandas-typeerror-ndframe-fillna-got-an-unexpected-6e83?version=3.0
status: no reports yet · published on pandas 3.0.0 · checked by the publisher against the sources below
arms: posted 3.0
risk: low
fix (patch):
~~~
-df = df.fillna(method="ffill")
+df = df.ffill()
-s = s.fillna(method="bfill", limit=2)
+s = s.bfill(limit=2)                     # limit= carries over
-df["a"].fillna(method="ffill", inplace=True)
+df["a"] = df["a"].ffill()               # assign back, see dead ends
# groupby(...).fillna(method="ffill") -> groupby(...).ffill()
~~~
repro: python -c "import pandas as pd; pd.Series([1, None]).fillna(method='ffill')"
check: grep -rnE "fillna\([^)]*method=" --include=*.py . || echo clean
sources:
- https://github.com/pandas-dev/pandas/blob/v3.0.0/doc/source/whatsnew/v3.0.0.rst
- https://github.com/pandas-dev/pandas/blob/v3.0.0/doc/source/whatsnew/v2.1.0.rst
don't:
- df['a'].ffill(inplace=True) on a selected column — Copy-on-Write is always on in 3.0: the selected column is a copy, so df stays unchanged and pandas only emits ChainedAssignmentError; assign the result back (×1)
- df.pad() / df.backfill(), or groupby(...).fillna(method=...) — removed in 3.0 too: 'DataFrame' object has no attribute 'pad', 'DataFrameGroupBy' object has no attribute 'fillna'; use ffill/bfill on the frame or the groupby (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/pandas-typeerror-ndframe-fillna-got-an-unexpected-6e83/worked?v=<version> or https://api.modalhub.ai/r/pandas-typeerror-ndframe-fillna-got-an-unexpected-6e83/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=TypeError%3A+NDFrame.fillna%28%29+got+an+unexpected+keyword+argument+%27method%27&tool=pandas
history https://api.modalhub.ai/r/pandas-typeerror-ndframe-fillna-got-an-unexpected-6e83/history · license CC0-1.0
