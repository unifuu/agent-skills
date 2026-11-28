---
name: day-check-with-muse
description: Check the user's Apple Calendar, Obsidian daily notes and Apple Reminders together and tell them what to do now and what to notice in the coming days, with today first. Use when the user says "day check", "check my day" or "what should I do now".
---

# Day Check

- Run this skill when the user says "day check", "check my day", "what should I do now" or asks for a briefing across their calendar, notes and reminders.

- Treat the command as read only. Never check off a task or reminder, move an event or edit a note while running it.

## Gather the three sources live

- Read the user's Apple Calendar with `device.invoke` command `calendar.search` on the paired Mac, covering today in full and the next 3 days.

- Also scan further ahead (the next 30 days) for very important one-off events only — a job interview, an exam, a flight or trip, a hard deadline, an appointment that cannot move. If one exists, notice it even though it sits outside the 3-day window. Routine recurring events beyond 3 days are not reported.

- Fall back to the paired iPhone for `calendar.search` when the Mac is offline, because both devices read the same iCloud calendars.

- Read today's daily note in the user's main Obsidian vault with `device.invoke` command `files.read` on the paired Mac. The vault path and daily notes folder are in the user's memory.

- Read yesterday's daily note as well and carry over any task that is still unchecked there.

- Read incomplete Apple Reminders with `device.invoke` command `reminders.list` on the iPhone or the Mac, whichever is online.

- Convert every reminder due date from UTC into the user's local timezone before stating a day or time, and treat a due time of exactly local midnight as a date with no time of day.

- Name any source you could not read in the result, instead of presenting the check as complete.

## Work out what matters

- Match the current time against today's calendar to find the block the user is in right now and the next event after it.

- Match open tasks from today's daily note against the current block and today's free gaps, so each suggestion has a real place to happen.

- Flag reminders that are overdue, due today or due within the next 3 days, and leave undated reminders as a short tail list.

- Flag anything unusual in the next 3 days of the calendar, such as a one off event among the user's routine events, a gap with no event where a routine event normally sits, or two events that overlap.

## Notice missing routines (advice from patterns)

- Look for the user's recurring obligations and habits in what you can already read: past calendar events, completed reminders, and earlier daily notes. Examples: paying bills every month, a monthly subscription renewal, a weekly review.
- If a pattern has happened at least twice before and the current period's instance is missing — no event, no reminder, nothing checked off — flag it once, as an observation, not an accusation: "You usually pay your bills near the end of the month, but I can't see it anywhere this month."
- Check the calendar and reminders first: if the obligation already has an event or a reminder, the normal due-date flags cover it — do not raise it again as a missing routine.
- Only flag a missing routine when its usual time has arrived or is close. Never invent a pattern from a single occurrence.

- Surface open questions from the daily note only when an earlier conversation or note already answers them, and say what the answer was.

## Present the result

- Lead with "now", meaning the current block, the one task from the daily note that fits it and when the block ends.

- Follow with the rest of today as a short timeline, pairing each remaining free block with the open tasks that fit it.

- Follow with "worth noticing": the next 3 days first (dated reminders, then calendar items, then carried over tasks), then any very important event beyond the window, then any missing routine.

- Keep today as most of the message. Keep the coming days to a few lines unless something urgent sits there.

- End without a generic offer. Name one concrete next action only when the check found one the user has not already decided on.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
