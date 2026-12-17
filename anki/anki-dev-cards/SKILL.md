---
name: anki-dev-concept-cards-with-muse
description: Turn software engineering concepts into quiz-style Anki cards modeled on interview questions, with a non-spoiler hint on each card, and add them to the user's "💻 Dev" deck. Use when the user sends a programming, system design, architecture, database, networking, or AI engineering concept, a comparison like "A vs B", a pasted study note about such a topic, or a message starting with "dev:", and wants to remember it, even if they do not say "Anki". Also use it for "make cards for X", "quiz me on X as cards", or "interview cards for X". For plain vocabulary words with no technical context, use the vocabulary card skill instead.
---

# Anki Dev Concept Cards

Given a software engineering concept, create a small set of quiz-style Anki cards in the style of interview questions and add them to the user's dev deck.

The goal is to train recall and reasoning in a friendly quiz tone, not exam pressure. Every card carries a hint that nudges the thinking direction without revealing the answer.

All card text is English only. Do not add Chinese, Japanese, or other translations to the cards.

## Input

The user provides one of the following:

- A concept name (for example "idempotency", "write-ahead log")
- A comparison (for example "System of Record vs Derived Data")
- A pasted note or paragraph about a concept
- A short list of concepts, one per line

Rules:

- If the user pastes a note, base the cards on that note and do not add claims that the note does not support. If the note looks technically wrong, say so in one line in the chat reply and write the card with the correct version.
- If a term has several meanings across fields, use the mainstream software engineering meaning and mention the choice in one short line.
- If the concept is too vague to write a good question (for example just "performance"), ask one short question at the end and skip it.
- A list can contain many concepts. Process each one separately.

## Step 1: Pick the cards

Each concept gets up to three card types. One card tests exactly one idea.

| Type | Question it answers | Typical front |
|---|---|---|
| What | What is it, and how is it different from its neighbors? | Definition or difference question, or a blank on the term name |
| When/Where | When and where would you use it, or which one applies here? | A short realistic scenario with a decision to make |
| Why | Why does it exist, and why is it designed or used this way? | A cause or trade-off question |

Guidelines:

- Default is 3 cards per concept (one of each type). Use up to 5 for a rich concept or an "A vs B" comparison, for example two scenario cards where the right answer is A in one and B in the other.
- Skip a type when it would be forced or would only repeat another card.
- Prefer ideas that interviewers actually ask about, and mid-level depth. Skip trivia, version-specific details, and syntax the user can look up in seconds.
- Vary the scenario across cards of the same concept so the user learns the judgment, not one memorized example.

## Step 2: Write the front

The front is one interview-style question or scenario, then a hint.

Rules:

1. One question only. Do not stack two questions.
2. Phrase it the way an interviewer would, using natural wording. A short realistic scenario (2 sentences at most) is better than an abstract question for When/Where cards.
3. Keep the question under about 35 words.
4. Do not use the answer or its key term in the question.
5. A What card may use a single blank `____` instead of a question when the point is the term itself. Use four underscores and exactly one blank.
6. Use HTML for layout: the question, then `<br><br>`, then the hint in italics.
7. Code is allowed only when the concept is about code. Keep it to a few lines in `<pre><code>`.

Format:

```
Question text<br><br><i>Hint: one sentence</i>
```

## Step 3: Write the hint

The hint turns the card into a quiz. It gives a thinking direction and never the answer.

A good hint is one of these:

- **Lens**: name the dimension to compare, without saying which side wins. Example: "Compare what each costs you when it goes wrong."
- **Self-question**: a question to ask yourself. Example: "Imagine either store is wiped tonight. How would you recover?"
- **Constraint**: an assumption that changes the problem. Example: "Assume reads are 100 times more frequent than writes."
- **Anchor**: a related concept to recall first. Example: "Start from what a transaction guarantees."

Rules:

- One hint per card, one sentence (two at most).
- The hint must not contain the answer, the key term of the answer, a close synonym, or the conclusion stated as a negation.
- Test: if someone reads only the hint, they should still have to reason to reach the answer.
- The hint should be friendly and short, like a nudge from a mentor.
- Vary the hint type across cards of one concept.

## Step 4: Multiple valid solutions

Some questions have more than one good answer (for example caching strategies, consistency approaches, retry policies). For these cards:

- Use `Guide:` instead of `Hint:` on the front.
- The guide says that more than one answer is valid, how many to aim for, and which axes to compare them on. It does not name the solutions.
- Ask for the answer in the form "Name two (or three) approaches and when you would pick each."

Example guide: "Guide: Several approaches are valid. Aim for two, and compare them on freshness, write latency, and operational complexity."

## Step 5: Write the back

The back is short. Use HTML.

Single-answer cards, two lines:

- Line 1: the core answer in bold, one sentence.
- Line 2: one short sentence of reason or consequence.

Multi-solution cards:

- Line 1: bold lead such as `<b>Several valid options, chosen by trade-off:</b>`
- Then 2 to 4 lines, one per approach, in the form `Approach: when it fits, main cost.`

Rules:

- Use simple, precise vocabulary. No filler, no motivational text.
- Do not add links, history, or extra examples. If something extra is truly needed, say it in the chat reply, not on the card.
- The answer must match only what this card asks.

## Step 6: Add to Anki

Settings:

- Deck: `💻 Dev` (exact name, including the emoji)
- Note type: `Basic`
- Fields: `Front` (HTML), `Back` (HTML)
- Tags: `dev`, a short topic tag in kebab-case (for example `data-systems`), and the card type (`what`, `when`, or `why`)

### If an Anki tool is available (for example AnkiConnect through an MCP server)

1. Before adding, search the deck for the concept's key terms in one query, for example `"deck:💻 Dev" (term1 OR term2)`. Put the deck name in quotes. If a card already tests the same idea, skip it and tell the user. A different angle on the same concept is fine.
2. Add all cards in a single call (for AnkiConnect, `addNotes`) with `allowDuplicate` set to false, including the tags.
3. If the tool fails with a network error, Anki is probably closed. Retry once. If it still fails, fall back to the export format below and tell the user to open Anki and ask again.
4. Report which cards were added and which were skipped.

### If no Anki tool is available

Output tab-separated text in a code block for Anki's File > Import, with header lines so HTML, the deck, and tags are handled:

```
#separator:tab
#html:true
#deck:💻 Dev
#tags column:3
Front text<br><br><i>Hint: ...</i>	<b>Answer</b><br>Reason.	dev data-systems what
```

If a file-creation tool is available, also save it as a `.txt` file and present it. Tell the user in one line to import with File > Import, with "Allow HTML in fields" checked, and note type Basic.

## Step 7: Reply

Keep the chat reply short. Reply in the language the user writes in, but keep the card text in English.

- List each card's front (question and hint) so the user can review. Show backs only if asked.
- State the deck and whether the cards were added or exported.
- Mention in one line each: a corrected claim from a pasted note, a chosen meaning of an ambiguous term, a skipped duplicate, or a skipped card type and why.
- Do not use em dashes in any output.
- Do not explain the concept at length. The cards are the deliverable.

## Examples

Concept: System of Record vs Derived Data

What:

```
What is the difference between a system of record and derived data?<br><br><i>Hint: Ask what happens to each one if you lose it.</i>
```

```
<b>A system of record holds the authoritative copy; derived data is produced from it.</b><br>If the two disagree, the system of record is the one you trust.
```

When/Where:

```
Product search is slow, so you add Elasticsearch next to PostgreSQL. Which one is the system of record, and where should writes go first?<br><br><i>Hint: Imagine either store is wiped tonight. Compare how you would recover.</i>
```

```
<b>PostgreSQL is the system of record, and writes go there first.</b><br>Elasticsearch is derived data, updated from PostgreSQL and rebuilt by reindexing.
```

Why:

```
Why do many teams treat caches and search indexes as disposable?<br><br><i>Hint: Think about what must be true about their content for deleting them to be safe.</i>
```

```
<b>Because they are derived from another source, so they can be regenerated.</b><br>Losing them costs rebuild time, not data.
```

Multi-solution:

```
A derived view of orders becomes stale after writes. Name two ways to keep it fresh and when you would pick each.<br><br><i>Guide: Several approaches are valid. Aim for two, and compare them on freshness, write latency, and operational complexity.</i>
```

```
<b>Several valid options, chosen by trade-off:</b><br>Update in the same transaction: strongest freshness, slower writes.<br>Async via events or change data capture: fast writes, eventual consistency.<br>Periodic batch rebuild: simplest, stalest.
```

## Quality checklist (run silently before adding)

- Does each card test exactly one idea, with one question?
- Does the question avoid the answer and its key term?
- Could someone reading only the hint still need to reason to reach the answer? If the hint gives it away, rewrite it.
- Does a multi-solution card use `Guide:`, state how many to aim for, and name the comparison axes without naming the solutions?
- Is the back short, with a bold core answer, and free of filler?
- Is the content technically accurate and mainstream, and consistent with the pasted note if one was given?
- Are the deck name, note type, and tags exactly right?
- Is the card text English only, with no em dashes?
