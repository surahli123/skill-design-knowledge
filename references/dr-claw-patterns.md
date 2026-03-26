# dr-claw Patterns for Eval, Scoring, and Skill Architecture

> Source: dr-claw (OpenLAIR) — Full-stack AI research workspace with 50+ skills.
> Repo: https://github.com/nicobailon/dr-claw

## What dr-claw Is

A full-stack AI research workspace (React + Express + WebSocket) that orchestrates Claude/Gemini/Cursor/Codex for end-to-end research projects. 50+ skills, multi-persona evaluation, autonomous pipeline execution.

## Key Patterns

### Multi-Persona Evaluation
Location: `skills/inno-idea-eval/`

Three personas evaluate from different angles, each with calibration anchors (concrete examples of what each score level looks like). Five dimensions per persona. Evidence must be stratified — claims need supporting data, not just opinions.

The evaluation includes:
- **Spread analysis** — checks whether personas are giving meaningfully different scores or just rubber-stamping
- **Refinement loop** — after initial evaluation, personas can revise based on each other's findings
- **Dual output** — both human-readable (txt) and machine-parseable (json) for downstream consumption

### Composable Scoring
Location: `server/scripts/research-news/scoring_utils.py`

Four scoring dimensions with weight profiles that switch based on context. The pattern:
1. Normalize raw scores to a common scale
2. Apply context-dependent weights (different weights for different use cases)
3. Produce a composite score

This avoids the "one scoring formula fits all" trap — the same dimensions get different weights depending on what you're optimizing for.

### Skill Catalog Architecture
Location: `skills/skills-catalog-v2.json`, `stage-skill-map.json`

111 skills with structured metadata. Each skill follows a contract:
- `SKILL.md` — the skill prompt
- `prompts/` — sub-prompts for different modes
- `references/` — domain knowledge the skill can read
- `evals/` — test fixtures and expected outputs

A `stage-skill-map.json` maps research stages to relevant skills, so the orchestrator knows which skills to invoke at each pipeline stage.

### Pipeline Manifest
Location: `instance.json`

A single config file with absolute paths and stage-independent entry points. Any stage of the pipeline can be run independently or as part of the full sequence. This makes debugging and iteration much faster — you don't have to re-run the entire pipeline to test one stage.

## How These Patterns Transfer

| dr-claw Pattern | Applies To |
|---|---|
| Multi-persona evaluation | AutoRefine judges, ds-review critique personas, any LLM-as-judge system |
| Composable scoring | Search metric health scoring, any multi-dimensional quality assessment |
| Skill catalog with contracts | Organizing skill portfolios at scale (5+ skills) |
| Pipeline manifest | SMA orchestrator stages, any multi-stage agent pipeline |
| Dual output (txt + json) | Skills that need both human review and machine consumption |
| Stage-skill mapping | AGENTS.md orchestration, workflow skills that chain atomic skills |
