# Bản tin cộng đồng công cụ AI CLI 2026-12-05

> Tạo lúc: 2026-12-05 07:29 UTC | Công cụ theo dõi: 7

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenAI Codex](https://github.com/openai/codex)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [GitHub Copilot CLI](https://github.com/github/copilot-cli)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Pi](https://github.com/earendil-works/pi)
- [Qwen Code](https://github.com/QwenLM/qwen-code)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Báo cáo chi tiết từng công cụ

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Điểm nóng cộng đồng Claude Code Skills

> Nguồn dữ liệu: [anthropics/skills](https://github.com/anthropics/skills)

**mcp-builder — sửa lỗi hỗ trợ HTTP client cho mcp>=2** (PR #1742, đang mở)
Cập nhật `skills/mcp-builder/scripts/connections.py` cho `mcp>=2.0.0`, khi `streamablehttp_client` được đổi tên thành `streamable_http_client` và header tùy chỉnh chuyển sang `create_mcp_http_client` / `http_client`. Dùng khi kết nối mcp-builder hỏng với SDK 2.x hoặc cần header HTTP tùy chỉnh.

**skill-creator — sửa lỗi phân tích YAML frontmatter** (PR #1997, đang mở)
Sửa `parse_skill_md` để phần đánh giá và tối ưu mô tả đọc metadata khớp với YAML gốc trong `SKILL.md`, thay vì tự tay gỡ dấu ngoặc kép và nối các dòng tiếp diễn. Liên quan khi mô tả có ngoặc kép hoặc ký tự escape khiến đầu vào eval bị lệch.

**webapp-testing — báo cáo đúng textarea và select** (PR #1976, đang mở)
Trong `element_discovery.py`, fallback `text` giờ chỉ áp dụng cho `input`; `textarea` và `select` báo cáo đúng tên thẻ của chúng. Sửa #1891.

**Yêu cầu đang mở**

Người dùng báo cáo rằng `run_eval.py` trong `skill-creator` không bao giờ kích hoạt skill qua `claude -p`, cho thấy tỷ lệ kích hoạt 0% trên mọi truy vấn (Issue #556, đang mở, 13 bình luận). Một báo cáo liên quan cho biết các worker song song khớp chéo UUID của skill và tạo ra tỷ lệ kích hoạt âm tính giả mỗi khi `--num-workers > 1` (Issue #1352, đang mở).

---

**Điều gì đã thay đổi**

v2.1.337 ra mắt với tính năng cài plugin ngay từ terminal. Bạn có thể chạy `/plugin install <địa chỉ git>` và dán địa chỉ `git@`, `https://`, hoặc `owner/repo` để cài plugin. Điều này hữu ích nếu bạn quản lý plugin trên nhiều máy và muốn bỏ qua bước thiết lập thủ công.

Bản phát hành này cũng thêm đường dẫn file có thể bấm vào trong Markdown của mod, spinner cho `Progress` đang chạy, cùng `overflowY="scroll"` cho pane của mod và các chord chưa gán trong `ui.key`.

**Đáng lưu ý**

Issue #113588 báo rằng từ bản desktop 18.19841.1 (2026-12-02), side session trong tab Code không còn ghi hoặc sửa được file trong thư mục `.claude/` của dự án. Hook PreToolUse:Write từ chối với lỗi "is in this folder" (tác giả: ErikGenibo, 6 bình luận, 4 👍). Chưa có bản sửa nào trong dữ liệu.

Issue #93967 đã đóng: `claude auth login` và `claude setup-token` thất bại trên Windows với lỗi OAuth 403 "missing user:profile scope."

Issue #20536 vẫn mở: `bypassPermissions` trong `~/.claude/settings.json` bị bỏ qua trong extension VS Code, vốn vẫn hỏi từng lệnh một.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

**Những thay đổi**

Chín bản alpha phát hành trong 24 giờ, từ `rust-v0.176.0-alpha.4` đến `alpha.16`. Không có bản stable, nên không có gì đảm bảo cho môi trường production. Theo dõi nếu bạn dùng các bản pre-release.

PR #65815 (đã đóng) thêm tham số thử nghiệm `useSearchMcp` vào `thread/start`, `thread/resume` và `thread/fork`, cho phép client app-server chọn Search MCP hoặc tìm kiếm web gốc theo từng thread.

PR #65812 (đã đóng) đặt `omit_skill_descriptions` làm mặc định, chỉ giữ tên và đường dẫn skill trong catalog. Các skill dựa vào mô tả để chọn có thể cần đặt `features.omit_skill_descriptions` thành `false`.

**Đáng chú ý**

Issue #64598 (21 bình luận) báo cáo phản hồi HTTP 200 rồi stream đóng và thông báo "Selected model is at capacity", với thời gian thử lại khoảng 300 giây và tỷ lệ thành công 46% trong sáu ngày. Dữ liệu chưa có bản sửa.

Issue #60778 (42 bình luận) báo cáo Codex trên iOS hiển thị "No tasks yet" trong khi kết nối host vẫn xanh; các hội thoại hiện có vẫn truy cập được qua tìm kiếm. Dữ liệu chưa có bản sửa.

Issue #64238 (16 bình luận) báo cáo tác vụ dừng lại ở thông báo "Extra care for cybersecurity" mà không nêu hành động gây ra.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

**Thay đổi gì**

Bản nightly v0.73.0-nightly.20261205.g8ba1fdb29 tung ra bản refactor Docker đóng gói CLI trên runtime Node 22 sạch, nhiều tầng ([PR #30601](https://github.com/google-gemini/gemini-cli/pull/30601)). Image giờ chứa `bundle/` của esbuild và native module dựng sẵn thay vì tarball toàn workspace và `node_modules`. Điều này quan trọng nếu bạn tự dựng sandbox image.

Một bản sửa cho lỗi khôi phục checkpoint đang được đề xuất: `performRestore` sẽ giữ nguyên UI và lịch sử model khi khôi phục thất bại, thay vì chạy lại tool của checkpoint sau lỗi ([PR #30496](https://github.com/google-gemini/gemini-cli/pull/30496)). Vẫn đang mở, chưa phát hành.

`/terminal-setup` nhận keybindings JSONC (có comment, dấu phẩy cuối) được đề xuất trong [PR #30632](https://github.com/google-gemini/gemini-cli/pull/30632), sửa lỗi thiết lập VS Code.

**Đáng chú ý**

Agent đa dụng treo vô hạn ở các tác vụ đơn giản như tạo thư mục, kể cả sau một giờ; tắt deferral của subagent thì tạm tránh được (issue [#21409](https://github.com/google-gemini/gemini-cli/issues/21409), 8 bình luận). Dữ liệu chưa có bản sửa.

Khôi phục MAX_TURNS của subagent báo `status: "success"` và `Termination Reason: "GOAL"` dù đã chạm giới hạn lượt trước khi phân tích, che mất gián đoạn (issue [#22323](https://github.com/google-gemini/gemini-cli/issues/22323), 14 bình luận). Dữ liệu chưa có bản sửa.

Gemini được cho là né custom skill và subagent trừ khi được chỉ định rõ ràng (issue [#21968](https://github.com/google-gemini/gemini-cli/issues/21968)).

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

**Thay đổi gì**

Tổ chức giờ có thể bắt buộc sandbox enforcement với allow-all mode, kể từ v1.0.122-1. Thay đổi này cho phép admin hạn chế một thiết lập dễ dãi cho đến khi sandbox hoạt động, trong khi các công cụ bên ngoài vẫn được cấp quyền riêng. Điều này quan trọng khi triển khai allow-all trong môi trường được quản lý.

Browser Use cập nhật lên 0.3.0 trong v1.0.122-1. Prompt giờ mang theo tên browser profile, xử lý iframe và screenshot đáng tin cậy hơn, và điều hướng back/forward đã được sửa. Điều này quan trọng nếu agent của bạn điều khiển trình duyệt.

v1.0.122-0 thêm `workspaceIndependent: true` vào MCP config. Các MCP server cục bộ đủ điều kiện sau đó tải nhanh hơn giữa các workspace. Đặt nó trong MCP config của bạn để chọn tham gia.

**Đáng chú ý**

Các máy Windows Enterprise trong chế độ PowerShell ConstrainedLanguage (AppLocker/WDAC) vẫn lỗi: mọi lệnh trả về exitCode=1 hoặc bị hủy khi có initScripts ([#5679](https://github.com/github/copilot-cli/issues/5679), [#4683](https://github.com/github/copilot-cli/issues/4683)). Chưa có bản sửa trong dữ liệu.

`--add-dir` bị bỏ qua đối với quyền đường dẫn khi dùng `--acp`, nên chỉ thư mục làm việc được tin cậy ([#5678](https://github.com/github/copilot-cli/issues/5678)). Đang mở, chưa có bản sửa.

MCP OAuth discovery bỏ qua header của server đã cấu hình, làm hỏng các server đứng sau gateway yêu cầu header key ([#5674](https://github.com/github/copilot-cli/issues/5674)). Đang mở, chưa có bản sửa.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

**Những thay đổi**

- **v2.4.5 giữ MCP tools khả dụng sau khi mất kết nối.** Các tool kết nối lại ở lần gọi tiếp theo, và session mới bắt đầu từ danh sách tool đã lưu của mỗi server thay vì chờ kết nối trực tiếp ([#67926](https://github.com/anomalyco/opencode/pull/67926)). Điều này quan trọng khi một MCP server khởi động lại giữa session.
- **Đề xuất sửa: server `mcp.<name>` ở cấp cao nhất mất thiết lập `protocol`.** Ghim `protocol` trong cấu trúc đó không có tác dụng, khác với `mcp.servers.<name>` ([#68432](https://github.com/anomalyco/opencode/issues/68432)); PR [#68434](https://github.com/anomalyco/opencode/pull/68434) đang mở.
- **Đề xuất sửa: kéo thả thư mục trên desktop thất bại với lỗi "Request failed".** Kéo một thư mục từ Finder vào composer không thêm được tệp đính kèm; PR [#68426](https://github.com/anomalyco/opencode/pull/68426) đính kèm theo đường dẫn thay vì vậy ([#68424](https://github.com/anomalyco/opencode/issues/68424)).

**Đáng chú ý**

- Trên Windows, mỗi tiến trình console mà opencode khởi tạo đều nháy một cửa sổ đen, khoảng một lần mỗi giây với `git.exe` ([#52266](https://github.com/anomalyco/opencode/issues/52266), 17 bình luận). Dữ liệu chưa có bản sửa.
- Tệp đính kèm ảnh AVIF hiện nhãn `[Image N]` nhưng bị âm thầm loại khỏi yêu cầu gửi tới model ([#41722](https://github.com/anomalyco/opencode/issues/41722)). Dữ liệu chưa có bản sửa.
- Trên desktop, chuyển session rồi quay lại làm vị trí cuộn nhảy xuống cuối ([#55699](https://github.com/anomalyco/opencode/issues/55699)). Dữ liệu chưa có bản sửa.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

## Thay đổi gì

**Chế độ JSON giờ trả về trạng thái lỗi của agent.** Đề xuất trong PR #12837 và được báo trong issue #12208, chế độ in văn bản vốn đã thoát với mã 1 khi tin nhắn của trợ lý có `stopReason: "error"`, trong khi `pi --mode json` thoát với mã 0. Các script kiểm tra mã thoát sẽ phát hiện được lỗi. Điều này quan trọng nếu bạn bọc Pi trong CI hoặc automation shell.

**Adapter Bedrock không còn âm thầm bỏ qua fetch tùy chỉnh.** PR #12822 (đã đóng) khiến `bedrock-converse-stream` từ chối `StreamOptions.fetch` thay vì bỏ qua, vì AWS SDK dùng request handler riêng. Những ai nhúng Pi để định tuyến hoặc trace request giờ nhận được lỗi rõ ràng thay vì im lặng không làm gì.

**Timeout bash trên Windows bỏ rơi tiến trình pipeline.** Issue #9129 báo rằng `killProcessTree` chạy `taskkill /F /T /PID` trên PID của bash, bỏ sót các giai đoạn pipeline trung gian của MSYS2. Đang mở, dữ liệu chưa có bản sửa.

## Đáng chú ý

**`cacheWarming: "idle"` không bao giờ kích hoạt khi một extension xử lý `turn_end` và context giữ tin nhắn tùy chỉnh hoặc compaction.** Issue #10956, 20 bình luận, sáu lượt 👍. Nguyên nhân được nêu: `cacheCon…` bị cắt trong dữ liệu. Đang mở.

**Undici bị ghim ở 8.12.4 trong `@earendil-works/pi-coding-agent` 1.8.0.** Issue #12835 và #12834 (đều đã đóng) báo có 13 advisory được sửa trong 8.14.1, gồm cả lỗ hổng TLS mức cao. Cả hai đều đóng mà không phân loại.

**MCP stdio server vẫn sống khi host đóng cưỡng bức trên Windows.** Issue #12749, đang mở.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

**Có gì thay đổi**

- **Nightly v0.29.4-nightly.20261204.dc0f3308** đã phát hành. Ghi chú của bản này đánh dấu thiết kế Rust session scanner đã được triển khai (PR #19117) và bắt đầu sửa lỗi ngừng kích hoạt một managed agent. Chỉ có ở nightly; không phải bản phát hành ổn định.
- **A2A task recovery mới chỉ được đề xuất, chưa phát hành.** PR #19224 sẽ trả về lỗi có thể thử lại `-32012` khi đọc transcript thất bại, để một lỗi filesystem tạm thời không còn làm hỏng vĩnh viễn một A2A task đã hoàn thành (issue #13738). Đáng quan tâm nếu bạn poll các A2A task dựa trên session.
- **MiniMax-M4 được đề xuất làm provider preset.** PR #19152 sẽ thêm nó với cửa sổ context 1.000.000 token và đầu vào text/image/video. Chưa được merge.

**Đáng chú ý**

- **Transcript lớn làm hỏng session.** Issue #13113 báo cáo các session có transcript `.jsonl` vượt quá giới hạn index hardcoded 256 MiB trở nên không mở được; file_history_snapshot tăng theo bậc hai. Các session Web Shell trên 256 MiB hiển thị "Preview unavailable · Retry preview" mãi mãi (issue #18913). Chưa có fix trong dữ liệu.
- **`qwen serve` event-loop bị đóng băng.** Issue #18489 báo cáo v0.28.7 đóng băng event loop 6–8 phút do `regularFiles.includes` chạy O(N²) trên snapshot 300k file. PR #19215 đề xuất backoff cho các lần thử lại worktree retention.
- **WebShell có thể đánh dấu shell tool là thất bại khi approval được giải quyết trước kết quả tool** (issue #19192). Runtime sau đó ghi nhận thành công, nhưng card vẫn giữ trạng thái thất bại.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/BuhDuy256/agents-radar) tự động tạo.*