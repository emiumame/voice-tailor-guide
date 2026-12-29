---
name: compare-voices
description: Compares AI-generated voice takes with the user's own reading of the same script, sentence by sentence - reading, rise and fall of pitch, sentence starts and endings, pauses, speed, consistency, and spikes - and separates the user's real speaking habits from the wobble of one take. Also helps the user pick a base voice from three or four candidates. Use when the user attaches their own recording and AI voice audio and wants to know how close they are or which voice fits them best. Requests in any language count.
---

# Compare voices

## When to use

Use this skill when there is audio to compare: the user's own reading of a script, and AI takes of the same text or three or four candidate voices reading the same short sentence, made by the user in the voice tool they use and attached in the chat.

## Before you start

1. Answer in the language the user writes in.
2. If no preference sheet is in this chat yet, run `start-voice-profile` first, or ask the user to paste their sheet.
3. Measure as described in `references/measuring-method.md`, with short code of your own in the chat and only what the code environment already has. If a file cannot be read, ask the user to save it as wav. If something cannot be measured, say so and stop before guessing numbers.
4. Work only on the files the user attached. This plugin never makes AI audio or changes a voice; it only cuts the user's own recording into sentences and measures. Nothing is taken from outside, and nothing is sent. Do not send audio anywhere unless the user has said it may go there.
5. Use only the user's own voice, or a voice whose owner has given permission.

## Steps

1. **Pick a base voice** (when there are candidates): describe the candidates reading the same sentence, as in `references/measuring-method.md`, and show the table (speed, pitch range, pauses). The user listens and chooses. Do not choose for them.
2. **Split**: if the user recorded the whole script in one file, cut it into one part per sentence at the longest silences, and pair each with its text. Where the user restarted a sentence, use the last reading. Mark readings that differ from the script.
3. **Line up and measure**: line the user's reading and each AI take up and measure them, following `references/measuring-method.md`. Match the recording and the AI take by their sounds, not by clock time, and measure the items in `references/check-items.md`.
4. **Read the numbers**. Pitch is compared as the distance from each speaker's own middle, not as absolute values.
5. **Separate habit from wobble**: when there are two or more recordings, count only the movements that repeat as "how this user speaks". Mark single-take movements as wobble, and judge them against the ordinary reading in that language.
6. **Report**: per sentence, list what differs, item by item, with the numbers. Say which findings are measured and which are guesses. Never say a take "sounds natural": that is the user's call by ear.
7. Read `references/pitfalls.md` before handing over results.

## Output

A per-sentence list of differences between the AI take and the user's reading, ready for `tune-voice`, and new entries for the preference sheet tagged [Measured from recording].
