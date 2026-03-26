# Harness Engineering Principles

> Sources:
> - Anthropic Engineering Blog: "Harness Design for Long-Running Applications" by Prithvi Rajasekaran
>   https://www.anthropic.com/engineering/harness-design-long-running-apps
> - Berryxia (@berryxia): Chinese commentary with GAN analogy and QA rationalization insights
>   https://x.com/berryxia/status/2036605929899302950
> - Qoder (@qoder_ai_ide): "How Qoder builds Harness Engineering into Experts Mode"
>   https://x.com/qoder_ai_ide/status/2036437931867644016

## Meta-Principle

The harness IS the product, not the model.

- Model = CPU (raw compute)
- Context Window = RAM (limited working memory)
- Agent Harness = Operating System (manages context, startup routines, standard drivers)
- Agent = Application (runs on the OS)

## 10 Principles

### 1. Separate generation from evaluation — always
AI rates its own work too high (self-evaluation bias). Use separate agents for generating and evaluating, inspired by GAN architecture. Generator produces, evaluator critiques, generator improves — the adversarial loop drives quality.

### 2. Evaluator tuning is the hidden bottleneck
QA agents rationalize away bugs ("this is acceptable"). Fix: systematically review QA logs, find divergence between AI judgment and human judgment, then iterate the evaluator prompt over multiple rounds. Aim for 30-40% failure rate on baseline — if it passes everything, the evaluator is too lenient.

### 3. Context resets > compression for long tasks
When context fills, clearing entirely with structured handoffs works better than summarizing (compaction). Give the model a "clean whiteboard." Design natural reset points between pipeline stages.

### 4. Agents communicate via files, not dialogue
Structured file artifacts prevent cross-agent framing bias. One agent's phrasing shouldn't influence another's judgment. Exchange structured outputs (JSON, markdown with defined sections), not conversational messages.

### 5. Sprint contracts — define "done" before starting
Evaluator and Generator agree on testable success criteria BEFORE each sprint begins. This bridges high-level specs and testable implementation. Without sprint contracts, the evaluator doesn't know what to test against.

### 6. Star topology > peer-to-peer for multi-agent
Route all communication through the orchestrator. Agents never talk directly to each other. Prevents contradictory decisions, keeps one entity holding the complete picture. Peer-to-peer causes exponential state tracking complexity as the team grows.

### 7. Cross-model scheduling — match model to task
Different models for different expert types:
- Strongest reasoning model → research and synthesis
- Best code generation model → implementation
- Multimodal model → browser verification
- Security-sensitive model → code review

Quality and cost improve simultaneously through precise model-task matching.

### 8. Self-evolution via skill extraction
When the system detects corrections, failures, or user instructions, each agent extracts reusable skills from its domain. Skills persist in memory and get recalled for similar future tasks. This turns a static harness into something that genuinely improves over time.

### 9. Shed scaffolding as models improve
Opus 4.6 eliminated the need for sprint decomposition and context resets that Opus 4.5 required. Harness assumptions should be re-tested with each model upgrade. A new model release is a signal to re-test the system, not just swap the model name and keep running.

### 10. Complexity follows the task, not the architecture
Don't build a 3-agent system when 1 agent suffices. Start with the simplest version, add complexity only when validated need arises. The Anthropic team removed the sprint mechanism when the model proved capable without it.

"Stronger models push the boundary of what's possible — but beyond that boundary are harder problems that may need MORE complex systems, not simpler ones. Faster ships don't eliminate navigation; they let you sail to stormier seas."

## Qoder's 5 Structural Limits of Single-Agent Harness

| Problem | Solution |
|---|---|
| Context as zero-sum game | Role isolation — each expert has its own context window |
| Cognitive role-switching overhead | Specialized experts with different toolsets, context strategies, execution constraints (not just prompt swaps) |
| Drift in long execution chains | Star topology — Leader coordinates, agents never talk directly |
| Missing functional correctness verification | 3 verification experts: Browser (E2E), QA (change-aware), Code Reviewer (semantic diff + call-chain) |
| Terminal execution risk | Multi-layer safety: AST parsers per shell + blocklist + rule engine + LLM semantic check |

**Qoder benchmark:** 67% higher quality than single-agent, 16% higher than Claude Code Agent Teams, at 2/3 the cost.

## Anthropic's Three-Agent Architecture

- **Planner:** Expands brief prompts into detailed product specs. Defines WHAT to build, not HOW. Over-specifying technical details causes cascading errors.
- **Generator:** Implements in sprints with self-evaluation. Git for rollback. React + Vite + FastAPI + SQLite.
- **Evaluator:** Playwright-based real-user testing. Sprint contracts define testable criteria before coding starts. Files bug reports with repro steps.

## Gradable Criteria (Converting Subjective → Measurable)

For subjective domains (design quality, writing style), convert "Is this good?" into concrete weighted criteria:
- Design quality (weighted high): coherent visual identity across colors, typography, layout
- Originality (weighted high): custom decisions, not templates
- Craft: technical execution, spacing, color harmony, contrast
- Functionality: usability, task completion

Few-shot examples with detailed breakdowns calibrate evaluator judgment and reduce score drift.
