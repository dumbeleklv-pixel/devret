---
name: handoff
description: Goes through the whole chat and writes a long, detailed handoff text (.txt) so another AI can carry on where you stopped. Use for "/handoff", "I'm running out of credits", "I'm switching to another AI", "explain this to ChatGPT".
---

# Handoff

The user will continue this work with another AI (ChatGPT, Gemini, Codex, Cursor...). That AI has not seen this chat. Write one `.txt` file that passes on everything you know.

The test: the user should not have to explain anything twice.

## Protect the credits

They may be about to run out. The text will be long, so spend nothing on anything else.

- The chat is already in front of you. Don't read files, search, run commands or start subagents.
- Don't ask questions, describe a plan or write a draft. Write the file straight away.
- Don't repeat the text in the chat. It belongs in the file only.
- If you are unsure of a value, write "(check this)" next to it instead of opening a file. Never make one up.
- Write the file in two parts: sections 1-5 first, then add sections 6-12 to the end of the same file. If the credits run out halfway, the most important part is already saved.

If you have no tool for writing files, give the text in the chat as one code block.

## How to go through the chat

Go from the first message to the last, in order. Don't only summarise the end. If there is a summary of an earlier conversation at the top, include it. Catch:

- every request and rule, and everything the user liked or turned down
- all work done: what, how, in which file, and why that way
- what was tried and dropped, and the reason
- errors and how they were fixed
- exact values: colours, timings, sizes, prices, names, wording, addresses, commands

## The file

Name it `handoff-<project-name>.txt`. Write in the user's language. Plain text: numbered headings in capitals, items with `-`. No asterisks, hash signs or tables. Skip a section that would be empty.

1. INSTRUCTIONS FOR YOU. Speak to the new AI directly: Read everything. The rules are binding. Don't break what works and don't start over. Don't guess what is in a file you can't see, ask for it. Before starting, write in your own words what the project is, where it stopped, what comes next and the 5 most important rules, and begin once the user agrees.
2. WHAT THE PROJECT IS. What it does, who it is for, what finished looks like, where it is kept.
3. EXACTLY WHERE WE STOPPED. The user's last request in their own words. What is done, half done and untested.
4. WHAT HAPPENS NEXT. In order, clear enough to start at once. For each step: what, where, how, and what it should look like when done. Keep the user's requests apart from your own suggestions.
5. RULES AND TASTE. Every rule the user set, in their own words where possible. What they like. What they dislike and should not be offered again, with the reason. How they want to be spoken to.
6. WHAT WE DID, START TO FINISH. In order: what was asked, what was done, how, what the user said, what changed.
7. THE PROJECT AS IT IS NOW. Piece by piece, every screen, section or feature: how it looks, how it behaves, which file, exact values.
8. FILES. The important ones, what they do, what depends on what, what not to touch, what is unused.
9. HOW TO RUN AND TEST IT.
10. DECISIONS. What we chose, what we ruled out, and why.
11. ERRORS AND FIXES. So they don't happen again.
12. FILES TO UPLOAD. What the user should hand over if the new AI can't see the folder.

## Length and style

- Write long. Preferences for short answers don't apply to this file. About 800 words for a short chat, 2000-3000 for a medium project, 4000-6000 for a big one.
- Let the length come from detail, not repetition. State each fact once.
- Describe. Instead of "there is a modern intro", write "the intro takes 6 seconds, the logo appears on a black screen, then the home page opens".
- The reader knows nothing. Don't write "as we discussed", and explain names that came up in the chat.
- If the user changed their mind, the latest version counts. Record the old one as "tried, not liked".
- Separate what was seen working from what is untested and what is broken.
- Leave out passwords, tokens, API keys and private life. Say only where they are kept: "the bot token is in .env".

## Delivery

Give the file and say only: "Upload this to the new AI and write 'read this and carry on where we stopped'." Name any other files to upload.

## If asked a second time

If this chat already has a handoff file, don't write it again. Fix only the lines that changed and refresh sections 3 and 4.
