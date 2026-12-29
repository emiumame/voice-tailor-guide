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
3. Check that ffmpeg and Python are available in the code execution environment, and that the program has what it needs to read audio and measure pitch and pauses, as described in `references/measure-voice-guide.md`. Set up anything that is missing in the code environment. If something cannot be set up, tell the user what cannot be measured and stop before guessing numbers.
4. Work only on the files the user attached. This plugin never makes AI audio or changes a voice; it only cuts the user's own recording into sentences and measures. Fetch nothing but what the program needs and, if the user asks for the reading check, the speech-recognition model named in `references/measure-voice-guide.md`. Do not send audio anywhere unless the user has said it may go there.
5. Use only the user's own voice, or a voice whose owner has given permission.
6. This skill has no script files. The measuring program is Python source in `references/measure-voice-code.md`. Before the first use in a chat, save its code block, unchanged, as `measure_voice.py` in your own working folder, tell the user in one line that you are saving and running it, and run only that saved copy.

## Steps

1. **Pick a base voice** (when there are candidates): run the saved program in its `voices` mode on the candidates reading the same sentence, and show the table (speed, pitch range, pauses). The user listens and chooses. Do not choose for them.
2. **Split**: if the user recorded the whole script in one file, cut it into one file per sentence with the saved program in its `split` mode, and pair each with its text. Where the user restarted a sentence, use the last reading. Mark readings that differ from the script.
3. **Line up and measure**: run the saved program in its `compare` mode. It matches the recording and the AI take by their sounds, not by clock time, and measures the items in `references/check-items.md`.
4. **Read the report** with `references/measure-voice-guide.md`. Pitch is compared as the distance from each speaker's own middle, not as absolute values.
5. **Separate habit from wobble**: when there are two or more recordings, count only the movements that repeat as "how this user speaks". Mark single-take movements as wobble, and judge them against the ordinary reading in that language.
6. **Report**: per sentence, list what differs, item by item, with the numbers. Say which findings are measured and which are guesses. Never say a take "sounds natural": that is the user's call by ear.
7. Read `references/pitfalls.md` before handing over results.

## Output

A per-sentence list of differences between the AI take and the user's reading, ready for `tune-voice`, and new entries for the preference sheet tagged [Measured from recording].
