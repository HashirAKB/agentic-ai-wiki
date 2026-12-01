# Cloudflare engineering (Kenton Varda, Sunil Pai, Matt Carey)

**Who:** Cloudflare Workers and Agents engineers. Varda created Cloudflare Workers and Cap'n Proto; Pai works on the Agents SDK; Carey wrote the MCP server post.
**Why credible:** They ship the platform and the server they describe, with a measured token figure for the second post. Caveat: the first post has no benchmarks.
**Ingested:** 2026-12-01
**Related:** [Anthropic Engineering](anthropic-engineering.md), [Philipp Schmid](philipp-schmid.md), [Core concepts](../concepts/core-concepts.md)

## Key practices
Sources: [Code Mode: the better way to use MCP](https://blog.cloudflare.com/code-mode/) (2025-09-26), [Code Mode MCP server](https://blog.cloudflare.com/code-mode-mcp/) (2026-02-20)
- **Code over tool calls:** models have seen far more real TypeScript than synthetic tool-call examples, and code can chain calls and return only the final result instead of routing every intermediate result through the model. This is the authors' reasoning, not a measured result.
- **Keep MCP, change the interface:** convert the MCP schema into TypeScript interfaces with doc comments, give the agent one "run code" tool, and dispatch the sandbox's RPC calls to the MCP servers. MCP still supplies uniform discovery, docs and out-of-band authorization.
- **Bindings, not network:** the sandbox has no internet (fetch and connect throw). It reaches only the connected servers through pre-authorized bindings, and the supervisor holds the tokens, so generated code never sees API keys.
- **Cheap isolates:** V8 isolates start in milliseconds with a few MB, so one per snippet is feasible without pooling.
- **Two-tool server for huge APIs:** the Cloudflare API has over 2,500 endpoints. One tool per endpoint would cost over 2M tokens (they estimate 1.17M for an equivalent server, counted with tiktoken). `search()` runs JavaScript against a typed OpenAPI representation so the spec never enters context. `execute()` runs code that calls the API, paginates and chains. Fixed cost is about 1,000 tokens, a claimed 99.9% input reduction.
- **Auth:** OAuth 2.1 with the token scoped to what the user approved; API tokens for CI.
- **Server-side vs client-side Code Mode:** they argue server-side gives fixed token cost, needs no agent changes and runs in a sandbox.

## Open questions
- No published accuracy or latency benchmarks for code vs direct tool calls. Anthropic's [code execution with MCP](anthropic-engineering.md) post reports a similar token saving, so the direction agrees, but both are vendor-reported.
- The first post loads the whole generated API into context; the second avoids that with `search()`. Which wins for mid-sized APIs is untested.
