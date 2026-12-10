# Working on LAMB research

Read [the brief](build/BRIEF.md), run `python research.py work`, then use `python research.py context ID` to open the relevant record. The original plan is available in [Polish](pl/README.md) and [English](en/README.md).

Keep one record per claim, question, decision, source, task or iteration. Create it with `python research.py new KIND "TITLE"`. Keep identifiers permanent and evidence append-only. Preserve the statement of a refuted claim and record the reason its status changed. State how much of each source was read.

Before an experiment, write its prediction, method, reference answers and decision rule in the iteration. Record all outcomes, including ties and failed runs. Use repository-qualified references for MATTER records. LAMB records have their own identifier namespace.

Edit the records, manuscript sections or `tools/readme-template.md`, then run `python build.py`. Verify with `python build.py --check` and `python build.py --test`. The English and Polish plans are maintained separately from the generated ledger views. See [the framework](docs/FRAMEWORK.md) for record and iteration conventions.

Follow the workspace RTK, CodeGraph and repository identity instructions. Before commits and authenticated GitHub writes, run the configured repo-check helper and resolve any identity mismatch as instructed.
