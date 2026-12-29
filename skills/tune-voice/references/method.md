# Bringing an AI voice closer to the user's own voice and way of speaking

This method lets each user fit an AI-generated voice to their own voice and preferences. It works in any language and holds no one person's preferences and no rules that belong to one language only. It was first tried on a short video in one language, so in another language, try it on a few short sentences first.

## A. Principles
1. The base is an AI-generated voice. Keep the good quality of that voice, and bring the reading, the rise and fall of pitch, the pauses, the speed, and the sentence endings closer to the user. Whether to also match the sound of the voice itself is the user's choice.
2. When in doubt, go in this order:
   1. What the user says after listening
   2. The way of speaking that several of the user's recordings share
   3. A single recording (judge it against the ordinary reading in that language)
3. A recording is not a perfect model. Do not copy misreadings or the wobble of one take.
4. Do not try to finish in one go. Make, listen, fix, and record, again and again.
5. Keep apart what Claude can check with numbers and what the user decides by ear. Never claim that a result "sounds natural".

## B. Ask the user first
1. Which language, and whether to keep a dialect or accent
2. What the voice is for (videos, announcements, reading aloud, and so on) and who will hear it
3. Whether the recording is the user's own voice. If it is someone else's, whether that person has given permission
4. Where the recordings are kept, and whether they may be sent to an outside service (send nothing until this is settled)
5. Which voice is the base, and the terms of use for that voice

## C. Preference sheet
See `skills/start-voice-profile/references/preference-sheet.md`. The user fills it in. It may start empty.

## D. Steps

> In this version of the plugin, Claude does not make or change audio. Steps 1, 6 and 7 below are done by the user in their own voice tool, with the fixes Claude suggests; Claude measures, compares, and records.
1. **Pick a voice**: make the same short sentence in three or four voices, and let the user listen and choose.
2. **Record**: the user reads the script they will use, leaving about 2 seconds between sentences. Where they restart a sentence, use the last reading. If possible, read it two or more times on different days.
3. **Split**: cut the recording into one sentence each and pair each with its text. Mark readings that differ from the script.
4. **Measure**: line up the recording and the AI voice by their sequence of sounds and compare the items in E. Compare pitch as the distance from that speaker's own middle, not as absolute values.
5. **Separate habit from wobble**: only movements that repeat across several recordings count as "how this person speaks".
6. **Generate**: make each sentence several times and keep the take that reads correctly and is already closest to the recording. For a word the voice misreads, change how it is spelled or how its pronunciation is written.
7. **Adjust**: move only by the size of the difference from the recording, in small steps. Stretch or shorten pauses only in silent parts.
8. **Check by machine**: use speech recognition made for that language to catch misreadings, and measure the items in E again.
9. **Let the user listen**: play before and after side by side, and ask for the words that bothered them and a few words on how they sounded.
10. **Record**: add what they said, what was changed, and what did not work to the sheet in C, and use it from the start with the next script.

## E. Items to check
1. Reading: missing sounds, added sounds, misreadings
2. Rise and fall: the shape of each word, seen through how that language works (stress, pitch accent, tones, and so on). Never break a movement that changes the meaning
3. Start of a sentence: it does not jump in suddenly higher or louder than the end of the sentence before
4. Breaks inside a sentence: where the sentence goes on, pitch does not rise too far
5. End of a sentence: the fall or rise matches the user's
6. Pauses: pauses between sentences are longer than pauses inside a sentence, so the breaks can be heard
7. Speed: sounds per second
8. Consistency: the same word is read the same way each time
9. Spikes: no single sound is much higher or louder than the sounds around it

## F. Common mistakes
1. Copying the whole pitch line of a recording. The sound blurs, and the quirks of one take get copied too.
2. Passing a sentence on one overall match score. A single sound that is off gets missed.
3. Throwing away low, husky, or very short sounds in a recording as measuring errors. Important movements can be lost.
4. Judging good or bad only from speech recognition. Even a correct reading can be written in different ways.
5. Fixing places nobody asked about. Change only what the user pointed out and leave the rest.

## G. Rules
1. Recordings and voice data belong to the user. Do not send them outside or publish them without the user's permission.
2. Use only the user's own voice, or a voice whose owner has given permission. Never use it to pass as someone else.
3. The plugin that is shared carries no recordings, comments, or personal measurements of the people who made or used it.
4. Keep one preference sheet per user, and never mix one user's sheet with another's.

## Kinds of tools that have been used
Any tools that do the same job will do. When the language changes, use speech recognition made for that language.
- Base voice: an open text-to-speech model, or the voice tool the user already uses
- Measuring and adjusting pitch and length: a speech analysis tool
- Checking the reading: a speech-recognition model made for the language in use
