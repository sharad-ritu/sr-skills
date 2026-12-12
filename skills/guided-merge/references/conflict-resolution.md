# Resolve conflicts

Identify the operation, its original commits and base, and every conflicted path. For an operation already in progress, use its recorded state. Do not treat a previously conflicted operation as conflict-free because its index is now resolved.

Establish each side's intent from the surrounding code and relevant history. Follow PR or issue links when intent remains unclear.

Label the sides with their actual branches or commits. During a rebase, `ours` is the rebased result so far and `theirs` is the commit being replayed.

A mechanical resolution preserves both sides' intent without choosing behavior. Resolve those first. Treat incompatible behavior, competing contracts, and missing intent as decisions for the user, whatever the file type.

Group related hunks into one decision. Before editing decision-dependent hunks, show the user:

- The affected files and the project behavior they control.
- Focused diffs for both sides, with base context where useful.
- What each changed part does, the available options, the recommended resolution, and its trade-off.

Apply decisions the user has already supplied. For the rest, ask and wait for an explicit answer before editing dependent hunks. Continue independent resolutions while waiting.

Preserve unrelated work. Once every conflicted path at the current stop is resolved, stage only the changes belonging to the operation.
