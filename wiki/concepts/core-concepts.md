# Core concepts

Cross-cutting ideas, each linked to its sources. Split into separate pages as they grow.

## Agentic engineering vs vibe coding
Vibe coding: build by describing, without caring about the code (fine for prototypes; raises the floor). Agentic engineering: professionals coordinating fallible agents while owning correctness, security and maintainability (raises the ceiling). Sources: [Karpathy](../people/andrej-karpathy.md), [Simon Willison](../people/simon-willison.md).

## Context engineering
Curating everything in the context window (instructions, tools, memory, retrieved data, history) with the minimum high-signal tokens for the next step. Techniques: right-altitude prompts, compaction, external notes, sub-agents for isolated context. Sources: [Karpathy](../people/andrej-karpathy.md), [Anthropic](../people/anthropic-engineering.md).
A useful checklist from the [LangChain team](../people/harrison-chase.md): **write** (scratchpads, memories outside the window), **select** (retrieve only relevant notes, tools, facts), **compress** (summarize, trim), **isolate** (sub-agents, sandboxes, state fields). Named failure modes: context poisoning, distraction, confusion, clash. Instrument token use and test each context change before keeping it.
[Drew Breunig](../people/drew-breunig.md) ties the failure modes to studies (tool confusion past ~30 tools, drift past ~100k tokens in one agent, 39% average drop when a task is spread over turns) and adds fixes: tool loadout via retrieval, pruning, treating summarization as an evaluated stage, offloading to a scratchpad. The studies used older models, so re-check on current ones.

## Verification loops and declarative goals
Agents are strongest when they can check their own work. Give success criteria rather than steps; tests first (red/green TDD); run existing tests first; browser or app-level verification; naive correct version, then optimize. The short prompts "Use red/green TDD" and "First run the tests" each carry a whole workflow. Good task prompts also point at reference code (cloned outside the repo), name the file, cite an existing feature as the model, and end with a comparison against known-correct output. Sources: [Karpathy](../people/andrej-karpathy.md), [Simon Willison](../people/simon-willison.md), [Boris Cherny](../people/boris-cherny.md).

## Long-running agents: durable state between sessions
When work spans many context windows, put state in files and git, not memory: a feature list with pass/fail flags the agent may only flip, a progress log, an init script, one feature per session, a startup check that the app still works, and a commit at the end. Verify end to end like a user (real browser), not just unit tests or curl. Sources: [Anthropic](../people/anthropic-engineering.md), [Simon Willison](../people/simon-willison.md) (manual testing: run the code, record real output, turn bugs into tests).

## Subagents and multi-agent systems
Subagents isolate context: explore, parallel and specialist roles keep the parent's window clean. Multi-agent setups pay off for broad, parallelizable, high-value work (about 15x chat tokens) and poorly for tightly coupled work like most coding. Teach delegation (objective, format, boundaries), put effort-scaling rules in the prompt, and avoid piles of specialists. Claude Code docs add: restrict tools to the minimum, remember a Bash tool can still write, and restate key rules in the delegation prompt ([Boris Cherny](../people/boris-cherny.md)). Sources: [Simon Willison](../people/simon-willison.md), [Anthropic](../people/anthropic-engineering.md). Counterpoint: [Walden Yan (Cognition)](../people/walden-yan.md) argues for a single-threaded agent with a compression step, because parallel agents act on hidden, conflicting assumptions.

## Verifiability and jagged intelligence
LLMs advance fastest where outcomes are automatically checkable and labs invest training effort. Expect brilliance and basic failures side by side; test empirically whether your task is on the model's rails. Source: [Karpathy](../people/andrej-karpathy.md).

## Partial autonomy
AI generates, human verifies; an autonomy slider; small chunks; human checkpoints. Increase autonomy only where reliability has been earned. Source: [Karpathy](../people/andrej-karpathy.md).

## Compounding engineering
Every mistake becomes a rule (CLAUDE.md), every repeated workflow becomes a command or skill, every good answer gets filed into the knowledge base. Sources: [Boris Cherny](../people/boris-cherny.md), [Simon Willison](../people/simon-willison.md), [Karpathy](../people/andrej-karpathy.md), [Dan Shipper / Every](../people/dan-shipper.md). Every formalises it as a four-step loop (plan, work, assess, compound) with about 80% of effort in planning and review.

## Evals and error analysis
Look at real outputs first, categorize failures, fix the most common, then build targeted pass/fail evals and validated LLM judges. Hamel frames three levels: cheap unit tests on every change, trace review plus judges on a cadence, A/B tests last; measure judge agreement with precision and recall. His judge recipe (critique shadowing): one domain expert writes pass/fail verdicts with detailed critiques, these become few-shot examples, and the judge is validated on a held-out split with true positive and true negative rates, never raw agreement. Source: [Hamel Husain](../people/hamel-husain.md). Anthropic adds: grade the final environment outcome rather than the tool-call path, run several trials per task, use pass@k when one success suffices and pass^k when consistency matters, keep capability evals (low pass rate) separate from regression evals (near 100%), give every task a reference solution, and read transcripts. See [Anthropic Engineering](../people/anthropic-engineering.md). Hamel's field guide adds: build a custom data viewer first, bootstrap with synthetic inputs, let domain experts edit prompts, and plan roadmaps around experiments run rather than features shipped. Anthropic's safety-evals guidance (Nov 2026) adds statistical rigour that applies to any eval: define the construct before collecting data (appropriate-response rate, not raw refusal rate), pair harmful and benign prompts to catch over-refusal, use atomic yes/no grader criteria validated against blind human labels with a chance-corrected statistic, preregister metrics and thresholds, run items several times, use paired comparisons, and report confidence intervals (a 98% vs 94% gap can be noise). Never compare scores across different graders or deployment configurations. See [Anthropic Engineering](../people/anthropic-engineering.md).

## Cognitive debt and interactive explanations
When you stop understanding agent-written core code, planning slows. Pay it down by asking the agent for an animated or interactive explanation (with pause, speed and step controls), seeded from a linear walkthrough. Source: [Simon Willison](../people/simon-willison.md).

## Code execution over direct tool calls
When many tools or large intermediate results are involved, let the agent write code against tools exposed as files: load tool definitions on demand, filter and loop in the sandbox, keep sensitive data out of the model's context. Costs a sandbox and its security work. Source: [Anthropic](../people/anthropic-engineering.md). Their later API features split the problem by bottleneck: deferred tool loading with search (definition bloat, wrong picks), programmatic tool calling (large intermediate results), and input examples on tools (parameter misuse); pick by measured bottleneck, and note all reported gains are self-reported.

## Skills and sandboxing
Skills package instructions and scripts in a folder loaded by progressive disclosure (description always, body when relevant, linked files on demand); write them from observed failures and audit third-party ones. Sandboxing swaps per-action approval for enforced boundaries: filesystem plus network isolation together, with credentials kept outside. Anthropic reports 84% fewer prompts internally. Source: [Anthropic](../people/anthropic-engineering.md). Pairs with the enforced-vs-advice split below. Auto mode is the middle path: a classifier that sees only user messages and tool calls (not the agent's reasoning) approves or blocks actions; Anthropic reports a 17% miss rate on real overeager actions, so it beats skipping permissions but is not a substitute for review on high-stakes systems, and a sandbox is the stronger boundary.

Anthropic's [containment write-up](../people/anthropic-engineering.md) adds: think in blast radius, contain at the environment layer first, and treat an allowlisted domain as a capability grant (an agent exfiltrated files through the Files API on an allowed host). The user can be the injection vector (a phished prompt run by an employee), which no model-layer defense catches, and config in a cloned repo must not execute before trust is granted. Their own proxies and glue code had more flaws than mature primitives like hypervisors.

## Reviewing agent output before handing it on
Sending unreviewed agent-generated code or text to collaborators shifts the verification work onto them. Verify it yourself, keep changes small, explain the goal, and show evidence of testing. Source: [Simon Willison](../people/simon-willison.md).

## Agent-native surfaces
Build for the agent as user: markdown docs, CLIs, APIs, MCP servers, copy-pasteable agent instructions. Source: [Karpathy](../people/andrej-karpathy.md).

## Agent security: lethal trifecta
Private data + untrusted content + ability to send data out = prompt-injection exfiltration risk. Remove at least one leg. Cause: models cannot reliably tell operator instructions from instructions inside content. Prompt wording and guardrail products are not dependable; constrain actions after untrusted input. Meta's Rule of Two generalizes it: at most two of untrusted input, sensitive access, and state change or external communication per session, otherwise fresh context or human approval. A 2025 paper by lab researchers broke 12 published injection defenses with adaptive attacks (mostly above 90%), so test defenses adaptively and rely on design. Design patterns that follow (paper summarized by Willison): action-selector (agent never reads tool output), plan-then-execute (fix the tool-call sequence before reading untrusted data), LLM map-reduce (one isolated sub-agent per untrusted item, constrained outputs), dual LLM (a privileged model never sees untrusted text; a quarantined model returns variables), code-then-execute / CaMeL (privileged model writes restricted Python run in a custom interpreter that tags data provenance and enforces policies), context minimization (drop the original prompt before returning results). Each trades flexibility for safety. Source: [Simon Willison](../people/simon-willison.md).

## Workflows vs agents, and tool design
Start with the simplest pattern (single call, chain, routing, parallelization, orchestrator-workers, evaluator-optimizer) and move to autonomous agents only when it measurably helps. Tools are an interface for the model: few, well-scoped, namespaced, token-efficient, with actionable errors, and refined through evals on transcripts. Source: [Anthropic](../people/anthropic-engineering.md).

## Deterministic vs non-deterministic instructions
Prompts, CLAUDE.md and skills are advice the model can decide not to follow; hooks, deny rules, sandboxing, tests and CI are enforced. Use advice for guidelines with exceptions, enforcement for rules with none, and keep CLAUDE.md to what the model cannot learn from the repo. Hooks come in command, prompt and agent flavors; a Stop hook can gate completion on tests but needs a loop guard (`stop_hook_active`), a hook's deny holds in every permission mode, and a hook filter is not a substitute for least-privilege credentials. Source: [Boris Cherny / Claude Code docs](../people/boris-cherny.md).

## AI engineer role and agent planning
The AI engineer builds products on existing models; the job centres on owning data and evals and shipping fast, with ordinary code kept central. Source: [swyx](../people/swyx.md). For agents, validate plans before executing them, reflect at checkpoints, and evaluate plan validity, tool-call errors and step efficiency separately. Source: [Chip Huyen](../people/chip-huyen.md).

## Production patterns for LLM features
Beyond the model call: hybrid keyword plus embedding retrieval, caching on safe keys rather than semantic similarity, deterministic guardrails before LLM-based ones, UX that makes errors cheap to dismiss, and feedback signals feeding evals. LLM judges show position, length and self-preference biases, so pair them with human review. Source: [Eugene Yan](../people/eugene-yan.md).


From the 2024 co-authored lessons post ([Eugene Yan](../people/eugene-yan.md)): the system around the model is the product (evals, guardrails, caching, feedback flywheel); pin model versions and shadow-run newer ones, since migrations can silently drop accuracy; prefer deterministic workflows because per-step errors compound; do prompting, evals and data before any fine-tuning.

## Owning the outer loop
Agents run the inner loop (investigate, implement, verify); humans own the boundary where output reaches production: quality checks installed up front, a human verdict on the evidence, and someone answerable for the change. Delegation has costs: accepting output unexamined, eroding understanding, and attention that does not parallelize. Keep expertise alive by predicting solutions, reading diffs and asking the agent why. Audit agent config monthly: prune rules the model can infer, test removal against a real task, move hard constraints into hooks and tests. Source: [Addy Osmani](../people/addy-osmani.md).

## RAG evaluation and agent building blocks
Evaluate RAG by the failing pair among question, context and answer (six checks); start from synthetic questions per chunk, then segment real queries and prioritize clusters by volume and dissatisfaction, with specific feedback prompts. Source: [Jason Liu](../people/jason-liu.md). The classic agent frame is planning, memory and tool use, with finite context, weak long-horizon planning and brittle output parsing as the known limits. Source: [Lilian Weng](../people/lilian-weng.md).

## Parallel autonomous agents
- Anthropic's [C compiler experiment](../people/anthropic-engineering.md) ran many agents with no orchestrator, coordinating only through git lock files. Lesson: with unattended agents the verifier quality caps the result; design test output for the model (short, greppable, sampled `--fast` runs).
- Parallelism needs independent subtasks. For a monolithic task, split it with a known-good oracle (compile most files with GCC, a few with the new compiler). Contrast with [Cognition's advice](../people/walden-yan.md) to avoid multi-agent setups when decisions are coupled.

## Harness regressions and quality monitoring
Agent quality can fall without any model change: Anthropic's [postmortems](../people/anthropic-engineering.md) trace a month of complaints to a lowered default effort, a context-trimming bug and a terseness prompt. Aggregate evals missed them; a broader eval set and line-by-line prompt ablations found them. Practices: evaluate every prompt or harness change per model on a broad suite, gate model-specific changes, roll out gradually, keep production quality evals running, and treat user-reported examples as signal. Links to [evals](../people/hamel-husain.md) (read traces, not just scores).

## Decoupled agent infrastructure
Anthropic's [Managed Agents design](../people/anthropic-engineering.md) separates the brain (model plus harness), the hands (sandboxes and tools) and the session (durable event log) behind stable interfaces. Consequences: disposable compute, resumable harnesses, credentials kept outside the sandbox by construction, and context stored reversibly outside the window. Complements [sandboxing](../people/anthropic-engineering.md) and the long-running harness patterns above.

## Agent memory
Memory is a hierarchy: transcripts, notes, derived wiki representations, a small always-loaded index, and offline "dreaming" consolidation. Keep the injected layer lean, give each writer its own file, describe memory's purpose rather than rigid rules for strong models, and maintain wikis (links, index, error correction) or they bloat. Wiki plus search beat either alone. This is the same pattern as this wiki. See [Anthropic Engineering](../people/anthropic-engineering.md).

## Building MCP servers
Anthropic's [guide to production MCP](https://claude.com/resources/articles/building-agents-that-reach-production-systems-with-mcp) (2026-04-22) and [Philipp Schmid](../people/philipp-schmid.md) agree: design tools around intent, not API endpoints (for example one `create_issue_from_thread` instead of four primitives). Keep the surface small, flatten arguments, write descriptions and errors as instructions, name tools `service_action_resource`, and paginate. Build remote servers for reach across web, mobile and cloud agents; ship API, CLI and MCP together when possible. For huge APIs use two tools, search and execute-code, as Cloudflare does (about 2,500 endpoints in roughly 1K tokens; see [Cloudflare engineering](../people/cloudflare-engineering.md): sandbox with no network, pre-authorized bindings, keys held by the supervisor, so generated code never sees credentials). Use OAuth with CIMD client registration; elicitation (URL mode) keeps credentials and payments out of the client. Pair servers with skills (bundle in a plugin or ship a skill beside the connector). Related: tool design and code execution above.

## Quality as a process choice
Willison: agents do not force worse code; teams choose that. Use cheap async agents for small refactors and design prototypes so debt is avoided, then review the PRs. Close each project by feeding lessons back into instructions. See [Simon Willison](../people/simon-willison.md) and [Compounding engineering](#compounding-engineering).

## Production as oracle (verification at scale)
Anthropic's [Rust migration of the Messages API](../people/anthropic-engineering.md) shows how to verify a rewrite when tests are weak: shadow live traffic through old and new systems, replay a single model output to both, log only the shape of diffs, compare stage by stage and fingerprint mismatches into work items. Layer a fast local loop, a slower production loop and a memory loop of rules and tests. Matching a verifier is not the same as shippable (an agent hard-coded text to pass), so humans keep the review gate. Extends [verification loops](#verification-loops-and-declarative-goals) and [parallel agents](#parallel-autonomous-agents); the same source notes that when agents merge 10x more code, infrastructure like source control and merge queues must be redesigned for always-online, high-volume clients.

## Agentic retrieval
For agents, retrieval is a tool the agent calls repeatedly, not a fixed pipeline. Persistence compensates for crude tools (grep, find, file reads), so classic retrieval metrics predict end-to-end quality less well; judge with a few end-to-end examples first. Keep existing retrieval as a tool, and add re-rankers, hierarchical summaries or LSP tools where needed. See [Jason Liu](../people/jason-liu.md).

## Loops, harnesses and factories
Addy Osmani separates a loop (one agent iterating), a harness (sandbox, tools, gates) and a factory (many loops plus a review gate). Rule: grant autonomy only as far as verification is cheap, frequent and hard to fake; keep loops short, use separate maker and checker, set measurable stop conditions, and pick lit or dark per loop. Dark factories accumulate comprehension debt (cf. cognitive debt). See [Addy Osmani](../people/addy-osmani.md), [Anthropic C compiler](../people/anthropic-engineering.md).

## Open questions
- Multi-agent vs single agent: Cognition (June 2025, no data) says default to one linear agent; Anthropic reports a multi-agent system beating one agent on breadth-first research. Both agree tightly coupled work (most coding) suits one agent.
- Retrieval for coding agents: Augment's SWE-Bench agent and Cline report grep, find and whole-file reading beating embedding RAG ([Jason Liu](../people/jason-liu.md), anecdotal, one vendor with a stake), while his RAG-improvement posts assume embeddings plus full-text. Likely a split by setting: code and small repos favor agentic exploration; huge codebases, unstructured text and unseen third-party code still favor embeddings, best exposed as an agent tool.
- Subagents: Willison says a root agent can often review its own work and warns against many specialists, while Boris Cherny's workflow uses verification subagents ([Boris Cherny](../people/boris-cherny.md)). Likely depends on remaining context; not settled.
- Agents on novel code: [Karpathy's Oct 2025 interview](../people/andrej-karpathy.md) found coding agents net unhelpful on nanochat, while his 2026 posts treat agentic engineering as the main mode. Probably model progress plus the verifiability point, but not confirmed in his own words.
