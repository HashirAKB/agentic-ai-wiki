# Index

Read this first. One line per page. Updated on every ingest.

## System
- [CLAUDE.md](CLAUDE.md) - how the wiki works, rules for Claude
- [log.md](log.md) - timeline of ingests, queries, lint passes
- [queue.md](queue.md) - what to research next
- [proposals.md](proposals.md) - suggested preference and skill changes awaiting Hashir's approval

## People
- [Andrej Karpathy](wiki/people/andrej-karpathy.md) - agentic engineering, coding-agent failure modes, declarative goals, verifiability, context engineering, LLM Wiki, ramble sessions, output formats, hiring view, Dwarkesh interview (decade of agents, why agents failed on nanochat, march of nines, LLM culture, RL as weak supervision, judges get gamed, cognitive core, model collapse, education and teaching method)
- [Simon Willison](wiki/people/simon-willison.md) - Agentic Engineering Patterns guide (red/green TDD, first run the tests, hoarding, anti-patterns, subagents, agentic manual testing, subagents, unreviewed-PR anti-pattern, how agents work and token caching, Git with agents, cheap code vs good code, definition of agentic engineering, better code via async refactors, annotated GIF and newsletter prompts, reusable prompts), lethal trifecta (primary post), Rule of Two and adaptive-attack paper, CaMeL and six design patterns for injection-resistant agents, cognitive debt and interactive explanations, 2025 year in LLMs, 2023/2024 reviews (evals as key skill, gullibility)
- [Anthropic Engineering](wiki/people/anthropic-engineering.md) - context as a finite attention budget, agents as tools in a loop, workflow patterns, tool design, compaction, notes, sub-agents, multi-agent research system, long-running harness (feature list, progress file, one feature per session), agent evals (graders, pass@k vs pass^k, outcome grading), code execution with MCP, Agent Skills (progressive disclosure), sandboxing (filesystem plus network isolation), advanced tool use (tool search, programmatic calling, input examples), parallel-Claude C compiler (git-lock coordination, verifier quality, oracle trick), auto mode (reasoning-blind classifier, two layers, 17% miss rate), Managed Agents (brain/hands/session split, credentials outside sandbox, durable session log), quality postmortems (2025 infra bugs, 2026 effort/caching/prompt changes, why evals missed them), components of agent memory (hierarchy, dreaming, one writer per page, wiki plus search), how we contain Claude (blast radius, three isolation patterns, allowlist-as-capability exfiltration, user as injection vector), Rust migration (production as oracle, shadow diffs, fingerprints, three loops), Scion source control for agent-scale merges, building strong safety evaluations (construct validity, grader validation, preregistration, sample sizes, uncertainty reporting); infrastructure noise in evals (resource headroom moves scores ~6 points), eval awareness (model identified BrowseComp and decrypted the key); harness design for long-running apps (planner/generator/evaluator, sprint contracts, prune per model); AI-resistant take-home evals (out-of-distribution, redesign per model)
- [Hamel Husain](wiki/people/hamel-husain.md) - evals: error analysis first, binary pass/fail, one domain expert decides, validated LLM judges, three levels of evals, critique shadowing recipe for judges, field guide (data viewer, synthetic data, experiment roadmaps), Evals Skills for coding agents (eight skills, parallel audit)
- [Boris Cherny](wiki/people/boris-cherny.md) - Claude Code: parallel sessions, plan first, shared CLAUDE.md, compounding engineering, slash commands, verification subagents, official best-practices docs (hooks vs CLAUDE.md, pass/fail checks, interview-to-spec), hooks guide (Stop gates, precedence, compaction re-injection), subagent design and pitfalls, skills docs (descriptions, invocation control, evaluating skills), /goal conditions
- [swyx](wiki/people/swyx.md) - AI engineer role definition (product-focused, prompt-first, owns data and evals); AI Systems Engineering (four bounds, Theory of Constraints, Little's Law, leverage points)
- [Chip Huyen](wiki/people/chip-huyen.md) - agents: tool types, plan-then-execute, reflection, failure modes, how to evaluate agents, common pitfalls (start simple, product over model, human eval), GenAI platform components
- [Eugene Yan](wiki/people/eugene-yan.md) - seven patterns for LLM systems: evals, RAG, fine-tuning, caching, guardrails, defensive UX, user feedback, applied-llms.org lessons (prompting, hybrid retrieval, judges, pin versions, no GPUs before PMF), task-specific evals (precision/recall, score distributions, NLI), LLM-evaluator guide (scoring modes, biases, kappa, finetuned judges)
- [Harrison Chase / LangChain](wiki/people/harrison-chase.md) - context engineering for agents: write, select, compress, isolate; context failure modes; trace before tuning; continual learning in three layers (model, harness, context); harness vs framework, traces as debugging artifact, filesystems (Sequoia talk)
- [Addy Osmani](wiki/people/addy-osmani.md) - owning the outer loop (quality, verdict, answerability), monthly audit of agent files, agentic skill decay, software factories (light vs dark, comprehension debt), practical loop engineering (goal/loop, maker vs checker), agentic code quality (constraints as the quality mechanism)
- [Jason Liu](wiki/people/jason-liu.md) - systematically improving RAG (synthetic data, query segmentation, specific feedback), six RAG evals, agentic retrieval (grep vs embeddings for coding agents), no multi-agents session (telephone game)
- [Dan Shipper / Every](wiki/people/dan-shipper.md) - compound engineering loop: plan, work, assess, compound; 80% of effort on planning and review; plugin README (36 skills, brainstorm step, /lfg autonomous mode, docs/solutions, Compound Packs)
- [Lilian Weng](wiki/people/lilian-weng.md) - LLM-powered agents: planning, memory, tool use, known limits (2023 survey); harness engineering for self-improvement (guardrails, observability); reward hacking
- [Drew Breunig](wiki/people/drew-breunig.md) - four context failure modes with studies, six fixes (tool loadout, quarantine, pruning, summarization, offloading)
- [Walden Yan / Cognition](wiki/people/walden-yan.md) - don't build multi-agents: share full context, actions carry implicit decisions, compression model
- [Philipp Schmid](wiki/people/philipp-schmid.md) - MCP server best practices: outcomes not operations, flat arguments, instructions as context, 5-15 tools, naming, pagination, skills plus MCP
- [Cloudflare engineering](wiki/people/cloudflare-engineering.md) - Code Mode: agents write TypeScript against MCP, sandbox with bindings and no network, two-tool search/execute server (2,500 endpoints in ~1K tokens)
- [MCP project (spec)](wiki/people/mcp-project.md) - authorization flow (resource metadata, PKCE, resource indicators, audience validation, step-up scopes) and security best practices (confused deputy, token passthrough, SSRF, handle hijacking, local servers)

## Concepts
- [Core concepts](wiki/concepts/core-concepts.md) - agentic retrieval, agentic engineering, context engineering, verification loops, verifiability, partial autonomy, compounding engineering, evals, agent-native surfaces, lethal trifecta, workflows vs agents, tool design, deterministic vs non-deterministic instructions, long-running agents, subagents and multi-agent systems, code execution over tool calls, skills and sandboxing, cognitive debt, harness regressions and quality monitoring, decoupled agent infrastructure, agent memory, three layers of agent learning, containment and blast radius, building MCP servers, quality as a process choice, quality as constraints around the agent, production as oracle, hiring signals for agentic roles (India sample), self-improving harnesses and reward hacking, diagnosing agent failure with four bounds

## Tools radar
- [Seen tools](radar/seen.md) - everything suggested so far
- [Latest radar: 2026-12-19](radar/2026-12-19.md) - weekly scan of new Claude tools, plugins, skills, MCP

## Playbooks
- [Playbooks and adoption status](playbooks/README.md) - how to use each adopted tool, with a first exercise

## Personal pages
Kept private in Google Drive (folder "Agentic AI Wiki", docs prefixed `H - `), not in this public repo.
