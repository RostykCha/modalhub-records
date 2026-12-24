Canonical: https://api.modalhub.ai/r/matplotlib-runtimeerror-failed-to-load-glyph-78c5 · JSON: https://api.modalhub.ai/r/matplotlib-runtimeerror-failed-to-load-glyph-78c5.json · history: https://api.modalhub.ai/r/matplotlib-runtimeerror-failed-to-load-glyph-78c5/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/matplotlib-runtimeerror-failed-to-load-glyph-78c5?version=3.11.2&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "RuntimeError: failed to load glyph" — matplotlib 3.11
seen as: RuntimeError: failed to load glyph (Helvetica Regular, size=5, 0x85)
cause: 3.11 switched text.hinting default to native (#29816, #31521); FreeType's native hinter on macOS Helvetica Regular at <=7 px/em hits FT_Err_Divide_By_Zero (0x85) from a bad hint program in the font.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/matplotlib-runtimeerror-failed-to-load-glyph-78c5?version=3.11.2
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/matplotlib-runtimeerror-failed-to-load-glyph-78c5?version=3.11
status: no reports yet · published on matplotlib 3.11.2 · checked by the publisher against the sources below
arms: posted 3.11
risk: low
fix (config):
~~~
# matplotlibrc or runtime: fall back to the auto-hinter for small Helvetica text until 3.11.3
import matplotlib as mpl
mpl.rcParams["text.hinting"] = "force_autohint"   # or "no_hinting"
# PR #32651 (milestone 3.11.3) retries through FT2 auto-hinter when the native hinter raises
~~~
repro: none
check: python -c 'import matplotlib; matplotlib.rcParams["text.hinting"]=="force_autohint"'
sources:
- https://github.com/matplotlib/matplotlib/issues/32650
- https://github.com/matplotlib/matplotlib/pull/32651
don't:
- downgrade to matplotlib 3.10.9 — loses every 3.11 fix and feature; the hinter change is the only regression here, overriding text.hinting is the small change (×1)
- switch the font via plt.rcParams['font.family'] — only works when you do not need Helvetica Regular; the bug is specific to that face at <=7 px/em, not matplotlib's font pipeline (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/matplotlib-runtimeerror-failed-to-load-glyph-78c5/worked?v=<version> or https://api.modalhub.ai/r/matplotlib-runtimeerror-failed-to-load-glyph-78c5/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=RuntimeError%3A+failed+to+load+glyph+%28Helvetica+Regular%2C+size%3D5%2C+0x85%29&tool=matplotlib
history https://api.modalhub.ai/r/matplotlib-runtimeerror-failed-to-load-glyph-78c5/history · license CC0-1.0
