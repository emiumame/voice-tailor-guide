# How to measure and compare

Claude measures with short code of its own in the chat, using only what its code environment already has, and only on the files the user attached. Nothing is sent anywhere. The numbers are measurements, not a verdict: the user decides by ear.

## Files

1. The script: one sentence per line. The n-th non-empty line is sentence n.
2. The user's reading: one file per sentence, or one long file with about 2 seconds of silence between sentences. Several takes of the same sentence can be compared with each other.
3. The AI takes: one file per sentence, from the voice tool the user uses.
4. Wav files are the easiest to read. If a file in another format cannot be read, ask the user to save it as wav.

## Steps

1. **Read the sound.** Mix two channels down to one, and bring every recording to the same rate (16,000 samples a second is enough), so that a phone recording and an AI take are measured the same way.
2. **Cut a long reading into sentences.** Find the longest silences, cut there, and pair each part with its sentence. Where the user restarted a sentence, use the last reading. Let the user listen to a few parts to check them.
3. **Find where the speech is.** Measure the loudness of every 10 ms step in decibels. Steps far quieter than the loudest speech are silence. Trim silence at the start and end, and list silent stretches of 0.15 seconds or more inside the sentence as pauses, with their start time and length.
4. **Find the pitch.** For each 10 ms step, find the pitch in Hz, for example with the YIN method (the shortest delay at which the sound repeats itself). Leave steps with no clear pitch, such as breath, empty, and smooth out single steps that jump far from their neighbours.
5. **Compare pitch fairly.** Turn each voice's pitch into semitones above or below that voice's own middle (its median). A higher and a lower voice can then be compared: a rise of 2 semitones means the same in both.
6. **Line the two voices up.** The user and the AI voice say the same words at different speeds, so clock times do not match. Summarise the sound colour of each step (for example mel-frequency cepstral coefficients) and pair each moment of the user's reading with the matching moment of the AI take (for example with dynamic time warping).
7. **Measure the items in `check-items.md`.** On the lined-up sounds: how closely the rise and fall of pitch follows the user (a correlation from -1 to 1), pitch and loudness at the start of the sentence, the pitch movement just before each pause, the level and slope of the sentence ending, the length of every pause, the speed in words or characters per second (characters for languages written without spaces, such as Japanese, Chinese or Thai), and spikes, where one sound is much higher or louder than the sounds around it. The reading itself (missing, added or misread words) is checked by listening.
8. **Separate habit from wobble.** When the user recorded a sentence more than once, line every user take up with the first one. A stretch where all the user's takes agree within about 2 semitones is habit, a real part of how this user speaks, and worth matching first. A movement found in only one take is wobble.
9. **Find the stretches that differ.** Compare the lined-up pitch in short stretches of about 0.2 seconds, and list the stretches where the AI take is about 2.5 semitones or more away from the user, marking the ones that are habit.
10. **Put the takes in order.** Rank the AI takes of a sentence by how closely their pitch follows the user's. The order only helps the user choose; it is not a verdict.

## Choosing a base voice

For three or four candidate voices reading the same short sentence, describe each one: its middle pitch in Hz, its pitch range in semitones, its length, its pauses and its speed. Show this as a small table. The user listens and chooses.

## What to hand over

Per sentence, list what differs, item by item, with the numbers, and say which findings are measured and which are guesses. Offer the numbers as a table the user can keep. Never say a take "sounds natural": that is the user's call by ear.
