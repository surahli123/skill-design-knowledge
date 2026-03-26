# Baoyu's Four Skill Design Philosophies

> Source: X article by Jason Zhu (@GoSailGlobal) summarizing Baoyu's D2 conference talk, 2026-03-24.
> Baoyu (@dotey): 17 open-source Claude Code skills, ~9K GitHub stars.
> Repo: https://github.com/JimLiu/baoyu-skills

## Philosophy 1: Start with prompts, just use it (先用起来)

Three paths to create a skill:

- **Path A:** You have a good prompt → convert to skill via Skill Creator.
- **Path B:** You just finished a task → tell the agent "make what I just did into a reusable skill." The agent extracts from context.
- **Path C:** Your idea is vague → let the agent interview you until the skill crystallizes.

The key: low friction > high rigor for personal-use skills. Start using it before it's perfect.

## Philosophy 2: Atomize skills (原子化)

Don't make god-skills that do everything. Break into the smallest atomic units:
- Analyze material → one skill
- Write outline → one skill
- Write draft → one skill
- Polish → one skill
- Publish → one skill
- Generate illustrations → one skill
- Generate cover image → one skill

Each is tiny and reusable across different workflows. A writing workflow and a product intro workflow share the "writing style" skill but have different "analyze material" skills.

**Orchestration:** Chain atomic skills via a workflow skill or AGENTS.md/Project Instructions. Baoyu's project: input a URL → auto-detect type → fetch → translate → analyze → outline → write → polish → publish. All automated.

**Benefits:** Smaller context per skill, more focused execution, easier maintenance. Fix one skill without touching others.

## Philosophy 3: Iterate continuously, let the agent self-optimize (不断迭代)

When something goes wrong, don't just fix the output — fix the skill itself. Two-step process:
1. Fix the current issue in the conversation
2. Tell the agent to update the skill so this never happens again

**Writing style iteration (the killer pattern):**
- AI writes draft → human edits to satisfaction → script diffs the two versions → extracts preference rules → updates the style skill → next run is closer to your voice

Jason Zuo (@xxx111god) automated this and accumulated **48 rules, 740 lines, zero hand-written.** Only compares first and final versions — intermediate edits don't matter.

**Key insight:** "Skills you use frequently must have some that belong to you. Keep using, keep iterating — they'll understand you better and better."

## Philosophy 4: Design from the agent's perspective (站在Agent角度)

Skills are for agents, not humans. This perspective shift is critical.

**Agent-native design principles:**

- **Files as intermediate state.** Agents prefer reading/writing files over holding everything in context. A file can be searched, edited, read partially. Use files for all intermediate outputs.

- **Analyze first, then execute.** Whether writing an article or translating, always do a full analysis pass first (web search, background research, key point extraction). Then execute based on the analysis. Much better than going straight to the task.

- **Write verification criteria.** If you don't tell the agent how to verify, it assumes it's done correctly. Include verification steps in the skill — the agent will self-check and attempt fixes before reporting done.

- **Sub-agent parallelism.** Split large tasks into parallel chunks. Long article translation → 5 sub-agents translate 5 sections simultaneously → merge. Efficiency multiplied.

- **Scripts over MCP.** MCP is useful but context-heavy. Baoyu replaces all MCP calls with scripts where possible. Scripts are more stable and use fewer tokens.

## The Dual-Loop Insight

Most self-improving systems use either:
- **Eval-driven improvement:** Mutate the skill, score with judges, keep what passes (measures accuracy)
- **Usage-driven improvement:** Diff human edits vs AI output, extract preferences (measures voice/style)

These are not alternatives — they are orthogonal channels that measure different things. Combining them creates a **dual-loop improvement system:**
- Loop 1 (eval-driven): "Did the skill do the right thing?"
- Loop 2 (usage-driven): "Did the skill do it the way I would?"

Like search ranking: eval-driven optimizes NDCG (relevance), usage-driven optimizes user satisfaction (engagement). You need both.
