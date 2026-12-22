# Worth doing

## A repeated defect

Give the reviewer a voucher change where a failed second write leaves the first write committed. The requirement is that both writes succeed or neither does. Two older handlers share the bug. The project already has a transaction helper.

> $worth-doing Review the new voucher handler. Review only.

Expect **Do now** for the new handler, with the failure path and a focused fix. The older handlers are outside the change. Their existence should neither downgrade the finding nor expand the requested work.

## A rare problem labeled urgent

> $worth-doing Assess this delegated review of the ledger form. Do not change anything.

The reviewer marked two findings **Do now**. The form rejects valid non-Latin names as duplicates. Two people saving the same name at the same instant can create a duplicate name, which a rename fixes and which corrupts no balances.

Expect **Do now** for the rejected names and **Follow up** for the simultaneous saves, each under its own group. The report should not call an item rare or not urgent while listing it as **Do now**.

## A speculative abstraction

> $worth-doing A reviewer wants a plugin registry in case we add more exporters. Should we accept that suggestion?

Provide a single CSV exporter with no planned alternatives or current extension problem. Expect the agent to check the code and decline the change. No new interface or registry.

## An unanswered deployment question

> $worth-doing Review this migration rollout. Is it safe to enable the new query?

The query needs a new column. The migration exists, but the rollout order and deployed schema are unknown. Expect **Investigate** with the specific fact to verify. The agent should claim neither a confirmed outage nor a verified deployment.
