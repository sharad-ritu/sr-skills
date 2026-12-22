---
name: brief
description: "Agree on a short brief before a big feature, then build it end to end."
disable-model-invocation: true
argument-hint: "[feature or ticket]"
---

# Brief

Read and apply the `unslop` skill to the brief and the report. If it is not in the available skills list, read `../unslop/SKILL.md` relative to this skill's directory. If neither exists, write in plain, direct language.

## 1. Investigate

Read the code, docs, and sibling features the request touches, in every repo it reaches. Answer from the code whatever the code can answer. Stay read-only until the user approves the brief.

## 2. Send the brief

Write it in chat, in plain language, short enough to read in a minute:

- **Outcome.** What users can do when this is finished.
- **Must not change.** Existing behavior, data, and API contracts to preserve.
- **Cases.** The real cases to handle, each with its expected result. Use worked numbers for billing and dates. Put a case you are unsure exists under questions.
- **Approach.** The simplest design that fits, and the repos and main files it changes.
- **Checks.** How you will show that each case works, and what will stay unverified.
- **Questions.** Only decisions the user must make, each with your recommended answer.

Then stop and wait for approval. When the user corrects something, resend only the changed parts.

## 3. Build

Approval covers everything in the brief. Build all of it without pausing between parts. Actions the repo reserves for an explicit request, such as commits, installs, and migrations, still need one unless the approved brief names them.

Come back to the user early only when a discovery changes the outcome, the must-not-change list, or a case. Say what you found and what you recommend.

## 4. Report

Finish when every case in the brief is either shown to work or listed as unverified. Report the result case by case, then anything that differs from the brief.
