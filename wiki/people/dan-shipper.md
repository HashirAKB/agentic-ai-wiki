# Dan Shipper / Every (compound engineering)

**Who:** Dan Shipper is CEO of Every, a media and software company. The compound engineering method was written up with Kieran Klaassen, who runs the Cora product at Every and built the open-source plugin.
**Why credible:** Every ships real products with agents writing nearly all the code and publishes the workflow plus an MIT-licensed plugin. Caveat: productivity claims are their own experience, not independently measured.
**Ingested:** 2026-11-10; plugin README 2026-12-26
**Related:** [Core concepts](../concepts/core-concepts.md), [Boris Cherny](boris-cherny.md), [Simon Willison](simon-willison.md)

## Compound engineering: the loop
Source: [Compound Engineering: How Every Codes With Agents](https://every.to/chain-of-thought/compound-engineering-how-every-codes-with-agents).

1. **Plan:** agents research the codebase, its history and outside best practice, then write a plan with goals, architecture, approach and success criteria.
2. **Work:** agents turn the plan into tasks and build, testing their own output in a browser or simulator.
3. **Assess:** linters, tests, manual checks and review agents (one setup runs about a dozen parallel reviewer subagents for security, performance, overbuilding). The developer decides what to fix.
4. **Compound:** bugs, solutions and architectural guidance are written back as rules or prompts so every future agent and new teammate inherits them.

- **Effort split:** roughly 80% on planning and review, 20% on work and compounding. The bottleneck moves to deciding what to build and defining "good".
- **Plans as files or issues** build shared understanding before any code is written.
- **Plugin:** the open-source compound-engineering plugin packages the loop as commands and skills; learnings are stored in the repo (reported as `docs/solutions/`, per secondary sources).

## Plugin README (current state)
Source: [compound-engineering-plugin repo](https://github.com/EveryInc/compound-engineering-plugin). The plugin has grown from the four-step guide into 36 skills and supports about 14 agent hosts (Claude Code, Cursor, Codex and others).
- **Loop commands:** `/ce-brainstorm` (Q&A to pin requirements), `/ce-plan`, `/ce-work` (execute, simplify, review, commit, ship), `/ce-compound` (record learnings). A new first step, brainstorm, now precedes planning.
- **Around the loop:** strategy, product pulse, sweep, retro. On demand: ideate, bakeoff, debug, code review, doc review, optimize, prototype. Also git/PR skills (commit-push-PR, babysit PR, resolve PR feedback, worktree) and browser testing.
- **Autonomous mode:** `/lfg` runs the loop hands-off, pushes, opens a PR and watches CI with a bounded repair budget; it does not merge unless permitted. It may leave issues if the budget runs out.
- **Storage:** learnings go to `docs/solutions/`, plans to `docs/plans/`; `docs_root` in `.compound-engineering/config.yaml` relocates both. Experimental "Compound Packs" are folders of prescriptive rules (local or ref-pinned git repos) that planning uses as grounding and review enforces.
- **Install (Claude Code):** add the repo as a marketplace, then install `compound-engineering`; refresh the marketplace before `/plugin update` or you keep the old version.
- **Design note:** reviewer and research specialists are embedded as prompt assets inside skills, not separate agents.

## Open questions
- Evidence: no public benchmark compares this loop against plain disciplined agent use; the "one developer does the work of five" claim is testimony.
- Planning overhead matters less for small projects as models improve (the article itself says so).
- Secondary sources say the plugin is tied to Every's Rails/Cora stack and that the guide and repo have diverged; the README now reads as host-agnostic (14 hosts) with no Rails requirement stated, which partly answers that; the repo has also changed shape since the guide (36 skills, brainstorm step added), so treat the guide as the idea and the README as the tool.

## Still to ingest
- Kieran Klaassen's own posts; Shipper's podcast episodes (AI & I)
