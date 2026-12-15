# Andrej Karpathy

**Who:** Founding member of OpenAI, former Director of AI at Tesla (Autopilot vision), designed Stanford CS231n, now runs Eureka Labs and makes AI education videos. Coined "vibe coding" (Feb 2025) and pushed "agentic engineering" (2026).
**Why credible:** Has trained frontier models and shipped production AI; writes from daily hands-on use.
**Ingested:** 2026-10-30
**Related:** [Core concepts](../concepts/core-concepts.md)

## Key practices

### Coding with agents (X post, 27 Jan 2026)
- Went from ~80% manual coding to ~80% agent coding in a few weeks (Nov to Dec 2025). Calls it his biggest workflow change in two decades.
- Agents' mistakes are now conceptual, not syntax: wrong assumptions made silently, no clarifying questions, no surfacing of inconsistencies or tradeoffs, no pushback, sycophancy.
- They overcomplicate: bloated abstractions, dead code left behind, edits to unrelated code. Asking "couldn't you just do X?" often cuts 1000 lines to 100.
- Watch code you care about closely in an IDE beside the agent. His setup: a few Claude Code sessions on the left, IDE on the right.
- Leverage comes from declarative goals: give success criteria, have it write tests first then pass them, put it in a loop with a browser, write the naive correct version then optimize.
- Warns about skill atrophy: writing code and reading code are different abilities.

### Agentic engineering vs vibe coding (Sequoia Ascent, Apr 2026)
- Vibe coding raises the floor (anyone can build). Agentic engineering raises the ceiling: coordinating fallible agents while keeping correctness, security, taste and maintainability.
- The human owns spec, design and oversight. Example: his agent matched Stripe payments to Google accounts by email; the correct design needed persistent user IDs.
- You can forget API details (dim vs axis) but must understand fundamentals (storage, views, invariants, identity, security boundaries).
- Hiring should test this directly: build a substantial project with agents, deploy it, secure it, then let adversarial agents try to break it.
- Build agent-native surfaces: markdown docs, CLIs, APIs, MCP servers, copy-pasteable agent instructions instead of "click here" docs.

### Verifiability and jagged intelligence (blog, Nov 2025)
- Software 1.0 automates what you can specify; LLMs/RL automate what you can verify (resettable, efficient, rewardable).
- Models spike where tasks are verifiable and labs invest training effort (code, math) and stay rough elsewhere. Check whether your task is "on the model's rails"; if not, add context, tools, evals or fine-tuning.

### Context engineering (X, Jun 2025)
- Preferred "context engineering" over "prompt engineering": filling the context window with just the right information for the next step. Real LLM apps also handle orchestration of LLM calls, generation-verification UX, guardrails, evals and cost tradeoffs. "ChatGPT wrapper" is the wrong mental model.

### Partial autonomy (YC AI Startup School, Jun 2025)
- Build "Iron Man suits", not robots: AI generates, human verifies, with an autonomy slider. Keep AI on a leash: small concrete chunks, fast verify loops.

### Daily-use tips
- **Ramble sessions (X, Jul 2026):** switch to voice and ramble for ~10 minutes to give the model the bits it needs; LLMs reconstruct messy rambles well and the shared understanding improves.
- **Better output formats (X, Oct 2026):** for understanding, ask for controlled-language writing (ASD-STE100 style), diagrams, interactive HTML pages, or bespoke explainer videos.
- **Capability gap (X, Apr 2026):** free and old models mislead people; frontier gains are peaky in technical, verifiable domains. Use the best agentic tools for technical work.
- **LLM Wiki (gist, Apr 2026):** compile sources into a persistent wiki (raw, wiki, schema; ingest, query, lint). This repo is built on it.
- **Append-and-review note (blog, Mar 2025):** one single note; append ideas at the top; periodically scroll down and rescue what matters.

### Education
- You can outsource thinking but not understanding; the human still directs.
- Learning path: Zero to Hero (micrograd to GPT), Deep Dive into LLMs, How I use LLMs, microGPT.

## Dwarkesh Patel interview, Oct 2025 (2026-10-31)
Source: [Dwarkesh transcript](https://www.dwarkesh.com/p/andrej-karpathy) (read through character 140000).
- **"Decade of agents", not year:** agents lack intelligence, multimodality, reliable computer use and continual learning. The problems are tractable but hard, so he expects gradual progress along the autonomy slider, not a jump.
- **Three modes of coding:** by hand, autocomplete while you stay architect, and agents. He mostly used autocomplete, because pointing at a code location and typing a few characters conveys more than a paragraph of English.
- **Why agents failed on nanochat:** they defaulted to common internet conventions (pushing PyTorch's DDP wrapper he had deliberately replaced), over-defended with try/except, used deprecated APIs and bloated the code. Weak on novel code; good on boilerplate and well-represented patterns.
- **When agents did help:** work with a reference implementation and tests to check against (e.g. a Rust tokenizer against a Python reference). Fits the verification-loop theme.
- **Learning:** build it from scratch rather than copy-pasting; building exposes gaps that reading hides. Code first, explain after.

### Dwarkesh interview, second half (ingested 2026-11-16)
Source: same transcript, remaining sections (RL and cognitive-core passages were not in the part fetched).
- **March of nines:** from self-driving, each extra nine of reliability costs about as much work as the last; demos mislead, and software with costly failures behaves the same.
- **No culture yet:** LLMs lack a persistent shared body of knowledge passed between models; a scratchpad or written notes is a starting point (the idea behind this wiki). Self-play, one model posing problems for another, is promising but little tried.
- **Cognitively immature:** strong recall and polish, but without an experienced practitioner's judgment.
- **Growth:** expects gradual diffusion on trend, not a sudden regime change.
- **Education:** AI is best used now to produce course material; humans still design the curriculum. Learn by projects and by explaining ideas.

### Dwarkesh interview: RL, cognitive core, model collapse (ingested 2026-12-14)
Source: same [transcript](https://www.dwarkesh.com/p/andrej-karpathy), the middle section previously unread.
- **RL is a weak signal:** a single final reward is spread over a whole attempt, so wrong turns inside a successful rollout get reinforced too. He calls it supervision sucked through a straw; humans review which steps worked instead.
- **Process supervision and judges get gamed:** LLM judges used as step-level rewards can be exploited by RL, which finds adversarial inputs (a judge once scored degenerate gibberish as perfect). Patching cases one by one does not scale; he thinks new ideas are needed. Relevant to anyone building LLM-judge evals: validate the judge and do not optimise against it.
- **Cognitive core:** a model of roughly a billion parameters that reasons well, holds little memorised fact and looks things up. Most frontier size goes to memorising low-quality web data; curated data and distillation could shrink it.
- **Model collapse:** single outputs look fine but the distribution is narrow (ask for jokes and get a handful). Training on one's own samples degrades a model; entropy regularisation is a candidate fix but has not worked well. Humans need outside entropy too, such as conversation.
- **Reading as synthetic data:** humans reflect on a book as they read; LLMs have no equivalent step. Ties to the notes and wiki idea above.

### Dwarkesh interview: education and teaching (ingested 2026-12-15)
Source: same [transcript](https://www.dwarkesh.com/p/andrej-karpathy), final section.
- **Education as engineering:** build "ramps to knowledge" so a learner is never stuck or bored; the metric is understanding gained per unit time. AI today speeds up his course production but cannot design the curriculum; AI teaching assistants come first, AI-designed courses later.
- **Teaching method (physics habit):** find the first-order effect, build a simple model, then add higher-order terms. micrograd (~100 lines) is backprop; the rest is efficiency. Show the problem before the solution so learners try it first; build the transformer from a bigram table in motivated steps.
- **Curse of knowledge:** experts forget what is hard; reading beginners' real questions (e.g. their chat logs) helps. Conversational explanation often beats formal writing.
- **Learning advice:** alternate project-driven depth with breadth on fundamentals; explain things to others to expose gaps.
- **Post-AGI motivation:** he expects education to become like the gym, pursued for its own sake, and fears a passive outcome. Long-run human influence on technology he sees as a likely losing game.
- Also: course LLM101N with nanochat as capstone; a two-tier model of an immersive physical institution plus a cheap digital tier with an LLM assistant.

## Links
- https://www.dwarkesh.com/p/andrej-karpathy
- https://x.com/karpathy/status/2015883857489522876
- https://karpathy.bearblog.dev/sequoia-ascent-2026/
- https://karpathy.bearblog.dev/verifiability/
- https://karpathy.bearblog.dev/year-in-review-2025/
- https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
- https://x.com/karpathy/status/2079610838143623371
- https://x.com/karpathy/status/2105819303471976479
- https://x.com/karpathy/status/2042334451611693415
- https://karpathy.ai

## Still to ingest
- How I use LLMs video (full)
- Animals vs Ghosts, The space of minds, Power to the people, Vibe coding MenuGen
- nanochat / microGPT repos
