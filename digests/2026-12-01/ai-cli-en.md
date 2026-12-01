# AI CLI Tools Community Digest 2026-12-01

> Generated: 2026-12-01 15:53 UTC | Tools covered: 7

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

**mcp-builder: support mcp>=2 streamable_http_client and custom headers**
Fixes the mcp-builder skill, which breaks on mcp>=2 because `streamablehttp_client` was renamed to `streamable_http_client` and headers must now be passed via `create_mcp_http_client`. Open, unmerged: anthropics/skills PR #1742.

**skill-creator: isolate trigger evals and handle Windows and runtime failures**
Corrects false negatives in trigger evaluation, where parallel worker probes compete, `select()` on subprocess pipes fails on Windows, and runtime failures are misread as non-triggers. Open, unmerged: anthropics/skills PR #1298.

**Add notion-spec-to-implementation and quantitative-resume-auditor skills**
Proposes two new community skills: one turns Notion spec pages into implementation tasks with acceptance criteria, the other audits resumes on quantitative grounds. Open, unmerged: anthropics/skills PR #1245.

**Open requests**

Community skills distributed under the `anthropic/` namespace impersonate official Anthropic skills, which the reporter says lets users grant elevated permissions to skills they believe are official — anthropics/skills Issue #492.

---

**What changed**

`/code-review` now reads a REVIEW.md from the root of your repository's default branch, so local reviews apply the same rules as the review you would run on GitHub. ([v2.1.333](https://github.com/anthropics/claude-code/releases))

The workflow can now stop one running agent while the others keep going, instead of ending the whole run to kill a single agent.

Gateway users get a spend limit error that names the cause (`error.details.error_code: spend_limit_rea…`), so a blocked request is easier to diagnose than a generic failure.

**Worth knowing**

Issue [#113029](https://github.com/anthropics/claude-code/issues/113029) reports that loading `mcp__claude-in-chrome__*` tools through ToolSearch rewrote more than half the prompt cache in 25 of 48 cases; the author says other deferred tools did not. Issue [#112762](https://github.com/anthropics/claude-code/issues/112762) reports the same cache invalidation on first load of Claude-in-Chrome tools. Both are open, both affect long sessions, and the data shows no fix linked to either.

Issue [#109838](https://github.com/anthropics/claude-code/issues/109838) reports a desktop Code tab mod's styling missing on the new-session screen until the first message; open, no fix in the data.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

**What changed**

- Five Rust alpha releases shipped: `rust-v0.174.0-alpha.10` through `alpha.14`. All are pre-release; no stable features are documented in the data.
- PR #64976 fixes relative `TMPDIR` resolution in the Linux filesystem sandbox, where `:tmpdir` rules could apply to a different directory than the executor's working directory. Marked CLOSED.
- PR #64893 rejects tar entries containing a colon in any path component on Windows, blocking extraction outside the plugin bundle staging directory. Marked CLOSED.

**Worth knowing**

- Issue #41220 tracks reports of subscription quota or credits depleting faster than the user's baseline predicts; 112 comments, 23 👍. No fix is documented in the data.
- Issue #62967 reports macOS Desktop 26.1117.41037 ignores enabled network access and forces `CODEX_SANDBOX_NETWORK_DISABLED=1`, breaking network access for local work. 29 comments; no fix shown.
- Issue #64598 reports HTTP 200 then a closed stream with "Selected model is at capacity," a ~300s retry delay, and 46% success over six days. 12 comments; no fix shown.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

**What changed**

- v0.73.0-nightly.20261201.g60f8082b1 shipped as the new nightly, versus the previous v0.73.0-nightly.20261130.g60f8082b1. The changelog lists a fix in core: quoting the IDE CLI command path (PR #30390, originally merged 2026-11-30). It matters if you run `/ide install` on Windows with VS Code under a path containing spaces.

- Proposed PR #30415 adds a time limit to `google_web_search` and stops retries on abort, addressing a hang reported in issue #29594. If landed, you would no longer wait minutes or indefinitely on one stalled tool call; the PR is still open, not released.

- Proposed PR #30557 includes bounded initial output plus a tool hint when a shell command moves to the background, fixing #30544, where `llmContent` omitted captured output. Still in review.

**Worth knowing**

- Issue #21409 (8 comments, 8 👍) reports the generalist agent hangs forever, including on simple folder creation, until the user cancels; instructing the model not to defer to subagents avoids it. No fix in this data.

- Issue #22323 (14 comments) says a subagent that hits MAX_TURNS reports `status: "success"` and `Termination Reason: "GOAL"`, hiding the interruption. Open, needs retesting.

- Issue #21968 (7 comments) reports Gemini rarely uses custom skills or subagents unless told explicitly. Open.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

**What changed**

v1.0.118 ships a folded transcript by default: each run of tool calls collapses into one row. Press Ctrl+O to cycle collapsed, grouped and detailed views, or set the mode persistently with `/settings timelineExpansion`. Matters when long tool-heavy sessions scroll too fast to follow.

v1.0.118 adds an SDK session option to exclude session-owned extensions while keeping other extension sources available. Matters when embedding the CLI and you need control over which extensions load.

**Worth knowing**

Plugin hooks from a marketplace (`sessionStart`, `preToolUse`, `Stop`) stopped running on Windows after the 1.0.112 → 1.0.114 update and are still broken in 1.0.115 and 1.0.117, per issue #5621. No fix is present in the data.

Non-interactive runs on 1.0.117 omit `edit` from the model tool catalog even when passed via `--available-tools`, so the model receives only `view`, `rg` and `glob` (issue #5620). No fix is present in the data.

Sandbox credential proxy leaf certificates lack an Authority Key Identifier, so Python 3.13+ with `VERIFY_X509_STRICT` rejects them (issue #5619). No fix is present in the data.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

**What changed**

No releases in the last 24h.

Two fixes are proposed, not shipped. PR #67531 scopes composer Up/Down history to the current session, closing #52154 (12 comments); today the keys recall prompts sent in other sessions. PR #67546 resyncs the Inbox sidebar when sessions are archived via `PATCH /api/session/:sessionID` or another client, closing #67548; stale rows currently stay visible until clicked. PR #67552 makes `execute` with `background: true` fail on syntax errors before starting a job.

**Worth knowing**

- #62529 (20 comments): OpenCode 2.2.5 on macOS rejects even "Hello" with a ChatGPT subscription-sharing limit error, though the ChatGPT Usage page shows allowance remaining. Open, no fix in the data.
- #52266 (15 comments): on Windows, every spawned console process flashes a black window, roughly one per second, because `CREATE_NO_WINDOW` is not passed. Open, re-reported.
- #67525 (6 comments): a desktop user says Hy4 flash Free was selected but requests used Step 5 and consumed OpenCode Go quota. Open.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

**What changed**

No releases in the last 24h, so nothing shipped. Two fixes were proposed for Windows terminal handling. PR #12369 (closed) passes long Git Bash commands through an environment variable instead of the command line, fixing silent truncation past 8,186 characters reported in issue #12340. PR #12701 (closed) explains the exit and cleans up state when the terminal connection drops, addressing issue #12317 where a single EIO/EPIPE killed the agent mid-turn on Windows.

For Bedrock users, PR #12574 (closed) extends retry to the "Too many tokens" throttle, which was not retried before (#12573).

**Worth knowing**

Large transcripts re-render every frame in fullscreen, saturating one core on resize; reported on Windows Terminal with 2 logical cores and 21 comments (#9549, open, no fix in the data).

`cross-spawn` is pinned at 7.0.6 in pi-coding-agent 1.7.0 and pi-mcp, affected by critical advisory GHSA-ghv9-86vm-4v8m (Windows batch-file command injection). Bump to 7.1.x (#12722, closed; #12729, closed).

Input dialogs and `/tree` search drop shifted printable keys on terminals using xterm `modifyOtherKeys` (#12727, open; PR #12728 open).

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

**What changed**

v0.29.1-nightly.20261201.1948bd1f fixes CI transcript rendering: legacy fetches now route through a proxy, npm registry mirror, and verified cache ([release](https://github.com/QwenLM/qwen-code/releases)). It enables transcript rendering to survive registry and proxy restarts; it matters if your pipeline builds transcripts behind a proxy.

**Worth knowing**

`qwen serve` can hang: a single `run_shell_command` with a large heredoc (e.g. an 18 KB script) makes `PermissionManager.evaluateCompoundCommand` re-parse the command in WASM hundreds of times, pinning one CPU core for minutes until the ACP child is SIGKILLed ([#18857](https://github.com/QwenLM/qwen-code/issues/18857), 5 comments, v0.29.1, Node v26.12.1, Linux x86_64). No fix in the data; avoid large heredocs via `run_shell_command`.

MCP OAuth to GitHub's remote server (`https://api.githubcopilot.com/mcp/`) cannot complete on 0.29.0: DCR re-discovery truncates the legacy issuer to its origin, and there is no static clientId for httpUrl servers ([#18694](https://github.com/QwenLM/qwen-code/issues/18694), 4 comments). No fix in the data.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/BuhDuy256/agents-radar).*