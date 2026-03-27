# Aeva — ESL Tutor Agent

A personal English tutor built entirely with [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — no application code, just a `CLAUDE.md` prompt and a set of skills. Aeva acts as a patient, encouraging tutor for upper-intermediate (B2) learners, with built-in spaced repetition, vocabulary tracking, and conversation practice.

## How It Works

Aeva is a **zero-code AI agent**. The entire tutor lives inside:

- **`CLAUDE.md`** — the system prompt that defines Aeva's personality, behavior, and rules
- **`.claude/skills/`** — slash-command skills for translation, correction, conversation, and review
- **`memory/`** — markdown files that persist learner progress between sessions

There is no backend, no framework, no dependencies. You open Claude Code, start talking, and Aeva teaches.

## Skills

| Command | Description |
|---|---|
| `/translate <word or sentence>` | Rich translation card with examples, saved to vocabulary |
| `/correct <text>` | Grammar and style correction with native-language explanations |
| `/talk [topic]` | Free conversation practice at B2 level |
| `/phrasal-verbs` | Spaced repetition review of phrasal verbs |
| `/vocab` | Flashcard review of saved vocabulary |

## Memory System

All learner data is stored as plain markdown in `memory/`:

```
memory/
├── profile.md          # Learner goals and focus areas
├── vocabulary.md       # Tracked words and phrases
├── phrasal-verbs.md    # Phrasal verbs with spaced repetition state
├── corrections.md      # Recurring mistake patterns
└── sessions/           # Session logs (YYYY-MM-DD.md)
```

Skills read and write these files directly — no database needed.

## Getting Started

1. Install [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
2. Clone this repo
3. Edit `memory/profile.md` with your name, native language, level, and goals
4. Run `claude` in the project directory
5. Start chatting, or try `/talk` for conversation practice

## Customization

- **Change the target language or level** — edit `CLAUDE.md` and `memory/profile.md`
- **Add new skills** — create a new directory in `.claude/skills/` with a `SKILL.md` file
- **Adjust personality** — modify the Personality section in `CLAUDE.md`

## License

MIT
