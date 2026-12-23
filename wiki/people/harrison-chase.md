# Harrison Chase / LangChain team

**Who:** Co-founder and CEO of LangChain (LangChain, LangGraph, LangSmith). The source ingested here is published under "LangChain Team", not under his name, so claims are attributed to the team.
**Why credible:** Builds widely used agent frameworks and observability tooling, and the post synthesizes work from Anthropic, Cognition, Windsurf and Karpathy with concrete implementations. Caveat: the post is also a vendor's guide (it recommends LangSmith/LangGraph).
**Ingested:** 2026-11-07 (Context Engineering for Agents, 2025-07-02); 2026-12-23 (Continual learning for AI agents, 2026-04-05, by Chase himself; Sequoia podcast on long-horizon agents)
**Related:** [Core concepts](../concepts/core-concepts.md), [Anthropic Engineering](anthropic-engineering.md), [Andrej Karpathy](andrej-karpathy.md), [Simon Willison](simon-willison.md), [Hamel Husain](hamel-husain.md)

## Key practices (Context Engineering for Agents)
Source: https://www.langchain.com/blog/context-engineering-for-agents
- **Framing:** borrows Karpathy's analogy of LLM as CPU and context window as RAM. Context covers instructions, knowledge and tool feedback. Long agent runs grow tokens quickly, raising cost, latency and error rates.
- **Failure modes** (citing Drew Breunig): poisoning (a hallucination enters context), distraction, confusion (superfluous context), clash (conflicting context).
- **Write:** persist information outside the window. Scratchpads (file or state field) within a task, memories across sessions. Example: Anthropic's researcher saves its plan so truncation cannot lose it.
- **Select:** pull in only what is relevant: scratchpad reads, memories (few-shot, instructions, facts), tool selection by retrieval over tool descriptions, knowledge retrieval. Simple setups load fixed files (CLAUDE.md, rules files); bigger ones need embeddings or graphs. Risk: wrongly surfaced memories (Willison's location-in-image example). Windsurf notes embedding search degrades on large codebases, so combine AST chunking, grep, graphs and re-ranking.
- **Compress:** summarization (Claude Code auto-compact near 95% capacity, summaries of heavy tool output or at agent handoffs) and trimming (drop old messages by heuristic).
- **Isolate:** sub-agents with their own windows (Anthropic reports better results than a single agent but up to 15x the tokens of chat), sandboxed code execution that returns only selected results, and state schemas exposing only some fields to the model.
- **Process:** trace and track token usage first, then build a simple test of whether a context change helps, then iterate.

## Open questions
- Isolate (multi-agent) vs one agent with good compaction: the post leans on Anthropic's multi-agent gains, while [Willison](simon-willison.md) cautions against many specialists. Cognition (cited) stresses context sharing across agents. Unresolved; token cost is the tradeoff.
- Terminology: Anthropic frames the same ideas as an attention budget; the write/select/compress/isolate split is the team's own taxonomy.

## Key practices (Continual learning for AI agents, Chase, April 2026)
Source: https://www.langchain.com/blog/continual-learning-for-ai-agents
- **Three layers where an agent can learn:** model (weights; SFT/RL; catastrophic forgetting still open), harness (code plus always-on instructions and tools, shared by all instances), context (instructions, skills, tools outside the harness; what people call memory).
- **Context learning has scopes:** agent-level, tenant-level (per user, team or org), or both. Updates happen offline (a background job mines recent traces, "dreaming") or on the hot path (agent edits memory mid-task, on its own or when asked).
- **Everything depends on traces:** full records of what the agent did feed model training, harness improvement (a coding agent reads traces and proposes harness changes; LangChain used this to improve Deep Agents on Terminal Bench) and context updates.
- **Practical reading:** decide which layer you are improving first; capture traces first; context is the cheapest starting point, but the harness must support memory.

## Key practices (Sequoia podcast, long-horizon agents)
Source: https://sequoiacap.com/podcast/context-engineering-our-way-to-long-horizon-agents-langchains-harrison-chase
- Long-horizon agents work now mainly because of better models and harnesses; best-fit tasks yield a first draft for human review (PRs, incident investigation, research reports, escalated support).
- **Framework vs harness:** a framework is unopinionated abstractions; a harness is batteries-included (planning tool, compaction, filesystem tools, long prompts) and should be tuned to a model family. He expects few teams to build their own.
- **Traces replace code as the debugging artifact:** behavior lives partly in the model, so you inspect what was in context at each step. Testing shifts to online evaluation plus offline tests built from traces, with human annotation and judges calibrated to human labels.
- **Filesystems:** strongly favoured for offloading big tool results and saving summarized history. Sub-agents return only a final message, so prompt the main agent to ask for complete output.
- **Outlook (his opinion):** memory may be a moat; async management of many agents; less bullish on browser use than code execution.

## Open questions (added)
- Chase treats harness changes learned from traces as an agent-level improvement; [Lilian Weng](lilian-weng.md) covers the same loop with reward-hacking risks. Guardrails for self-edited memory or harness are not detailed in either source.
- Vendor caveat: the traces advice leans on LangSmith tooling.

## Still to ingest
- Deep Agents docs, Meta-Harness paper, later posts on harness engineering; LangGraph docs; (Drew Breunig and Cognition are now ingested: see [Drew Breunig](drew-breunig.md), [Walden Yan](walden-yan.md).)
