# Senior Java Interview Prep

A public MkDocs Material site with senior Java interview notes. Topics are learned in chat first, then exported here as structured notes that can teach the topic again. Pushing to `main` publishes the site.

## Learn first, export later

1. While a topic is being discussed, teach it: explain, ask check questions, and correct misunderstandings. Do not edit `docs/`.
2. Export only after the user says they fully understand the topic. A correct answer, "ok" or "thanks" is not that signal. If it is unclear, ask.
3. Export only the topics they confirmed. Leave the rest of the chat for later.

If the user shares an existing chat (link, pasted text or file) and asks to add it, that request is the signal to export.

## Export a topic

Read these two files before the first export and follow them. Cursor uses them too, so change a shared rule there, not only here.

- `.cursor/skills/ingest-chat/SKILL.md`: the full procedure, including how to read ChatGPT share links
- `.cursor/rules/interview-notes-style.mdc`: the page style

When the chat to export is the current conversation, use it directly as the source text.

These rules always apply:

- **Check facts.** Verify claims against primary sources (JLS, JVM specification, JEPs, official Oracle and Spring docs). Tag version-specific facts, for example "Java 21+". Leave out what you cannot confirm and report it.
- **Write to relearn, not to summarize.** For each concept: the problem it solves, how it works, a real example, the interview answer, and questions with hidden answers. The style rule has the details, and `docs/java-core/jvm-memory-gc.md` is the model.
- **Merge into the matching page.** Read the page first, extend its sections, keep what is still correct, and do not duplicate. Never commit raw chat text.
- **New page only when nothing fits.** Add it to `nav` in `mkdocs.yml` with the same title as the page, and to `docs/roadmap.md` if it is a study topic.
- **Feed the question bank.** Add each practice question to the matching table in `docs/question-bank.md` with a one-line answer and a level: `strong`, `medium` or `weak`. Use `weak` until the user has practised it.
- **Build before finishing.** Run the command below and fix every warning.

## Build

```bash
pip install -r requirements.txt
mkdocs build --strict
```

A passing build does not prove that a page looks right. Markdown that needs an extension missing from `markdown_extensions` in `mkdocs.yml` is shown as raw text, so check the generated HTML in `site/` when you use new syntax. Do not commit `site/`.

## Privacy

The repository and the site are public. Never commit salary, offer or personal details. If a chat or an interview log entry includes names of people or companies, or work stories that identify an employer, leave them out unless the user confirms they can be public, and say what was left out.

## Commit and report

- One commit per exported topic or chat, for example `docs: add virtual threads notes`.
- Work on a branch and open a pull request. Merging it publishes the notes.
- Finish with a short summary: pages changed, what was added, what was skipped and why, doubtful claims, and topics that still need a page.
