# Chip Huyen

**Who:** ML/AI engineer, author of *AI Engineering* (O'Reilly) and *Designing Machine Learning Systems*.
**Why credible:** Long record building ML platforms and teaching production ML; writes from primary experience.
**Ingested:** 2026-11-05 (agents post); 2026-12-17 (pitfalls post, GenAI platform post)
**Related:** [Core concepts](../concepts/core-concepts.md), [swyx](swyx.md), [Anthropic Engineering](anthropic-engineering.md)

## Key practices (Agents post)
Source: https://huyenchip.com/2025/01/07/agents.html
- An agent is defined by its environment and the actions it can take; the model is the planner that decides steps and when to stop.
- Three tool types: knowledge augmentation (retrieval, search, APIs), capability extension (calculator, code interpreter, other models), and write actions (email, transfers) which need the strongest safeguards.
- Separate plan generation from execution, so plans can be validated by heuristics, an AI judge or a human before running. Plans can be sequential, parallel, conditional or looping.
- Reflect at several points: after the request, the plan, each step and completion. ReAct and Reflexion help but cost latency and tokens.
- Failure modes: invalid tools or parameters, plans that miss constraints, falsely declaring success, wrong tool outputs, too many steps or cost.
- Evaluating agents: build tasks with tool inventories, sample several plans per task, measure the validity rate and attempts needed, test tools independently, log every call, run ablations, and compare efficiency with a human baseline.

## Key practices (Common pitfalls in generative AI development)
Source: https://huyenchip.com/2025/01/16/ai-engineering-pitfalls.html
- Check whether generative AI is needed at all; a greedy schedule or linear programming can beat it.
- A rejected feature is often a product problem, not a model problem (e.g. a blank chat box with no suggested questions). Models are shared, so product design differentiates.
- Start simple: direct API calls, keyword retrieval and prompting before agent frameworks, vector DBs, finetuning or semantic caching. Heavy abstractions hide details and can change behavior on update.
- Demos mislead: the first chunk of quality is fast, the last (hallucinations, reliability, compliance, safety) is slow. Plan milestones accordingly.
- Keep humans in evaluation: review a sample of outputs regularly (she cites 30 to 1,000 a day at strong teams) to validate AI judges and spot drift. Annotation guidelines also improve prompts and become finetuning data.
- Do not crowdsource use cases from staff; pick them by strategy and return on investment.

## Key practices (Building a generative AI platform)
Source: https://huyenchip.com/2024/07/25/genai-platform.html
- Platform components: context enhancement (RAG, text-to-SQL, web search, query rewriting), input/output guardrails, model router and gateway, caching (prompt, exact, semantic), complex logic and write actions, observability, orchestration.
- Add components only when a real need appears; evaluate at every stage.
- Begin with term-based retrieval before embeddings. Treat semantic caching cautiously (extra failure points, needs high hit rates).
- Require human approval for risky write actions such as database changes.
- Build without an orchestration framework first; build observability in from the start with step-level traces.
- Run independent steps (routing, PII removal) in parallel when latency matters.

## Open questions
- Whether LLMs truly plan (backtracking, outcome prediction) is debated; she treats them as useful components inside a larger planner.

## Still to ingest
- *AI Engineering* book themes (book itself not read), her evaluation and RAG posts.
