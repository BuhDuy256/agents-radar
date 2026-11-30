# AI CLI Tools Community Digest 2026-11-30

> Generated: 2026-11-30 07:58 UTC | Tools covered: 7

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

**Skills in flight as of 2026-11-30**

**mcp-builder — fix for mcp>=2 client imports** (PR #1742, open)
Repairs `connections.py` so `mcp-builder` works with `mcp>=2.0.0`, where `streamablehttp_client` was renamed to `streamable_http_client` and custom HTTP headers moved to `create_mcp_http_client`. Reach for it if you use the MCP builder skill against a recent MCP SDK; the author reports it fixes issue #1668.

**skill-creator — trigger-eval and Windows fixes** (PR #1298, open)
Isolates per-worker command probes, replaces failing `select()` pipe reads on Windows, and stops unrelated tools from aborting the scan. It also separates runtime failures from genuine non-triggers, which the author says otherwise passes negative examples and skews optimization scores.

**docx — LibreOffice timeout now reported as an error** (PR #1792, open)
`accept_changes.py` returns an error when `soffice` times out and only reports success after verifying the output DOCX has no leftover `w:ins`, `w:del`, `w:moveFrom` or `w:moveTo` revision marks. Use it when you need to trust that accepting tracked changes actually completed.

**Open requests**

Community skills are being published under the `anthropic/` namespace and impersonating official skills, which one user (issue #492, 46 comments) argues lets people grant elevated permissions to skills they believe are first-party.

---

**What changed**

No releases shipped in the last 24 hours. One fix is proposed: PR #65344 corrects a premature `return` in `scripts/sweep.ts`'s `markStale()` that stopped pagination early, and adds a `--debug` flag to `scripts/auto-close-duplicates.ts`. It is open, not merged.

Issue #52517 (Mermaid code blocks not rendering in the Claude Code tab of the Desktop app) was closed on 2026-11-30 after 23 comments.

**Worth knowing**

Bypass permissions no longer skips every prompt: since 2026-10-20, `mcp__ccd_session__start_session` raises "Allow Claude to start the session?" even in Bypass mode, so `own_initiative` needs two approvals (issue #103832, open, 18 comments).

Auto mode missed `git reset --hard` when it appeared on the third line of a multi-line Bash command, letting it run without confirmation and discard uncommitted changes (issue #97881, open, has repro).

On Windows, pasting into the prompt does nothing since 2.1.317 (issue #106960, open, regression).

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

**What changed**

No releases shipped in the last 24h. Merged or closed PRs on 2026-11-30 are the only concrete changes:

- **TUI preferences now load from configuration layers.** PR [#64650](https://github.com/openai/codex/pull/64650) and [#64645](https://github.com/openai/codex/pull/64645) stop deriving `LocalSettings` from core `Config` and reload them from the effective layers while preserving the transcript. Matters if you edit config mid-session and expect the TUI to pick it up.
- **TUI Git diff stops dropping untracked files.** PR [#64616](https://github.com/openai/codex/pull/64616) reads NUL-delimited paths from `git ls-files`, fixing omissions when Git quotes filenames or names have leading/trailing whitespace. Matters when reviewing untracked work before a commit.
- **MCP HTTP header helpers can receive selected env vars.** PR [#64672](https://github.com/openai/codex/pull/64672) lets a helper read a host setting such as `HTTPS_PROXY` while the rest of the environment stays restricted. Matters for proxied local MCP servers.

**Worth knowing**

- Windows Codex desktop loses the permission and execution-location selectors in new ChatGPT Work conversations, and Max reasoning effort disappears ([#62943](https://github.com/openai/codex/issues/62943), 46 comments). No fix in the data.
- Codex CLI 0.171.0 ignores `file_opener`, so local file links open in the sidebar viewer instead of your OS app ([#62732](https://github.com/openai/codex/issues/62732)). Open.
- Codex desktop sampling requests return HTTP 200 then close with "Selected model is at capacity", followed by ~300s retries ([#64598](https://github.com/openai/codex/issues/64598)). Open.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

**What changed**

No releases in the last 24h, so nothing is shipped. Three fixes are in development:

- PR #30521 fixes headless `--output-format stream-json` mode, where a failed `run_shell_command` was emitted as `tool_result` with `"status": "success"` and no exit code. Scripts consuming stream-json can then detect shell failures. Not merged yet.
- PR #30504 forwards `setProtocolVersion` and `sessionId` from `McpComplianceTransport`, so MCP requests carry the `MCP-Protocol-Version` header. Without it, stateless MCP servers rejected later requests.
- PR #30551 fixes `safeJsonStringify`, which kept every visited object in a global `WeakSet` and dropped shared non-circular references. This affected OpenTelemetry metrics with reused arrays.

**Worth knowing**

- Issue #22323 (14 comments): `codebase_investigator` reports `status: "success"` and `Termination Reason: "GOAL"` after hitting MAX_TURNS. Scripts parsing that status can't tell success from interruption. Open, tagged `status/need-retesting`.
- Issue #21409 (8 comments, 8 👍): the generalist agent hangs indefinitely on simple tasks like folder creation. No fix in the data.
- Issue #20079: a subagent file under `~/.gemini/agents/` is ignored if it's a symlink.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

**What changed**

No releases or pull requests landed in the last 24 hours, so there is no new behavior to adopt today.

**Worth knowing**

- **GHE.com updater failures (#5571, open, 3 comments).** On Windows PowerShell with GitHub Enterprise Cloud on a `*.ghe.com` host, the updater fails with "GitHub credential owner did not provide a token." It reproduced on CLI 1.0.115-4, -7, and -8. The author's workaround is to add a GitHub credential.

- **Drive MCP OAuth not attached (#3838, open, 13 comments).** Drive MCP connects and the OAuth browser flow reports success, but tool calls still fail with "missing required authentication credential." Reported on CLI 1.0.63 via Homebrew. No fix is stated in the data.

- **Background subagent stuck running (#4850, open, 3 comments).** A background review subagent stayed marked running past 15 minutes at 100 completed tool calls, and the parent session never received a result. No fix is stated in the data.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

**What changed**

OpenCode v2.4.3 adds Desktop Automations: open Automations from the sidebar or Home to see scheduled and event-driven automations across servers, see which session each wakes, and pause, resume, or delete them.

Proposed: PR #66366 adds `experimental.stream_delta_interval_ms` so you can set the batch window between published `session.text.delta` events.

Proposed: PR #67282 persists plugin activation toggles from `/plugins` in the TUI config, so disabled plugins stay disabled.

**Worth knowing**

Permission checks are inconsistent: issue #56288 (6 comments, reproduced) reports the `external_directory` "ask" rule applies to file tools but not `shell`.

Prompt caching breaks after a location reload: issue #67116 (4 comments) reports requests for a plugin-provided model keep resolving to the disposed plugin generation's SDK. No fix in the data.

Desktop Browser on Windows 11 flashes then goes black: issue #67283 (4 comments). No fix in the data.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

**What changed**

No releases in the last 24h, so these are in‑flight fixes.

- PR #12677 fixes prefilled input fields placing the cursor before the text. `/model son` now opens with the cursor after `son`, so typing `net` gives `sonnet` instead of `netson`. This closes issue #12676.
- PR #12673 lets codemode scripts shadow `tools` and `console` like other globals, removing the `invalid redefinition of parameter name` syntax error from a top‑level `const tools`. Closes issue #11226. That PR is closed and not yet released.
- Issue #5366, supporting branch deletion in `/tree` with `shift-d`, is closed.

**Worth knowing**

- Failed auto‑compaction can resume work and retry indefinitely, hitting the model's 128k output limit each cycle (issue #12483, p0, open). The reporter says it continued until manually stopped. No fix in the data.
- Pasting ANSI output leaves escape sequences in the prompt, and an unterminated bracketed paste wedges the editor so Ctrl+C stops responding (issue #11383, open). Affects `pi-tui` 1.4.0 users. No fix in the data.
- Skill `allowed-tools` documentation doesn't explain the format or whether MCP tools are supported (issue #12675, closed).

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

**What changed**

- **v0.29.1 released**, with the release notes referencing a Hosted Harness change: Sessions can now be claimed over a work poll instead of round-robin placement. The setting is opt-in and off by default ([#18592](https://github.com/QwenLM/qwen-code/pull/18592), [#18624](https://github.com/QwenLM/qwen-code/pull/18624)). Scheduled in v0.29.0-nightly.20261129.d038c00f and desktop-v0.29.1; SDK TypeScript v0.1.41 bundles CLI 0.29.1.

- **Proposed, not released:** pull scheduling for the Hosted Harness is still in development ([#18514](https://github.com/QwenLM/qwen-code/issues/18514), [#18722](https://github.com/QwenLM/qwen-code/pull/18722)). [#18705](https://github.com/QwenLM/qwen-code/pull/18705) makes pull-held Turns stream-free but notes no deployment marks a placement pull-held yet, so behavior is unchanged.

**Worth knowing**

- `/advisor` model picker corrupts `advisorModel` in `settings.json` on 0.28.7 — writes `"openai:<model>\u0000https://..."`, a null byte plus URL, preventing advisor initialization ([#18562](https://github.com/QwenLM/qwen-code/issues/18562)). Open, 5 comments, no fix in the data.

- Subagent worktree cleanup deletes gitignored deliverables: a foreground subagent's `reports/result.csv` disappeared with the worktree and branch after success ([#18651](https://github.com/QwenLM/qwen-code/issues/18651)). Open, 5 comments.

- Auto mode renders only one approval dialog for a parallel subagent batch; the rest orphan and freeze the batch ([#17332](https://github.com/QwenLM/qwen-code/issues/17332)). Open, P1, 4 comments.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/BuhDuy256/agents-radar).*