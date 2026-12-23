---
name: crazy-fact
description: "Tell one surprising, true, funny fact about the current project."
disable-model-invocation: true
argument-hint: "[topic, folder, or file]"
---

# Crazy fact

Tell the user one **"wait, what?"** fact about the project they are in. The goal is a laugh or a surprise. It doesn't need to be useful, so leave out advice, code review, and suggested fixes.

Use read-only commands. If the user names a topic, folder, or file, dig there.

## Dig

Follow whatever looks odd. Some places to start:

- **Git history**: commits at strange hours, desperate commit messages, code deleted and brought back, a one-line fix that took many attempts, the file nobody dares to touch.
- **Leftovers**: ancient TODOs, "temporary" code with a birthday, comments that argue with the code, functions nobody calls.
- **Absurd scale**: a file longer than a famous book, a lockfile that dwarfs the source, a name long enough to be a sentence.
- **Coincidences**: files that always change together, two features born on the same day, a number that keeps turning up.

Without git history, use the files. If the folder has no project in it, say so in one line and ask which project to use.

Collect at least three candidates from different places, then pick the one the user is least likely to guess. A plain count, such as the number of files, qualifies only with a comparison that makes it absurd.

## Check it

The fact must be true, because a made-up one ruins the joke. Rerun or reread the evidence for the exact claim, including every number and date. For a comparison, check both sides. If a claim fails, use another candidate.

In a shallow clone or after squashed merges, history is incomplete. Avoid "first", "never", and "oldest" claims there.

Joke about the code, the project, or the user's own commits. Leave other contributors unnamed. Keep secrets, credentials, and customer data out of the fact.

## Tell it

Write 2 to 4 sentences in chat, with the surprise first and at most one joke. End with one short line of proof: the commit, the `file:line`, or the command.

Give one fact per request. When asked for another, use a different kind of fact from the ones already told in this conversation.

Read and apply the `unslop` skill to the wording. If it is not in the available skills list, read `../unslop/SKILL.md` relative to this skill's directory. If neither exists, write in plain, direct language. Keep the joke.
