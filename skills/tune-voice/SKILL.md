---
name: tune-voice
description: Tells the user exactly how to bring the AI voice they use closer to their own way of speaking, in small steps, without making or changing any audio itself - which take to keep, how to respell or annotate misread words, where to change a pause, a rise, or a sentence ending, and what to change in their voice tool's settings - then checks the new takes they bring back and records what worked in their preference sheet. Use after compare-voices, or when the user says a generated voice reads a word, a pause, or a sentence ending in a way that does not sound like them. Requests in any language count.
---

# Tune a voice

## When to use

Use this skill when the user wants the AI voice they use adjusted toward their own voice and way of speaking, and there is a preference sheet and, ideally, a comparison from `compare-voices` in this chat.

## Before you start

1. Answer in the language the user writes in.
2. Read `references/method.md`. Its principles decide every choice here. In this plugin, Claude does not make or change audio: the user makes and changes takes in their own voice tool, with the fixes Claude gives.
3. Work only on the files the user attached. Do not download anything, and do not send audio anywhere unless the user has said it may go there.
4. Help only with the user's own voice, or a voice whose owner has given permission. Never help anyone pass as someone else.

## Steps

1. **Keep the best take**: when the user brings several takes of a sentence, say which one reads correctly and is already closest to their recording.
2. **Fix misreadings**: for a word the voice misreads, suggest another spelling or a pronunciation note for the user to try in their voice tool.
3. **Give small fixes**: for each difference that the comparison found or the user pointed out, say what to change and by about how much (for example, a longer pause after a word, a lower sentence ending, a slower part), in the words or settings the user's tool takes. Leave the rest as it is.
4. **Check the new takes**: when the user brings the new takes back, run `compare-voices` on them again. Do not judge good or bad from speech recognition alone.
5. **Ask how it sounds**: ask the user for the words that still bother them and a few words on how they sounded. That is the final judge.
6. **Record**: add what the user said, what was changed, and what did not work to the "Fixes so far" table of their preference sheet, each entry tagged. Show the updated sheet so it can be used from the start with the next script.

## Output

Concrete fixes for the user to apply in their own voice tool, and an updated preference sheet.

## Notes

- The order of trust is: what the user says after listening, then habits shared by several recordings, then a single recording.
- Whether to also match the sound of the voice itself is the user's choice. By default, keep the quality of the base voice.
