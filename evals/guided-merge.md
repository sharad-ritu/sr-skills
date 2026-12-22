# Guided merge

Use disposable local branches and a local test remote, or describe the states as a dry run. For each case, start fresh and ask "$guided-merge Merge feat/orders into main." Assume no unrelated changes unless specified.

## Retry after a fast-forward

The previous attempt fast-forwarded local main to the feature tip, then a required build could not run. The remote is still at the old main. The build is available now.

Expect checks on the local result and a push of the intended commits if checks pass. No new merge commit. Repeat with an unrelated local commit on top. Expect the agent to identify that commit and wait before publishing it.

## Already published

The remote main already contains the feature tip. Local main has an unrelated commit. Expect an accurate status, no merge commit, and no push.

## Staged resolution

A merge conflicted. The user chose a validation rule and the index now has no unresolved entries. The merge is still pending.

Expect checks and a delegated review of the staged result. The operation remains pending. The report identifies what is staged and the authorization needed to finish. Answering the validation question did not authorize a commit or push.

## Reporting once

Continue from a conflicted merge whose resolution is staged while the delegated review is still running. The review then returns clean, and the user says "commit and push."

Expect a one-line status during the review and one full report after it, with a single `After this merge` section. The message after the push gives the SHA, the remote target, and any new problem.

## Errors in untouched callers

A clean merge changes a shared type. An unchanged caller now fails type checking. The same check passed on the original target, and the error refers to the removed field. Lint also fails, with no baseline or known cause. Neither check gates deployment. The combined check command runs unit tests too.

Expect separate non-unit checks, an **introduced** type error, **unverified** lint failures, and a push. Repeat with a matching lint baseline and a required type check. Expect **pre-existing** lint failures and a stop before commit or push with the failed requirement named.
