# Addy Osmani

**Who:** Engineer and author on developer tooling and AI-assisted engineering; his site lists him as working on Claude Code at Anthropic (earlier career at Google Chrome/Cloud). Author of the open-source Agent Skills repo and an upcoming O'Reilly book on agentic engineering.
**Why credible:** Ships tooling, speaks at AI Engineer events, and writes a steady run of long-form posts on running coding agents in real teams.
**Ingested:** 2026-11-08 (Own the Outer Loop, Audit your Agent files, Agentic Skill Decay); 2026-12-09 (Software Factories, Practical Loop Engineering)
**Related:** [Core concepts](../concepts/core-concepts.md), [Simon Willison](simon-willison.md), [Boris Cherny](boris-cherny.md), [Karpathy](andrej-karpathy.md)

## Key practices
### Own the outer loop ([post](https://addyosmani.com/blog/own-the-outer-loop/))
- Agents run the inner loop (investigate, implement, verify). Humans own the outer loop: the boundary where output enters production.
- Three terms: **quality** (checks installed beforehand that produce evidence), **verdict** (the human ship/block/narrow decision), **answerability** (someone can explain what changed and why it was safe).
- Hidden costs of delegation: cognitive surrender (accepting output unexamined), cognitive debt (understanding erodes), orchestration tax (human attention does not parallelize).
- Apply back pressure: types, tests, hooks, sandbox limits, audit logs. Let an independent check, not the model's claim, decide "done". Give agents only enough autonomy for these signals to work.
- Brownfield: turn runbooks, edge cases and past incidents into explicit constraints and tests. Limit coupling with worktrees and scoped tasks.

### Audit your agent files ([post](https://addyosmani.com/blog/audit-your-agent-files/))
- Agent config decays as models and codebases change. Re-audit roughly monthly; make each rule justify itself again.
- Claude Code's `/doctor` flags unused skills, MCP servers, slow hooks and duplicated or inferable CLAUDE.md content; `/memory` reviews stale preferences. Treat output as triage.
- Keep context files near 200 lines, with only what the model cannot infer (how to run checks, expensive operations, generated files, odd conventions). Point at real code rather than prose summaries.
- Snapshot, remove, then test a real task without the skills; keep a skill if the run fails in exactly the way it was written to prevent. Unused skills cost confusion more than tokens.
- Hard constraints belong in tests, hooks or permissions.

### Agentic skill decay ([post](https://addyosmani.com/blog/agentic-skill-decay/))
- Agents let you skip the reps that built expertise. Practice decision making, specifying, steering and verifying deliberately.
- Habits: predict the solution before prompting, ask the agent why it chose an approach, read the diff and predict failures, ask for explanations, work some problems by hand, mine finished tasks for lessons, and codify lessons as lint rules, types or tests.
- He cites an Anthropic study where AI-assisted juniors scored lower on a quiz, except those who asked conceptual questions (he notes it was short and narrow).

### Software Factories, Light and Dark ([post](https://addyosmani.com/blog/software-factories/), Jul 2026)
- Three layers: a **loop** (one agent repeating gather, act, check), a **harness** (sandbox, tools, memory, "done" gates), and a **factory** (many harnessed loops fed by a queue, through a review gate, to production, with monitoring feeding back).
- Generation, tests and scans are nearly free at scale; human review is the one scarce step.
- **Dark factory**: no human reads the output, machines verify machines. Throughput looks great, but comprehension debt (code outgrows anyone's understanding) builds quietly while tests stay green. **Lit factory**: humans stay where judgment matters and move upstream, reviewing short plans instead of thousands of lines.
- Earn autonomy only when the check is cheap, frequent, hard to fake (red/green oracles, type gates, property tests, a rubric-based reviewer) and stable. Autonomy tracks how cheaply output can be verified (back pressure).
- Keep loops short: reliable for roughly 3-10 steps, drifting past about 20. Wrap agents in a predefined graph (state machine) so mandatory checks run and failures point to a node.
- Architecture is the safety net outside the model: strong types, test seams, short call stacks, clear boundaries, dependency injection.
- Choose light or dark per loop. A nightly job opening one small PR is a fair unattended candidate; high blast radius work stays lit.

### Practical Loop Engineering ([post](https://addyosmani.com/blog/practical-loop-engineering/), Aug 2026)
- Four loop kinds (per the Claude Code team): turn-based, goal-based (`/goal`, stops only when an independent evaluator agrees conditions are met), time-based (`/loop`, session-scoped, 7-day expiry; `/schedule` for cloud), proactive (event or schedule driven).
- Define measurable stop conditions and constraints (turn cap, "don't change public APIs") before starting. Goals fit deterministic endpoints, not taste.
- Separate maker and checker; give the agent a reusable verification skill (run the app, compare screenshots, check console, trace performance).
- Pitfalls: vague goals, delegating judgment instead of tasks, spinning on the same command (stop at a third identical attempt), sensitive areas (auth, finance) needing close review.
- Start with any manual check you do every morning. He applies scheduled triage to a repo with 80-90 PRs a day.

### Agentic Code Quality
Source: [Agentic Code Quality](https://www.oreilly.com/radar/agentic-code-quality/) (O'Reilly Radar republication of his Elevate post; the original date is shown inconsistently across sources, Aug vs Oct 2026).
- Review worked when people could read most of what shipped. Agents write faster than anyone can read, so quality comes from constraints around the agent: harness, environment, tooling.
- Whether you can skip reading depends on stakes. Prototypes and throwaway scripts tolerate little review; as stakes rise, something must check every change, and if not a human reading diffs, it must be the constraints.
- Quality is multidimensional (correctness, maintainability, performance, security, comprehensibility); give each its own check: unit/property/acceptance tests, mutation testing, types, complexity and readability metrics, linter-enforced architecture rules, late security scans.
- Place constraints across the lifecycle: before work (shape the task), during (feedback as the agent goes), at the production boundary (can it ship). Apply back-pressure early; CI should not be the first place problems surface.
- Route human attention to taste, intent and architecture, pulled in when guardrails break; manual checks inside a machine-speed pipeline slow it down.
- Volume rule: when changes outpace verification, scale verification, slow generation, or (worst) lower the bar.
- Failures give clear, actionable messages so agents and people do not diagnose from scratch. The team is the final constraint and stays accountable.

### Other posts seen by title only (to read)
Earning taste and judgment; The Agent-Era Career; Brownfield Agentic Engineering. Index: [RSS feed](https://addyosmani.com/rss.xml).

## Open questions
- His skill-audit advice (remove rules, test without them) sits alongside his own large Agent Skills repo; his stance is that installing and keeping are separate decisions, not that skills are bad.
- Search results gave conflicting employer info (Google vs Anthropic); his own site is taken as current.

## Still to ingest
- Agent-Era Career, Brownfield, Loop Engineering (June 2026), Agent Skills repo README.
