# Voice Tailor Guide

This plugin helps you bring an AI voice closer to your own voice and way of speaking. It does not make or change any audio itself. You make takes in the voice tool you already use, read your script aloud yourself, and attach both. Claude compares them sentence by sentence: the reading, the rise and fall of pitch, how sentences start and end, the pauses, and the speed. Then it tells you exactly what to change in your tool, checks the new takes you bring back, and keeps what you like in a preference sheet that you fill in, so each new script starts closer to how you speak.

The base voice keeps its own good sound quality. What moves toward you is the way of speaking. Whether to also match the sound of the voice itself is your choice.

It works in any language. Claude checks the rise and fall of pitch through how your language works (stress, pitch accent, tones, and so on). The method was first tried in one language, so in a new language, start with a few short sentences. The files in this plugin are written in English, and you can talk to Claude in your own language; Claude answers, and fills in your preference sheet, in that language.

## Skills

1. **start-voice-profile**: asks a few first questions (language, purpose, whose voice, where recordings may go, which base voice) and gives you an empty preference sheet to fill in.
2. **compare-voices**: compares takes from your voice tool with your own reading, sentence by sentence, and helps you pick a base voice from three or four candidates.
3. **tune-voice**: tells you, in small steps, what to change in your voice tool, checks the new takes, and records what worked in your sheet.

## How to use

1. Install the plugin in Claude.
2. In a new chat, ask Claude to start your voice profile, and answer the first questions.
3. Make the same short sentence in three or four voices in your voice tool, attach them, and pick your base voice.
4. Read your script aloud, leaving about 2 seconds between sentences, and attach the recording together with takes of the same script in your chosen voice.
5. Ask Claude to compare them, and to tell you what to change. Make new takes in your tool, attach them, and say which words still feel wrong.
6. Copy your preference sheet into your next chat, so the next script starts from what you have learned.

## What it runs and sends

- The plugin contains no script files. It contains the full source of one small Python program, as a readable code block in Markdown: `skills/compare-voices/references/measure-voice-code.md`.
- When you use it, Claude saves that code to a file in its own working folder and runs it there with Python and ffmpeg, inside Claude's code execution environment, only on the files you attach in the chat.
- The program uses a few open-source Python libraries that read audio and measure pitch and pauses. Claude finds and sets up what it needs in its code environment. If you ask for the optional reading check, Claude also looks for a speech-recognition model for your language on Hugging Face, and tells you which one first.
- The plugin never makes AI audio and never changes a voice. It only cuts your own recording into one file per sentence and measures.
- The plugin does not send your recordings, scripts, or any other data to any outside server. Your recordings and voice data belong to you, and Claude will not send them anywhere without your permission.
- The plugin contains no recordings, comments, or personal measurements of anyone.

## Use only voices you may use

Use your own voice, or a voice whose owner has given permission. Do not use this plugin to pass as someone else. Check the terms of use of the AI voice you choose as your base.

## Requirements

- A Claude plan with code execution turned on. Claude's default network access for code execution is enough to set up what the program needs. The optional reading check also needs access to Hugging Face.
- Audio files of your own reading and of the AI voice, made in a voice tool of your choice (wav, flac, ogg, m4a or mp3).

## License

Licensed under the Apache License, Version 2.0. See `LICENSE` and `NOTICE`.

The names "Voice Tailor", "Voice Tailor Studio", "Voice Tailor Guide", and "asaame art design" are not covered by this license and may not be used to name or promote other works without permission.
