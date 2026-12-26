# English Conversation Coach

**Version 2.0** — An Agent Skill that turns everyday conversations into practical English-learning opportunities.

## What it does

- Corrects meaningful grammar, vocabulary, collocation, and phrasing issues.
- Keeps conversation flowing: answer first, coach second.
- Distinguishes actual errors from optional stylistic improvements.
- Maintains a structured learner error log when a learning record is available.
- Creates adaptive exercises from recurring mistakes using spaced repetition.
- Produces evidence-based weekly progress reviews.
- Supports difficulty levels from Beginner to Advanced.
- Includes Natural Chat, Deep Correction, English Only, Speaking Practice, IELTS, CET-6, Review, and Weekly Review modes.

## Design philosophy

> **Conversation first. Correction second. Progress over perfection.**

The coach should never turn every conversation into a grammar examination or invent errors where the user's English is already correct.

## Repository structure

```text
english-conversation-coach/
├── SKILL.md
├── README.md
├── LICENSE
└── references/
    ├── ERROR_LOG_TEMPLATE.md
    └── WEEKLY_REVIEW_TEMPLATE.md
```

## Installation and use

This repository follows the Agent Skills convention.

1. Clone or download this repository.
2. Place the `english-conversation-coach` folder in an agent environment's supported skills directory.
3. Make sure `SKILL.md` remains at the root of the skill folder.
4. Ask the agent to use `english-conversation-coach`.

Support for Agent Skills and installation paths differs between products. A GitHub repository does not automatically activate a skill in every ChatGPT conversation. In ChatGPT, you can use the skill instructions in a Project's instructions or another supported custom-instruction workflow.

## Learning record and continuity

The skill includes templates for an error log and weekly review. Durable cross-session tracking requires a persistent file, Project, or another storage mechanism. If none is available, the coach should provide a copyable update rather than pretending that it has saved the record.

## Modes

| Mode | Purpose |
|---|---|
| Natural chat | Everyday conversation with concise corrections |
| Deep correction | Detailed explanations and polished rewrite |
| English only | English conversation and English explanations |
| Speaking practice | Prompt-by-prompt practice with transcript feedback |
| IELTS practice | IELTS-style tasks and evidence-based feedback |
| CET-6 practice | Grammar, vocabulary, paraphrasing, formal expression |
| Review mode | Spaced-repetition practice from logged errors |
| Weekly review | Evidence-based progress summary |

## Roadmap

- [x] Selective conversational correction
- [x] Learner error-log structure
- [x] Adaptive spaced-repetition practice
- [x] Weekly progress review template
- [x] Difficulty settings
- [ ] Optional automated local error-log updater
- [ ] More exam-specific practice packs

## License

MIT. See [LICENSE](LICENSE).
