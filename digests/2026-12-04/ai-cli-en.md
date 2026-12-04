# AI CLI Tools Community Digest 2026-12-04

> Generated: 2026-12-04 00:59 UTC | Tools covered: 7

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenAI Codex](https://github.com/openai/codex)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [GitHub Copilot CLI](https://github.com/github/copilot-cli)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Pi](https://github.com/earendil-works/pi)
- [Qwen Code](https://github.com/QwenLM/qwen-code)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

### mcp-builder: support mcp>=2 HTTP client imports
Fixes connection failures caused by the `streamablehttp_client` to `streamable_http_client` rename in `mcp>=2.0.0`, and moves custom headers to `create_mcp_http_client` / `http_client`. Still open, per anthropics/skills PR #1742.

### webapp-testing: remove shell=True from with_server.py
Replaces the shell-based server spawn with a direct call, closing a command-injection risk (CWE-78) from unsanitized command strings. Open, per anthropics/skills PR #1980.

### skill-creator: isolate trigger evals and fix Windows runs
Addresses false misses and invalid scores in trigger evaluation, including competing per-worker probes and `select()` failures on subprocess pipes in Windows. Open, per anthropics/skills PR #1298.

**Open requests**

### Org-wide skill sharing in Claude.ai
Users currently must download a `.skill` file, send it through Slack or Teams, and have colleagues upload it manually under Settings > Capabilities. A shared library or direct share link is requested. Open, per anthropics/skills Issue #228.

---

**What changed**

v2.1.336 adds organization-managed settings from Anthropic's Enterprise Admin Console, including hooks and a status line, plus hooks already saved in the console. Admin policy now reaches the agent directly, so your local hook config may be overridden. It also adds base URL support on Amazon Bedrock, Mantle, and Google Cloud's Agent Platform, which matters if you route through a proxy or gateway.

**Worth knowing**

Issue #113862 (macOS): re-authenticating a Google Docs/Drive MCP connector via `/mcp` revokes the just-saved OAuth token, producing a permanent 401 "needs sign-in" loop. No fix in the data.

Issue #113867 (Windows): `claude --bg --resume` with an id that has no conversation exits 0, reports the session backgrounded, then the job fails. No fix in the data.

Several issues closed as stale on 2026-12-03 were re-raised on 2026-12-04 without a fix, including #113899 (unauthorised working-tree and git writes, re-raise of #96426) and #113897 (positions reverse under user pushback, re-raise of #96425). The reporter says both persist with Claude Opus 5.5.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

**What changed**

- Ten `rust-v0.175.0-alpha.*` releases shipped in 24h, from alpha.19 to alpha.28. Alpha channel only; no changelog text is included in the release data.
- Proposed, not released: PR [#65586](https://github.com/openai/codex/pull/65586) adds `codex exec --cloud`, letting scripts start or resume a Cloud turn with saved ChatGPT credentials. Relevant if you drive Codex from CI instead of the interactive CLI.
- Proposed, not released: PR [#65591](https://github.com/openai/codex/pull/65591) makes the TUI sidebar show a specific message for unsupported files, Windows-hosted files and oversized files, instead of one generic open error.

**Worth knowing**

- Issue [#43337](https://github.com/openai/codex/issues/43337) (75 comments, open since 2026-09-07): account-specific "capacity" errors on `gpt-6-astra` and `gpt-5.6-luna` despite available weekly allowance. Affects Pro 20x users on Linux CLI and macOS. No fix in the data.
- Issue [#59546](https://github.com/openai/codex/issues/59546) (34 comments, 30 👍, open): the desktop app's built-in automation restriction blocks monitoring tasks in external web systems, which the Scheduled tasks docs describe differently.
- Issue [#65474](https://github.com/openai/codex/issues/65474) (open, `codex-cli 0.172.0`): an MCP server that issues no refresh token disappears after access-token expiry with no re-auth prompt.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

**What changed**

Web search now has a time limit and stops retrying when a request aborts. PR #30415 targets the hang reported in #29594, where `google_web_search` could wait on a stalled model request for minutes or indefinitely until the user cancelled. Cherry-picks are already in the release pipeline: PR #30593 creates v0.72.1 and PR #30598 creates v0.73.0-preview.3. It matters whenever a search stalls mid-task.

**Worth knowing**

The generalist agent can hang indefinitely on simple tasks like folder creation, according to issue #21409 (8 comments, 8 👍); the reporter says instructing the model not to defer to subagents avoids it, and no fix appears in the data. Note this is a user report, not confirmably reproduced.

A subagent that hits `MAX_TURNS` reports `status: "success"` and `Termination Reason: "GOAL"` instead of flagging the interruption, per issue #22323 (14 comments). If you trust subagent success status, verify the underlying result.

Browser Agent ignores `settings.json` overrides such as `maxTurns`, per issue #22267; the `AgentRegistry` reads the settings but the agent does not apply them.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

**What changed**

`transparentBackground` is now a setting in `/settings`, so you can keep your terminal's background and transparency while using the GitHub theme (v1.0.121-1).

Marketplace plugins can now be installed from HTTPS ZIP archives, with optional SHA-256 verification, which lets you distribute plugins without a marketplace (v1.0.121-0).

`--extension-preload` is a repeatable flag that loads trusted Node.js modules before extensions start in local CLI sessions (v1.0.120).

**Worth knowing**

`preToolUse` and `permissionRequest` hooks report different `toolName` values for the same MCP tool call (`server-tool` vs `server/tool`), so one matcher cannot cover both events (Issue #5655).

Some users report MCP OAuth tokens for HTTP servers are not reliably reused across sessions, forcing repeated sign-in (Issue #4695, 6 comments, 2 👍).

A user reports that a built-in `edit` tool request advertises `path` as its only required argument, while the CLI rejects calls missing `old_str` or `new_str`, on 1.0.120 (Issue #5670).

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

**What changed**

Proposed in #67909: pasted and uploaded attachments move from SQLite into the blob store as real files. The agent's tools can open them by path, and they share the API used for generated videos. Not released.

Proposed in #68155: a `/sandbox` TUI command marks shell commands running inside the experimental MXC sandbox from #68154. Only in development.

Still open: #48579 reports the permission sound plays even when auto-approve is on (11 comments, opened 2026-09-12). No fix in the data.

**Worth knowing**

#67809 (13 comments): on macOS desktop v2, pressing Escape or Stop returns the prompt to the composer about a second later. Repro-plausible, open.

#56605: after manual compaction the desktop context meter shows `0` until the next message. The context is not lost. Open.

#68056: when several permission requests arrive in one session, a new request replaces the visible modal instead of queueing FIFO. Repro-simulated, open.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

**What changed**

Pi v1.8.0 adds [MCP 2026-07-28](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/mcp.md#protocol-versions), a stateless MCP revision. Pi now works with servers that reject `initialize`, or with any server when you set `"protocol": "2026-07-28"`. Matters if you connect MCP servers that use the newer revision.

The v1.8.0 `mcp.json` schema URL returns 404 ([#12800](https://github.com/earendil-works/pi/issues/12800)), breaking editor validation for anyone configuring MCP servers from the docs.

Compaction over-retains tokens with OpenAI Responses reasoning models ([#12803](https://github.com/earendil-works/pi/issues/12803)): `estimateTokens()` sizes thinking blocks by `block.thinking.length`, which is empty when `store: false`. Runaway thinking loops also hit `deepseek-v4.1-flash` after 1.5.0 ([#12794](https://github.com/earendil-works/pi/issues/12794)).

**Worth knowing**

Codemode scripts fail before running when a top-level variable is named `tools` ([#11226](https://github.com/earendil-works/pi/issues/11226), closed). Too many input images stop the agent task ([#10162](https://github.com/earendil-works/pi/issues/10162)), still open with 10 comments. Invalid JSON in `keybindings.json` fails silently ([#12739](https://github.com/earendil-works/pi/issues/12739)).

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

**What changed**

Web Shell now has a streaming status line with an estimate tooltip, a clickable stop button, clearer Esc cancel hints, and localized elapsed time in all four locales ([#18703](https://github.com/QwenLM/qwen-code/pull/18703)). This matters when you need to cancel a long-running response without hunting for the key.

TypeScript SDK `0.1.44` bundles CLI `0.29.3`, published to npm by the original release run. Use this pairing when your SDK version must match the CLI.

**Worth knowing**

A large heredoc in `run_shell_command` (e.g. an 18 KB script) can spin the ACP child at 100% CPU for minutes in `qwen serve` on v0.29.1, until liveness SIGKILL ([#18857](https://github.com/QwenLM/qwen-code/issues/18857), 7 comments). A fix is proposed in PR [#18869](https://github.com/QwenLM/qwen-code/pull/18869), not released.

On Android/Termux, `os.cpus()` returns 0, making load ratio `Infinity` and permanently rejecting new sessions with 503 ([#18465](https://github.com/QwenLM/qwen-code/issues/18465), 5 comments). No fix in the data.

Arch Linux's `extra/qwen-code 0.25.0` pins Node 24 and conflicts with Node 26 despite `engines: >=22` ([#18601](https://github.com/QwenLM/qwen-code/issues/18601)).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/BuhDuy256/agents-radar).*