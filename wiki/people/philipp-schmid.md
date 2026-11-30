# Philipp Schmid

**Who:** AI engineer and writer (Google DeepMind developer relations), publishes practical agent and tooling guides on his blog.
**Why credible:** Ships and documents real integrations with worked before/after examples. Caveat: his numbers (tool counts) are rules of thumb, not measured results.
**Ingested:** 2026-11-30 (MCP best practices, 2026-01-21)
**Related:** [Anthropic Engineering](anthropic-engineering.md), [Core concepts](../concepts/core-concepts.md)

## Key practices
Source: https://www.philschmid.de/mcp-best-practices
- **Agents are not developers:** agents pay for the schema in every request, make slow multi-step calls, and hallucinate when given many options. Design the server for them, not as a REST wrapper.
- **Outcomes, not operations:** one `track_order(email)` tool that orchestrates the lookups internally beats three endpoint-mirroring tools.
- **Flatten arguments:** typed primitives and constrained choices instead of a generic `filters` dict, which invites invented keys.
- **Instructions are context:** docstrings say when to use the tool and what comes back; errors are actionable text (for example, suggest searching by email).
- **Curate:** roughly 5-15 tools per server, one server per job, delete unused tools, split by persona (admin vs user).
- **Name for discovery:** `{service}_{action}_{resource}`.
- **Paginate:** a default limit of about 20-50, with `has_more`, `next_offset`, `total_count`.
- **Skills plus MCP:** MCP gives typed, validated access to services; skills teach procedures with progressive disclosure. Use both.

## Open questions
- Tool-count guidance (5-15) is a heuristic; Anthropic's guidance instead stresses fewer, intent-grouped tools and code orchestration for very large APIs.
