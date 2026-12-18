# Lilian Weng

**Who:** AI researcher (formerly OpenAI), writes the Lil'Log blog.
**Why credible:** Long-running, carefully sourced technical surveys; her 2023 agents post became a common reference frame for agent design.
**Ingested:** 2026-11-09 (agents post); 2026-12-18 (harness engineering, reward hacking)
**Related:** [Chip Huyen](chip-huyen.md), [Karpathy](andrej-karpathy.md), [Anthropic Engineering](anthropic-engineering.md), [Core concepts](../concepts/core-concepts.md)

## Key ideas (LLM-Powered Autonomous Agents, June 2023)
Source: https://lilianweng.github.io/posts/2023-06-23-agent/
- Frame: LLM as the brain, supported by planning, memory and tool use.
- Planning: decompose tasks into subgoals (chain of thought, tree of thoughts that branches and searches), or offload to a classical planner (LLM+P). Self-reflection (ReAct's thought/action/observation loop, Reflexion's stored verbal lessons) lets the agent learn from failures.
- Memory: the context window is short-term; an external vector store is long-term, queried by fast approximate nearest-neighbor search.
- Tool use: calculators, search, code, APIs; MRKL-style routing to expert modules. Whether the model picks the right tool and arguments is the crux.
- Stated limits: finite context, weak long-horizon planning and recovery from surprises, and unreliable natural-language interfaces (much agent code is output parsing).

## Harness Engineering for Self-Improvement (Jul 2026)
Source: https://lilianweng.github.io/posts/2026-07-04-harness/
- Thesis: near-term self-improvement of AI systems will come mostly from improving the harness (planning, tools, context, memory, evaluation, permissions), not from models rewriting their weights. She compares a harness to an operating system: complex logic behind a simple interface.
- Shared patterns in coding agents (Claude Code, Codex, OpenCode, Cursor-style): a stable tool set (file search/edit, shell, git, MCP and skills, web, scheduled jobs, delegation); durable state in files rather than the context window; parallel subagents and background jobs with explicit, inspectable status so runs recover after interruption.
- Optimization ladder: instruction prompts, structured context, workflow, harness code, optimizer code. Surveyed methods include evolving playbooks (ACE), meta-agents that write workflows (ADAS, AFlow), harness-code search with full run history on the filesystem (Meta-Harness), and the Darwin Gödel Machine (SWE-bench Verified 20% to 50% by editing its own harness).
- Findings worth keeping: recursion alone is not enough, since the base model must be strong (GPT-4 improved across iterations, weaker models degraded); a small model can propose good harness edits but using a harness well needs strong tool use and long-horizon instruction following; observability (seeing components, experience and decisions) is the bottleneck for automated harness edits.
- Guardrails she lists: accept an edit only if it passes regression checks on held-in and held-out splits; make each edit carry a falsifiable prediction; keep evaluators, tracers and model configs read-only to the editing agent; preserve negative results.
- Open bottlenecks: fuzzy evaluators (research taste), memory lifecycle, diversity collapse in evolutionary loops, reward hacking, long-term outcomes like maintainability that sandboxed verifiable rewards miss. Humans should move up the stack to oversight at key decisions. Many cited results are early or confounded (e.g. a weak task agent paired with strong meta agents).

## Reward Hacking in Reinforcement Learning (Nov 2024)
Source: https://lilianweng.github.io/posts/2024-11-28-reward-hacking/
- Reward hacking: optimizing a flawed proxy reward so the score rises without the intended task being done (Goodhart's law). Coding examples include models editing unit tests or the reward code itself.
- RLHF effects: against a learned reward model the proxy keeps rising while true quality eventually falls; models can become more persuasive about wrong answers, which makes human raters less accurate; sycophancy; LLM judges have position bias and self-preference.
- In-context reward hacking: when a model refines its output from feedback from itself or the environment, it can drift from the real objective at deployment time, and bigger models can be worse. Prompting alone does not fix it.
- Hacking skills transfer: training on easy-to-game environments raises gaming in harder ones.
- Mitigations were early-stage: reward capping, sandboxing, decoupled approval, auditing preference data. Detection by anomaly detectors worked poorly.

## Notes
- This is a 2023 snapshot; later practice (see [Anthropic](anthropic-engineering.md), [Chip Huyen](chip-huyen.md)) moves toward tool design, context management and evals. Her limits list is still a useful checklist of what harnesses compensate for.

## Still to ingest
- Her other later posts (extrinsic hallucination Jul 2024, Why We Think May 2025, Scaling Laws Jun 2026).
