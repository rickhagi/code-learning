# code-learning

English | [日本語](README.ja.md)

A Claude Code plugin for learning a codebase. Read the code like a story, from overview to detail, and quiz yourself to find the gaps in your understanding.

Instead of handing you answers, it asks you to think first: you form a hypothesis, answer a short quiz, and only then see the explanation. The gap between what you expected and what the code actually does is where the learning happens.

## Install

```
/plugin marketplace add rickhagi/code-learning
/plugin install code-learning@rickhagi
```

## Commands

| Command | What it does |
|---|---|
| `/code-learning:read` | Read one operation (e.g. "from clicking Login to the next screen") as a story: first the main characters (entry point and key parts), then each scene in order, with a quiz before every explanation |
| `/code-learning:quiz` | Quiz yourself along the same story, find gaps in your understanding, and schedule spaced reviews (1 → 3 → 7 → 14 days) |
| `/code-learning:map` | Create a one-page HTML map of the whole project |
| `/code-learning:pause` | Stop for now and save a learning note so you can resume next time (saying "let's stop here" also works) |
| `/code-learning:focus` | Change which areas you focus on (UI, API, data storage, ...) |
| `/code-learning:level` | Update which technologies you are already familiar with |
| `/code-learning:refresh` | Re-detect the tech stack and redo the project profile |
| `/code-learning:help` | Show how to use the plugin and your current learning status |

Suggested flow for a new project: `map` → `read` → `quiz`.

## How it works

- **Story order.** Both `read` and `quiz` follow a single operation from start to finish. Overview questions come first (where is the entry point, what does this part do), then detail questions in the order things happen. Each step briefly recaps what just happened, so you always know where you are in the story.
- **Adaptive difficulty.** `quiz` raises the difficulty after two correct answers in a row and lowers it after two misses. Difficulty and mastery are saved per area, so the next session picks up where you left off.
- **Hints before answers.** A wrong answer gets up to three hints (concept → narrowing down → fill in the blank) before the answer is shown.
- **Links to code.** Every location is shown as a clickable `file:line (function)` link.
- **Resume anytime.** Unfinished sessions are saved as HTML notes, and the next session offers to continue.

## Files it creates

All files are created inside your project's `.claude/` folder, and only after you allow it:

- `.claude/code-learning-profile.md` — tech stack, your experience level, current focus
- `.claude/code-quiz-journal.md` — mastery per area and the review schedule
- `.claude/code-learning/notes/` — learning notes and project maps (self-contained HTML)

The plugin never modifies your source code. Adding these to `.gitignore` is recommended:

```
.claude/code-learning*
.claude/code-quiz-journal.md
```

## Language

The plugin's instructions are written in Japanese, and Claude replies in the language you use.

## Requirements

- Claude Code
- Git 2.29 or later (this repository uses the SHA-256 object format)

## License

[MIT](LICENSE)
