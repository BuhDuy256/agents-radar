# AI CLI Tools Community Digest 2026-11-29

> Generated: 2026-11-29 07:09 UTC | Tools covered: 7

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

### mcp-builder: fix `streamable_http_client` import for mcp>=2
Reach for this when building MCP servers against `mcp>=2.0.0`, where `streamablehttp_client` was renamed to `streamable_http_client` and custom HTTP headers moved to `create_mcp_http_client` / `http_client` instead of a direct kwarg. Open — anthropics/skills PR #1742.

### skill-creator: isolate trigger evals and handle Windows
Fixes false misses in trigger evaluation, where competing per-worker command probes, `select()` on subprocess pipes failing on Windows, and unrelated tools stopping the scan could report non-triggers and let negative examples pass. Open — anthropics/skills PR #1298.

**Open requests**
Issue #492 reports community skills distributed under the `anthropic/` namespace, which the reporter says lets users grant elevated permissions to skills they believe are official.

---

**What changed**

No releases in the last 24h. One fix landed: MCP server `timeout` was ignored in `~/.claude.json` and project `.mcp.json`, hard-capped at 30s even when configured higher. Issue #108288 is now closed, so MCP servers that need longer startup can connect once you're on a build with the fix. Matters if you run stdio MCP servers with slow cold starts.

Two proposed changes to auto-triage are in development, not released: PR #112436 stops marking `has repro` and `high-priority` issues stale, and PR #112684 posts a comment when the sweep adds the stale label, capped at 100 issues per run.

**Worth knowing**

Issue #103442 (open, has repro): after each auto-compaction, the task reminder re-injects every task in full with no cap. The author measured 14 `compact_boundary` records in one session on 2.1.299, re-compacting roughly every 11 minutes. No fix in the data.

Issue #111336 (open): false-positive `reasoning_extraction` safeguard blocks on ordinary dev work, 78 blocked requests between 2026-11-13 and 2026-11-20 across Fable 5.2, Opus 5.5 and Sonnet 5.5. No fix in the data.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

**What changed**

No releases shipped in the last 24 hours. Two pull requests were closed on 2026-11-29, both bot-authored and not yet confirmed as released. PR #64540 limits per-stream buffering in the Noise relay, so one stalling stream cannot fill the outgoing queue and disconnect existing streams. PR #64527 adds an optional `connectorId` filter to MCP server status tools, letting clients request one connector's tools instead of filtering a shared inventory themselves. Treat both as proposed until they appear in a release.

Issue #62700, a macOS regression in 26.1117.31558 where enabled local skills vanished from the slash menu, is now closed. Issue #29546, where `gpt-5.5` returned 404 Model not found while `gpt-5.4` worked, is also closed.

**Worth knowing**

December usage limits dominate the open queue. Issue #58530 (60 comments, 92 👍) asks OpenAI to preserve ChatGPT High and Codex/Work access on Plus; Issue #58655 (8 comments) argues against merging ChatGPT Web and Codex quotas. Both are user requests, not confirmed changes. No fix exists in the data.

Windows users report several unresolved problems: sandbox `CreateProcessAsUserW` failures (#44783), MSIX-virtualized AppData paths (#41665), and flickering file-path breadcrumbs at certain window widths (#62669, 22 comments).

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

**What changed**

No releases in the last 24h. Two proposed fixes touch daily behavior:

- **Headless MCP diagnostics** (#30527) would surface the underlying error instead of suggesting the interactive `/mcp list` command during non-interactive runs. Merged into no release yet.
- **Stream-JSON tool results** (#30521) would report `status: error` and the non-zero exit code for failed `run_shell_command` calls. Currently they report `success` with no error object.
- **npm 12 installs** (#30526, issue #30525): proposed `.npmrc` change sets `allow-remote=all`; today `npm ci` fails with `EALLOWREMOTE` on npm 12.0.2.

**Worth knowing**

- **Generalist agent hangs** (#21409, 8 comments, 👍 8): the agent waits indefinitely on simple tasks like folder creation. Instructing it not to defer to subagents works around it; open.
- **More than 128 tools** (#24246): a 400 error appears past that count, per the report. Open, no fix in the data.
- **Subagent turn-limit reporting** (#22323, 14 comments): a subagent reports `status: "success"` after hitting MAX_TURNS. Open, marked need-retesting.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

## What changed

No releases or pull requests landed in the last 24 hours, so nothing shipped. All items below are open feature requests, not delivered changes.

- **Persist `/add-dir` directories** ([#2284](https://github.com/github/copilot-cli/issues/2284)): requested so allowed directories survive session end. Today they are session-scoped only. A related request ([#1740](https://github.com/github/copilot-cli/issues/1740)) for persisting `/cwd` and `/add-dir` in a config file is already closed.
- **Disable Esc-Esc prompt clearing** ([#5610](https://github.com/github/copilot-cli/issues/5610)): vim-mode users pressing Esc twice for normal mode lose unsent prompts.
- **Configurable decision model for assisted approval** ([#5608](https://github.com/github/copilot-cli/issues/5608)): requests a lighter model for permission reviews, reported at roughly 0.1 AI credits per call.

## Worth knowing

- **Permission limits are bypassable** ([#5614](https://github.com/github/copilot-cli/issues/5614)): the author reports `--deny-tool`, working-directory boundaries and plan mode block the plain route but not alternative routes. No fix in the data.
- **`sandbox` and `disabledSkills` ignored** ([#5615](https://github.com/github/copilot-cli/issues/5615)): the author reports SDK sessions ignore these settings, and blocking `preToolUse` hooks fail open on timeout. No fix in the data.
- **Windows resize closes sessions** ([#5616](https://github.com/github/copilot-cli/issues/5616)): dragging the chat column can end the active session on Windows. No fix in the data.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

**What changed**

`opencode run` and `opencode mini` now resolve their directory from the process working directory instead of the inherited `PWD` environment variable. This fixes callers like systemd `WorkingDirectory` and `subprocess(cwd=...)` that spawn without updating `PWD` (issue #56386, PR #67047).

MCP connections now fall back to the legacy protocol when a slow stdio server refuses `initialize` within the 5-second probe window. Proposed in PR #66595, this addresses regressions introduced by #65282.

Web search with `"provider": "random"` is fixed to rotate providers on quota and other provider errors, not only on HTTP 429. Issued as #60176, resolved in PR #66881.

**Worth knowing**

A restarted, idle OpenCode Desktop service leaks about 16 MiB of heap per local plugin file reload (issue #66944, 18 comments). The growth is independent of the plugin cleanup timeout, so plugin authors cannot work around it.

On Linux, MCP HTTP handlers can read an empty registry on a cold directory, making the first `opencode mcp list` report "No MCP servers configured" (issue #54192, 9 comments).

On Windows, timed-out or aborted `bash` tool commands stay alive under the `opencode-pty.exe` daemon (issue #66617, 8 comments).

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

**What changed**

MCP `2026-07-28`, the stateless protocol revision, is added to `pi-mcp` and Pi's MCP extension in PR #12652 (closed). Servers on earlier versions keep working as before, so this only matters when you connect a server that already speaks the new revision.

A `/reload` or resume no longer reorders the system prompt's tool list when an extension registers a tool late, fixed in PR #12662 for issue #12547. That ordering change caused the next Anthropic request to miss the prompt cache. The fix matters if you reload code mid-session with extensions that register tools after an await.

Codemode no longer crashes with `guidelines.flatMap is not a function` when an MCP tool supplies a non-array `promptGuidelines`; guarded in PR #12659 for issue #12660.

**Worth knowing**

Issue #12150 (open, 5 comments): a malformed `codemode` call with empty arguments `{"":""}` poisons the session. Pi rejects the call locally, but the report says the session stays affected. A fix is proposed in #12521, which awaits maintainer approval.

Issue #12588 (open): `pi auth check --no-refresh` reports `ready` and exits 0 for an expired OAuth access token when a refresh token is stored, so scripts can trust a stale credential. Reported on 1.6.0; no fix in the data.

Issue #12572 (open): auto-compaction fails permanently when the char-based token estimate undercounts, reported on 1.6.1 with a CJK transcript.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

**What changed**

Hosted Harness now recovers interrupted Turns after Broker failover, resuming the original Turn once its result and checkpoint are verified ([PR #18455](https://github.com/QwenLM/qwen-code/pull/18455)). This matters when a Broker dies mid-Turn and you need the Turn to finish rather than restart.

v0.29.0 shipped, and SDK TypeScript v0.1.40 bundles CLI version 0.29.0. Update both together if you depend on a matching CLI in the SDK.

The `/advisor` model picker corrupts `advisorModel` in `settings.json` by appending a null byte and URL (issue [#18562](https://github.com/QwenLM/qwen-code/issues/18562), 4 comments, reported on 0.28.7). No fix appears in the data; if you use `/advisor`, check the value after picking.

**Worth knowing**

Gemini 2.5 Pro, Flash, and Flash-Lite are capped at 8K output tokens instead of 64K, because the output table only lists Gemini 3 and 4 (issue [#18629](https://github.com/QwenLM/qwen-code/issues/18629)). The user report says this overrides the bundled catalog. No fix in the data.

Kimi Code's bare K3 names (`k3.1-pro`, `k3.1-pro-highspeed`, `k3-256k`) get a 32K output limit instead of 128K (issue [#18627](https://github.com/QwenLM/qwen-code/issues/18627)). No fix in the data.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/BuhDuy256/agents-radar).*