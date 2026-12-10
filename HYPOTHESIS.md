# LAMB research hypothesis

**Version:** 0.1.0

**Status:** Working formulation from the bilingual research plan for author review.

## Statement

For tasks with a fixed capability catalog, LAMB Sentence with typed binding and repair diagnostics may reduce tokens per accepted task relative to Python with MCP execution and the same discovery mechanism, while meeting a preregistered correctness threshold.

## What is assumed

Both variants must have access to equivalent operations, inputs and execution budgets. An independent reference must distinguish a correct answer from an unsupported one. These are conditions of the proposed comparison.

## What would refute it

For a frozen task family, the cost prediction fails if LAMB uses as many or more tokens per accepted task under the agreed scoring rule. Failing the correctness threshold also prevents a positive conclusion. Freeze the margin, treatment of failed runs and held-out tasks before running the language comparison.

## What remains

Start with Q-0001. Determine whether the pilot case has a reproducible reference and agreed comparison rule. The pilot concerns MATTER and SQLite. A subsequent language experiment must measure LAMB and Python directly.
