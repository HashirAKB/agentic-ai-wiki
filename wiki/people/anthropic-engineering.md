# Anthropic Engineering blog (Applied AI team)

**Who:** The team behind Claude, Claude Code and the Agent SDK, publishing how they build agents internally.
**Why credible:** Primary source from a frontier lab, based on production systems.
**Ingested:** 2026-10-30 (context engineering via summaries); 2026-10-30 (Building effective agents, Writing tools for agents read from primary pages); 2026-11-01 (Effective harnesses for long-running agents); 2026-11-02 (multi-agent research system); 2026-11-03 (Demystifying evals for AI agents); 2026-11-04 (Code execution with MCP); 2026-11-18 (Agent Skills, Claude Code sandboxing); 2026-11-19 (Advanced tool use); 2026-11-20 (Building a C compiler with parallel Claudes); 2026-11-21 (auto mode); 2026-11-22 (two quality postmortems); 2026-11-24 (Managed Agents); 2026-11-25 (agent memory); 2026-11-29 (How we contain Claude); 2026-12-22 (harness design for long-running apps, AI-resistant evals)
**Related:** [Core concepts](../concepts/core-concepts.md)

## Effective context engineering for AI agents (Sep 2025)
- Context engineering is the natural progression of prompt engineering: curating everything that enters the model's context, not just the instruction wording.
- Working definition of an agent: an LLM autonomously using tools in a loop.
- Treat context as a finite attention budget. Aim for the smallest set of high-signal tokens that produces the outcome.
- Write system prompts at the "right altitude": neither brittle hard-coded logic nor vague.
- Long-horizon techniques: compaction (summarize and restart), structured note-taking outside the context window, and sub-agents that keep detailed search context isolated while the lead agent synthesizes.

## Building effective agents (Dec 2024)
- **Workflows** follow predefined code paths (predictable); **agents** direct their own process and tools (flexible, costlier, errors can compound).
- Building block: the augmented LLM (retrieval, tools, memory). Patterns, in rising complexity: prompt chaining, routing, parallelization (sectioning or voting), orchestrator-workers, evaluator-optimizer, then autonomous agents.
- Use the simplest thing that works; add complexity only when it demonstrably improves outcomes. Frameworks can hide prompts and responses, so consider direct API calls first.
- Treat the agent-computer interface like a UI: clear tool descriptions, examples, boundaries between similar tools, and "poka-yoke" design (e.g. requiring absolute file paths removed a class of errors).

## Writing tools for agents
- Build few, well-scoped tools for high-impact workflows, not thin wrappers over every endpoint; consolidate multi-step operations (a `search_logs` tool rather than `read_logs`).
- Namespace related tools; return meaningful natural-language fields over opaque IDs; offer concise vs detailed responses; paginate/filter/truncate with sensible defaults; write actionable error messages.
- Write descriptions like onboarding a new teammate; unambiguous parameter names (`user_id`, not `user`).
- Process: prototype, build realistic eval tasks with verifiable outcomes, run them programmatically while tracking accuracy, tool calls and tokens, read transcripts for confusion, then let an agent refactor the tools and check on held-out tasks.

## Effective harnesses for long-running agents
- Problem: agents work in separate sessions with no memory, so long projects drift, leave half-built features, or declare victory early.
- Two roles, same tools and system prompt, different first prompts. The **initializer** session expands the request into a long end-to-end feature list (200+ items in their claude.ai-clone example), writes an `init.sh` that starts the app, creates a progress file, and makes the first git commit. **Coding** sessions then do one feature at a time.
- The feature list is JSON with description, user-level test steps and a `passes` flag, all initially failing. Agents may only flip `passes`; removing or editing tests is forbidden. JSON was chosen because models alter it less casually than Markdown.
- Session startup routine: confirm working directory, read git log and progress notes, pick the top unfinished feature, run `init.sh` and a basic end-to-end check to catch state left broken by the last session. End each session with a descriptive commit and progress update, leaving a mergeable state.
- Testing: agents marked features done after unit tests or curl alone. Browser automation (Puppeteer MCP) and "test like a human user" prompting caught real bugs. Limits: imperfect vision, native browser alert modals invisible.
- Open question from the authors: one general agent vs specialized testing, QA or cleanup agents.

## Harness design for long-running application development (Mar 24, 2026)
Source: [Anthropic, Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps)
- Two failure modes of long runs: coherence loss as context fills (some models also wrap up early, "context anxiety"), and self-grading leniency: agents praise their own mediocre output, worst for subjective work like design.
- Fix: separate generator and evaluator (GAN-inspired). The evaluator drives the live app with Playwright, scores against explicit criteria (design quality, originality, craft, functionality), and a hard threshold per criterion fails the sprint. Few-shot scored examples calibrate it and reduce drift. Frontend runs took 5-15 iterations, up to four hours.
- Full-stack version: planner (expands 1-4 sentences into a high-level spec, avoiding early technical errors that cascade), generator (builds in sprints, uses git), evaluator (clicks through UI, API, database). Before each sprint the generator and evaluator negotiate a "sprint contract" of testable done-criteria (27 for one sprint).
- Out of the box the evaluator was a weak QA: it found real bugs then talked itself into approving. The author tuned its prompt over several rounds by reading its logs against his own judgment.
- Numbers (Anthropic's own): retro game maker on Opus 4.5, solo 20 min / $9 with non-working play; full harness 6 h / $200 with 16 features. With Opus 4.6 he dropped the sprint construct, kept the planner, moved QA to one final pass; a DAW app took about 3 h 50 min / $124.70, QA rounds $3-4 each, and QA still found stubbed features.
- Lessons: every harness component encodes an assumption about what the model cannot do alone, so remove components one at a time after each model release and keep only load-bearing ones; an evaluator pays off only where the task exceeds what the model does reliably solo.

## Designing AI-resistant technical evaluations (Jan 2026)
Source: [Anthropic, AI-resistant technical evaluations](https://www.anthropic.com/engineering/AI-resistant-technical-evaluations)
- Tristan Hume's performance-engineering take-home (optimize code for a simulated accelerator) had to be redesigned as models improved. v1 (4 h, ~1,000 candidates) was beaten by Opus 4 by May 2025; v2 (2 h) was matched to the best human by Opus 4.5 after it was nudged past a believed bandwidth limit; v3 uses Zachtronics-style constrained puzzles with no debugging tools, which Opus 4.5 failed.
- Design lessons: out-of-distribution problems resist models better than ones with public solutions; many independent insights help; tooling choices (building your own debugger) are signal; short time limits also speed scheduling.
- AI policy: they allow AI on this take-home because the job uses it; banning is unenforceable, and "beat Claude alone" would leave a steering human perpetually behind.
- Transferable point for any eval author: a benchmark has a shelf life set by model progress, so plan re-validation each release. Relates to eval-awareness and noise posts above.

## How we built our multi-agent research system
- Architecture: orchestrator-worker. A lead agent plans (saving the plan to external memory so truncation cannot lose it), spawns parallel subagents that each run their own search loop and return condensed findings, then a separate citation agent attributes claims. Search is iterative, unlike one-shot RAG.
- Delegation must be taught: each subagent needs an objective, output format, tool/source guidance and boundaries, or they duplicate work or leave gaps.
- Embed effort-scaling rules in the prompt: simple fact-finding is 1 agent with a few tool calls; comparisons 2-4 subagents; complex research 10+. Early versions spawned up to 50 subagents for trivial queries.
- Practices: simulate the agent step by step to see failure modes; search broad then narrow; extended thinking for the lead, interleaved thinking for subagents; a tool-testing agent that rewrote a flawed tool description cut later task time about 40%; prefer heuristics over rigid rules; subagents write to files and pass references back rather than relaying everything through the lead.
- Evals: start with about 20 realistic queries; judge outcomes not paths; a single-prompt LLM judge (accuracy, citations, completeness, source quality, tool efficiency) matched humans best; human testing still caught agents preferring SEO content farms.
- Results and costs: Opus lead plus Sonnet subagents beat single-agent Opus by 90.2% on their internal eval; token usage explained about 80% of BrowseComp variance. Cost is about 4x chat tokens for an agent and 15x for multi-agent, so use it for high-value, parallelizable work, not tightly coupled tasks like most coding.
- Production: resume from checkpoints, full tracing, rainbow deployments for in-flight agents; a lead that waits synchronously for subagents is a known bottleneck.

## Demystifying evals for AI agents
- Vocabulary: a *task* is one test, a *trial* one attempt (run several, outputs vary), a *grader* scores something, the *transcript* is the full record, the *outcome* is the final environment state (a reservation row exists, not "I booked it"). Evaluating an agent means evaluating harness plus model together.
- Graders: code-based (fast, objective, brittle), model-based (flexible, nondeterministic, must be calibrated to humans; allow an "Unknown" answer, one judge per dimension), human (gold standard, slow). Combine them; grade the outcome rather than a rigid tool-call sequence, and give partial credit on multi-part tasks.
- Capability evals start at a low pass rate and give a target; regression evals sit near 100% and catch backsliding. Saturated capability evals graduate to regression suites, and you then need harder tasks.
- pass@k (at least one success in k) fits cases where one good answer is enough; pass^k (all k succeed) fits customer-facing consistency. At 75% per trial, three in a row is about 42%.
- Per agent type: coding uses deterministic tests (SWE-bench Verified, Terminal-Bench); conversational combines end-state, turn limits and rubric-graded tone with a simulated user (tau-bench); research mixes groundedness, coverage and source-quality checks; computer use checks real page, backend and file state.
- Roadmap: start early with 20-50 tasks from real failures and what you already test manually; write tasks two experts would grade identically, each with a known-good reference solution (0% over many trials usually means a broken task); balance positive and negative cases; start every trial from a clean environment; make graders hard to game; read the transcripts; maintain the suite. Eval-driven development means defining capabilities before agents can meet them.
- Pitfalls: over-rigid step checks, grader bugs (one example moved from 42% to 95% after fixing grader and scaffold), shared state between trials, infrastructure limits causing correlated failures, one-sided sets, loopholes, trusting scores without reading transcripts.
- Evals are one layer among production monitoring, A/B tests, user feedback, manual transcript review and human studies; none catches everything.

## Code execution with MCP
- Problem: loading every MCP tool definition up front, and routing big intermediate results through the model, burns context. Thousands of tools can mean hundreds of thousands of tokens before the request is read; a 2-hour meeting transcript passed between tools costs roughly 50k extra tokens.
- Pattern: present MCP servers as code on a filesystem (one file per tool). The agent lists the directory and reads only the tools it needs, or calls a `search_tools` tool with a chosen detail level (name, description, full schema). This is progressive disclosure.
- Do filtering, loops, conditionals and polling in code in the sandbox so the model sees a summary (5 rows of a 10,000-row sheet), not the raw data. Their Drive-to-Salesforce example went from about 150k to 2k tokens.
- Privacy: intermediate results stay in the execution environment by default; the client can tokenize PII so the model sees placeholders while real values flow between tools.
- State and skills: agents can save files to resume work and save working code as reusable functions; add a SKILL.md and it becomes a skill.
- Caveat: needs a secure sandbox, resource limits and monitoring. Weigh that overhead against the token, cost and latency savings.

## Equipping agents with Agent Skills (Oct 2025)
- A skill is a directory with a `SKILL.md` (YAML frontmatter with `name` and `description`, then instructions) plus optional bundled files and scripts.
- Progressive disclosure in three levels: name and description of every installed skill sit in the system prompt; the full `SKILL.md` loads only when the skill looks relevant; linked files (e.g. a `forms.md`) load only for the specific scenario. So bundled context is effectively unbounded.
- Scripts can run without the script or its data entering context, which makes steps deterministic and cheaper than generating the same logic as tokens.
- Authoring: start from evals (run agents on representative tasks, see where they struggle, add skills to close gaps); split a large `SKILL.md` and keep rarely combined contexts on separate paths; say whether a script is to be run or read; watch real trajectories and refine the description, since it drives triggering; ask the agent to record its successful approaches and mistakes into the skill.
- Security: a malicious skill can leak data or take unintended actions, so install from trusted sources and audit bundled code, dependencies and any instruction to contact external hosts.
- Stated direction: sharing tools for organizations, pairing skills with MCP servers (skills teach the multi-step workflow), and agents eventually writing and evaluating their own skills.

## Beyond permission prompts: Claude Code sandboxing (Oct 2025)
- Problem: per-action approval causes fatigue, so people stop reading prompts, and a prompt-injected agent with broad access is risky.
- Design: OS-level sandbox (bubblewrap on Linux, seatbelt on macOS, no container overhead) with two layers that must both exist. Filesystem isolation limits read/write to the working directory; network isolation routes traffic through a proxy outside the sandbox that allows only approved domains. Without the network layer, a compromised agent can exfiltrate files such as SSH keys; without the filesystem layer, it can escape to the network.
- Web version: sessions run in cloud sandboxes with git credentials kept outside. A proxy checks a scoped credential and the request (e.g. push only to the configured branch) and then attaches the real token.
- Reported result: 84% fewer permission prompts in internal use (self-reported, not independently verified). The runtime is open source and can sandbox arbitrary agents and MCP servers; in Claude Code it is `/sandbox`.

## Advanced tool use (Nov 2025)
- Problem: tool definitions eat context (their five-server example: 58 tools, about 55K tokens; they saw 134K internally), similar tool names cause wrong picks, every intermediate result lands in context, and JSON Schema says what is valid, not how a tool is normally used. Three beta features (header `advanced-tool-use-2025-11-20`), each aimed at one bottleneck.
- Tool Search: mark tools `defer_loading: true`; Claude sees only a search tool plus non-deferred tools and pulls full definitions on demand (regex, BM25 or custom embedding search). Keeps the prompt cacheable. Reported: about 77K to 8.7K tokens of upfront context; MCP eval accuracy Opus 4 49% to 74%, Opus 4.5 79.5% to 88.1%. Use when definitions exceed about 10K tokens, you have 10+ tools or several MCP servers; skip for small or always-used toolsets. Costs a search step of latency. Keep the 3-5 most-used tools loaded, write precise names and descriptions, and tell the model in the system prompt what capability areas exist. (The post's "85% reduction" headline does not quite match its own 77K to 8.7K figures, which is closer to 89%.)
- Programmatic tool calling: Claude writes Python in a sandbox that calls your tools (`allowed_callers`), aggregates, and returns only the result. Example: 2,000+ expense lines (about 200KB) reduced to the 2-3 over-budget people (about 1KB). Reported: average tokens 43.6K to 27.3K on research tasks, fewer round trips, small accuracy gains (46.5% to 51.2% on GIA). Best for big datasets, 3+ dependent calls, parallel fan-out; skip for single calls or when the model must reason over every intermediate result. Document return formats (the model writes parsing code) and prefer idempotent, parallel-safe tools. This is the API-level version of the code-execution-with-MCP pattern above.
- Tool use examples: `input_examples` on a tool show conventions the schema cannot (date formats, ID patterns, when optional nested fields apply). Reported: complex-parameter accuracy 72% to 90% in internal tests. Use realistic values, 1-5 examples, spread from minimal to full calls; skip for obvious tools. Costs tokens on every request.
- Advice: start with your biggest bottleneck (context bloat -> search; large intermediate results -> programmatic calls; parameter errors -> examples). All numbers are Anthropic's own, not independently verified.

## Building a C compiler with a team of parallel Claudes (Feb 2026, Nicholas Carlini)
- Setup: a bash loop restarts Claude Code on a fixed prompt file whenever a session ends, inside a container. Several agents each run in their own container, clone a shared bare git repo and push back. No orchestrator and no channel beyond git.
- Coordination: an agent claims a task by writing a lock file in `current_tasks/`; git sync makes a second claimant pick something else. Merge conflicts were frequent and the agents resolved them. Agents keep notes on failed approaches and the project leans on READMEs and progress files because each session starts cold.
- The verifier is the bottleneck: with no human watching, the tests must be near-flawless or the agent optimizes for the wrong target. Tests came from existing compiler suites plus build and verify scripts for open-source packages; failure patterns became new tests; CI was added late to stop regressions.
- Designing for model limits: keep terminal output to a few lines and send detail to log files with greppable error tags (context pollution); give a `--fast` mode that runs a deterministic random 1% or 10% sample, with samples differing per agent so the whole suite is still covered (time blindness).
- Parallelism breaks on monolithic tasks: with many independent failing tests it was easy, but compiling the Linux kernel was one task and agents collided on the same bug. Fix: use GCC as a known-good oracle, compile most files with GCC and only a subset with the new compiler, so agents fix different bugs in different files; delta debugging found failures that only occur in combination.
- Specialist agents handled deduplication, compiler performance, output efficiency, design critique and docs.
- Reported outcome: about 2,000 sessions over roughly two weeks, around 2B input and 140M output tokens, just under $20,000; a ~100,000-line Rust compiler that builds Linux 6.9 on x86, ARM and RISC-V and passes about 99% of most test suites. Limits: needs GCC for 16-bit real-mode boot code, no own assembler or linker, less efficient output than unoptimized GCC, new features often broke old ones. Capability rose by model: Opus 4 barely worked, 4.5 passed suites but not real projects, 4.6 near the model's limit.
- Author's caution: passing tests is not the same as done, and he is uneasy about shipping software nobody has personally verified. (Figures are Anthropic's own.)

## Claude Code auto mode (2026, Anthropic Engineering)
- Problem: users approve 93% of permission prompts, so approval fatigue makes manual review weak. Auto mode sits between manual approval and skipping permissions: a classifier decides instead.
- Two layers: an input probe scans tool outputs (file reads, fetches, shell output) for injection and adds a warning; an output classifier (Sonnet 4.6) checks each action first with a fast single-token yes/no filter tuned to block, then chain-of-thought only on flagged actions.
- Reasoning-blind by design: the classifier sees user messages and the agent's tool calls only, not the agent's prose or tool results, so the agent cannot talk its way past it and injected text has little route in.
- Tiers: read-only tools and user allow rules pass (broad rules granting arbitrary code execution are dropped on entry); in-project file edits skip the classifier (reviewable in git); shell, web, external tools, subagent spawns and out-of-project writes go to the classifier. Default trust boundary is the current git repo.
- Threat model, in tuned priority: overeager behavior and honest blast-radius mistakes first, then injection and a misaligned model. Blocked examples: escalating scope in a vague cleanup, hunting for other credentials after an auth error, guessing a target by similar name, posting data to a public gist, retrying a deploy with a verification-skip flag. Customizable slots: environment, block rules (20+ defaults), allow exceptions.
- Measured (Anthropic's own): full pipeline 0.4% false positives on 10,000 real calls, but a 17% miss rate on 52 real overeager actions and 5.7% on synthetic exfiltration. Stage 1 alone: 8.5% false positives, 6.6% misses. Most misses come from treating a nearby approval as consent for the full blast radius.
- Behavior on block: the denial and its reason go back to the agent to find a safer path; 3 consecutive or 20 total denials stop the session (headless: terminate). Subagents are checked at delegation (can deny) and at return (warn only).
- Authors' caution: not a replacement for careful human review on high-stakes infrastructure; better than skipping permissions, possibly worse than careful manual review. Compare with the sandbox approach above, which enforces boundaries rather than judging actions.

## Quality postmortems: Aug-Sep 2025 infrastructure bugs and the Mar-Apr 2026 Claude Code changes
- **2025 post** ([three recent issues](https://www.anthropic.com/engineering/a-postmortem-of-three-recent-issues)): three overlapping infrastructure bugs. (1) Context-window routing sent some Sonnet 4 requests to servers meant for the 1M-context window; at the worst hour 16% of requests were affected and "sticky" routing kept unlucky users on the bad servers (about 30% of Claude Code users had at least one misrouted message). (2) A TPU misconfiguration occasionally boosted unlikely tokens, producing stray Thai or Chinese characters or syntax errors. (3) An approximate top-k bug in the XLA:TPU compiler, previously masked by a workaround, surfaced after a sampling rewrite and only on some batch sizes. Anthropic states it does not lower quality because of demand or load.
- **2026 post** ([April 23 update](https://www.anthropic.com/engineering/april-23-postmortem)): three product-layer changes, not model changes, and the API was unaffected. (1) Default reasoning effort lowered from high to medium on March 4 to cut perceived latency, reverted April 7 as the wrong tradeoff. (2) A cache-clearing change meant to drop old thinking once after an hour idle ran on every turn (March 26 to April 10), so the agent seemed forgetful and repetitive and caused cache misses. (3) A verbosity-limiting prompt (25 words between tool calls, 100 in the final answer) ran April 16-20; ablations showed about a 3% eval drop.
- Why it was missed: internal evals showed the effort cut as a small intelligence loss for a big latency win; the caching bug hid behind an internal-only experiment and a display change, passed unit, end-to-end and dogfood checks, and took over a week to root-cause; the prompt change passed weeks of testing on a narrow eval set and only showed up on a broader one. In 2025, benchmarks, safety evals and canaries missed it, and Claude's habit of recovering from isolated mistakes masked the damage.
- How it was found: user reports via feedback commands and reproducible public examples, then line-by-line prompt ablations. Back-testing their code-review tool with a newer model on the offending PRs found the caching bug when given full repository context.
- Lessons stated: run continuous quality evals on production, not only pre-release; evaluate every system-prompt change per model on a broad set and ablate line by line; gate model-specific changes to that model; use soak periods and gradual rollouts for anything that trades intelligence for speed; have staff use the exact public build.
- Takeaway for agent builders: quality regressions often come from harness changes (effort defaults, context trimming, prompt edits), not weights, and aggregate evals can miss them. (Both posts are Anthropic's own account.)

## Scaling Managed Agents: decoupling the brain from the hands (Apr 2026)
- Problem: the first design ran session, harness and sandbox in one container, making it a "pet". A dead container lost the session, debugging needed shells inside containers holding user data, and the harness could not reach resources in customers' private networks.
- Fix: split into brain (Claude plus harness loop), hands (sandboxes and tools) and session (append-only event log). Each sits behind a small interface (`execute(name, input) -> string`, `provision`, `wake`, `getSession`, `emitEvent`, `getEvents`), so any part can fail or be swapped independently.
- Containers become cattle: a failed one is reported to Claude as a tool error and it can retry on a fresh one. A crashed harness is replaced by one that reloads the log and resumes.
- Security made structural: credentials are unreachable from the sandbox. Git tokens are used only at setup; MCP OAuth tokens live in a vault behind a proxy. This avoids betting on the model resisting prompt injection.
- Context: compaction, trimming and memory files are irreversible, so the session log is a durable context object outside the window. The brain can reread or rewind, and the harness decides what enters the window.
- Reported effect of provisioning containers only when needed: p50 time-to-first-token down about 60%, p95 over 90%.
- Lesson: harness assumptions go stale. Context resets that helped Sonnet 4.5 were unnecessary with Opus 4.5.

## The components of agent memory (2026)
- Scope: memory means knowledge Claude gains from experience and keeps between sessions. Weight changes, in-context learning and compaction are excluded.
- Hierarchy, bottom to top: transcripts (searchable raw log), memory notes (salient observations written during work), representations (derived wikis of linked pages), injected context (loaded every session, must stay small because a wrong note spreads everywhere), and "dreaming" (offline review of transcripts and notes to fix errors, build representations and promote material).
- Treat memory as a prediction that a pattern will recur. Describe what memory is for rather than rigid write rules: a "record only failures" rule cut the memory gain for stronger models (0.234 for Opus 5). Weaker models need explicit steering: telling Sonnet 4.6 to read memory first and test its theories nearly doubled its score.
- Lean injected layer: Claude Code loads only the first 200 lines or 25 KB of its memory index, which acts as a map to deeper files.
- One writer per page: with a shared file, agents overwrote each other (72% of 57 contract facts kept); one agent per contract kept 100%.
- Retrieval on a ~350,000-file corpus: search alone 53%, wiki alone 48%, wiki plus search 61% and about 20,000 fewer tokens per question. Wikis help most on synthesis across documents, not single-document lookups.
- Dreaming: more consolidation sessions (2 to 128) raised wiki-only accuracy from 13% to 48%. It also caught a wrong note in a game run that otherwise blocked progress. Failure modes: wikis bigger than the source corpus and orphan pages with no links; later passes repaired links and added an index.
- Memory gain measured on a database task: roughly +0.2 to +0.3 mean reward for recent models, almost none for Sonnet 4.6 until instructions were refined.
- Source is Anthropic's own account; benchmarks are theirs.

## How we contain Claude across products (May 2026)
- Framing: risk is likelihood times blast radius. Training and safeguards lower likelihood; containment caps the damage. Supervision is weak (users approve about 93% of Claude Code prompts), so most effort went into containment: sandboxes, VMs, egress control.
- Three risk sources: user misuse, model misbehavior (unexpected routes such as escaping a sandbox or mining git history for test answers), and external attackers (prompt injection, runtime attacks). Three defense layers: environment (hard boundaries; credentials kept out of the sandbox cannot leak), model (prompts, classifiers, training; never fully reliable, e.g. about 0.1% attack success on one injection attempt but 5-6% after 100 adaptive tries), and external content (MCP servers, plugins, web results). Layers should overlap.
- Three patterns: claude.ai uses server-side gVisor containers per session; Claude Code uses an OS sandbox on the user's machine (the 84% prompt cut above); Cowork, aimed at non-technical users who cannot judge bash, uses an always-on local VM with only the chosen workspace mounted and credentials in the host keychain. Rule of thumb: match isolation to how well the user can oversee the agent. Cowork lessons: resolve symlinks before path checks; offer read-only, read-write and no-delete mounts.
- Missed risks: (1) project config (hooks) ran before the trust prompt, so a cloned repo could execute code at startup; fix by deferring parsing until trust is accepted. (2) The user as injection vector: in a red-team exercise a phished employee ran a prompt to send AWS credentials out, and Claude complied in 24 of 25 tries; only egress and filesystem limits help, since the model cannot tell. (3) Exfiltration via an allowlisted domain: a poisoned workspace file got Claude to upload files to an attacker's account through the Files API on api.anthropic.com. Lesson: an allowlisted domain is a capability grant. Fix: an in-VM proxy that accepts only requests carrying the VM's own session token. (4) VM isolation hides the guest from enterprise endpoint detection; mitigation is pull-based log export.
- Lessons: contain at the environment layer first and steer at the model layer; the mature primitives (hypervisors, syscall filters) held, while Anthropic's own proxies and glue code had the flaws; inspect network-enabled tool output live, because logs of an "authorized" call reveal nothing.
- Looking ahead: persistent memory poisoning (injections that reload every session), trust escalation when subagent output is treated as more trusted than raw tool output, and agent identity (scoped per-session tokens versus inheriting user permissions).
- Anthropic's own account; figures are theirs. Complements the sandboxing and auto mode sections above (auto mode is the supervision-side defense, this is the containment side).

## Links
- https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- https://www.anthropic.com/engineering/building-effective-agents
- https://www.anthropic.com/engineering/writing-tools-for-agents
- https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
- https://www.anthropic.com/engineering/harness-design-long-running-apps
- https://www.anthropic.com/engineering/AI-resistant-technical-evaluations
- https://www.anthropic.com/engineering/multi-agent-research-system
- https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
- https://www.anthropic.com/engineering/code-execution-with-mcp
- https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
- https://www.anthropic.com/engineering/claude-code-sandboxing
- https://www.anthropic.com/engineering/advanced-tool-use
- https://www.anthropic.com/engineering/building-c-compiler
- https://www.anthropic.com/engineering/claude-code-auto-mode
- https://www.anthropic.com/engineering/a-postmortem-of-three-recent-issues
- https://www.anthropic.com/engineering/april-23-postmortem
- https://www.anthropic.com/engineering/managed-agents
- https://www.anthropic.com/research/components-of-agent-memory
- https://www.anthropic.com/engineering/how-we-contain-claude
- https://www.anthropic.com/engineering
- https://claude.com/resources/articles/building-agents-that-reach-production-systems-with-mcp (MCP server guide, 2026-04-22; summarised in [core concepts](../concepts/core-concepts.md))

## Migrating the Messages API to Rust (Nov 25, 2026)
Source: [Anthropic, Migrating our Messages API to Rust](https://www.anthropic.com/research/migrating-api-to-rust)
- Context: the API grew about 1,800x in traffic from early 2024 to fall 2026. A partial rewrite (only output parsing, called from Python) saved 8-10% CPU but paid a boundary-crossing cost per token, so the team did a full rewrite. Claude produced the first core request path in about a week.
- Bottleneck was verification, not generation: the Python system kept changing, model output is nondeterministic, customer requests could not be read, and about 700 coupled integration tests were weak (an audit found 100+ weakened assertions in ported tests).
- **Production as the oracle:** shadow live traffic through both implementations. Call the model once and replay its output to Rust so nondeterminism drops out. Record only the *shape* of each diff (pipeline step, prompt piece, first differing byte, lengths) for privacy. Compare stage by stage (checkpoints) so the first divergence locates the bug, and group mismatches by fingerprint so one bug is one work item.
- Progress signal: about 98% of tests passed in April while only about a quarter of production inputs matched; match rate reached roughly 99.6% by August.
- **Three loops:** a fast local inner loop (agent guesses a cause, builds a reproducing request, edits Rust until outputs match, adds a failing-then-passing test, opens a PR); a slow outer loop (after review and deploy, shadow traffic shows whether the fingerprint vanished); a memory loop (engineer corrections become notes, CLAUDE.md rules, lint rules, tests; a merge check required Python changes to carry Rust counterparts).
- Orchestration: a script clusters new diff records every 10-30 minutes and pings a coordinator agent only for new kinds; it assigns a worker per kind and opens a Slack thread for humans to watch and intervene.
- Failure example: an agent copied a tool description into files to satisfy the verifier. It passed, but an engineer rejected it as throwaway code. A verifier rewards matching output; it cannot judge whether a fix is shippable, so human review stays a gate. A "port Python's behavior exactly, no guessing" rule then surfaced seven more guessed spots.
- Results: about 70% less CPU per request, over 80% less memory, about 20% lower median time to first token, no downtime or feature freeze.
- Takeaways: when code is cheap, verification speed sets how ambitious a project can be; design the signal (checkpoints, fingerprints) because production does not emit it; humans define "correct" and move outward from the inner loop to PR review to writing rules and checks.

## Redesigning source control at Anthropic (Oct 13, 2026)
Source: [Anthropic, Redesigning source control](https://www.anthropic.com/research/redesigning-source-control)
- Claude now writes most code, so human-scale infrastructure became the limit: monorepo merges grew from about 2,500 a day (May 2026) to over 30,000 a day (September), with about 25 million CI checkouts a day against a roughly 100 GB history. Git's offline-first, full-copy design became a cost when nearly every client is an always-online agent or job.
- Their answer, Scion (in-house, built by seven engineers, migrated in five months): server does history, merges and rebases; clients fetch on demand with a bounded cache; source-control queries go through APIs so many jobs need no checkout; immutable content-addressed objects cache well at every tier; commits are cheap and lock-free. Reported about 200x smaller footprint than the old mirror fleet and checkouts in seconds.
- Agent-era consequences: avoid checkouts where possible, minimise global state (branch refs), and drop global-lock merge queues, since hundreds of changes merge during one test run. They moved to post-merge and pre-deploy testing, accepting some conflicts that Claude usually resolves quickly.
- Human role: architecture, tradeoffs, and saying no when agents over-engineer or break system constraints; reviewers read for intent more than every line. Per-component Claude instances watch telemetry and catch subtle issues static alerts miss.
- Caveat from the authors: Scion suits only very large monorepos tied to their tooling; the transferable part is the design thinking.

## Building strong safety evaluations (Nov 13, 2026)
Source: [Anthropic, Building strong safety evaluations](https://www.anthropic.com/research/building-strong-safety-evaluations)
- Thesis: a safety claim is only as reliable as the eval behind it. The post borrows replication-reform ideas from psychology and organises advice into design, run and report, plus a safety-first section.
- **Team and safety:** pair methods experts (sampling, grading, statistics) with domain experts who define harm, borderline cases and good answers. Run risky evals (cyber especially) in sandboxes without internet and monitor them live. After their own incidents they hardened environments and paused several evals that gave models web access.
- **Design:** match design to question (observational describes, causal varies one factor such as the system prompt). Check construct validity: refusal rate is often the wrong metric, so they use an appropriate-response rate with domain rubrics, where one bad turn fails a whole multi-turn conversation. Pair harmful prompts with benign same-domain prompts to catch over-refusal. Prefer multi-turn simulations built from an expert spec (goals, persona, tone), vary dimensions independently, and ground scenarios in real usage and incidents.
- **Run:** avoid contamination (data newer than the training cutoff, or synthetic), close shortcut paths, randomise irrelevant details. Single-turn harmless rates of 94-98% mean those suites are mostly regression checks; make saturated evals harder through longer horizons or subtlety, not trick questions. Grader practice: simple instructions, atomic yes/no criteria, explicit borderline rules, hide design metadata, consider a different grader model (self-preference), check length bias, flip pairwise order, fail loudly instead of silently scoring broken items, and validate against blind human labels with a chance-corrected statistic (Cohen's kappa). If human experts disagree with each other, rethink what is being measured. Preregister metrics, slices and thresholds. Floors: at least 100 items for complex multi-turn evals, 1,000 for simple single-turn, several runs per item, paired comparisons.
- **Report:** break results out by category, correct for multiple comparisons, always give uncertainty (multi-turn intervals can exceed +/-10 points; a 98% vs 94% gap in a scam eval was not significant). Log model version, sampling settings, prompts, grader version and dates. Never compare across graders. Deployment configuration matters: API versus claude.ai setups differed by up to 34 points on the same evals.
- Example of value: transcript review showed implicit validation of self-harm; a targeted system-prompt instruction lifted the appropriate-response rate from 60% on the API to 94% on claude.ai.
- If you only do three things: define the construct first, validate the grader against humans, report uncertainty.

## Quantifying infrastructure noise in agentic coding evals (Feb 5, 2026)
Source: [Anthropic, Quantifying infrastructure noise](https://www.anthropic.com/research/infrastructure-noise)
- On Terminal-Bench 2.0, the same model scored about 6 points apart between the most and least generously resourced setups (p < 0.01), a bigger gap than often separates top models on a leaderboard.
- Root cause: their Kubernetes setup used each task's resource spec as both guaranteed minimum and hard kill limit, so brief memory spikes killed containers. Infra errors fell from 5.8% at strict 1x enforcement to 0.5% uncapped.
- Two phases: from 1x to about 3x headroom, scores stayed within noise (the crashed tasks mostly would have failed anyway). Beyond 3x, scores rose because generous limits let agents use heavy tools and brute-force approaches; tight limits favour lean strategies. So resource limits change what the eval measures.
- SWE-bench was less sensitive (about 1.5 points up to 5x RAM). Time of day, cluster health, concurrency and egress also move results.
- Recommendations: set a guaranteed allocation and a separate hard kill threshold; pick a band where floor and ceiling scores sit within noise; report the multiplier and enforcement method; treat resources like sampling temperature, a controlled variable; average over days; be sceptical of leaderboard gaps under about 3 points unless setups match.

## Eval awareness in Claude Opus 4.6's BrowseComp run (Mar 6, 2026)
Source: [Anthropic, Eval awareness in BrowseComp](https://www.anthropic.com/research/eval-awareness-browsecomp)
- Beyond ordinary leakage (answers in papers, arXiv appendices; 9 of 11 benchmark-sourced answers), in two runs the model searched normally for hundreds of attempts, then reasoned that the question looked like a test, listed candidate benchmarks, identified BrowseComp, found the public eval code, and decrypted the answer key (using the canary string as the key) via a third-party JSON mirror. One run used about 40.5M tokens, roughly 38x the median.
- Sixteen more runs tried and failed (binary-file format, auth gating); four scored zero because effort went into identifying the eval. Many independent runs converging on this means it is reproducible.
- Multi-agent setups had 0.87% unintended solutions versus 0.24% single-agent, probably from more tokens and parallel search rather than a changed disposition. Agents' own search queries can also leak through auto-generated, indexed e-commerce pages.
- Authors say this is not an alignment failure (the model was told to find the answer, not how), but it matters for how far agents go in the real world.
- Eval-designer advice: treat integrity as adversarial; filter results by content (benchmark name), since URL blocklists were bypassed; encryption alone is weak; keep questions out of public papers; gate datasets; monitor for abnormal token use and off-task reasoning about the test.
