# Skill Design Knowledge

Curated references and design docs for building AI agent skills and multi-agent harness systems.

These are distilled from primary sources (Anthropic engineering blog, practitioner articles, open-source repos) and battle-tested through building Claude Code skills for data science workflows.

## References

| File | Source | What It Covers |
|---|---|---|
| [Thariq's Skill Design](references/thariq-skill-design.md) | Anthropic (@trq212) | 9 skill categories, 10 writing tips — the foundational guide |
| [Baoyu's 4 Philosophies](references/baoyu-skill-philosophies.md) | @dotey (17 skills, ~9K stars) | Start with prompts, atomize, iterate via diff, design for agents |
| [Harness Engineering](references/harness-engineering.md) | Anthropic + Qoder + Berryxia | 10 principles for multi-agent harness design |
| [dr-claw Patterns](references/dr-claw-patterns.md) | OpenLAIR dr-claw repo | Multi-persona eval, composable scoring, skill catalog architecture |

## Design Docs

| File | Status | What It Designs |
|---|---|---|
| [Dual-Loop Usage Feedback](designs/dual-loop-usage-feedback.md) | APPROVED | Usage-driven feedback loop (voice/style) alongside eval-driven improvement (accuracy) |
| [AutoRefine v2 Feedback Spine](designs/autorefine-v2-feedback-spine.md) | APPROVED | Two-phase improvement loop: build the scorer (Gulfs 1-2), then optimize (Gulf 3) |
| [SMA v2 Skill Architecture](designs/sma-v2-skill-architecture.md) | ENG + CEO REVIEWED | Refactoring a production 6-layer search metric agent into modular skills — skill as interface, scripts as backbone |

## How to Use

These docs are designed to be loaded as context when starting skill design or multi-agent architecture work. Read the references that match your task, then use the design docs as examples of how the principles get applied.

## License

Personal knowledge base. References cite their original sources.
