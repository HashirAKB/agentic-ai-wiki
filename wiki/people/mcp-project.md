# Model Context Protocol project (spec and docs)

**Who:** the maintainers of the open MCP specification and its documentation at modelcontextprotocol.io.
**Why credible:** primary, normative source for how MCP auth and security must work. Caveat: it is a draft/versioned spec (2026-07-28 revision), so details change; re-check before shipping.
**Ingested:** 2026-12-25 (Authorization spec, Security Best Practices); 2026-12-27 (Inspector, debugging guide)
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

## Open questions
- The spec says clients with no scope guidance should request all of `scopes_supported`, while the security page says to start minimal. The two are reconciled only by servers keeping `scopes_supported` to a minimal baseline; real servers may not.
