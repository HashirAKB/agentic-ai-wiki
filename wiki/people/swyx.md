# swyx (Shawn Wang)

**Who:** Founder of Latent Space and the AI Engineer conference series; popularised "AI Engineer" as a job title.
**Why credible:** Runs the main practitioner podcast and conference for applied AI, and wrote the role definition others cite.
**Ingested:** 2026-11-05 (role post); 2026-12-19 (AI Systems Engineering essay)
**Related:** [Core concepts](../concepts/core-concepts.md), [Chip Huyen](chip-huyen.md)

## Key practices (The Rise of the AI Engineer)
Source: https://www.latent.space/p/ai-engineer
- AI engineering is a subdiscipline of software engineering: applying foundation models (via API or open weights) inside products, rather than training them.
- Rationale: research talent is concentrated in a few labs, and software engineers far outnumber researchers, so an in-between role fills the gap.
- Prompt-first prototyping lets you validate an idea before collecting data for fine-tuning, which reverses the old ML order.
- Code stays central: good products combine ordinary code with LLM calls.
- Core of the job: owning your product's data and evals; shipping user-facing work fast.
- Stack: retrieval, vector search, chaining, agents; Python and JavaScript.
- Entry advice: no PhD needed; learn by using and building with products rather than starting from papers.

## The Case for AI Systems Engineering (Dec 2026)
Source: [latent.space/p/aisys](https://www.latent.space/p/aisys) (adapted from a conference keynote).
- Argues AI engineering talk is too anecdotal; wants engineering-style diagnosis of why AI cannot yet do a given task.
- **Four bounds** (like CPU-bound vs I/O-bound): intelligence, efficiency (time or money, with reliability folded in), context (RAG, memory), throughput (GPUs, rate limits, sandboxes). Trace a misbehaving agent to one bound and use that bound's standard fixes.
- **Theory of Constraints** (Goldratt): identify, exploit, subordinate, elevate, repeat. Most real constraints are policy and process (handoffs, batching, rituals), so fixes are often sociotechnical.
- **Overutilization hurts:** with a capped bottleneck (e.g. human review), more agent output lengthens cycle time (Little's Law); delay grows nonlinearly near full utilization, and LLM variance worsens it (Kingman).
- **Ackoff:** dissolving a problem by redesigning the system beats solving it inside the old one.
- **Meadows' leverage points:** parameters-level tuning (reasoning effort, skills, harness tweaks) is low leverage; information flows and self-organizing systems are higher. Example: identical homes used about 30% less electricity when the meter was in the hallway. Practical version: let agents see their own logs and token efficiency.
- Proposes "AI Systems Engineering" as the counterpart to ML systems engineering.

## Open questions
- The essay is a framework, not measured results; the productivity-gap figures it opens with (e.g. ~0.1% GDP lift estimate) are cited, not verified here.

## Still to ingest
- Latent Space posts and talks on agents; AI Engineer conference keynotes.
