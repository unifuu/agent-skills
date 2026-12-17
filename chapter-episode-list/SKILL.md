---
name: chapter-episode-list-with-muse
description: List chapters of a book or game, or episodes of an anime, as a numbered markdown checklist with English titles. Use when the user asks for a chapter list, episode list, or table of contents.
---

# Chapter and Episode List

Produce a clean markdown checklist of chapters or episodes for a book, game, or anime, so the user can track their progress. All boxes are unchecked by default.

## Output Format

### Books

Use the heading `## Chapters` and a flat list:

```
## Chapters

- [ ] 0. Introduction
- [ ] 1. ENGLISH TITLE 1
- [ ] 2. ENGLISH TITLE 2
```

### Games

Use the heading `## Chapters`. If the game groups its chapters into sections (locations, days, acts, parts), add a `### N. Section Name` sub-heading for each group, then list that group's chapters below it. Chapter numbers are continuous across the whole game and do NOT restart in each section. Section numbers are separate and start at 1.

```
## Chapters

### 1. Jackson

- [ ] 1. Prologue
- [ ] 2. Waking Up
- [ ] 3. The Overlook
- [ ] 4. Patrol
- [ ] 5. The Horde
- [ ] 6. The Chalet
- [ ] 7. Packing Up

### 2. Seattle Day 1 (Ellie)

- [ ] 8. The Gate
- [ ] 9. Downtown
- [ ] 10. Eastbrook Elementary
- [ ] 11. Capitol Hill
- [ ] 12. Channel 13
- [ ] 13. The Tunnels
- [ ] 14. The Theatre
- [ ] 15. The Birthday Gift
```

If the game has no sections, use the flat list from the book format (without the `0.` rule).

### Anime

Use the heading `## Episodes` and a flat list:

```
## Episodes

- [ ] 1. The Beat of Emotions
- [ ] 2. Glowing Dawn
- [ ] 3. Facing Mirrors
```

(Sample from Digimon Beatbreak, season 1, first 3 episodes only. A real answer must list every episode the user asked for.)

## Numbering Rules

1. Every item is `- [ ] N. Title`: an unchecked box, the number, a period, a space, then the title. Never output `- [x]`, even if the user's example is checked.
2. Games and anime: number from 1 in official order.
3. Books: the number in the list must match the real chapter number printed in the book. Titles must NOT include the original "Chapter N:" prefix, only the title text. Example: the original "Chapter 1: API Design" becomes `- [ ] 1. API Design`.
4. Books with an unnumbered Introduction before Chapter 1: list it as `- [ ] 0. Introduction`. This keeps the list numbers aligned with the real chapter numbers, so "1" never clashes with "Chapter 1".
   - Original contents:
     ```
     1. Introduction
     2. Chapter 1: API Design
     3. Chapter 2: XXXX
     ```
   - Correct output:
     ```
     ## Chapters

     - [ ] 0. Introduction
     - [ ] 1. API Design
     - [ ] 2. XXXX
     ```
5. If a book has no numbered chapters at all (only titles), number every item from 1 in order, including the introduction.
6. Skip other front and back matter (preface, foreword, acknowledgments, index, appendix) unless the user asks for it, or the appendix is a numbered chapter.

## General Rules

1. Output only the heading(s) and the checklist. No intro, no summary, no extra commentary unless something needs a warning (see "Accuracy").
2. Use `## Episodes` for anime and `## Chapters` for books and games.
3. Titles must be in English. If the official title is in another language, use the official English release title. If no official English title exists, use a short, faithful English translation.
4. Keep the capitalization of the official English release. Do not add quotes, bold, or extra symbols around titles.
5. Wrap the final answer in a fenced markdown code block so the user can copy the raw markdown directly. Use four backticks for the outer fence because the content contains its own formatting.
6. Do not use the em dash character anywhere in the output. Use a colon, comma, or parentheses instead.

## Accuracy

- Do not invent titles. If the work is recent, niche, or you are not fully sure of the exact titles and count, use web search to verify the official list before answering.
- For books, use the table of contents of the latest edition unless the user names a specific edition.
- For games, use the main story chapters in official order. If a game uses another term (stages, missions, acts), still use the `## Chapters` heading and keep the official English names. Use the game's own grouping for the `###` sections, and skip sections if the game has none.
- For anime, list the episodes of the season or series the user asked for. If the user did not specify a season and the series has several, default to season 1 and say so in one short sentence after the code block.
- Do not include recap episodes, OVAs, or specials unless the user asks. If included, keep them in release order and label them in the title, for example `Recap: Title`.
- If part of the list cannot be verified, say so in one short sentence after the code block instead of guessing.