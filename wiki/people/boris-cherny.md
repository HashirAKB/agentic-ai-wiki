# Boris Cherny

**Who:** Created Claude Code at Anthropic (started as a side project in Sep 2024).
**Why credible:** Builds the tool and ships heavily with it daily.
**Ingested:** 2026-10-30 (via write-ups of his Jan 2026 X threads; primary threads still to read)
**Related:** [Core concepts](../concepts/core-concepts.md)

## Key practices
- **Parallel sessions:** runs about five Claude Code sessions in numbered terminal tabs with system notifications, plus more in the browser. The Claude Code team calls parallel work with git worktrees its biggest productivity unlock.
- **Strongest model with thinking:** prefers the top model with extended thinking over faster small models, because fewer correction loops save time overall.
- **Plan first:** starts complex tasks in plan mode and iterates on the plan until it's right, then lets it implement, often in one shot.
- **Shared CLAUDE.md in git:** whenever Claude does something wrong, add a rule so it doesn't repeat. During PR review, tag Claude to add learnings to CLAUDE.md ("compounding engineering").
- **Slash commands** for every repeated inner-loop workflow (e.g. commit, push, open PR), checked into the repo.
- **Subagents** for recurring jobs, e.g. a code simplifier after work is done and a verify-app agent that tests end to end.
- **Hooks:** a post-tool-use hook to auto-format code.
- **Permissions:** pre-allow known-safe commands rather than skipping permission checks.
- **Give Claude a way to verify its work** (tests, browser, running the app). This closes the loop and raises quality.
- **Learning mode:** use explanatory output styles, or ask for an HTML presentation to understand unfamiliar code.

## Claude Code best-practices docs (team guidance, 2026-10-31)
Source: [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices). Written by the Claude Code team, not Boris personally; it matches his practices above and adds detail.
- **Deterministic vs non-deterministic instructions:** prompts, CLAUDE.md and skills are advice the model may skip; hooks, deny rules and managed settings are enforced by the harness. If a CLAUDE.md line keeps being missed even with emphasis, make it a hook. If a hook only encodes a preference, delete it.
- **Only write what Claude can't see:** for each CLAUDE.md line ask: could it find this by reading the code, and would it actually look? If yes to both, drop it. Keep exact test/typecheck/lint commands, misleading code areas, decisions not in the repo, and anything corrected twice. Stay under about 200 lines; scope rules to paths with `.claude/rules/`.
- **Give Claude a pass/fail check** and ask for evidence (command and output), not a bare "all tests pass". Options from soft to hard: a prompt to loop until green, a `/goal` condition judged by a separate model, a Stop hook that blocks finishing until typecheck passes, review by a fresh subagent that never saw the conversation.
- **Interview first:** for vague features, ask Claude to interview you and write a SPEC.md, then build in a fresh session. Review against the spec and say to skip style, because a reviewer asked to find problems always finds something.
- **Be specific:** name the file, the symptom and what "fixed" looks like. Saying "be ambitious" helps when you want edge cases and follow-ons, since Claude reads requests conservatively.
- **Skills over CLAUDE.md for procedures:** only name and description load each session; mark side-effect workflows (e.g. release) as manual-only.
- **Trim MCP servers:** connected servers add tool descriptions to context even when unused; prefer a CLI (e.g. `gh`) when one exists.

## Hooks and subagents docs (2026-12-12)
Sources: [Automate actions with hooks](https://code.claude.com/docs/en/hooks-guide), [Subagents](https://code.claude.com/docs/en/sub-agents). Team docs, not Boris personally.
- **Hooks are the deterministic layer.** Handlers can be shell commands, HTTP calls, MCP tools, a single-turn model prompt, or a multi-turn agent with tools (agent hooks are experimental). Use command hooks for fixed rules, prompt/agent hooks when judgment or inspecting the codebase is needed.
- **Useful patterns:** notify when input is needed; auto-format after edits; block edits to protected files; re-inject key context after compaction with a `SessionStart` hook matching `compact`; audit config changes; reload env on directory change.
- **Stop hook as a quality gate:** block finishing until tests or typecheck pass. The harness overrides a Stop hook after eight consecutive blocks, so the script must read `stop_hook_active` and exit early to avoid loops.
- **Precedence:** when several PreToolUse hooks disagree, the most restrictive wins (deny, defer, ask, allow). A hook's deny holds even in bypass mode; a hook's allow cannot override deny rules. PostToolUse cannot undo what already ran. Do not have two hooks rewrite the same tool input.
- **Subagents:** worth it when a side task floods context (test logs, searches) and only a summary should return, or when the same worker recurs. Stay in the main thread for iterative, tightly shared-context work.
- **Subagent design:** only `name` and `description` are required; the description drives delegation, so make it specific and short. Give minimum tools. Listing `Bash` does not make an agent read-only; use deny rules or a PreToolUse hook, and pair a hook filter with real least-privilege (e.g. a read-only DB user). Restate critical CLAUDE.md rules in the delegation prompt. Route cheap read-heavy work to a small model.
- **Pitfalls:** unknown frontmatter fields are silently ignored (typos go unnoticed), plugin subagents drop hooks and permission settings, nesting depth and concurrency are capped, and many detailed subagent results still eat the parent's context.

## Links
- https://code.claude.com/docs/en/best-practices
- https://x.com/bcherny/status/2017742741636321619
- https://threadreaderapp.com/thread/2007179832300581177.html

## Still to ingest
- Original X threads in full (X blocks fetching; use thread mirrors); his talk on mastering Claude Code
- Docs pages on skills and `/goal` (hooks and subagents done 2026-12-12)
