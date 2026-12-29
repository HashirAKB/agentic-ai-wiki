# Model Context Protocol project (spec and docs)

**Who:** the maintainers of the open MCP specification and its documentation at modelcontextprotocol.io.
**Why credible:** primary, normative source for how MCP auth and security must work. Caveat: it is a draft/versioned spec (2026-07-28 revision), so details change; re-check before shipping.
**Ingested:** 2026-12-25 (Authorization spec, Security Best Practices); 2026-12-27 (Inspector, debugging guide); 2026-12-28 (build-a-server guide)
**Related:** [Philipp Schmid](philipp-schmid.md), [Cloudflare engineering](cloudflare-engineering.md), [Anthropic Engineering](anthropic-engineering.md), [Core concepts](../concepts/core-concepts.md)

## Authorization spec (HTTP transports only)
Source: https://modelcontextprotocol.io/specification/draft/basic/authorization
- **Optional, and transport-specific.** Auth is optional; stdio servers should take credentials from the environment instead of following this flow.
- **Roles:** the MCP server is an OAuth 2.1 resource server, the client is an OAuth client, and a separate or co-hosted authorization server issues tokens.
- **Discovery:** a server must publish Protected Resource Metadata (RFC 9728). An unauthenticated request gets a 401 whose `WWW-Authenticate` header points to it; the client then discovers the authorization server via RFC 8414 or OpenID Connect metadata.
- **Client registration:** prefer Client ID Metadata Documents (the client_id is an HTTPS URL), then pre-registration. Dynamic Client Registration is now deprecated, kept for compatibility.
- **Every flow:** PKCE, plus the `resource` parameter (RFC 8707) naming the server's canonical URI in both authorization and token requests, sent even if the authorization server ignores it.
- **Mix-up defense:** the client records the issuer before redirecting and checks the `iss` parameter on the response (RFC 9207) with exact string comparison before sending the code anywhere.
- **Tokens:** bearer header on every request, never in the query string. The server must validate that the token's audience is itself, and must not accept or forward any other token. Clients never send a token to a server other than the one its authorization server issued it for.
- **Scopes:** the server puts the needed scope in the `WWW-Authenticate` challenge; the client uses it, else falls back to `scopes_supported`. At runtime, insufficient scope gives a 403 with `error="insufficient_scope"`; the client does step-up authorization with the union of old and new scopes, retries only a few times. Servers should list all scopes for an operation in one challenge, not one per retry.
- **Refresh tokens:** clients keep them confidential and must not assume they will be issued; servers should not advertise `offline_access` as a resource scope.

## Security best practices
Source: https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices
- **Confused deputy (proxy servers):** an MCP proxy using one static client ID upstream, plus dynamic registration, plus an upstream consent cookie, lets an attacker skip consent and steal a code. Fix: per-client consent stored server-side, a consent page naming client, scopes and redirect URI, CSRF and clickjacking protection, exact-match redirect URIs, and `state` set only after consent.
- **Token passthrough:** forbidden. It bypasses rate limits and controls tied to audience, muddies audit trails, and breaks trust boundaries.
- **SSRF against clients:** a malicious server can put internal URLs (cloud metadata at 169.254.169.254, localhost, private ranges) in discovery fields. Require HTTPS, block private and link-local ranges with a library rather than hand-rolled parsing, validate every redirect hop, pin DNS between check and use, and use an egress proxy for server-side clients. The same applies to authorization servers fetching client metadata URLs.
- **State handle hijacking:** the protocol is stateless; server-minted handles (cart or workflow IDs) must be random, expiring, and bound server-side to the user from the verified token. Possessing a handle is not authentication.
- **Local servers:** one-click install must show the full untruncated command and require consent; run servers sandboxed with minimal privileges; prefer stdio, or tokens or unix sockets for local HTTP.
- **Authorization URL validation:** only allow http(s) (http only for loopback), reject `javascript:`, `file:` and similar, and never open URLs through a shell. In proxy architectures, XSS can escalate to command execution through stdio spawning.
- **Localhost redirect impersonation:** a metadata document proves a domain, not which local process owns a localhost port; authorization servers should warn and show the redirect host.
- **Scope minimization:** start with a low-risk baseline, elevate through targeted challenges, avoid wildcard or omnibus scopes and publishing every scope in `scopes_supported`, log elevation events.

## Testing and debugging a server
Sources: [Inspector](https://modelcontextprotocol.io/docs/tools/inspector), [debugging guide](https://modelcontextprotocol.io/docs/2026-07-28/tools/debugging.md), [CLI client](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector/cli.md), [load testing](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector/load-testing.md)
- **Inspector is the first stop.** One package, three clients on a shared core: web UI (richest), CLI (CI, pipelines, coding agents), TUI. Iterate against it during development, then test in the real client, since config changes and server code changes both need a client restart.
- **Logging rules:** a stdio server must never write to stdout (it corrupts the protocol); log to stderr. HTTP servers get no stderr capture, so use your own aggregation or OpenTelemetry. Protocol-level log notifications are deprecated as of 2026-07-28. Log startup, resource access, tool runs, errors, timings; sanitize secrets.
- **Common stdio failures:** the client's working directory may be undefined, so use absolute paths; servers inherit only a few env vars, so pass others through an `env` key.
- **Connection debugging (new protocol era):** call `server/discover` to see supported versions; every request needs protocol version and client capabilities in `_meta`, else error -32602; a missing capability gives -32021.
- **CLI as an agent-friendly verifier:** one request per run, `--format json` on stdout, a one-line JSON error envelope on stderr, and stable exit codes (3 auth, 4 unreachable, 5 tool error or not found, 6 schema portability, 10 load breach, 14 stdio server never started). `isError: true` results exit non-zero, so `&&` chains stop. `--stored-auth-only` is the CI-safe auth flag. `tools/list --strict` gates tool-schema portability.
- **Load testing built in:** concurrency, rate, warm-up, stepped or ramped stages, weighted scenarios across tools, resources and prompts, varied arguments (`{{seq}}`, `{{rand:1-50}}`) so caches do not flatter results. Thresholds (error rate, p50/p95/p99, throughput) or a saved baseline with a regression budget fail the job with exit 10. Closed-loop rate runs drop slots when the server is slow and can look healthy; open-loop mode times calls from their scheduled start to show queueing. Latency of failed calls is reported separately so fast failures cannot hide slowness.
- **Safe output:** the CLI neutralizes control characters in server text so a server cannot rewrite the terminal. The Inspector stores OAuth tokens in the OS keychain, or unencrypted in `~/.mcp-inspector/secrets.json` on headless machines.

## Building and shipping a server
Source: [build-a-server guide](https://modelcontextprotocol.io/docs/develop/build-server) (first ~100k of ~107k characters read)
- **Support both protocol eras.** The TypeScript `serveStdio` helper negotiates the revision per client, so one server serves 2026-07-28 clients and older `initialize` clients. Wiring the transport by hand compiles but serves only the older era. The Java and Kotlin samples still use 2025-11-25, so new-only clients cannot connect to them.
- **Build servers from a factory.** The helper may build a server more than once (including a throwaway `server/discover` probe), so each call must return a fresh instance.
- **Test both eras in CI** with the Inspector CLI (`--protocol-era modern` and `legacy`, `--method tools/list`).
- **Never write to stdout on stdio servers**; log to stderr or a file, and check the logging library's defaults. HTTP servers may log to stdout.
- **Tool hygiene:** set the four annotation hints, but treat them as hints a host should trust only from trusted servers; validate inputs in the schema; return both text content and structured content (older clients accept only an object at the top level of an output schema, so wrap lists); report failures as tool errors so the model sees them; keep responses short.
- **Outbound calls:** descriptive User-Agent, timeouts (samples use 30s), and handle explicit nulls from upstream APIs (a default for a missing key does not fire on null).
- **Client config:** absolute paths, full launcher path if the host cannot find it, build before configuring, restart the host after edits.
- The guide says little about remote hosting; deployment of HTTP servers is still unread.

## Architecture and the Tasks extension (2026-07-28 era)
Sources: [architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture.md), [Tasks extension overview](https://modelcontextprotocol.io/extensions/tasks/overview.md). The remote-connection guide ([connect to remote servers](https://modelcontextprotocol.io/docs/develop/connect-remote-servers)) is user-facing and thin: verify a server before connecting, review requested permissions, enable only the tools you need, prune unused connectors.
- **Stateless protocol.** Every request carries protocol version, client capabilities and (normally) client identity in `_meta`, so a server infers nothing from earlier requests. `server/discover` is mandatory for servers to implement but optional for clients to call; its response is cacheable (`ttlMs`, `cacheScope`). An unsupported version returns an error listing supported ones, and the client retries.
- **Opt-in change notifications.** A client opens a long-lived `subscriptions/listen` stream naming the events it wants; the server acknowledges the subset it will honor. Delivery is best effort, so clients should still poll to stay fresh.
- **Deprecated as of 2026-07-28:** roots (pass paths through tool parameters or config), sampling (call the LLM provider directly; no replacement), and protocol logging (stderr or OpenTelemetry). Elicitation stays, delivered through a multi round-trip request pattern.
- **Federating many servers:** clients should use progressive tool discovery instead of loading every tool upfront.
- **Tasks extension** (`io.modelcontextprotocol/tasks`), for work too slow to block on (CI, batch jobs, approvals, wrapped job APIs):
  - Both sides opt in through capabilities; a server must never return a task to a client that did not declare support. The server decides per request, so clients must handle either a normal result or a `resultType: "task"` handle.
  - The task is durably created before the handle is sent. The client polls `tasks/get` at the suggested interval, and should persist task IDs so polling survives a crash.
  - States: working, input_required, completed, failed, cancelled (last three terminal). Input needs surface as `inputRequests` and are answered with `tasks/update`.
  - Cancellation is cooperative: acknowledged, not guaranteed. Push updates through `notifications/tasks` are optional.
  - Why not just block: intermediaries time out, connections drop, and a durable ID gives progress and resumability.

## Open questions
- The spec says clients with no scope guidance should request all of `scopes_supported`, while the security page says to start minimal. The two are reconciled only by servers keeping `scopes_supported` to a minimal baseline; real servers may not.
