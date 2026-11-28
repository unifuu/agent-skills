---
name: anki-cards-with-muse
description: Turn words the user provides (English, Japanese or Korean) into Anki cards in the current month's deck — front is the word, back is one common-usage example sentence in Japanese, English and Korean — written directly into the user's Anki collection on their Mac after they quit Anki.
---

# Anki Cards

- Run this skill when the user gives Muse words (one or many, in English, Japanese or Korean) and wants them added to Anki, or asks Muse to check what is in one of their Anki decks.
- Do every word in the batch. Never do only the first one.

## Fixed facts about the user's Anki

- Anki (version 26.x) is installed on the user's paired Mac. Discover the profile folder at runtime: `~/Library/Application Support/Anki2/<profile>/`, and the collection file inside it is `collection.anki2`. Never hard-code a username or an absolute home path.
- Check the add-ons folder (`Anki2/addons21`) before assuming anything: if it is empty there is no AnkiConnect, so no API into the running app exists.
- Decks are named by month, e.g. `🗓️ 2026-11`. New words always go into the **current month's** deck.
- Cards use the built-in `Basic` note type. In the current (2026) schema its note type id is `1774176012971`, fields `Front` and `Back`. Confirm ids from the collection itself (`notetypes` table) instead of trusting these numbers blindly.
- The collection is a SQLite database in WAL mode. While Anki is running, a `collection.anki2-wal` file sits next to it and Anki locks the database. **Never edit the collection while the `-wal` file exists.** When the user quits Anki, the WAL is checkpointed and disappears — that is the signal that a direct write is safe.

## Card format (the user's rules)

- **Front:** the word exactly as the user gave it. Do not add translations or punctuation.
- **Reading (Japanese words only):** if the word is Japanese and contains kanji, append its reading in hiragana in full-width parentheses on the front: `混ざる（まざる）`. English and Korean words get no reading.
- **Back:** exactly ONE example sentence, as an HTML list in this shape:
  `<ul><li>🇯🇵 …</li><li>🇺🇸 …</li><li>🇰🇷 …</li></ul>` (three `<li>` lines, flag emoji first).
- **Example choice:** only the most common usage of the word, in plain, simple language. Avoid other new or difficult words inside the example — the example should not teach extra vocabulary by accident.
- **Language order follows the word's own language, which goes first:**
  - Japanese word → 🇯🇵, 🇺🇸, 🇰🇷
  - English word → 🇺🇸, 🇯🇵, 🇰🇷
  - Korean word → 🇰🇷, 🇺🇸, 🇯🇵
- The three lines are translations of the same sentence.
- Format reference (generic example, an English word so English goes first): front `game`; back lines:
  - 🇺🇸 This game is fun.
  - 🇯🇵 このゲームは楽しいです。
  - 🇰🇷 이 게임은 재미있다.

## Reading a deck (check flow)

1. Copy the collection to the VM with `device.invoke` command `files.upload` on the Mac — upload `collection.anki2` **and** `collection.anki2-wal` if present (the WAL holds the newest data), place them side by side under the same basename in a scratch folder, and open the copy with Python `sqlite3`.
2. The Anki schema uses a custom collation: register it before querying or SQLite errors with "no such collation sequence: unicase":
   `con.create_collation('unicase', lambda a, b: (a.casefold() > b.casefold()) - (a.casefold() < b.casefold()))`
3. Useful queries: decks are in the `decks` table (`id`, `name`, `mtime_secs`). Find the current month's deck id by name — never hard-code a deck id. Cards: `select count(*) from cards where did = ?`. Card contents: join `cards` to `notes` on `notes.id = cards.nid`; `notes.flds` is the fields joined by `\x1f`. Review counts per deck come from `revlog` where `cid` is in that deck's cards.
4. Reading is safe while Anki is running, because it works on a copy. Never write to the original from this flow.

## Writing cards — chosen method: direct write while Anki is closed

The user chose this method and declined the AnkiConnect route. The only manual step left for the user is quitting and reopening Anki; everything else is Muse's job.

1. **Ask the user to quit Anki** (Cmd+Q) and confirm. Then verify with `files.list` on the profile folder: `collection.anki2-wal` must be gone and `collection.anki2`'s modified time should be the moment they quit. If the WAL is still there, Anki is still running — wait, do not proceed.
2. **Back up first, every time:** `files.copy` the collection to `collection-backup-before-muse-<YYYY-MM-DD>.anki2` in the same profile folder.
3. **Upload** the collection with `files.upload` and work on the VM copy.
4. **Prepare the notes with genanki** (a Python venv with the `genanki` package installed):
   - Build a `genanki.Deck` with the **real deck id** (looked up from the `decks` table at runtime) and the deck's exact name, and a `genanki.Model` with the Basic note type id above, fields Front/Back, one card template (`{{Front}}` / `{{FrontSide}}<hr id="answer">{{Back}}`).
   - genanki derives each note's GUID from its fields (`guid_for(front, back)`). Keep the GUID stable when a card's content changes: pass the GUID computed from the *old* fields explicitly (`genanki.Note(..., guid=guid_for(old_front, old_back))`), so Anki treats a re-import or a database update as the same note instead of a duplicate.
5. **Apply the change to the VM copy with Python `sqlite3`** (register the `unicase` collation first):
   - *Updating an existing card:* find the note by its GUID (`notes.guid`) and `update notes set flds = ?, mod = <now, epoch seconds>, usn = -1`. The front does not change, so `sfld` and `csum` stay valid.
   - *Adding new cards:* generate them into an `.apkg` with genanki (step 4), open the `.apkg`'s inner `collection.anki2`, and copy its `notes` and `cards` rows into the target collection, remapping the cards' `did` to the real deck id and regenerating note/card ids (current timestamp in ms, plus an offset per row) if any id collides. Keep the genanki GUIDs.
   - Afterwards bump the collection stamp: `update col set mod = <now, epoch milliseconds>`.
   - Run `pragma integrity_check` — it must return `ok` — and confirm total note/card counts moved by exactly the batch size.
6. **Write back** with `files.write` (`vm_path` pointing at the edited copy) to the original `collection.anki2` path. Re-check the profile folder first: if a `-wal` file has reappeared, the user reopened Anki — stop and ask them to quit again.
7. **Verify from the Mac, not from the VM copy:** `files.upload` the written-back collection once more, re-open it, and confirm the deck's card count, every new/updated front and back, the total card count, and `integrity_check = ok`. Only then report success and tell the user they can reopen Anki.

## Fallback: .apkg import file

- If the user would rather import themselves (or Anki cannot be closed), build the `.apkg` with genanki as in step 4 (real deck id + name, stable GUIDs), verify it by unzipping and reading its `collection.anki2` (note count matches the batch, fields exactly as intended), and `files.write` it to the user's `~/Downloads` as `<YYYY-MM>-words-<YYYY-MM-DD>.apkg`. Importing it merges into the existing deck by name/id and updates notes whose GUIDs match.

## Safety rules

- Never edit the live collection while Anki is running (WAL present). No exceptions — the collection holds the user's whole study history.
- Always make the dated backup before a direct write, and always verify by re-reading the file that is actually on the Mac.
- If anything in verification disagrees (counts, integrity, missing notes), restore the backup with `files.copy` and report what happened instead of retrying blindly.
- Do not install add-ons (e.g. AnkiConnect) or change Anki settings unless the user asks — they already declined that route.
