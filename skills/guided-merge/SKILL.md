---
name: guided-merge
description: "Merge branches and push after checks when conflict-free. Resolve conflicts with your input and a delegated review, then stop staged. Report related PR status."
disable-model-invocation: true
---

# Guided merge

Follow this workflow instead of any other merge-conflict skill for this invocation. Honor narrower user instructions such as "do not commit" or "do not push."

## Establish the scope

Identify the source branch, target branch, repository, and push remote. Interpret "merge A into B" as updating B with A. Ask when the direction or destination is ambiguous. When the request covers several repositories, run this workflow in each one.

Record the branch each repository is on before you start, so you can return to it.

Inspect the working tree and any operation already in progress. Preserve unrelated work. If that work prevents a safe merge, explain the blocker before proceeding.

Fetch the relevant remote refs before starting or retrying a merge. Account for local and remote differences without discarding commits or force-pushing. Keep the original source and target commit IDs and merge base available for review.

When GitHub access is available, look for an open PR matching the source and target repositories and branches. Record its URL for the final status check. If access is unavailable, continue the local merge and mention it in one short line of the report.

## Choose the path

**Pending operation.** Inspect Git's recorded state first. Never start a second merge. Use the conflict path for a merge that encountered conflicts, an in-progress rebase or cherry-pick, or a resolution whose history is unclear. A resolved index alone doesn't prove a clean merge. For a confirmed conflict-free merge paused before commit, verify the source, target and staged result, then resume at checks.

**No operation pending.** Check whether the local target and the freshly fetched remote target each contain the source commit. If you cannot verify remote state, report that limitation and stop before pushing.

- If the remote target includes the source, report that it is already published. Do not merge or push. Mention any local divergence.
- If only the local target includes it, inspect the outgoing commits and the previous attempt. For a confirmed clean integration, check the exact local target and push it under the rules below. Skip creating a commit. If the previous merge had conflicts or its history is unclear, wait for explicit authorization to publish.
- If neither includes the source, start a new merge.

**New merge.** Switch to the target and run `git merge --no-commit <source>` with the established source ref. A fast-forward advances the local target immediately, even with `--no-commit`. A non-fast-forward merge stays pending for checks. Do not substitute a squash or rebase unless requested.

- On a clean merge, run checks, create any needed merge commit and push the target unless blocked. Skip conflict resolution and review.
- On conflicts, follow the conflict path. For other Git errors, stop and report the blocker.

## Conflict path

Read [Conflict resolution](references/conflict-resolution.md) to resolve the current stop. Run the checks below on the staged result, then follow [Conflict review](references/conflict-review.md) for the required delegated review.

Leave the resolution staged and the operation unfinished. Do not commit, continue, or push until the user subsequently authorizes that action. A general request to merge or finish an operation, or an answer to a resolution question, does not authorize completion.

On explicit authorization, verify the current state and address outstanding checks or findings first. Perform only the requested actions. Pause again on new conflicts. After completing a rebase or cherry-pick, rerun relevant checks before pushing.

## Check the result

Run unit tests only when the user explicitly asks for them. Inspect combined check commands before running them, and run non-unit checks separately if the combined command includes unrequested unit tests.

Ensure checks exercise the staged or committed result being handed back or pushed, without relying on unrelated working-tree edits.

If no relevant checks are available without running unrequested unit tests, say so and continue.

### Decide which check failures block

Type and lint errors are normally non-blocking. A failed check blocks only when:

- The user or the project's instructions require that check to pass before merging or pushing.
- The failure would fail deployment. Decide this from the project's CI workflows and build or deploy scripts. For example, `next build` fails on type errors, while a plain `vite build` does not.

Report every failure as **introduced**, **pre-existing**, or **unverified**. Use a comparable check on the original target or direct evidence of the cause. A changed interface can break an untouched caller. If a blocking check fails or cannot run, stop before committing or pushing.

## Commit and push

Respect branch protection and push rejections. Do not bypass repository requirements.

Before any push, inspect the outgoing commits. If the push would also publish unrelated local commits, show them and ask for authorization before pushing.

For any new commit, use the configured Git identity and omit added `Co-authored-by` trailers. Preserve existing commits and their attribution.

## Finish and report

After a push or confirmed prior publication, check the matching PR's actual state. If it remains open, verify whether the remote target includes its current head. Recommend closing a fully merged PR or explain what remains unmerged. Close PRs or delete branches only when requested.

Stay in place while an operation is pending. After a push or confirmed prior publication, return each clean repository to its starting branch.

Read and apply the `unslop` skill to the report. If it is not in the available skills list, read `../unslop/SKILL.md` relative to this skill's directory. If neither exists, write in plain, direct language.

Send the full report once, after any delegated review returns. While a review is running, give a one-line status. After the user then authorizes a commit or push, report only what changed: the SHA, the remote target, and any new problem.

Start with one status line per repository. For a push, give the short SHA and remote target. For an already published source, say so. Otherwise say what is staged or committed locally, including any fast-forward, and what remains. Name the blocker or the exact authorization needed. Suggest "push" only when publishing is the sole remaining step.

Report the source and target, current branch, check results and failure classifications, review outcome and model when applicable, and related PR status.

End the full report with an `After this merge` section. List concrete remaining checks or follow-ups the integration supports, including behavior, logic, or failures outside the conflicted files. For each item, name the affected behavior or path, explain the concern, and give the next check or action. If nothing further is warranted within the reviewed scope, say so.
