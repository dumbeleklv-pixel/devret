[README.md](https://github.com/user-attachments/files/36768886/README.md)
![/handoff turns the whole chat into one text file](images/cover.png)

# devret

My credits kept running out in the middle of a project. I'd open another AI and it knew nothing, so I had to explain everything again: what we built, what I didn't like, where we stopped.

So now I type one command before the credits run out. Claude goes through the whole chat and writes a long `.txt`. I give that file to the other AI and it carries on.

`/handoff` writes it in English, `/devret` in Turkish.

![The same request to a new AI, without the file and with it](images/before-after.png)

## Install

**Claude app:** download the repo, zip the `handoff` folder and add it as a skill.

**Claude Code:** copy the `handoff` folder into `~/.claude/skills/`, or run:

```
/plugin marketplace add YOUR-NAME/devret
/plugin install handoff@devret
```

## Use

1. Type `/handoff` while you still have some credits left.
2. Give the `.txt` to the other AI and write "read this and carry on where we stopped".

That works with ChatGPT, Gemini, Codex, Cursor or anything else that reads text.

## What it writes down

- where you stopped and what comes next
- your rules, and the things you already said no to
- what was done, how, and in which file
- the errors you hit and how they were fixed

[ornek.txt](ornek.txt) shows what a file looks like (it's in Turkish).

## Before you ask

**Does it eat credits?** Writing a long text uses some. It doesn't open files, search or ask questions on top of that. The important half comes first, so if you run out midway you still have it.

**What if my credits are already gone?** Then it's too late for that chat. Run it a bit early.

**Will the new AI be exactly the same?** No. It knows what the old one knew, but it still works its own way.

**Passwords?** The skill says to leave them out. Check the file before you send it anyway.

If the new AI still got something wrong, open an issue and tell me what it missed.

[Türkçe](README.tr.md)
