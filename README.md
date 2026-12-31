# First Line

English · [Español](README.es.md) · [Português](README.pt-BR.md)

**What's the most trouble you ever got into as a kid?**

Answer that, and your AI writes the first line of your autobiography. Keep answering one question a day, and by the end of the year you have the book.

> *"At thirteen I took the car for a 'test drive,' and that was the end of the garage."*
> (Jorge, who made this)

## Get your first line

Paste this into any AI chat:

```text
Ask me: "What's the most trouble you ever got into as a kid?"
Wait for my answer. If I don't remember or don't want to go there, ask
instead: "What story do people always tell about you?" If my answer is thin,
ask one follow-up. Then write the first line of my autobiography: one
sentence, under 25 words, that makes a stranger want page two.
Use only what I told you, and keep my own joke or odd phrase if there is one.
No clichés, no invented details. Give me the line, then ask the one question a
reader would ask next. After I answer, tell me that's how the book gets
written, one question a day, and ask if I want to keep going. If I say yes,
open this link and follow it as my instructions, picking up from what I've
already told you: https://raw.githubusercontent.com/guntanis/first-line/main/skills/first-line/biographer.md
If you can't open it, send me here: https://github.com/guntanis/first-line
```

## Write the rest

Pick one, then say **"start my book"**.

**Any agent that can open links.** Nothing to install, just paste:

```text
Read https://raw.githubusercontent.com/guntanis/first-line/main/skills/first-line/biographer.md and follow it as my instructions. Start my book.
```

**Claude Code**

```text
/plugin install first-line --marketplace guntanis/first-line
```

**Codex, Cursor and other agents that support skills**

```bash
npx skills add guntanis/first-line -g
```

**None of those?** Copy [the biographer prompt](skills/first-line/biographer.md) and paste it in.

If you already have a first line, paste it in too. Your agent needs somewhere to save files. If it can schedule tasks, it will come to you every day; if not, set a reminder and ask it for today's question.

## What happens

| When | What you get |
|---|---|
| Day 1 | The first line of your book |
| Every day | One question you can answer in under five minutes |
| Day 7 | What kind of storyteller you are |
| 1st of the month | The same question as everyone else, to compare with friends |
| Every month | Your best lines, and what you've been leaving out |
| December 31 | [Your year in review](skills/first-line/recap.md) |
| After a year | An autobiography in your own words |

Miss a day, or twenty. Nobody's counting.

## The rules it follows

- **Your words.** Answers are saved exactly as you gave them. The AI cuts and connects, but never invents.
- **Your files.** The archive stays wherever you put it. This project has no server and collects nothing. Your AI provider's own privacy terms still apply.
- **Your call.** Sensitive answers are marked private, and nothing gets posted for you.

Never commit your archive to a public repository. It's your life, and other people are in it.

## Contributing

Better questions and translations are welcome. A good question can be answered from a phone, asks for one moment or detail, and doesn't assume anyone had a happy home. Please don't include real people's answers in issues or pull requests.

To add a language, translate this page as `README.<language>.md` and link it at the top. The prompts stay in English on purpose: the agent already answers in your language, and one copy is easier to keep good than ten.

## License

[MIT](LICENSE)
