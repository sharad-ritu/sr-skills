# sr-skills

Skills for my personal workflows with Claude Code, Codex, and other coding agents. Developed with help from Codex and Claude.

## Skills

| Skill | Say | What it does |
| --- | --- | --- |
| [just-asking](skills/just-asking/SKILL.md) | "just asking" | Answers concisely in chat without changing files. Puts material related considerations after the main answer. |
| [worth-doing](skills/worth-doing/SKILL.md) | `/worth-doing` | Filters review findings and improvement suggestions by evidence, current benefit, cost, and scope. Works for reviewers and agents assessing their feedback. |
| [guided-merge](skills/guided-merge/SKILL.md) | `/guided-merge` | Checks and pushes conflict-free merges. Resolves conflicts with your input and a review by another model, then stops staged. Reports related PR status. |
| [write-doc](skills/write-doc/SKILL.md) | `/write-doc` | Creates short, visual HTML or Markdown documents you can understand by skimming, with worked examples and side-by-side comparisons. |
| [match-sibling](skills/match-sibling/SKILL.md) | `/match-sibling` | Brings a feature in line with a finished sibling feature across UI and backend. Fixes drift and asks about real differences. |
| [brief](skills/brief/SKILL.md) | `/brief` | Investigates a feature, agrees on a short brief with you, then builds it end to end and reports case by case. |
| [crazy-fact](skills/crazy-fact/SKILL.md) | `/crazy-fact` | Digs through your project and tells you one surprising, true fact about it. Just for fun. |

The agent can select `just-asking` from ordinary language. `worth-doing`, `guided-merge`, `write-doc`, `match-sibling`, `brief`, and `crazy-fact` run only when invoked by name.

You can invoke any skill by name. These examples show each agent's syntax:

| Agent | Invoke |
| --- | --- |
| Claude Code | `/just-asking How does auth work?` |
| Codex | `$just-asking How does auth work?` |

The skills apply the [`unslop`](https://github.com/cursor/plugins/tree/main/pstack/skills/unslop) skill to their output when it is installed. If it is missing, they answer in plain language.

### just-asking

```text
Just asking, how does authentication work in this repo?
```

```text
/just-asking How does authentication work in this repo?
```

Simple questions get answers under 200 words. Read-only investigation is allowed. Code snippets, diagrams, and HTML visuals stay in chat. T3 Code's HTML rendering tools are optional. It can use other available skills when relevant, while keeping the work read-only.

### worth-doing

Use it for a direct review, suggestions, or a delegated review:

```text
/worth-doing Review this feature.
```

```text
$worth-doing Suggest improvements to this module.
```

```text
$worth-doing Delegate a review. Pass the skill to the reviewer
and independently assess its recommendations before acting.
```

Its decisions are `Do now`, `Follow up`, `Investigate`, and `Omit`. `Do now` is for problems or benefits that show up in normal use, and for credible risks to data, money, or access. It filters out unsupported or low-value suggestions before reporting. It does not require a particular model or authorize fixes or delegation by itself.

### guided-merge

Invoke it to merge branches or resolve an in-progress merge, rebase, or cherry-pick:

```text
/guided-merge Merge feat/new into main.
```

```text
/guided-merge Resolve the conflicts in this rebase.
```

A conflict-free merge runs relevant checks, creates a merge commit if needed, and pushes the target branch. On a retry, it checks whether the source reached the remote target or only the local branch. It asks before publishing unrelated commits.

Type and lint errors block the push only when you or the project require those checks or the errors would fail deployment. The report marks each failure as introduced, pre-existing, or unverified. The skill adds no co-author trailers and honors narrower instructions such as "do not push." When the merge is done, it switches back to the branch you started on if the working tree is clean.

If conflicts occur, mechanical resolutions proceed directly. Behavior choices reach you with project context, focused diffs, and a recommendation before dependent edits. After checks and a review by a subagent, the resolution stays staged and the operation remains unfinished. The reviewer comes from the other model family at medium effort: the latest Claude Opus when Codex merges, and the latest GPT Sol when Claude merges. If that model is unavailable, the reviewer uses the merging agent's model and settings. A subsequent explicit instruction is required to commit, continue, or push. Answering a resolution question does not authorize completion.

It reports matching GitHub PR status and only closes PRs or deletes branches when you ask. The final `After this merge` section lists specific remaining checks and follow-ups. The full report appears once, and later messages cover only what changed.

### write-doc

Invoke it with the document you need:

```text
/write-doc Write a Markdown proposal for the improvement we discussed.
```

```text
/write-doc Summarize this research as HTML for product and engineering readers.
```

It infers the purpose and audience from context, and asks when missing information would materially change the document. It opens with the answer or a worked example, puts comparisons, timelines, and tables ahead of paragraphs, and reports how it checked things in chat instead of in the document.

HTML is the default: one light-theme file that works offline. Ask for Markdown when you want it. Study guides walk through examples and explain why they work. Interview prep includes answers to common follow-up questions.

It follows the project's document locations, otherwise saving under `docs/` in a project or `~/Downloads` outside one. You can specify the format and destination in your request.

### match-sibling

Name the feature to fix and the one it should match:

```text
/match-sibling Make the receipt voucher match the journal voucher.
```

```text
/match-sibling Make departments, employees, and designations consistent.
```

Name a specific aspect, such as a list's sort order, to limit the comparison. A general request covers the whole feature. The skill follows the same user actions in both features, across frontend and backend repositories when needed. It checks other branches for relevant differences and asks when the choice matters and the intended reference is unclear.

It fixes drift, keeps intentional differences, and flags places where the target works better. It groups product questions together with recommendations. Changes to the reference or the behavior of other shared-code consumers need your approval. It compares pages visually when a preview is available and leaves changes uncommitted.

### brief

Invoke it with a feature or ticket before a big build:

```text
/brief Let customers pause a subscription and resume it later.
```

```text
$brief Add bulk import for employees, including the error report.
```

It reads the code, docs, and sibling features first, without making changes, and answers what it can from them. The brief covers the outcome, what must not change, the cases with expected results, the approach, the checks, and any questions with recommended answers. Then it waits for your approval. Corrections bring back only the changed parts.

Approval covers the whole brief, so it builds without pausing between parts. It returns early only when a discovery changes the outcome, what must not change, or a case. Actions your project reserves for an explicit request, such as commits, installs, and migrations, still need one unless the approved brief names them. The final report shows each case as working or unverified, then anything that differs from the brief.

### crazy-fact

Invoke it when you want a laugh:

```text
/crazy-fact
```

```text
/crazy-fact Something about the auth folder.
```

It digs through git history and the code, picks the fact you are least likely to guess, and ends with the commit, line, or command that proves it. It changes nothing and gives no advice. Say "another one" for a different kind of fact.

### Combining them

Combine the skills to keep a review in chat:

```text
$worth-doing Just asking: delegate a review of this feature.
Report worthwhile recommendations without making changes.
```

## Install

You need [Node.js](https://nodejs.org) 22.20 or later for `npx`. The [`skills`](https://www.npmjs.com/package/skills) installer supports Claude Code, Codex, Cursor, and other coding agents.

Install all skills for your user account:

```bash
npx skills add sharad-ritu/sr-skills --skill '*' -g
```

Choose your coding agents when prompted. To install only some skills, name each one:

```bash
npx skills add sharad-ritu/sr-skills -s just-asking -s worth-doing -g
```

Install [`unslop`](https://github.com/cursor/plugins/tree/main/pstack/skills/unslop) too. The skills use it to keep their writing plain, and work without it:

```bash
npx skills add cursor/plugins --skill unslop -g
```

Leave out `-g` to install into the current project instead. Start a new agent session if the skills do not appear.

### Update or remove

```bash
npx skills update -g
npx skills remove guided-merge -g
```

The installer keeps one copy of each skill in `~/.agents/skills` and links each agent to it.

### Install without npx

Copy a skill folder from [`skills/`](skills) into your agent's skills directory:

- Claude Code reads `~/.claude/skills/<name>/`.
- Codex reads `~/.agents/skills/<name>/`.

Keep the folder name equal to the skill's `name`, and keep `unslop` beside the other skills so they can find it.

### Contribute

Each skill lives in `skills/<name>/SKILL.md`, with optional `references/` and Codex metadata in `agents/openai.yaml`.

The [behavioral scenarios](evals/) cover each skill. In a fresh conversation, point the agent at the checkout's skill file and supply only the scenario setup and prompt. Compare its actions and output with the expected behavior. Keep related turns together. Use disposable projects and local test remotes for any changes, or ask for a dry run.

To install the checkout globally after testing:

```bash
npx skills add . --skill '*' -g
```

## References

The skill structure and writing draw on [pstack](https://github.com/cursor/plugins/tree/main/pstack), [Matt Pocock's skills](https://github.com/mattpocock/skills), and [Theo's tstack](https://github.com/t3dotgg/tstack). Theo's [video on his skill workflow](https://www.youtube.com/watch?v=5Bmp9cz1JN8) explains the natural-language triggers and explicit stopping points used here. `just-asking` is tailored to chat-only requests.

`worth-doing` also draws on [sol-loop](https://github.com/t3dotgg/tstack/blob/main/skills/sol-loop/SKILL.md) for scope control, minimal changes, independent assessment, and bounded review rounds. It applies those ideas to both fixes and improvements without requiring Sol or a review loop.

`write-doc` draws on [Karpathy's post about understanding model outputs](https://x.com/karpathy/status/2105819303471976479) for diagrams and interactive HTML.
