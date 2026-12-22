---
name: worth-doing
description: "Judge which review findings and suggested improvements are worth acting on."
disable-model-invocation: true
---

# Worth doing

Recommend changes whose concrete benefit justifies their cost in this project. Apply this both when producing a review and when deciding whether to accept one.

This skill evaluates recommendations. It does not authorize implementation, delegation, commits, or external actions.

## Establish the scope

Identify the user's goal, the code or feature under review, and relevant constraints. Judge against that scope, and distinguish issues a change introduced from ones that already existed.

## Assess each recommendation

Read the relevant implementation and callers before accepting a claim. Ask:

- For a bug, what credible input or path triggers it, and does existing validation already prevent it? A nullable schema or permissive type alone does not establish a reachable bug. A convention or a few valid rows do not prove invalid data impossible.
- For an improvement, what becomes simpler, faster, or easier to change now? Speculative future flexibility is insufficient. Performance claims need evidence from actual usage.
- How much does it matter at real usage, against the effort, added complexity, and regression risk? A cheap fix is not worthwhile merely because it is cheap.
- What is the smallest sufficient change? Consider deletion or an existing mechanism before a new abstraction or defensive check.
- What do comparable paths do? A deliberate convention can weaken a speculative concern. Judge a demonstrated defect by its impact even when other paths repeat it.

## Decide what deserves attention

Assign each candidate one decision:

- **Do now.** Within scope, and either people hit the problem or feel the benefit in normal use, or a credible path loses or corrupts data, moves money wrongly, or grants access the actor never had. If your own explanation calls it rare, unlikely, or not urgent, and none of those harms apply, it is a Follow up.
- **Follow up.** Worthwhile, but it can wait or belongs outside this task. Surface it only if it justifies interrupting the user. Create a ticket only when requested.
- **Investigate.** A specific missing fact could change the decision. Make a targeted check within the authorized scope. If it stays unresolved and matters, report the uncertainty as an open question, neither a proven defect nor a clean result.
- **Omit.** Unsupported, already prevented, irrelevant, or costs more than it helps.

If the behavior is clear but the fix depends on a product decision, explain the tradeoff and what the owner needs to decide.

## Produce or assess a review

As the reviewer, filter your own recommendations before returning them.

As the receiving agent, check each recommendation against the code and scope, and assign your own decision. Accept, narrow, or decline it with evidence. The reviewer's confidence or label is not authority. A worthwhile improvement is not automatically a release blocker.

When delegating or assessing a delegated review, read [Delegated reviews](references/delegated-reviews.md) for what to pass to the reviewer and how to bound follow-up rounds. This skill supplements the chosen review workflow and model.

## Report and stop

Read and apply the `unslop` skill to the report. If it is not in the available skills list, read `../unslop/SKILL.md` relative to this skill's directory. If neither exists, write in plain, direct language.

Group findings by decision, Do now first, highest impact first within each group. Start each with one plain sentence saying what could go wrong or improve. Then give the location, evidence, and smallest sufficient change. Use stable IDs when delegating or rechecking. Leave out omitted findings unless the user asks to audit the decisions.

If nothing qualifies, say that no worthwhile changes were identified within the reviewed scope. State material review limitations.
