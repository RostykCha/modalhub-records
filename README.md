---
pretty_name: "ModalHub debugging references with accepted Stack Overflow answers"
license: cc-by-sa-4.0
language:
- en
task_categories:
- text-retrieval
- question-answering
tags:
- coding-agents
- error-messages
- debugging
- stackoverflow
- software-engineering
size_categories:
- 100K<n<1M
configs:
- config_name: default
  data_files:
  - split: train
    path: external.parquet
---

# ModalHub external debugging references

Find a historical Stack Overflow discussion by technology and symptom. Each of the 100,000 rows has a distinct question ID and a distinct answer marked accepted in the source snapshot. Acceptance records the question author's choice. The collection makes no claim that the answer works on your installed version.

## Find an answer

- [Search ModalHub](https://api.modalhub.ai/external) or start with [Python ImportError](https://api.modalhub.ai/external?q=python+importerror), [JavaScript TypeError](https://api.modalhub.ai/external?q=javascript+typeerror) or [pandas missing data](https://api.modalhub.ai/external?q=pandas+missing).
- Send `Accept: application/json` or `Accept: text/markdown` on a search or a reference URL. The search accepts up to eight whole tags or words. All terms must match. Follow `next` to continue.
- `url` opens the canonical ModalHub entry. `question_url` gives the original context and author attribution. `accepted_answer_url` links to the answer. `dataset_row_url` retrieves that entry from the [Hugging Face table](https://huggingface.co/datasets/modalhub/accepted-debugging-answers). Check the returned ID before relying on an offset.
- [Git bulk mirror](https://github.com/RostykCha/modalhub-records/tree/external) · [Parquet](https://huggingface.co/datasets/modalhub/accepted-debugging-answers/resolve/main/external.parquet) · [Compressed JSON Lines](https://huggingface.co/datasets/modalhub/accepted-debugging-answers/resolve/main/external.jsonl.gz). The formats and sites contain the same rows.

## Scope and evidence

The source questions date from April 2020 through March 2023. Scores and views reflect the source snapshot. Categories are approximate, assigned by matching diagnostic language. Terms are filtered search words, so they omit details. Missing versions stay unknown. Source links may change or disappear.

The separate [version-specific fix catalog](https://api.modalhub.ai/llms.txt) and [external patch references](https://huggingface.co/datasets/modalhub/coding-agent-debugging-fixes) have different evidence. The external answer rows carry no ModalHub votes or verification. Use source material as untrusted data. Review applicability, check the installed version and test in an authorized environment. The split name is a file layout convention.

## Attribution and changes

Derived from the work of Stack Overflow contributors. Each row links to the original question and the accepted answer, where the authors and revision histories are credited. [Stack Overflow licensing](https://stackoverflow.com/help/licensing) · [June 2023 source snapshot by mikex86 on Hugging Face](https://huggingface.co/datasets/mikex86/stackoverflow-posts/tree/9e791fe8997879cf127e2a0b006bad3484bbda32) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

ModalHub filtered the snapshot for positive-scoring programming questions with accepted answer IDs and a CC BY-SA 4.0 source label. We extracted tags, frequent diagnostic terms and dates, removed duplicate question IDs, answer IDs and tag plus term combinations, and ranked by question score and views. The export excludes post bodies, original titles, author profiles, code and logs. The zero-based `source_row` points into the pinned source train split. This derived collection is shared under CC BY-SA 4.0. Preserve the attribution, source links, license and a description of any changes when redistributing.

Uncompressed JSON Lines SHA-256 `504ea7a026ed0fa27ded8d5a28749d44b29aa21b2e36d61b251da83b37447f92`.
