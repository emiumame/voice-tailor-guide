---
name: start-voice-profile
description: Starts a voice profile for a user who wants an AI-generated voice to sound more like their own voice and way of speaking - asks the first questions (language, purpose, whose voice, where recordings may go, which base voice), then gives them an empty preference sheet to fill in. Use when the user wants to set up, start, or update their voice preferences, or to bring a text-to-speech or narration voice closer to how they speak. Requests in any language count.
---

# Start a voice profile

## When to use

Use this skill when the user wants an AI-generated voice to sound more like them, and no preference sheet has been made yet in this chat, or the user wants to change theirs.

## Before you start

1. Answer in the language the user writes in.
2. Work only on what the user gives you in this chat. Do not send recordings or text to any outside service until the user has said where they may go (question 4 below).
3. Never put another user's sheet, recordings, or measurements into this user's work.

## Steps

1. Ask the first questions in `references/first-questions.md`, one short list at a time. Skip any the user has already answered.
2. If the recording is someone else's voice and the user has not said that person agreed, stop and ask. Do not go on without that permission.
3. Show the empty preference sheet from `references/preference-sheet.md`, translated into the user's language. Tell the user they can leave any line empty and fill it in later.
4. Fill in only what the user has told you, tagged [User's words]. Do not guess their tastes at this stage.
5. Show the sheet so it stays in this chat for `compare-voices` and `tune-voice`. Tell the user they can copy it into a new chat to carry on there.

## Output

The answers to the first questions, and a preference sheet with the user's own words filled in where they gave them.
