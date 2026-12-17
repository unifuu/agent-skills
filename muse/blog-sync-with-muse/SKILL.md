---
name: blog-sync-with-muse
description: Sync a note from the user's Obsidian Writing folder to a blog post, copying the body as-is and keeping only the blog frontmatter. Use when the user says "sync", names a Writing note to sync or publish to the blog, or asks to sync blog posts with Obsidian.
---

# Blog Sync

Sync one Obsidian Writing note to one blog post, or sync all existing blog posts when the user just says "sync".

## Locations

- Source: the Writing folder in the user's Obsidian vault. Search only there, not other vault folders. Ask for the vault path if it is not already known.
- Target: the blog posts folder in the user's blog repo. Ask for the path if it is not already known.
- Blog filenames are `snake_case.md`, derived from the note title: lowercase, spaces become `_`, digits stay. For example, `MY 2K26` becomes `my_2k26.md` and `Learn Anything So Fast` becomes `learn_anything_so_fast.md`.

## Which notes to sync

- The user names a note: sync that note. Match an existing blog post by title or filename and update it. If no post matches, create a new post file with the snake_case filename.
- The user just says "sync": the existing blog post list is the base. For each blog post, find the matching Writing note and update the post. Do not create new posts in this mode, and do not sync Writing notes that have no blog post.
- If a named note is not in the Writing folder, or the match is ambiguous, stop and report it instead of guessing or searching other folders.
- Check the note's `status` property before creating a new post. Synced notes have `status: true`. If it is empty or `false`, flag it and ask before publishing it as a new post.

## Format

Obsidian Writing notes carry frontmatter such as `type`, `title`, `desc`, `date`, `source`, `related`, `tags` and `status`. The blog post keeps only:

```yaml
---
title: <from the Obsidian note>
desc: <from the Obsidian note>
date: <from the Obsidian note, YYYY-MM-DD>
---
```

- `title`, `desc`, `date`: copy from the Obsidian note. Never change `date` to the sync date.
- Do not copy Obsidian `type`, `source`, `related`, `tags` or `status` to the blog.
- If an existing blog post already has `tags`, keep the blog post's own tags. Never add tags from Obsidian, and do not invent tags for a new post.
- Quote a `title` or `desc` value in YAML when it contains characters that need quoting, such as a colon followed by a space.
- Copy the Obsidian note body to the blog post body verbatim, after one blank line following the frontmatter. Wikilinks stay as `[[...]]`. Keep headings, tables, lists, tabs and strikethrough as written. Do not add an H1 title heading; the body starts with the note's own first heading or line.

## Style

- Syncing is copying, not rewriting. Do not expand, summarise, translate or formalise the text, and keep the author's slang, language mixing and discourse markers as written.
- Only fix grammar when the user asks for it. Then make the smallest fix in the Obsidian note first, sync the fixed note, and report exact changed lines as ❌ → ✅. Keep the author's voice: no added subjects or pronouns, no formalising slang, no em dash.

## Before and after writing

- Re-read the current Obsidian note and the current blog post right before writing. The user edits notes themselves, so never write from a stale copy.
- If the frontmatter and body already match, make no change.
- After writing, re-read the blog post and verify the body matches the Obsidian note body and the frontmatter holds only the blog fields.
- Syncing files only. Do not commit, push, publish or deploy unless the user asks.

## Report

- One line per post: created, updated, no change, or no matching Writing note found.
