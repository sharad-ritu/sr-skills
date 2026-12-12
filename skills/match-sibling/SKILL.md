---
name: match-sibling
description: "Bring a feature in line with a sibling feature it should match, across UI and backend."
disable-model-invocation: true
argument-hint: "[target feature] [like reference feature]"
---

# Match sibling

Make a **target** feature behave and look like its **reference**, a finished sibling feature in the same product. Compare only the aspects the user names. For a general consistency request, compare the whole feature.

This skill does not authorize commits, pushes, merges, or branch switches.

## Establish the target and the reference

Use the features the user names. For "make these consistent" across several siblings, compare all of them. Then pick a reference for each aspect: the most complete and polished version wins. Say which sibling you used for each aspect.

When the user names no reference, pick the most complete sibling in the same module or domain (for example, other vouchers or other HR list pages). State your choice in one line. Ask only when two candidates differ on aspects that matter.

Use the requested revision or the current checkout. Check other branches for relevant changes with `git log --all -- <reference paths>`. Inspect the differences without switching branches. A newer commit alone doesn't establish which version to follow. Ask only if the choice would change the requested result and the intended version is unclear.

Follow the requested behavior across layers and repositories as needed. Matching a list's default sort may require checking the API. Matching a filter's width usually ends in the UI.

## Compare the same actions on both sides

Trace the relevant actions with equivalent inputs and permissions. For a whole form, compare the untouched state, invalid input, failed and successful submissions, "Save and create another", editing, and cancelling or navigating away. Check what users see and which values persist, reset, or get saved.

Use the relevant parts of this checklist:

- **Routes and navigation**: list, create, edit, and detail routes; breadcrumbs; menu entries; redirects after save or cancel.
- **List page**: columns and their order, empty-value display, default sort, page size, search debounce, filters and their widths, row actions.
- **Forms**: component choice (shared components such as shadcn first), field styling, required markers, date pickers, select behavior, validation timing (whether errors show on an untouched form), disabled and loading states of footer buttons, and reset after each save action.
- **Dialogs and actions**: button labels, sizes, and variants; confirmation wording and style; toasts and error messages.
- **Outputs**: PDF or download layout, number-to-words formatting, logos, and file names.
- **Backend**: endpoints present, request validation, role checks, pagination and ordering, soft delete, transactions, response shape, and error messages.
- **Code shape**: shared hooks, components, and services the reference uses, where the target has its own copy instead.

For each requested aspect, distinguish a match, a difference, and anything you couldn't verify.

## Classify each divergence

- **Drift**: the target differs for no domain reason. Fix it to match the reference.
- **Intentional**: the domain differs, such as fields only one voucher type needs. Keep it, and note it.
- **Reference is worse**: the target does it better. Keep the target's version, and recommend updating the reference.
- **Decision**: the right behavior depends on the product. Ask, with a recommendation.

Send all Decision questions in one message before editing the parts they affect. Proceed with Drift fixes meanwhile.

## Fix drift

Prefer a target-only change. Before editing shared code, identify its consumers. Preserve behavior for the reference and all other consumers unless the user approves a broader change. Ask before editing the reference itself.

Prefer reusing what the reference already uses. When matching would duplicate a block the reference owns, extract it into a shared component or helper only if both copies would be identical. Name every other feature that uses changed shared code.

Run type checks and lint for each touched package. Recheck the affected actions, including existing behavior for consumers of changed shared code. When a preview or running app is available for UI work, compare both pages at the same viewport and in equivalent states. Use safe test data for actions that persist changes.

## Report and stop

Read and apply the `unslop` skill to the report. If it is not in the available skills list, read `../unslop/SKILL.md` relative to this skill's directory. If neither exists, write in plain, direct language.

Report:

1. What you fixed, grouped by aspect, with one line each.
2. Intentional divergences you kept, with a few words of reason.
3. Places where the reference is worse, with the suggested change.
4. Open decisions, each with a recommendation.
5. Checks run and their results. Distinguish actions you exercised from behavior inferred from code, and flag anything you couldn't verify.
6. Env changes, installs, or migrations needed, as a plain list, or "none".

Leave all changes uncommitted.
