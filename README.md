# Agent Skills

A collection of agent skills.

## Skills

| Skill | Description |
| --- | --- |
| [`anki-dev-cards`](./anki/anki-dev-cards) | Turns software engineering concepts into quiz-style Anki cards with a hint on each card. |
| [`anki-prompts-cards`](./anki/anki-prompts-cards) | Checks English prompts for grammar and unnatural expression, then turns fixes into Anki cards. |
| [`anki-vocab-cards`](./anki/anki-vocab-cards) | Turns English or Japanese words into fill-in-the-blank Anki cards, one per core meaning. |
| [`chapter-episode-list`](./chapter-episode-list) | Lists book chapters, game chapters, or anime episodes as an unchecked, numbered Markdown checklist. |
| [`blog-sync-with-muse`](./muse/blog-sync-with-muse) | Syncs a note from an Obsidian Writing folder to a blog post, copying the body as-is and keeping only the blog frontmatter. |
| [`day-check-with-muse`](./muse/day-check-with-muse) | Checks Apple Calendar, Obsidian daily notes, and Apple Reminders together, then provides a current and upcoming daily briefing. |

## Naming Rules

- One folder per skill, named in kebab-case, for example `anki/anki-vocab-cards/`.
- The skill file is always named `SKILL.md` inside its folder, for example `anki/anki-vocab-cards/SKILL.md`.
- Every `SKILL.md` starts with YAML frontmatter: `name: <skill>-with-muse` and a `description:` ending with a "Use when ..." trigger sentence.
- No personal information in skill files: no personal names, home paths, device IDs, tokens, or private deck/vault details beyond generic examples.
