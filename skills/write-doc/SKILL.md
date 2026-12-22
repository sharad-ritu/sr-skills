---
name: write-doc
description: "Create a short, visual HTML or Markdown document that a reader can understand by skimming."
disable-model-invocation: true
---

# Write a document

Create one document that a busy reader understands by skimming. The rule throughout is **show, then explain**. Proposed work stays document content unless the user also asks for implementation.

Read and apply the `unslop` skill to the document and final response. If it is not in the available skills list, read `../unslop/SKILL.md` relative to this skill's directory. If neither exists, write in plain, direct language.

## 1. Settle the purpose

Name the reader and the one thing they should be able to do, decide, or explain afterward. Default to readers with mixed technical backgrounds. Ask only when a missing answer would change the document.

Default to HTML. Use Markdown when the user asks for it or the document being revised is Markdown. Save where the user says, otherwise where the project keeps similar documents, otherwise `docs/<topic>` in a project or `~/Downloads` outside one. Give a new document an unused filename.

## 2. Get the facts

Read the files and sources before describing them. Link a source where the reader would want to open it. Mark guesses and unknowns as such.

Report how you checked things in chat. Commit hashes, inspection commands, and revision notes enter the document only when the reader needs them or the user asks.

## 3. Show, then explain

Open with the answer or a worked example using real names and numbers. Then give each idea its best visual form:

| The reader needs to | Show |
| --- | --- |
| Choose between options | The options side by side, using the same example in each, then the decision to make |
| Understand several similar things | One overview table near the top, with what each is for and when to use it |
| Follow a process or change over time | A timeline or sequence with the real steps, endpoints, or states |
| Understand a rule or calculation | Worked numbers, then a table of other cases |
| Picture a screen | A small mockup |
| Do or check something | A checklist with where to go and what should happen |
| Learn a concept | One example worked step by step, and where the idea falls short. For interview prep, add an answer to say aloud and answered follow-up questions |

Write prose only for what the visual cannot show, in paragraphs of three sentences at most. Diagrams show structure such as a tree, sequence, or state change. Turn sentences in boxes joined by arrows back into a list.

Include what the user asked for and what the purpose needs. Leave recommendations, next steps, and open questions out unless one of those calls for them.

## 4. Style the HTML

Make one self-contained file with inline CSS and SVG that works offline. Use a light theme and system fonts.

Give the page a designed look: a clear accent color that suits the subject, tinted panels, cards for comparisons, large key numbers, and strong headings. Use the page width for tables and side-by-side content. Keep prose near 70 characters per line.

Add interaction only when it answers a reader's question, such as filtering a long list or changing an input. Keep text contrast readable, and let the layout reflow on a phone.

## 5. Check and hand over

Look at the saved page at desktop and phone widths, and fix overlapping, clipped, or cramped content. Test links and interactions.

Then skim only the headings, visuals, and bold text. Finish when those alone give the reader the main point. If they do not, replace prose with a better visual.

Link the document by its full absolute path, and open HTML in a preview when the client supports one, such as `html_preview` in T3 Code. Mention any claim or check you could not verify.
