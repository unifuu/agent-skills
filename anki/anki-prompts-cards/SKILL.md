---
name: anki-prompts-with-muse
description: Check the user's own English prompts for grammar and unnatural expression, fix them with the smallest natural change, and turn the fixes into Anki cards in the "💬 Prompts" deck. Use when the user sends an English prompt to check or fix, says "prompt cards", "fix my prompt", or asks to collect prompt mistakes for Anki.
---

# Anki Prompt Cards

Turn the user's own English prompts into recall cards. The point is not vocabulary. The point is: next time they want to say the same thing, the natural phrasing comes first.

All card text is English only. No Chinese or Japanese on cards. No em dash in cards or replies.

## Standing collection rule

- When the user sends English prompts during normal work and one has a clear grammar or expression problem, do not interrupt the task to correct it.
- Finish the task first. At the end, batch the prompt fixes: show ❌ original → ✅ natural, one short reason each.
- Add a card only for a real, repeatable pattern: missing verb, wrong preposition, singular/plural mismatch, unnatural collocation, word order, "base on" for "based on", "the left" for "the rest".
- Not only grammar mistakes. Also card prompts that are grammatical but unnatural ("you should say it like this" phrasing), and instructions that are unclear or could cause misunderstanding/discrepancy: missing referent ("Fix again", "How about now?"), unnamed tool or object ("Plz call MCP", "The add-ons"), ambiguous scope, fragment follow-ups, and vague limits. For these, Purpose states what the user meant, Tips names what is unclear (never the answer), and Back gives the clear natural prompt they should say next time, with the missing referent/tool/scope named explicitly.
- Same-issue cap: max 2 cards per issue type in the deck. Check pattern tags before adding.
- Do not card typos, one-off names, or prompts that are already natural. A prompt that is already natural needs no card.
- Keep the user's casual chat style when it is natural in chat. Keep "plz", "gimme", "gonna", "tryna", "btw" as they write them. Do not formalise slang into formal English. Fix grammar and collocation, not voice.
- Smallest natural fix only. Do not rewrite the prompt into a different, longer, more polite prompt.

## Card design

One card per prompt. One main pattern per card. If a prompt has two separate problems, the back fixes both, Tips names both parts that are wrong without giving the answer, and line 2 of the back names the main pattern.

### Same-issue cap

- Do not add cards for the same issue repeatedly. Max less than 3 per same issue, so max 2 cards per issue type.
- Issue types include: plural (word -> words, idea -> ideas), based on, missing verb, article, preposition, collocation, word order, question form, uncountable noun, adjective form.
- Before adding, count existing cards in the deck by pattern tag. If an issue type already has 2 cards, skip new cards for that issue, even if the prompt is wrong. Mention skipped in reply only briefly.
- Prefer a new pattern over a third example of an old pattern.

### Front

Exact format, three labelled sections. The user must produce the natural version from memory.

```
Purpose:<br>[one line intent, what the user wanted to do]<br><br>Attempt:<br>"[the exact original]"<br><br>Tips:<br>[which part is incorrect, do NOT mention the answer or correct form]
```

Rules:

- Purpose: one line, plain English, different words from the answer where possible. Do not put the corrected phrase in Purpose.
- Attempt: quote the attempt exactly, including "plz" and punctuation. Do not silently clean it up. If the original prompt is long, quote only the sentence with the problem.
- Tips: point to the incorrect part only, for example: `Check the verb form after "then".` / `One noun should be plural. One preposition is wrong.` / `A verb is missing in the first sentence.`
- Tips must NOT mention the answer, the correct word, or the correct form. No corrected phrase, no "use X instead of Y" on the front.
- No blank needed. The whole prompt is the thing to re-say.

### Back

Exactly two lines, HTML:

```
<b>[natural version, smallest fix, casual style kept]</b><br>[one line: the pattern, why the fix works]
```

Rules:

- Line 1 is the full natural prompt in bold, ready to copy and reuse.
- Line 2 names the pattern in simple English. Examples: `Use "based on" at the start, not "base on".` / `Missing verb: "New ... is just 199."`
- No grammar lecture, no synonyms list, no translation.

### Examples

Front:
```
Purpose:<br>You want Backup words moved into the English deck, then deleted from Backup.<br><br>Attempt:<br>"Plz read my Backup deck, then move the word one by one to English deck with this SKILL (then delete the words from Backup deck)."<br><br>Tips:<br>Check singular/plural. Check the preposition before "English deck". Check the phrase for using a skill.
```
Back:
```
<b>Plz read my Backup deck, then move the words one by one into my English deck using this skill, then delete them from the Backup deck.</b><br>Plural "words / them", move "into" a deck, and "using this skill".
```

Front:
```
Purpose:<br>You ask where the other new cards are.<br><br>Attempt:<br>"But my New in English deck just 199, where is the left?"<br><br>Tips:<br>A verb is missing in the first part. The last phrase for the remaining cards is wrong.
```
Back:
```
<b>But New in my English deck is just 199. Where are the rest?</b><br>Missing verb "is", and "the rest" means the remaining ones, not "the left".
```

## Add to Anki

Settings:

- Deck: `💬 Prompts` (exact name). Create it with AnkiConnect `createDeck` if it does not exist.
- Note type: `Basic`
- Fields: `Front` (HTML as above), `Back` (HTML as above)
- Tags: `prompts`, plus one pattern tag in kebab-case, for example `based-on`, `missing-verb`, `the-rest`, `plural`, `preposition`, `collocation`.

Route (AnkiConnect):

- AnkiConnect runs locally with Anki, by default at 127.0.0.1:8765. It is only reachable from the same machine unless the user sets up a relay.
- If the agent runs on a different machine, direct adds can go through a browser on the Anki machine: tab on `http://127.0.0.1:8765`, DevTools console same-origin `fetch('/', POST ...)` with `action`, `version: 6`, `params`. The browser may come to the front briefly.
- Retry the local route once before any export fallback. A failed first attempt is not proof it is blocked.
- Before adding: `deckNames`, `createDeck` for `💬 Prompts` if missing, duplicate check with `findNotes` on `"deck:💬 Prompts"` searching a distinctive phrase from the original attempt, then `canAddNotes` with the exact notes.
- Add in one `addNotes` call, `allowDuplicate: false`. Verify `error` is null, returned ID count matches, no null IDs. Re-query deck count; the deck screen new count can lag or sit at a daily limit.
- Export TSV only after the local route was attempted and retried and Anki is verified closed or unreachable, and say that is why.

## Reply

Keep it short.

- Show each card as ❌ original → ✅ natural, with the one-line reason.
- State deck and added count, or skipped duplicates.
- Do not explain English at length. The cards are the deliverable.

## Quality checklist (run silently)

- Is the problem a repeatable pattern, not a typo?
- Does the front use exactly Purpose / Attempt / Tips, with Tips naming only which part is wrong and never the answer?
- Is this issue type under the cap of 2 cards in the deck?
- Is the attempt quoted exactly?
- Is the back the smallest natural fix, casual style kept?
- Does line 2 name one pattern in simple English?
- English only, no em dash, deck exactly `💬 Prompts`?
