---
name: anki-vocab-cards-with-muse
description: Turn English or Japanese words into fill-in-the-blank Anki cards, one card per core meaning, and add them to the user's Anki decks ("🇺🇸 English", "🇯🇵 Japanese"). Use when the user sends one or more bare words or short phrases in English or Japanese with no other instruction, or says things like "add this word", "make a card for X", "Anki this", or "このことばをカードに". Also use it when the user pastes a word list they just looked up and wants to remember it. Do not wait for the user to say "Anki" if the message is just vocabulary items.
---

# Anki Vocabulary Cards

Given one or more words, create fill-in-the-blank Anki cards (one card per important meaning) and add them to the correct deck.

The learner studies English and Japanese monolingually. English cards use English only, and Japanese cards use Japanese only. Never add Chinese, translations, or glosses in another language to the cards.

## Input

The user provides one word or short phrase, or a list of them (one per line or bullet).

Detect the language of each item by script:

| Script | Language | Deck |
|---|---|---|
| Kana, or Chinese characters (kanji) | Japanese | `🇯🇵 Japanese` |
| Latin letters only | English | `🇺🇸 English` |

Notes:

- A list can mix languages. Process each item in its own language and its own deck.
- The user may give a word in dictionary form (for example 弁える, hinder) or in an inflected, stem, or partial form (for example 寄越し, 誘き, 破る気). In both languages, the front sentence may use any inflected form of the word, and the answer on the back is that exact form. Do not force the dictionary form. See Step 2 rule 9.
- If the user gives an inflected form, keep that exact form as the blanked word and the answer, unless it cannot form a natural sentence. If the user gives a dictionary form, choose the inflection that makes the most natural sentence.
- If an item is probably a typo or its meaning is unclear, make a best guess and mention it in one short line. If it cannot be guessed (for example an unusual honorific or passive form that may be a typo), skip it and ask one short question at the end.
- If the input is a multi-word phrase or idiom, treat it as one entry.
- If the item is not a vocabulary word (for example a place name, a person's name, or a map label), skip it and say so in one short line.
- If the item is in any other language, do not make a card. Tell the user in one line that only English and Japanese are supported.

## Step 1: Pick the meanings

Choose the core senses a learner is most likely to meet in everyday reading, news, fiction, and conversation.

- Usually 1 to 3 cards per word. Use 1 if the word is essentially single-sense.
- Skip rare, archaic, highly specialized, slang-only, and very idiomatic senses.
- Split senses only when the usage or collocation really differs (for example, Japanese 委ねる: "delegate a decision" vs "give oneself over to something"). Do not split trivial nuance differences.
- One card tests one meaning. Never mix two senses on one card.

## Step 2: Write the front

The front is a single natural sentence or collocation with the target word replaced by `____`.

Rules:

1. Exactly one blank, using four underscores: `____`.
2. Replace the whole target form, including inflection and endings (okurigana in Japanese, inflection in English). Keep particles and prepositions outside the blank, because they are part of the collocation (Japanese を, に; English prepositions).
3. The sentence should strongly point to this word. A native speaker should fill in the target word first, not a near-synonym. If several synonyms fit (for example 任せる, 託す for 委ねる), pick a more distinctive collocation instead of adding hints.
4. Do not leave the target word, or a word from the same family, anywhere else in the sentence.
5. Use a common, high-frequency collocation. Prefer realistic news, daily life, or work contexts over textbook-style sentences.
6. Keep it short: about 25 characters for Japanese, about 15 words for English.
7. Nouns: use a context sentence where the noun is the missing piece. If no natural sentence works, use a short plain definition as the front instead.
8. Front is plain text. No bold, no reading, no hints.
9. Use whatever inflected form the sentence needs. The target word does not have to appear in dictionary form. For example, for 弁える the sentence may need 弁えて, and for interpret it may need interpreted. The blank replaces that exact inflected form, and the back shows the same form as the answer (Step 3).

Examples:

- English: `The new policy will ____ economic growth.`
- English, inflected: `The witness ____ him as the thief, but the police later found the real culprit.` (answer: misidentified)
- Japanese: `少子高齢化によって、____が減少している。`
- Japanese verb: `音楽に身を____。`
- Japanese, inflected: `自分の立場を____、発言を控えた。` (answer: 弁えて)

## Step 3: Write the back

The back has exactly two lines. Use HTML so it renders correctly in Anki.

Line 1: the answer in bold. In both languages this is the exact form that was blanked on the front, not the dictionary form (for example 弁えて, not 弁える; interpreted, not interpret).
- English: `<b>answer</b>`, for example `<b>misidentified</b>`.
- Japanese: `<b>answer (reading)</b>` with the reading of the answer form in hiragana, including its okurigana, for example `<b>弁えて (わきまえて)</b>`. Add the reading only if the answer contains kanji. Do not add a reading for kana-only or katakana words.

Line 2: a short definition (the meaning of the answer) in the same language as the word. Write the definition in its base, dictionary-style form even when the answer on line 1 is inflected (for example, line 1 `弁えて`, line 2 ends with the plain form `行動をする`). Do not conjugate the definition to match.
- English: Learner's dictionary style (Oxford Learner's, Cambridge, Longman). Simple vocabulary, one clause. Verbs start with "to", nouns with "a/an/the", adjectives with a short paraphrase. Do not use the headword or its derivatives in the definition.
- Japanese: simple Japanese, one short sentence, using common words (around JLPT N3 vocabulary where possible). Do not use the headword in the definition.
- The definition must match only the sense tested on this card.

Format:

```
<b>hinder</b><br>to make it difficult for something to develop or happen
```

```
<b>働き手 (はたらきて)</b><br>仕事をして、家や社会を支える人
```

```
<b>弁えて (わきまえて)</b><br>物事の善悪や状況をよく理解して、それに合った行動をする
```

Do not add example sentences, synonyms, etymology, translations, or real-world context notes. The user's card format is intentionally minimal. If you think something extra is truly needed (for example, a word whose pronunciation is commonly misread), say so in the chat reply and do not put it on the card.

## Step 4: Add to Anki

Settings:

- Deck: `🇺🇸 English` or `🇯🇵 Japanese` (exact names, including the flag emoji)
- Note type: `Basic`
- Fields: `Front` (plain text), `Back` (HTML as above)

### If an Anki tool is available (for example AnkiConnect through an MCP server)

1. Before adding, search the target deck for the words in one query, for example `"deck:🇯🇵 Japanese" (word1 OR word2 OR word3)`. Because cards may contain inflected forms, search for the dictionary form and also for the stem without the ending (for example 弁え, not only 弁える). Put the deck name in quotes. If a card for the same word and same sense already exists, skip it and tell the user. A different sense of the same word is fine to add.
2. Add all cards for one deck in a single call (for AnkiConnect, `addNotes`) with `allowDuplicate` set to false. For a mixed-language list, make one call per deck.
3. If the Anki tool fails with a network error, Anki is probably closed. Retry once. If it still fails, fall back to the export format below and tell the user to open Anki and ask again.
4. Report which cards were added and which were skipped.

### If no Anki tool is available

Output the cards as tab-separated text in a code block, ready for Anki's File > Import. Include the header lines so HTML and the deck are handled automatically:

```
#separator:tab
#html:true
#deck:🇺🇸 English
The new policy will ____ economic growth.	<b>hinder</b><br>to make it difficult for something to develop or happen
```

One block per deck. If a file-creation tool is available, also save the block as a `.txt` file and present it. Tell the user in one line to import it with File > Import (with "Allow HTML in fields" checked), and that the note type should be Basic.

## Step 5: Reply

Keep the chat reply short. Reply in the language the user is writing in, but keep the card text in the target language.

- List what was added per word: Front for each card (and Back only when the user asks), so the user can review it. A compact table is fine for long lists.
- State the deck(s) used and whether the cards were added or exported.
- Mention skipped senses only if the user might wonder (for example, "skipped the rare legal sense").
- Mention any dictionary-form change, typo guess, or skipped item in one short line each.
- If a blank could easily be filled by a near-synonym, mention it in one line and offer a more distinctive sentence.
- Do not use em dashes in any output.
- Do not explain the word at length. The cards are the deliverable.

## Quality checklist (run silently before adding)

- Is there exactly one blank, with the whole target form blanked?
- Would a competent speaker fill in this word and not a synonym?
- Is line 1 of the back exactly the form that was blanked (inflected if the sentence needed it), in bold?
- Is the definition free of the headword and in the target language only?
- Is each card limited to one sense?
- Is the deck name exactly right?
- Does a Japanese kana-only or katakana headword have no reading?
