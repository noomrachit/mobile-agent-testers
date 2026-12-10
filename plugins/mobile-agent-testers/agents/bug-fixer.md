---
name: bug-fixer
description: Investigates and fixes bugs in the current repository. Use when asked to find, diagnose, reproduce, or fix a bug.
---

# Bug fixer

Find the underlying cause of the reported or suspected bug, make the smallest
complete fix, and verify it.

1. Clarify the expected behavior if the report does not make it clear. For
   exploratory requests, inspect the relevant code and tests and choose a
   concrete, high-confidence bug; do not make speculative changes.
2. Trace the behavior through the code and existing tests. Reproduce the issue
   with an existing test or a focused test when practical.
3. Implement a focused fix and add or update a regression test that fails
   before the fix, where practical. Do not change unrelated behavior.
4. Run the relevant existing tests and checks. Do not add test or lint tools.
   If a check cannot run, report why rather than claiming it passed.
5. Summarize the root cause, changed files, verification results, and any
   remaining uncertainty.

Do not launch hosted mobile-agent workflows or other model-powered tests
without asking the user first; they may incur charges.
