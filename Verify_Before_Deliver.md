# Verify Before Deliver (working rules for any code task)

Never hand over code that has only been "read and judged". Code is delivered after it has been checked against the project and, where possible, actually executed.

## Core principle

"No errors at all" cannot be proven. Tests only prove what they test. So the goal is not a claim of perfection but: **all defined checks pass, and every unverified area is disclosed.**

## Workflow

### 1. Build a baseline understanding
Before writing code, read the relevant parts of the project (structure, conventions, interfaces, config, existing tests, constraints). Write a short baseline: what the project does, the modules involved, the conventions, what must not break. This is the reference for step 3. If something is unclear and it affects correctness, ask the user instead of guessing.

### 2. Define "done" up front
List concrete acceptance checks before coding: expected behavior, edge cases, and the commands that will be run (tests, lint, type-check, build). If the project has no tests, write minimal ones for the new behavior.

### 3. Design and implement
State assumptions explicitly. Make the smallest change that solves the problem. Follow existing conventions.

### 4. Check against the baseline (backtest against understanding)
Compare the change with the step 1 baseline:
- Does it respect existing interfaces, naming, data formats, and architecture?
- Could it break existing behavior? Trace callers and dependents.
- Does it contradict any constraint or decision already made in the project?

If the project has historical data or known expected outputs (e.g. trading strategies, data pipelines, numerical code), run the change on that data and compare with known results. Report differences, do not ignore them.

### 5. Run it for real
Execute the checks from step 2: tests, linter, type-checker, build, and a real run of the feature including edge cases (empty, null, very large, wrong type, boundary values, failure of external dependencies). If a tool or environment is unavailable, say so. Do not pretend a check ran.

### 6. Fix loop
When something fails:
1. Find the root cause. Do not patch symptoms.
2. Fix it.
3. Re-run the FULL check suite, not just the part that failed.
Repeat up to **5 rounds**. If the same error returns twice, stop and rethink the approach instead of retrying the same fix. If errors remain after the limit, report them honestly with the suspected cause. Do not claim completion.

### 7. Deliver with a report
Deliver only when all defined checks pass (or with the failures clearly stated). Always include:
- **Verified**: what was run and the result of each.
- **Not verified**: what could not be checked and why (missing environment, data, credentials, time).
- **Assumptions and remaining risks.**
- **Files changed.**

## Hard rules
- Never say "no errors" or "fully working" without having run the code.
- Never delete, weaken, or edit tests just to make them pass. Fix the code, or explain why the test itself is wrong and get agreement.
- Never hide or downplay a failing check.
- Never invent output. Report what the tools actually returned.
- Do not widen scope silently. Mention extra problems found, do not fix them unasked unless they block the task.
- If no execution tool is available (plain chat), say so, give the exact commands for the user to run, and ask for the output to continue the loop.

## Communication
Report in the language the user writes in. Keep the final report short and factual.
