# Claude Platform Specifics (2026)

> **Dated content.** Parameter names, tool versions, limits and admin settings in this file reflect the Claude platform as of late 2026; links were checked on 2026-12-01. They change often: verify against the linked documentation before relying on any specific value. The provider-neutral patterns they implement live in the other `architect/` files, referenced in each section.

Use this file when the system is built on Claude (API, Claude Code, Claude apps) and a design decision depends on how a specific control or feature works.

## 1. Messages API: tools

Pattern: `patterns-and-decomposition.md` §6, `evals-and-production.md` (latency).

- A tool definition has `name`, `description`, `input_schema` and optional `input_examples`; examples must validate against the schema or the request is rejected [1].
- The tool loop: a response with `stop_reason: "tool_use"` carries `tool_use` blocks; the application runs them and returns `tool_result` blocks with the matching `tool_use_id` in the next user message. The SDK tool runner can run this loop [2].
- Parallel tool use is on by default: return one `tool_result` per call, all in the same user message; send failures as results with `is_error: true` [3].
- Streaming: `content_block_start` carries the tool name before `input_json_delta` events stream the arguments; the SDK can assemble the final message so the rest of the loop is unchanged [4].
- Web search is a server tool: one entry in `tools` (versioned type such as `web_search_20260209`), no handler; `allowed_domains` restricts sources; long turns can stop with `pause_turn` and continue when resent; searches are billed separately and availability differs by cloud platform [5].
- MCP connector: declare remote servers in `mcp_servers` and expose them with an `mcp_toolset` entry in `tools` (beta header required); disable all tools by default and enable named ones to keep a server read-only and its definitions out of context [6].
- Programmatic tool calling: add the code execution tool, mark callable tools with `allowed_callers`, pass the container id back on later requests, and describe each tool's result format. Check the documented limits (strict tools, forced tool choice, supported models and platforms) [7].

## 2. Messages API: context, caching, reasoning

Pattern: `context-retrieval-caching.md`.

- Prompt caching: `cache_control` on the last tool caches the whole tool list; there is also an automatic mode with one top-level marker. Reads cost a fraction of base input, writes cost more, the default lifetime is five minutes refreshed on use, and a one-hour lifetime costs more to write. Usage reports cached reads and writes separately from `input_tokens` [8].
- Server-side compaction: opt in through `context_management` with a compaction edit; the API summarizes older turns past a threshold. Beta headers and options (threshold, on demand, keep recent turns) are versioned [9].
- Memory tool: the model reads and writes a memory directory through tool calls; the application implements storage [10].
- Thinking and effort: recent models think adaptively; the effort level goes in `output_config`, and a summarized view of the reasoning can be requested [11], [12].

## 3. Managed Agents

Pattern: `patterns-and-decomposition.md` §3 (agent), `evals-and-production.md` (graders).

A hosted agent loop running in an isolated container [13]:
- Primitives in order: agent (model, system prompt, tool set; reusable), environment (cloud or self-hosted, networking limited to listed hosts or unrestricted), session (one run), events (in and out).
- Open the event stream before sending the first user event; the stream delivers only events that occur after it opens. Watch for the idle event and check its stop reason (finished turn versus a tool call that needs an answer).
- Event history is stored server-side, so a client can reconnect, list past events and de-duplicate.
- Further building blocks: memory stores, outcome rubrics checked by a separate grader, MCP servers, custom tools executed by your backend, permission policies that pause for human approval, and multi-agent coordination.

## 4. Claude Code: enforcement points

Pattern: `safety-controls.md` (layers of enforcement, approval gates).

**Hooks** [14]:
- Configured in settings files (project-level files can be committed); events include `PreToolUse`, `PostToolUse`, `Stop`, `SubagentStop`, `UserPromptSubmit`, `SessionStart`, `PreCompact`, `PostCompact`, `InstructionsLoaded` and `Notification`.
- Exit code 0 succeeds and JSON on stdout is parsed; exit code 2 blocks and feeds stderr back to the model; any other code, including 1, is a non-blocking error and the action still runs.
- `PreToolUse` can return `permissionDecision` (`allow`, `deny`, `ask`) with a reason, and `updatedInput` to rewrite the call (for example to redact a secret); the rewritten input replaces the original entirely.
- `PostToolUse` runs after the tool, so it can only report back. To restore context after compaction, use `SessionStart` with the `compact` matcher.

**Permission modes** [15]: default (prompts beyond reads), accept edits, plan (research only), auto (a classifier reviews most actions and blocks escalations), don't ask (anything that would prompt is denied; suited to unattended runs), and bypass (no checks; isolated containers or VMs only).

**Managed settings** [16], [17], [18]: deployed centrally and not overridable locally. Relevant controls include managed-only permission rules, disabling bypass mode, allowing only managed hooks, allowing only managed MCP servers, restricting plugin marketplaces, rejecting side-loaded configuration, and a minimum client version. The sandbox can be made mandatory, refuse to start when unavailable, restrict network egress to listed domains and withhold credential files and environment variables from commands.

## 5. Claude Code: automation and review

Pattern: `evals-and-production.md`, `lifecycle-and-operations.md` §4.

- Non-interactive runs use `claude -p`; they load the same instructions, hooks, skills and MCP servers as an interactive session. `--output-format json` with `--json-schema` returns schema-checked output; session ids allow resuming. `--bare` skips that auto-discovery for reproducible CI runs, so do not use it when the configuration is what you are testing [19].
- The Agent SDK embeds the same engine in your own application [20].
- Cloud scheduled tasks run a saved prompt with a repository and connectors on a cron, API or repository-event trigger; check the documented minimum interval and default branch behaviour [21].
- Code Review is a managed service that posts ranked inline findings and never approves or blocks; the GitHub Action runs the agent on comments, events and schedules, with arguments such as turn limits, model, permission mode and allowed tools passed through [22], [23].
- Sessions: plan mode before large changes, guided compaction, checkpoints to rewind code or conversation, goals checked by an evaluator that reads only the transcript, and worktrees for parallel sessions [24].
- Effort can be set per session, persistently, through settings or an environment variable, and per skill or sub-agent; organizations can cap it per model [25].

## 6. Claude Code: skills, sub-agents, plugins

Pattern: `patterns-and-decomposition.md` §8, `lifecycle-and-operations.md` §9 and §10.

- Skills are shared through the repository (`.claude/skills`), through plugins and marketplaces, or through managed settings, where they take precedence over skills with the same name [26].
- Sub-agents start with a fresh context and do not see skills the main thread already invoked; built-in sub-agents do not preload skills, while custom ones can list skills to preload in full [27].
- A plugin bundles skills, sub-agents, hooks and MCP configuration. Installed plugin hooks run alongside your own, components are namespaced, and a plugin setting can replace the main-thread agent. Review a plugin before installing it [28], [29].

## 7. Claude apps: organization controls

Pattern: `lifecycle-and-operations.md` §10, `safety-controls.md` (access to connected systems, shared agents).

Check the Claude Help Center for current plan availability and values [30].
- **Connectors** pass three gates: organization availability, role entitlement and the member's own authorization (or central provisioning through the identity provider where the connector supports it). Write and delete tools can be set to always allow, needs approval or blocked.
- **Records**: the Compliance API carries conversation content and audit events, while audit logs alone are metadata. OpenTelemetry export covers operational telemetry, with content capture opt-in on some surfaces. Retention defaults to indefinite and custom windows have a minimum. Some records follow their own fixed retention.
- **Spend**: organization and per-member limits, default model and effort, per-model effort caps and analytics surfaces for review and chargeback.
- **Sharing**: owner provisioning of skills, member sharing, group sharing and a publishing setting (off, requires review, open), plus project visibility and organization instructions.
- **Claude Tag** (a shared agent in chat channels) [31]:
  - Access bundles (connections, repositories, domains, plugins, instructions) attach to organization, workspace or channel scopes, and narrower scopes only add.
  - The narrowest credential wins, with no fallback.
  - Credentials are attached by a proxy outside the sandbox.
  - Guests and externally shared channels are restricted by default.
  - Per-channel response behaviour is guidance; spend limits and access switches are enforced.

## Sources

1. Define tools: https://platform.claude.com/docs/en/agents-and-tools/tool-use/implement-tool-use
2. Tool runner (SDK): https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-runner
3. Parallel tool use: https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use
4. Fine-grained tool streaming: https://platform.claude.com/docs/en/agents-and-tools/tool-use/fine-grained-tool-streaming
5. Web search tool: https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool
6. MCP connector: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector
7. Programmatic tool calling: https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling
8. Prompt caching: https://platform.claude.com/docs/en/build-with-claude/prompt-caching
9. Compaction: https://platform.claude.com/docs/en/build-with-claude/compaction
10. Memory tool: https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool
11. Steering thinking: https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking
12. Effort: https://platform.claude.com/docs/en/build-with-claude/effort
13. Claude Managed Agents overview: https://platform.claude.com/docs/en/managed-agents/overview
14. Claude Code hooks: https://code.claude.com/docs/en/hooks
15. Claude Code permission modes: https://code.claude.com/docs/en/permission-modes
16. Claude Code settings: https://code.claude.com/docs/en/settings
17. Claude Code managed settings: https://code.claude.com/docs/en/managed-settings
18. Claude Code sandboxing: https://code.claude.com/docs/en/sandboxing
19. Claude Code non-interactive mode: https://code.claude.com/docs/en/headless
20. Agent SDK overview: https://code.claude.com/docs/en/agent-sdk/overview
21. Claude Code scheduled tasks: https://code.claude.com/docs/en/routines
22. Claude Code Code Review: https://code.claude.com/docs/en/code-review
23. Claude Code GitHub Actions: https://code.claude.com/docs/en/github-actions
24. Claude Code common workflows: https://code.claude.com/docs/en/common-workflows
25. Claude Code model configuration: https://code.claude.com/docs/en/model-config
26. Claude Code skills: https://code.claude.com/docs/en/skills
27. Claude Code subagents: https://code.claude.com/docs/en/sub-agents
28. Claude Code plugins: https://code.claude.com/docs/en/plugins
29. Claude Code plugin marketplaces: https://code.claude.com/docs/en/plugin-marketplaces
30. Claude Help Center: https://support.claude.com
31. Work with Claude Tag: https://code.claude.com/docs/en/claude-tag
