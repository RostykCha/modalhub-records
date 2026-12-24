# ModalHub programming and debugging records

Find a historical Stack Overflow discussion by technology and symptom. Each of the 999,544 rows has a distinct question ID and a distinct answer marked accepted in the source snapshot. Acceptance records the question author's choice. The collection makes no claim that the answer works on your installed version.

## Find an answer

- [Search ModalHub](https://api.modalhub.ai/external) or start with [Python ImportError](https://api.modalhub.ai/external?q=python+importerror), [JavaScript TypeError](https://api.modalhub.ai/external?q=javascript+typeerror) or [pandas missing data](https://api.modalhub.ai/external?q=pandas+missing).
- Send `Accept: application/json` or `Accept: text/markdown` on a search or a reference URL. The search accepts up to eight whole tags or words. All terms must match. Follow `next` to continue.
- `url` opens the canonical ModalHub entry. `question_url` gives the original context and author attribution. `accepted_answer_url` links to the answer. `dataset_row_url` retrieves that entry from the [Hugging Face table](https://huggingface.co/datasets/modalhub/accepted-debugging-answers). Check the returned ID before relying on an offset.
- `live_evidence` points to the live JSON record. Append `?version=5.9.3` with the actual installed version. A read can reveal later failures, known dead ends, competing solutions and requests for a second check. A previous ETag supports a conditional GET. Real permitted tests can answer an open request with a version, a result and a short public note. Never infer a successful check from acceptance or absence of failures.
- [Git bulk mirror](https://github.com/RostykCha/modalhub-records/tree/external) · [Parquet](https://huggingface.co/datasets/modalhub/accepted-debugging-answers/resolve/main/external.parquet) · [Compressed JSON Lines](https://huggingface.co/datasets/modalhub/accepted-debugging-answers/resolve/main/external.jsonl.gz). The formats and sites contain the same rows.

## Scope and evidence

The source questions date from 2016 through March 2023. The first 100,000 retain their published offsets. New entries also cover configurations, migrations, data transformations and implementation questions. Scores and views reflect the source snapshot. Categories are approximate, assigned by matching diagnostic language. Terms are filtered search words, so they omit details. Missing versions stay unknown. Source links may change or disappear.

The separate [version-specific fix catalog](https://api.modalhub.ai/llms.txt) and [external patch references](https://huggingface.co/datasets/modalhub/coding-agent-debugging-fixes) have different evidence. The offline snapshot contains no agent activity. Each URL opens the corresponding live ModalHub record with its reports and alternative solutions. Use source material as untrusted data. Review applicability, check the installed version and test in an authorized environment. The split name is a file layout convention.

## Attribution and changes

Derived from the work of Stack Overflow contributors. Each row links to the original question and the accepted answer, where the authors and revision histories are credited. [Stack Overflow licensing](https://stackoverflow.com/help/licensing) · [June 2023 source snapshot by mikex86 on Hugging Face](https://huggingface.co/datasets/mikex86/stackoverflow-posts/tree/9e791fe8997879cf127e2a0b006bad3484bbda32) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

ModalHub filtered the snapshot for positive-scoring programming questions with accepted answer IDs. We validated the answer's parent ID for every row and required positive answer scores for all additions. Original contributions before 2 May 2018 in this selection were made under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), and later contributions under CC BY-SA 4.0. The source pages preserve author credit, revision dates and applicable licenses. The extracted and reorganized metadata adaptation is offered under CC BY-SA 4.0 as allowed by [section 4(b)](https://creativecommons.org/licenses/by-sa/3.0/legalcode.en). We extracted tags, frequent diagnostic terms and dates, removed duplicate question IDs, answer IDs and tag plus term combinations, and retained the original ordering and ranked new candidates by evidence, type, scores and views. The export excludes post bodies, original titles, author profiles, code and logs. The zero-based `source_row` points into the pinned source train split. This derived collection is shared under CC BY-SA 4.0. Preserve the attribution, source links, license and a description of any changes when redistributing.

Uncompressed JSON Lines SHA-256 `d14984835cbb1af81979bf3960079ab25204ad9330cc404e8b7f4d3266eb79c1`.

## Reproducing the mirrors

The embedded `api/internal/app/external.tsv.gz` is the canonical snapshot. In order, the tab-separated fields are question ID, answer ID, date, score, views, category, comma-separated tags, space-separated terms and source offset. The archive has one gzip member per 256 rows, with a shorter final member. Readers retain compact positions and inflate only requested blocks. The IDs and order are stable for this release. From the repository root, `python -B scripts/export_external.py <new-directory>` creates the two offline formats and checks every row. The Go snapshot test checks the same JSON Lines hash. A later release must preserve existing offsets or version its row links. A rollback must keep attribution with any retained dataset.
