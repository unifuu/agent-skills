---
name: anki-vocab-cards-with-muse
description: Turn English, Japanese, or Korean words into fill-in-the-blank Anki cards, one card per core meaning, and add them to the user's Anki decks ("🇺🇸 English", "🇯🇵 Japanese", "🇰🇷 Korean"). Use when the user sends one or more bare words or short phrases in English, Japanese, or Korean with no other instruction, or says things like "add this word", "make a card for X", "Anki this", "このことばをカードに", or "단어 카드 만들어줘". Also use it when the user pastes a word list they just looked up and wants to remember it. Do not wait for the user to say "Anki" if the message is just vocabulary items.
---

# Anki Vocabulary Cards

Given one or more words, create fill-in-the-blank Anki cards (one card per important meaning) and add them to the correct deck.

The learner studies English and Japanese monolingually. English cards use English only, and Japanese cards use Japanese only. Never add Chinese, translations, or glosses in another language to those cards.

Korean cards are the one exception. They are Korean plus a Traditional Chinese (繁體中文) gloss in half-width parentheses, as described in Step 2 and Step 3. Never use Simplified Chinese.

## Input

The user provides one word or short phrase, or a list of them (one per line or bullet).

Detect the language of each item by script:

| Script | Language | Deck |
|---|---|---|
| Hangul | Korean | `🇰🇷 Korean` |
| Kana, or Chinese characters (kanji) | Japanese | `🇯🇵 Japanese` |
| Latin letters only | English | `🇺🇸 English` |

Notes:

- Chinese characters alone are treated as Japanese unless the user says the word is Korean.
- A list can mix languages. Process each item in its own language and its own deck.
- The user may give a word in dictionary form (for example 弁える, hinder, 맡기다) or in an inflected, stem, or partial form (for example 寄越し, 誘き, 破る気, 중요한). In every language, the front sentence may use any inflected form of the word, and the answer on the back is that exact form. Do not force the dictionary form. See Step 2 rule 10.
- If the user gives an inflected form, keep that exact form as the blanked word and the answer, unless it cannot form a natural sentence. If the user gives a dictionary form, choose the inflection that makes the most natural sentence.
- If an item is probably a typo or its meaning is unclear, make a best guess and mention it in one short line. If it cannot be guessed (for example an unusual honorific or passive form that may be a typo), skip it and ask one short question at the end.
- If the input is a multi-word phrase or idiom, treat it as one entry.
- If the item is not a vocabulary word (for example a place name, a person's name, or a map label), skip it and say so in one short line.
- If the item is in any other language, do not make a card. Tell the user in one line that only English, Japanese, and Korean are supported.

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
2. Replace the whole target form, including inflection and endings (okurigana in Japanese, verb or adjective endings in Korean, inflection in English). Keep particles and prepositions outside the blank, because they are part of the collocation (Japanese を, に; Korean 을/를, 에게; English prepositions).
3. The sentence should strongly point to this word. A native speaker should fill in the target word first, not a near-synonym. If several synonyms fit (for example 任せる, 託す for 委ねる), pick a more distinctive collocation instead of adding hints.
4. Do not leave the target word, or a word from the same family, anywhere else in the sentence.
5. Use a common, high-frequency collocation. Prefer realistic news, daily life, or work contexts over textbook-style sentences.
6. Keep it short: about 25 characters for Japanese or Korean, about 15 words for English (not counting the Korean Chinese translation).
7. Nouns: use a context sentence where the noun is the missing piece. If no natural sentence works, use a short plain definition as the front instead.
8. Front is plain text. No bold, no reading, no hints.
9. Korean only: after the sentence, add a space and a Traditional Chinese translation of the whole sentence, with the answer word filled in, inside half-width parentheses `( )`. Translate naturally, not word for word. Do not mark or bold the answer word in the translation.
10. Use whatever inflected form the sentence needs. The target word does not have to appear in dictionary form. For example, for 弁える the sentence may need 弁えて, and for interpret it may need interpreted. The blank replaces that exact inflected form, and the back shows the same form as the answer (Step 3).

Examples:

- English: `The new policy will ____ economic growth.`
- English, inflected: `The witness ____ him as the thief, but the police later found the real culprit.` (answer: misidentified)
- Japanese: `少子高齢化によって、____が減少している。`
- Japanese verb: `音楽に身を____。`
- Japanese, inflected: `自分の立場を____、発言を控えた。` (answer: 弁えて)
- Korean: `이번 시험은 나에게 아주 ____ 기회다. (這次考試對我來說是非常重要的機會。)` (answer: 중요한)

## Step 3: Write the back

The back has exactly two lines. Use HTML so it renders correctly in Anki.

Line 1: the answer in bold. In every language this is the exact form that was blanked on the front, not the dictionary form (for example 弁えて, not 弁える; interpreted, not interpret; 중요한, not 중요하다).
- English: `<b>answer</b>`, for example `<b>misidentified</b>`.
- Japanese: `<b>answer (reading)</b>` with the reading of the answer form in hiragana, including its okurigana, for example `<b>弁えて (わきまえて)</b>`. Add the reading only if the answer contains kanji. Do not add a reading for kana-only or katakana words.
- Korean: `<b>answer</b> (Hanja / Chinese meaning)`. No romanization.
  - If the word has Hanja, write the Hanja first, then ` / `, then the Traditional Chinese meaning, for example `<b>결정</b> (決定 / 決定、決斷)`.
  - If the word has no Hanja (native Korean words and loanwords), write only the Traditional Chinese meaning, for example `<b>맡겼다</b> (託付、交給)`.
  - Give the Chinese meaning for the sense on this card only. Use half-width parentheses `( )`, never full-width.

Line 2: a short definition (the meaning of the answer) in the same language as the word. Write the definition in its base, dictionary-style form even when the answer on line 1 is inflected (for example, line 1 `弁えて`, line 2 ends with the plain form `行動をする`). Do not conjugate the definition to match.
- English: Learner's dictionary style (Oxford Learner's, Cambridge, Longman). Simple vocabulary, one clause. Verbs start with "to", nouns with "a/an/the", adjectives with a short paraphrase. Do not use the headword or its derivatives in the definition.
- Japanese: simple Japanese, one short sentence, using common words (around JLPT N3 vocabulary where possible). Do not use the headword in the definition.
- Korean: simple Korean, one short sentence, using common words (around TOPIK level 3 vocabulary where possible). Verbs and adjectives end in ~다, nouns end as a noun phrase. Do not use the headword in the definition. After the Korean definition, add a space and a Traditional Chinese translation of the definition in half-width parentheses `( )`.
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

```
<b>맡겼다</b> (託付、交給)<br>어떤 일이나 책임을 다른 사람이 하도록 하다 (讓別人去做某件事或承擔某項責任)
```

```
<b>중요한</b> (重要 / 重要、要緊)<br>아주 큰 가치가 있거나 꼭 필요하다 (非常有價值，或是絕對必要)
```

Do not add example sentences, synonyms, etymology, or real-world context notes. Do not add translations either, except the Traditional Chinese glosses required on Korean cards. The user's card format is intentionally minimal. If you think something extra is truly needed (for example, a word whose pronunciation is commonly misread), say so in the chat reply and do not put it on the card.

## Step 4: Add to Anki

Settings:

- Deck: `🇺🇸 English`, `🇯🇵 Japanese`, or `🇰🇷 Korean` (exact names, including the flag emoji)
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
- Korean cards: is there a Traditional Chinese translation of the full sentence on the front, a Chinese meaning (plus Hanja if the word has it) on line 1 of the back, and a Chinese translation of the definition, all in half-width parentheses, and no romanization?
