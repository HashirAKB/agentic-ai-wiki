# Jason Liu

**Who:** Independent consultant on RAG and LLM applications, creator of the Instructor library (structured outputs), teaches a course on systematically improving RAG. His current employer is reported inconsistently across sources, so it is not recorded here.
**Why credible:** Ships a widely used open-source library and consults for production AI teams; writes from that practice at [jxnl.co](https://jxnl.co/writing/).
**Ingested:** 2026-11-09 (two posts); 2026-12-11 (two coding-agent series posts)
**Related:** [Core concepts](../concepts/core-concepts.md), [Hamel Husain](hamel-husain.md), [Eugene Yan](eugene-yan.md), [Chip Huyen](chip-huyen.md)

## Key practices
### Systematically improving RAG
Source: https://jxnl.co/writing/2024/05/22/systematically-improving-your-rag/
- Start with synthetic data: generate the questions each chunk should answer and check retrieval finds that chunk. This gives a baseline before any user traffic and shows which retrieval changes help.
- Measure each change on recall and latency together; how much latency is acceptable depends on the stakes.
- Segment real queries by topic and by capability (tables, comparisons, deadlines), with domain experts naming the clusters. Prioritize clusters by volume times dissatisfaction, and watch for traffic shifts (his example: one query type jumping from 2% to 80% after onboarding a client).
- Make feedback questions specific ("did we answer the question correctly?") instead of vague thumbs, then fold the answers into the eval set and re-cluster regularly.
- Extract metadata (dates, owners) and use hybrid full-text plus vector search; text similarity alone cannot answer "latest" style questions.

### Only six RAG evals
Source: https://jxnl.co/writing/2025/05/19/there-are-only-6-rag-evals/
- A RAG system is question, context, answer. Judging each ordered pair gives six checks: context relevance, faithfulness (answer vs context), answer relevance, context support coverage, question answerability, self-containment.
- Tier them: cheap non-LLM retrieval metrics (precision, recall, MRR) daily; the first three LLM-judged checks as the core; the rest for monthly or release reviews.
- Use the failing pair to diagnose: wrong answer points to faithfulness, off-topic to answer relevance, missing facts to context relevance or support.
- Weight by domain: medical leans on faithfulness, support on answer relevance, docs on answerability.

### Agentic retrieval for coding agents (grep vs embeddings)
Sources: [Why Grep Beat Embeddings in Our SWE-Bench Agent](https://jxnl.co/writing/2025/09/11/why-grep-beat-embeddings-in-our-swe-bench-agent-lessons-from-augment/) (talk by Colin Flaherty, ex-Augment), [Why I Stopped Using RAG for Coding Agents](https://jxnl.co/writing/2025/09/11/why-i-stopped-using-rag-for-coding-agents-and-you-should-too/) (discussion with Nik Pash of Cline). Both are Liu's write-ups of other people's talks.
- Flaherty's SWE-Bench agent used mostly grep and find; the agent's persistence (many refined searches) made up for the plain tools, so embeddings were not the bottleneck. No scores are given in the write-up.
- Do not throw away existing retrieval: expose it to the agent as a tool. Embeddings still earn their place for very large codebases, unstructured text (chat, docs), third-party code the model has not seen, and non-text media.
- Evaluate vibe-first: 5-10 end-to-end examples before metrics. A better embedding model may not improve end-to-end results because the agent retries anyway, so classic retrieval metrics matter less for agentic systems.
- Ways to improve agentic retrieval: re-rankers, domain-specific embedding models, prompt-tuned tool schemas, hierarchical file/directory summaries, LSP tools, and async LLM-written "dossiers" per item.
- Pash (Cline) argues for direct exploration: read folders and whole files, follow imports, so reasoning keeps a coherent thread instead of disconnected snippets. He also cites index upkeep, distraction and security as RAG costs, prefers one agent over multi-agent setups, uses summaries and task handoffs for long work, and wants memory updates under user control.
- Liu frames this as a "bitter lesson" for app builders: as models improve, remove scaffolding.

### No multi-agents (session with Walden Yan)
Source: [Why Cognition does not use multi-agent systems](https://jxnl.co/writing/2025/09/11/why-cognition-does-not-use-multi-agent-systems/) (Liu's write-up of a talk by Cognition's co-founder; details in [Walden Yan](walden-yan.md)).
- Splitting work is a telephone game: sub-agents see only what was passed down. Even with full history, parallel agents cannot coordinate and make conflicting implicit decisions (style, APIs, duplicate code).
- Linear pipelines avoid conflicts but overflow context on long tasks; compression needs careful engineering (Cognition trained a model for it).
- Read-only subagents (Claude Code, OpenCode) are the safe pattern; edit-apply splits (Cursor, Windsurf style) are fragile when instructions lack precision.
- Collaboration needs agents to model what others know, which current LLMs do poorly; expected to improve as single agents improve.
- Useful agent skills: knowing when to escalate, reporting confidence, concise communication. Plans reduce repeated recompression. Design for caching, tag code modules for evals, prefer general tools like a shell.
- Review: send screenshots of visual changes so reviewers judge relevance before reading code.

## Open questions
- Evidence for "grep beats embeddings" is anecdotal and tied to code and SWE-Bench (which Flaherty calls somewhat artificial, with small repos). Cline is a vendor competing with RAG-based tools, and Pash concedes RAG can cut token cost. Treat it as strong for code agents, not a universal result for RAG.
- Pash's single-agent stance overlaps with the subagent disagreement in core concepts (see [Walden Yan](walden-yan.md) vs Anthropic's multi-agent research system).

## Still to ingest
- RAG series index, "AI from the trenches", Instructor docs, career advice.
