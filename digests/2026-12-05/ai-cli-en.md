# AI CLI Tools Community Digest 2026-12-05

> Generated: 2026-12-05 07:29 UTC | Tools covered: 7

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

**mcp-builder — fix for mcp>=2 HTTP client support** (PR #1742, open)
Updates `skills/mcp-builder/scripts/connections.py` for `mcp>=2.0.0`, where `streamablehttp_client` was renamed to `streamable_http_client` and custom headers moved to `create_mcp_http_client` / `http_client`. Reach for it when mcp-builder connections break against the 2.x SDK or need custom HTTP headers.

**skill-creator — YAML frontmatter parsing fix** (PR #1997, open)
Corrects `parse_skill_md` so evaluation and description optimization read metadata matching the raw YAML in `SKILL.md`, instead of hand-stripping quotes and joining continuation lines. Relevant when quoted or escaped descriptions cause mismatched eval input.

**webapp-testing — reports textarea and select correctly** (PR #1976, open)
In `element_discovery.py`, the `text` fallback now applies only to `input`; `textarea` and `select` report their tag name. Fixes #1891.

**Open requests**

Users report that `run_eval.py` under `skill-creator` never triggers skills via `claude -p`, showing a 0% trigger rate across all queries (Issue #556, open, 13 comments). A related report says parallel workers cross-match skill UUIDs and produce false-negative trigger rates whenever `--num-workers > 1` (Issue #1352, open).

---

**What changed**

v2.1.337 shipped with new terminal-side plugin installation. You can now run `/plugin install <git address>` and paste a `git@`, `https://`, or `owner/repo` address to install a plugin. This matters if you manage plugins across machines and want to skip manual setup.

The same release adds clickable file paths inside a mod's Markdown and a spinner for a running `Progress`, plus `overflowY="scroll"` for a mod's pane and unbound chords in `ui.key`.

**Worth knowing**

Issue #113588 reports that since desktop build 18.19841.1 (2026-12-02), side sessions in the Code tab can no longer write or edit files under the project's `.claude/` folder. A PreToolUse:Write hook refuses with a "is in this folder" error (author: ErikGenibo, 6 comments, 4 👍). No fix appears in the data.

Issue #93967 is closed: `claude auth login` and `claude setup-token` failed on Windows with OAuth 403 "missing user:profile scope."

Issue #20536 remains open: `bypassPermissions` in `~/.claude/settings.json` is ignored in the VS Code extension, which still prompts per command.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

**What changed**

Nine alpha releases shipped in 24 hours, `rust-v0.176.0-alpha.4` through `alpha.16`. No stable release, so nothing is guaranteed for production use. Track these if you follow pre-release builds.

PR #65815 (closed) added an experimental `useSearchMcp` parameter to `thread/start`, `thread/resume` and `thread/fork`, letting app-server clients choose Search MCP or native web search per thread.

PR #65812 (closed) makes `omit_skill_descriptions` the default, keeping only skill names and paths in catalogs. Skills relying on descriptions for selection may need `features.omit_skill_descriptions` set to `false`.

**Worth knowing**

Issue #64598 (21 comments) reports HTTP 200 responses followed by a closed stream and "Selected model is at capacity", with roughly 300-second retries and 46% success over six days. No fix in the data.

Issue #60778 (42 comments) reports iOS Codex showing "No tasks yet" while the host connection stays green; existing conversations remain reachable through search. No fix in the data.

Issue #64238 (16 comments) reports tasks stopping on an "Extra care for cybersecurity" message without naming the triggering action.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

**What changed**

Nightly v0.73.0-nightly.20261205.g8ba1fdb29 shipped a Docker refactor that bundles the CLI on a clean, multi-stage Node 22 runtime ([PR #30601](https://github.com/google-gemini/gemini-cli/pull/30601)). The image now includes the esbuild `bundle/` and the prebuilt native module instead of full workspace tarballs and `node_modules`. This matters if you build sandbox images yourself.

A fix is proposed for checkpoint restore failures: `performRestore` would preserve UI and model history when restoration fails, instead of replaying the checkpoint's tool after the error ([PR #30496](https://github.com/google-gemini/gemini-cli/pull/30496)). Still open, not released.

`/terminal-setup` accepting JSONC keybindings (comments, trailing commas) is proposed in [PR #30632](https://github.com/google-gemini/gemini-cli/pull/30632), fixing VS Code setup failures.

**Worth knowing**

The generalist agent hangs indefinitely on simple tasks like folder creation, even after an hour; disabling subagent deferral works around it (issue [#21409](https://github.com/google-gemini/gemini-cli/issues/21409), 8 comments). No fix in the data.

Subagent MAX_TURNS recovery reports `status: "success"` and `Termination Reason: "GOAL"` despite hitting the turn limit before analysis, hiding interruptions (issue [#22323](https://github.com/google-gemini/gemini-cli/issues/22323), 14 comments). No fix in the data.

Gemini reportedly avoids custom skills and subagents unless explicitly instructed (issue [#21968](https://github.com/google-gemini/gemini-cli/issues/21968)).

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

**What changed**

Organizations can now require sandbox enforcement with allow-all mode, per v1.0.122-1. The change lets admins restrict a permissive setting until a sandbox is active, while external tools stay separately authorized. This matters when rolling out allow-all in managed environments.

Browser Use updated to 0.3.0 in v1.0.122-1. Prompts now carry browser profile names, iframe and screenshot handling is more reliable, and back/forward navigation is fixed. It matters if your agent drives a browser.

v1.0.122-0 adds `workspaceIndependent: true` to MCP config. Eligible local MCP servers then load faster across workspaces. Set it in your MCP config to opt in.

**Worth knowing**

Enterprise Windows hosts in PowerShell ConstrainedLanguage mode (AppLocker/WDAC) still fail: every command returns exitCode=1 or aborts when initScripts are present ([#5679](https://github.com/github/copilot-cli/issues/5679), [#4683](https://github.com/github/copilot-cli/issues/4683)). No fix in the data.

`--add-dir` is ignored for path permissions under `--acp`, so only the working directory is trusted ([#5678](https://github.com/github/copilot-cli/issues/5678)). Open, no fix.

MCP OAuth discovery ignores configured server headers, breaking servers behind gateways that require a key header ([#5674](https://github.com/github/copilot-cli/issues/5674)). Open, no fix.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

**What changed**

- **v2.4.5 keeps MCP tools available after a dropped connection.** Tools reconnect on the next call, and new sessions start from each server's saved tool list instead of waiting for a live connect ([#67926](https://github.com/anomalyco/opencode/pull/67926)). This matters when an MCP server restarts mid-session.
- **Proposed fix: top-level `mcp.<name>` servers lose their `protocol` setting.** Pinning `protocol` in that layout has no effect, unlike `mcp.servers.<name>` ([#68432](https://github.com/anomalyco/opencode/issues/68432)); PR [#68434](https://github.com/anomalyco/opencode/pull/68434) is open.
- **Proposed fix: desktop folder drops fail with "Request failed".** Dragging a folder from Finder into the composer adds no attachment; PR [#68426](https://github.com/anomalyco/opencode/pull/68426) attaches by path instead ([#68424](https://github.com/anomalyco/opencode/issues/68424)).

**Worth knowing**

- On Windows, every console process opencode spawns flashes a black window, roughly once per second for `git.exe` ([#52266](https://github.com/anomalyco/opencode/issues/52266), 17 comments). No fix in the data.
- AVIF image attachments show an `[Image N]` label but are silently dropped from the model request ([#41722](https://github.com/anomalyco/opencode/issues/41722)). No fix in the data.
- Desktop switching sessions and back drops the scroll position to the bottom ([#55699](https://github.com/anomalyco/opencode/issues/55699)). No fix in the data.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

## What changed

**JSON mode now returns the agent's error status.** Proposed in PR #12837 and reported in issue #12208, text print mode already exits 1 when the assistant message has `stopReason: "error"`, while `pi --mode json` exits 0. Scripts that check exit codes will catch failures. Matters if you wrap Pi in CI or shell automation.

**Bedrock adapter no longer silently ignores a custom fetch.** PR #12822 (closed) makes `bedrock-converse-stream` reject `StreamOptions.fetch` instead of skipping it, since the AWS SDK uses its own request handler. Embedders routing or tracing requests now get an explicit error rather than a silent no-op.

**Windows bash timeout orphans pipeline processes.** Issue #9129 reports `killProcessTree` runs `taskkill /F /T /PID` on the bash PID, missing intermediate MSYS2 pipeline stages. Open, no fix in the data.

## Worth knowing

**`cacheWarming: "idle"` never fires when an extension handles `turn_end` and context holds a custom or compaction message.** Issue #10956, 20 comments, six 👍. Cause named: `cacheCon…` truncates in the data. Open.

**Undici pinned to 8.12.4 in `@earendil-works/pi-coding-agent` 1.8.0.** Issues #12835 and #12834 (both closed) report 13 advisories fixed in 8.14.1, including high-severity TLS. Both closed as untriaged.

**MCP stdio servers survive host force-close on Windows.** Issue #12749, open.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

**What changed**

- **Nightly v0.29.4-nightly.20261204.dc0f3308** shipped. Its notes mark the Rust session scanner design as implemented (PR #19117) and begin a fix to stop activating a managed agent. Nightly-only; not a stable release.
- **A2A task recovery is proposed, not released.** PR #19224 would return retryable error `-32012` when a transcript read fails, so a transient filesystem error no longer permanently fails a completed A2A task (issue #13738). Matters if you poll session-based A2A tasks.
- **MiniMax-M4 is proposed as a provider preset.** PR #19152 would add it with a 1,000,000-token context window and text/image/video input. Not yet merged.

**Worth knowing**

- **Large transcripts break sessions.** Issue #13113 reports sessions whose `.jsonl` transcript exceeds a hardcoded 256 MiB index limit become unopenable; file_history_snapshot grows quadratically. Web Shell sessions above 256 MiB show "Preview unavailable · Retry preview" forever (issue #18913). No fix in the data.
- **`qwen serve` event-loop freezes.** Issue #18489 reports v0.28.7 freezes the loop for 6–8 minutes via O(N²) `regularFiles.includes` on 300k-file snapshots. PR #19215 proposes backoff for worktree retention retries.
- **WebShell may mark a shell tool failed when approval resolves before the tool result** (issue #19192). The runtime later records success, but the card stays failed.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/BuhDuy256/agents-radar).*