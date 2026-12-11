# Working on LAMB

Start with the [research brief](../build/BRIEF.md) for standing claims, open questions and decisions. The [English plan](README.md) describes the proposed research. [Polski przewodnik](../pl/START.md).

## Project history

The starting point was MATTER 0.33.0 on the NOVA core and the LAMB v0.0.4 language proposal. The plan, version `plan-0.1`, also covers future OmniThreads and Academy integrations. [Commit 96d87a8](https://github.com/clickbytes/LAMB/commit/96d87a8) introduced both language editions. [Commit 1c05b59](https://github.com/clickbytes/LAMB/commit/1c05b59) added the ledger adapted from `research-boilerplate`, validation, tests and the first-week planning graph. Version 0.1.0 identifies the draft compendium. The [version index](../VERSIONS.md) tracks releases.

## First experiment

1. **Reproduce the starting point.** In a separate MATTER checkout, locate iteration I-0033 at revision `085534e`. Record the command, input versions and expected and actual output. If reproduction stops, record the first error and the conditions that produced it. [LAMB task T-0002](../tasks/T-0002.md)
2. **Agree on scoring.** When both answers are correct, the outcome may depend on whether an extra representation convention carries a cost. Before scoring, the author records the rule and an example of a countable convention for each representation. [Pending decision](../tasks/T-0001.md)
3. **Prepare three records of a 21 °C measurement.** The source identifies the air in the first case, the sensor housing in the second and leaves the object unspecified in the third. Record the prediction, method, reference answers and scoring rule in the iteration. Compare MATTER and SQLite on the same inputs. A second person reproduces the per-case answers and convention counts. [LAMB question Q-0001](../questions/Q-0001.md)
4. **Record the result and its scope.** A tie, an advantage for either method and an execution error lead to different next steps. Open the local [first-week graph (Polish)](../output/matter-pierwszy-tydzien.html) in a browser to explore these branches. Selecting an outcome previews the plan. Record the actual outcome in the ledger.

The pilot examines what a measurement refers to. Testing the [LAMB language cost hypothesis](../HYPOTHESIS.md) requires a separate LAMB versus Python/MCP experiment. Trial and token counts in the plan are budget estimates.

## Day-to-day work

Run these commands from the repository root with Python 3.10 or later. The ledger uses the standard library.

```sh
python research.py work
python research.py context T-0002
python research.py context Q-0001
```

Create a record with `python research.py new KIND "TITLE"`. Supported kinds are `claim`, `question`, `decision`, `source`, `task` and `iteration`. Keep IDs permanent and append evidence with its provenance. Qualify an external record with its project, e.g. `MATTER/Q-0030`. [Working conventions](../AGENTS.md)

| To change | Edit |
|---|---|
| A question, task, piece of evidence or decision | Its record in the corresponding directory |
| Paper prose | Sections in [manuscript](../manuscript/) |
| Fixed text in the root README | The [README template](../tools/readme-template.md) |
| Proposed research plan | Corresponding chapters in [pl](../pl/) and [en](./) and both `ALL_IN_ONE.md` editions |

After editing, run in order:

```sh
python build.py
python build.py --check
python build.py --test
```

The first command regenerates ledger views, including the [paper](../build/paper.md), [questions](../OPEN_QUESTIONS.md) and [tasks](../TODO.md). The second checks that the views match the records, and the third runs the tooling tests. CI runs on pull requests and pushes to `research/**` and `version/**` branches. Run the checks locally for direct pushes to `main`. See [CREDITS](../CREDITS.md) for tooling provenance and licences.
