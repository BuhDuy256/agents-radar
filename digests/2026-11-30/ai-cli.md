# Bản tin cộng đồng công cụ AI CLI 2026-11-30

> Tạo lúc: 2026-11-30 07:58 UTC | Công cụ theo dõi: 7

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

**Kỹ năng đang xử lý tính đến 2026-11-30**

**mcp-builder — sửa lỗi import client mcp>=2** (PR #1742, đang mở)
Sửa `connections.py` để `mcp-builder` hoạt động với `mcp>=2.0.0`, trong đó `streamablehttp_client` được đổi tên thành `streamable_http_client` và các HTTP header tùy chỉnh chuyển sang `create_mcp_http_client`. Dùng bản này nếu bạn chạy skill MCP builder với MCP SDK gần đây; tác giả cho biết nó khắc phục issue #1668.

**skill-creator — sửa trigger-eval và Windows** (PR #1298, đang mở)
Cô lập từng probe lệnh theo worker, thay thế các lần đọc pipe `select()` bị lỗi trên Windows, và ngăn các công cụ không liên quan làm hỏng quá trình quét. Bản này cũng tách lỗi runtime khỏi trường hợp thực sự không kích hoạt — tác giả nói nếu không tách thì các ví dụ âm tính bị tính là đạt và làm lệch điểm tối ưu.

**docx — timeout LibreOffice giờ báo thành lỗi** (PR #1792, đang mở)
`accept_changes.py` trả về lỗi khi `soffice` hết thời gian chờ, và chỉ báo thành công sau khi kiểm tra DOCX đầu ra không còn dấu revision `w:ins`, `w:del`, `w:moveFrom` hay `w:moveTo`. Dùng khi bạn cần chắc rằng việc chấp nhận tracked changes đã thực sự hoàn tất.

**Yêu cầu đang mở**

Các skill cộng đồng đang được công bố dưới namespace `anthropic/` và mạo danh skill chính thức. Một người dùng (issue #492, 46 bình luận) lập luận rằng điều này khiến người ta cấp quyền nâng cao cho những skill họ tưởng là của bên thứ nhất.

---

**Có gì thay đổi**

Không có bản phát hành nào trong 24 giờ qua. Một bản sửa đang được đề xuất: PR #65344 sửa lỗi `return` quá sớm trong `markStale()` của `scripts/sweep.ts` khiến phân trang dừng sớm, và thêm cờ `--debug` cho `scripts/auto-close-duplicates.ts`. PR này đang mở, chưa được hợp nhất.

Issue #52517 (khối mã Mermaid không hiển thị trong tab Claude Code của ứng dụng Desktop) đã đóng vào 2026-11-30 sau 23 bình luận.

**Đáng chú ý**

Bypass permissions không còn bỏ qua mọi lời nhắc: từ 2026-10-20, `mcp__ccd_session__start_session` vẫn hiện "Allow Claude to start the session?" ngay cả ở chế độ Bypass, nên `own_initiative` cần hai lần phê duyệt (issue #103832, đang mở, 18 bình luận).

Chế độ Auto đã bỏ sót `git reset --hard` khi lệnh này nằm ở dòng thứ ba của một lệnh Bash nhiều dòng, để nó chạy mà không cần xác nhận và xóa mất các thay đổi chưa commit (issue #97881, đang mở, có bước tái hiện).

Trên Windows, dán vào prompt không có tác dụng kể từ 2.1.317 (issue #106960, đang mở, lỗi hồi quy).

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

**Đã thay đổi gì**

Không có bản phát hành nào trong 24 giờ qua. Các PR được hợp nhất hoặc đóng vào ngày 2026-11-30 là những thay đổi cụ thể duy nhất:

- **Tùy chọn TUI giờ tải từ các lớp cấu hình.** PR [#64650](https://github.com/openai/codex/pull/64650) và [#64645](https://github.com/openai/codex/pull/64645) ngừng suy ra `LocalSettings` từ `Config` lõi và tải lại chúng từ các lớp hiệu lực trong khi giữ nguyên bản ghi. Quan trọng nếu bạn sửa cấu hình giữa phiên và mong TUI nhận thay đổi.
- **TUI Git diff ngừng bỏ sót các file chưa được theo dõi.** PR [#64616](https://github.com/openai/codex/pull/64616) đọc các đường dẫn phân tách bằng NUL từ `git ls-files`, khắc phục việc bỏ sót khi Git trích dẫn tên file hoặc tên có khoảng trắng đầu/cuối. Quan trọng khi xem lại công việc chưa được theo dõi trước khi commit.
- **Các helper HTTP header của MCP có thể nhận các biến môi trường được chọn.** PR [#64672](https://github.com/openai/codex/pull/64672) cho phép một helper đọc một thiết lập của máy chủ như `HTTPS_PROXY` trong khi phần còn lại của môi trường vẫn bị hạn chế. Quan trọng với các máy chủ MCP cục bộ đi qua proxy.

**Đáng chú ý**

- Codex desktop trên Windows mất các bộ chọn quyền và vị trí thực thi trong các cuộc trò chuyện ChatGPT Work mới, và mức suy luận Max biến mất ([#62943](https://github.com/openai/codex/issues/62943), 46 bình luận). Không có bản sửa trong dữ liệu.
- Codex CLI 0.171.0 bỏ qua `file_opener`, nên các liên kết file cục bộ mở trong trình xem thanh bên thay vì ứng dụng OS của bạn ([#62732](https://github.com/openai/codex/issues/62732)). Đang mở.
- Các yêu cầu lấy mẫu của Codex desktop trả về HTTP 200 rồi đóng với "Selected model is at capacity", sau đó thử lại trong khoảng 300 giây ([#64598](https://github.com/openai/codex/issues/64598)). Đang mở.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

**Có gì thay đổi**

Không có bản phát hành nào trong 24 giờ qua, nên chưa có gì được ship. Ba bản sửa đang trong quá trình phát triển:

- PR #30521 sửa chế độ headless `--output-format stream-json`, nơi một `run_shell_command` thất bại được phát ra dưới dạng `tool_result` với `"status": "success"` và không có exit code. Các script tiêu thụ stream-json nhờ đó có thể phát hiện lỗi shell. Chưa được merge.
- PR #30504 chuyển tiếp `setProtocolVersion` và `sessionId` từ `McpComplianceTransport`, để các request MCP mang theo header `MCP-Protocol-Version`. Không có nó, các MCP server stateless từ chối các request sau.
- PR #30551 sửa `safeJsonStringify`, vốn giữ mọi object đã ghé thăm trong một `WeakSet` toàn cục và làm mất các tham chiếu chia sẻ không vòng. Điều này ảnh hưởng đến các metrics OpenTelemetry dùng mảng được tái sử dụng.

**Đáng chú ý**

- Issue #22323 (14 bình luận): `codebase_investigator` báo cáo `status: "success"` và `Termination Reason: "GOAL"` sau khi chạm MAX_TURNS. Các script phân tích status đó không thể phân biệt thành công với bị ngắt. Đang mở, gắn tag `status/need-retesting`.
- Issue #21409 (8 bình luận, 8 👍): agent tổng quát bị treo vô thời hạn ở các tác vụ đơn giản như tạo thư mục. Không có bản sửa trong dữ liệu.
- Issue #20079: một file subagent trong `~/.gemini/agents/` bị bỏ qua nếu nó là symlink.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

**Có gì thay đổi**

Không có bản phát hành hay pull request nào trong 24 giờ qua, nên hôm nay không có hành vi mới nào để áp dụng.

**Đáng chú ý**

- **Lỗi updater trên GHE.com (#5571, đang mở, 3 bình luận).** Trên Windows PowerShell với GitHub Enterprise Cloud tại host `*.ghe.com`, updater báo lỗi "GitHub credential owner did not provide a token." Lỗi tái hiện trên CLI 1.0.115-4, -7 và -8. Cách xử lý tạm của tác giả là thêm một GitHub credential.

- **Drive MCP OAuth không được gắn (#3838, đang mở, 13 bình luận).** Drive MCP kết nối được và luồng OAuth trên trình duyệt báo thành công, nhưng các lệnh gọi tool vẫn lỗi với thông báo "missing required authentication credential." Được báo cáo trên CLI 1.0.63 qua Homebrew. Dữ liệu không nêu cách khắc phục.

- **Subagent chạy nền bị kẹt (#4850, đang mở, 3 bình luận).** Một subagent review chạy nền vẫn ở trạng thái đang chạy sau hơn 15 phút với 100 lệnh gọi tool đã hoàn tất, và phiên cha không bao giờ nhận được kết quả. Dữ liệu không nêu cách khắc phục.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

**Những gì đã thay đổi**

OpenCode v2.4.3 bổ sung Desktop Automations: mở Automations từ sidebar hoặc Home để xem các automation chạy theo lịch và theo sự kiện trên các server, xem mỗi automation đánh thức session nào, và tạm dừng, tiếp tục hoặc xóa chúng.

Đề xuất: PR #66366 thêm `experimental.stream_delta_interval_ms` để bạn đặt khoảng thời gian gom lô giữa các sự kiện `session.text.delta` được phát ra.

Đề xuất: PR #67282 lưu các nút bật/tắt kích hoạt plugin từ `/plugins` vào cấu hình TUI, để plugin đã tắt vẫn tắt.

**Đáng chú ý**

Kiểm tra quyền không nhất quán: issue #56288 (6 bình luận, đã tái hiện) báo cáo rằng quy tắc "ask" của `external_directory` áp dụng cho các công cụ file nhưng không áp dụng cho `shell`.

Prompt caching hỏng sau khi reload vị trí: issue #67116 (4 bình luận) báo cáo rằng các request cho model do plugin cung cấp vẫn tiếp tục resolve về SDK của thế hệ plugin đã bị hủy. Dữ liệu chưa có bản sửa.

Desktop Browser trên Windows 11 nhấp nháy rồi chuyển đen: issue #67283 (4 bình luận). Dữ liệu chưa có bản sửa.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

**Thay đổi gì**

Không có bản phát hành nào trong 24 giờ qua, nên đây là các bản sửa đang trong quá trình xử lý.

- PR #12677 sửa lỗi trường nhập liệu được điền sẵn đặt con trỏ trước văn bản. `/model son` giờ mở ra với con trỏ sau `son`, nên gõ `net` cho ra `sonnet` thay vì `netson`. PR này đóng issue #12676.
- PR #12673 cho phép script codemode ghi đè `tools` và `console` như các biến toàn cục khác, loại bỏ lỗi cú pháp `invalid redefinition of parameter name` từ một `const tools` ở cấp cao nhất. Đóng issue #11226. PR đó đã đóng và chưa được phát hành.
- Issue #5366, hỗ trợ xóa nhánh trong `/tree` bằng `shift-d`, đã đóng.

**Đáng chú ý**

- Auto-compaction thất bại có thể tiếp tục công việc và thử lại vô hạn, chạm giới hạn đầu ra 128k của model mỗi chu kỳ (issue #12483, p0, đang mở). Người báo cáo nói nó tiếp tục cho đến khi bị dừng thủ công. Không có bản sửa trong dữ liệu.
- Dán đầu ra ANSI để lại các chuỗi escape trong prompt, và một bracketed paste không kết thúc làm kẹt editor khiến Ctrl+C ngừng phản hồi (issue #11383, đang mở). Ảnh hưởng đến người dùng `pi-tui` 1.4.0. Không có bản sửa trong dữ liệu.
- Tài liệu về `allowed-tools` của skill không giải thích định dạng hay liệu các công cụ MCP có được hỗ trợ không (issue #12675, đã đóng).

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

**Những gì đã thay đổi**

- **Phát hành v0.29.1**, ghi chú phát hành đề cập thay đổi ở Hosted Harness: Session giờ có thể được nhận qua work poll thay vì xếp vòng tròn. Cài đặt này là tùy chọn và mặc định tắt ([#18592](https://github.com/QwenLM/qwen-code/pull/18592), [#18624](https://github.com/QwenLM/qwen-code/pull/18624)). Đã lên lịch trong v0.29.0-nightly.20261129.d038c00f và desktop-v0.29.1; SDK TypeScript v0.1.41 đóng gói CLI 0.29.1.

- **Đề xuất, chưa phát hành:** pull scheduling cho Hosted Harness vẫn đang phát triển ([#18514](https://github.com/QwenLM/qwen-code/issues/18514), [#18722](https://github.com/QwenLM/qwen-code/pull/18722)). [#18705](https://github.com/QwenLM/qwen-code/pull/18705) khiến các Turn được giữ bằng pull không cần stream nhưng lưu ý chưa có bản triển khai nào đánh dấu placement là pull-held, nên hành vi không đổi.

**Đáng chú ý**

- Trình chọn model `/advisor` làm hỏng `advisorModel` trong `settings.json` trên 0.28.7 — ghi `"openai:<model>\u0000https://..."`, một null byte kèm URL, khiến advisor không khởi tạo được ([#18562](https://github.com/QwenLM/qwen-code/issues/18562)). Đang mở, 5 bình luận, dữ liệu chưa có bản sửa.

- Dọn worktree của subagent xóa luôn các file gitignore: `reports/result.csv` của một subagent foreground biến mất cùng worktree và branch sau khi thành công ([#18651](https://github.com/QwenLM/qwen-code/issues/18651)). Đang mở, 5 bình luận.

- Chế độ auto chỉ hiện một hộp thoại phê duyệt cho một lô subagent chạy song song; phần còn lại bị bỏ rơi và làm lô đó đứng ([#17332](https://github.com/QwenLM/qwen-code/issues/17332)). Đang mở, P1, 4 bình luận.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/BuhDuy256/agents-radar) tự động tạo.*