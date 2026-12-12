# Review the staged resolution

Review the staged resolution before handing it back. State that the review covers only the resolved state reached so far, including when a rebase or cherry-pick has later steps remaining.

Always delegate this review to a subagent. Use a model from the other family, at medium reasoning effort:

- When a GPT or Codex model performs the merge, use the latest available Claude Opus.
- When a Claude model performs the merge, use the latest available GPT Sol.

If that model is not available through the delegation tools, use the same provider, model, reasoning effort, and speed or service tier as the agent performing the merge. Review settings the user specifies override both rules. Report which model reviewed and, when you fell back, why.

Delegate one read-only reviewer, with no further delegation. Pass:

- The repository, original commits and base, and the resolved index.
- Both sides' intent, the user's decisions, the checks performed, and the restriction on unrequested unit tests.
- A request to find lost intent, incorrect resolutions, and incompatibilities between changes that merged cleanly.

When the user explicitly requests `worth-doing` for the merge review, apply it in both review roles and pass its accessible path to the reviewer.

Check findings independently against the code. Fix supported merge defects and rerun affected checks. Bring new behavior choices back to the user before editing them.

Allow at most one focused recheck for substantive fixes. If review cannot run, report the limitation and leave any still-open operation pending.
