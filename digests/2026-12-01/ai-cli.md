# Bản tin cộng đồng công cụ AI CLI 2026-12-01

> Tạo lúc: 2026-12-01 15:53 UTC | Công cụ theo dõi: 7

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

**mcp-builder: hỗ trợ mcp>=2 streamable_http_client và custom headers**
Sửa skill mcp-builder, vốn hỏng với mcp>=2 vì `streamablehttp_client` đã đổi tên thành `streamable_http_client` và header giờ phải truyền qua `create_mcp_http_client`. Đang mở, chưa merge: anthropics/skills PR #1742.

**skill-creator: tách biệt trigger evals và xử lý lỗi trên Windows và runtime**
Sửa lỗi âm tính giả trong đánh giá trigger, khi các worker probe chạy song song tranh nhau, `select()` trên pipe của subprocess hỏng trên Windows, và lỗi runtime bị hiểu nhầm thành không kích hoạt. Đang mở, chưa merge: anthropics/skills PR #1298.

**Thêm skill notion-spec-to-implementation và quantitative-resume-auditor**
Đề xuất hai skill cộng đồng mới: một skill biến trang spec Notion thành task triển khai kèm tiêu chí nghiệm thu, skill còn lại audit resume dựa trên số liệu. Đang mở, chưa merge: anthropics/skills PR #1245.

**Yêu cầu đang mở**

Các skill cộng đồng phát hành dưới namespace `anthropic/` mạo danh skill chính thức của Anthropic, theo người báo cáo thì điều này khiến người dùng cấp quyền nâng cao cho những skill họ tưởng là chính thức — anthropics/skills Issue #492.

---

**Điều gì đã thay đổi**

`/code-review` giờ đọc file REVIEW.md từ thư mục gốc của nhánh mặc định trong repo, nên review cục bộ áp dụng cùng bộ quy tắc như review chạy trên GitHub. ([v2.1.333](https://github.com/anthropics/claude-code/releases))

Workflow giờ có thể dừng một agent đang chạy trong khi các agent khác tiếp tục, thay vì kết thúc cả lượt chạy chỉ để tắt một agent.

Người dùng gateway nhận lỗi vượt hạn mức kèm nguyên nhân cụ thể (`error.details.error_code: spend_limit_rea…`), nên dễ chẩn đoán request bị chặn hơn là lỗi chung chung.

**Đáng chú ý**

Issue [#113029](https://github.com/anthropics/claude-code/issues/113029) báo cáo rằng việc nạp các tool `mcp__claude-in-chrome__*` qua ToolSearch đã ghi lại hơn nửa prompt cache trong 25 trên 48 trường hợp; tác giả nói các deferred tool khác thì không. Issue [#112762](https://github.com/anthropics/claude-code/issues/112762) báo cáo cùng hiện tượng vô hiệu cache khi nạp Claude-in-Chrome tool lần đầu. Cả hai đều đang mở, đều ảnh hưởng đến các phiên dài, và dữ liệu không cho thấy bản sửa nào liên quan đến hai issue này.

Issue [#109838](https://github.com/anthropics/claude-code/issues/109838) báo cáo lỗi thiếu style của mod Code tab trên desktop ở màn hình phiên mới cho đến khi gửi tin nhắn đầu tiên; đang mở, dữ liệu không có bản sửa.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

**Những thay đổi**

- Năm bản phát hành Rust alpha ra mắt: `rust-v0.174.0-alpha.10` đến `alpha.14`. Tất cả đều là pre-release; dữ liệu không ghi nhận tính năng ổn định nào.
- PR #64976 sửa cách phân giải `TMPDIR` tương đối trong sandbox hệ thống tệp Linux, nơi các quy tắc `:tmpdir` có thể áp dụng cho thư mục khác với thư mục làm việc của executor. Đánh dấu CLOSED.
- PR #64893 từ chối các mục tar chứa dấu hai chấm trong bất kỳ thành phần đường dẫn nào trên Windows, chặn trích xuất ra ngoài thư mục staging của gói plugin. Đánh dấu CLOSED.

**Đáng chú ý**

- Issue #41220 theo dõi các báo cáo về việc hạn mức đăng ký hoặc credit cạn nhanh hơn dự đoán cơ bản của người dùng; 112 bình luận, 23 👍. Dữ liệu không ghi nhận bản sửa nào.
- Issue #62967 báo cáo macOS Desktop 26.1117.41037 bỏ qua quyền truy cập mạng đã bật và ép `CODEX_SANDBOX_NETWORK_DISABLED=1`, làm hỏng truy cập mạng cho công việc cục bộ. 29 bình luận; không có bản sửa nào được nêu.
- Issue #64598 báo cáo HTTP 200 rồi luồng đóng với thông báo "Selected model is at capacity," độ trễ thử lại ~300 giây, và tỷ lệ thành công 46% trong sáu ngày. 12 bình luận; không có bản sửa nào được nêu.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

**Thay đổi gì**

- v0.73.0-nightly.20261201.g60f8082b1 ra mắt với tư cách bản nightly mới, thay cho bản trước đó là v0.73.0-nightly.20261130.g60f8082b1. Changelog ghi một bản sửa trong core: đặt dấu ngoặc kép cho đường dẫn lệnh IDE CLI (PR #30390, hợp nhất ban đầu ngày 2026-11-30). Điều này quan trọng nếu bạn chạy `/ide install` trên Windows với VS Code trong đường dẫn có dấu cách.

- PR đề xuất #30415 thêm giới hạn thời gian cho `google_web_search` và dừng thử lại khi bị hủy, nhằm xử lý tình trạng treo được báo trong issue #29594. Nếu được hợp nhất, bạn sẽ không còn phải chờ vài phút hoặc vô thời hạn cho một lần gọi tool bị kẹt; PR vẫn đang mở, chưa phát hành.

- PR đề xuất #30557 gồm đầu ra ban đầu có giới hạn kèm gợi ý tool khi một lệnh shell chuyển sang chạy nền, sửa #30544, nơi `llmContent` bỏ sót đầu ra đã ghi lại. Vẫn đang xem xét.

**Đáng chú ý**

- Issue #21409 (8 bình luận, 8 👍) báo rằng agent tổng quát treo vô hạn, kể cả khi tạo thư mục đơn giản, cho đến khi người dùng hủy; yêu cầu model không giao lại cho subagent sẽ tránh được. Chưa có bản sửa trong dữ liệu này.

- Issue #22323 (14 bình luận) cho biết một subagent chạm MAX_TURNS báo `status: "success"` và `Termination Reason: "GOAL"`, che mất việc bị ngắt. Đang mở, cần kiểm thử lại.

- Issue #21968 (7 bình luận) báo rằng Gemini hiếm khi dùng skill tùy chỉnh hoặc subagent trừ khi được yêu cầu rõ ràng. Đang mở.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

**Thay đổi gì**

v1.0.118 mặc định gộp transcript: mỗi chuỗi lệnh gọi tool thu lại thành một dòng. Nhấn Ctrl+O để xoay vòng giữa chế độ thu gọn, nhóm và chi tiết, hoặc đặt cố định bằng `/settings timelineExpansion`. Đáng chú ý khi phiên làm việc dài, nhiều tool cuộn quá nhanh để theo dõi.

v1.0.118 thêm tùy chọn phiên SDK để loại trừ các extension thuộc phiên trong khi vẫn giữ các nguồn extension khác. Đáng chú ý khi nhúng CLI và cần kiểm soát extension nào được nạp.

**Cần biết**

Hook plugin từ marketplace (`sessionStart`, `preToolUse`, `Stop`) ngừng chạy trên Windows sau bản cập nhật 1.0.112 → 1.0.114 và vẫn lỗi ở 1.0.115 và 1.0.117, theo issue #5621. Dữ liệu chưa có bản sửa.

Chạy phi tương tác trên 1.0.117 bỏ sót `edit` khỏi danh mục tool của model dù có truyền qua `--available-tools`, nên model chỉ nhận `view`, `rg` và `glob` (issue #5620). Dữ liệu chưa có bản sửa.

Chứng chỉ lá của proxy thông tin xác thực trong sandbox thiếu Authority Key Identifier, nên Python 3.13+ với `VERIFY_X509_STRICT` từ chối chúng (issue #5619). Dữ liệu chưa có bản sửa.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

**Thay đổi gì**

Không có bản phát hành nào trong 24 giờ qua.

Hai bản sửa đang được đề xuất, chưa phát hành. PR #67531 giới hạn lịch sử Up/Down của composer trong phiên hiện tại, đóng #52154 (12 bình luận); hiện tại các phím này gọi lại prompt đã gửi ở phiên khác. PR #67546 đồng bộ lại sidebar Inbox khi phiên bị lưu trữ qua `PATCH /api/session/:sessionID` hoặc từ client khác, đóng #67548; các dòng cũ hiện vẫn hiển thị cho đến khi được nhấp vào. PR #67552 khiến `execute` với `background: true` thất bại khi gặp lỗi cú pháp trước khi bắt đầu job.

**Đáng chú ý**

- #62529 (20 bình luận): OpenCode 2.2.5 trên macOS từ chối cả "Hello" với lỗi giới hạn chia sẻ gói ChatGPT, dù trang ChatGPT Usage vẫn hiển thị hạn mức còn lại. Đang mở, chưa có bản sửa trong dữ liệu.
- #52266 (15 bình luận): trên Windows, mọi tiến trình console được spawn đều nháy một cửa sổ đen, khoảng một lần mỗi giây, vì không truyền `CREATE_NO_WINDOW`. Đang mở, được báo cáo lại.
- #67525 (6 bình luận): một người dùng desktop cho biết đã chọn Hy4 flash Free nhưng request lại dùng Step 5 và tiêu tốn hạn mức OpenCode Go. Đang mở.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

**Thay đổi gì**

Không có bản phát hành nào trong 24 giờ qua, nên không có gì được ship. Hai bản sửa đã được đề xuất cho xử lý terminal trên Windows. PR #12369 (đã đóng) truyền các lệnh Git Bash dài qua biến môi trường thay vì dòng lệnh, sửa lỗi cắt ngắn âm thầm sau 8.186 ký tự được báo trong issue #12340. PR #12701 (đã đóng) giải thích exit và dọn trạng thái khi kết nối terminal bị ngắt, xử lý issue #12317 nơi một lỗi EIO/EPIPE duy nhất giết agent giữa lượt trên Windows.

Với người dùng Bedrock, PR #12574 (đã đóng) mở rộng retry cho throttle "Too many tokens", trước đây không được retry (#12573).

**Đáng chú ý**

Các transcript lớn render lại toàn bộ mỗi frame ở chế độ toàn màn hình, làm bão hòa một nhân khi resize; được báo trên Windows Terminal với 2 nhân logic và 21 bình luận (#9549, mở, chưa có fix trong dữ liệu).

`cross-spawn` bị ghim ở 7.0.6 trong pi-coding-agent 1.7.0 và pi-mcp, bị ảnh hưởng bởi advisory nghiêm trọng GHSA-ghv9-86vm-4v8m (command injection qua batch file trên Windows). Cần nâng lên 7.1.x (#12722, đã đóng; #12729, đã đóng).

Hộp thoại nhập liệu và tìm kiếm `/tree` làm mất các phím printable có shift trên terminal dùng xterm `modifyOtherKeys` (#12727, mở; PR #12728 mở).

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

**Đã thay đổi**

v0.29.1-nightly.20261201.1948bd1f sửa lỗi hiển thị transcript trên CI: các fetch kiểu cũ giờ đi qua proxy, registry npm gương, và cache đã xác minh ([release](https://github.com/QwenLM/qwen-code/releases)). Bản này giúp việc hiển thị transcript không chết khi registry và proxy khởi động lại; điều này quan trọng nếu pipeline của bạn dựng transcript sau proxy.

**Đáng lưu ý**

`qwen serve` có thể bị treo: một lệnh `run_shell_command` với heredoc lớn (ví dụ script 18 KB) khiến `PermissionManager.evaluateCompoundCommand` phân tích lại lệnh trong WASM hàng trăm lần, giữ một nhân CPU trong nhiều phút cho đến khi tiến trình con ACP bị SIGKILL ([#18857](https://github.com/QwenLM/qwen-code/issues/18857), 5 bình luận, v0.29.1, Node v26.12.1, Linux x86_64). Dữ liệu chưa có bản sửa; tránh heredoc lớn qua `run_shell_command`.

MCP OAuth tới server từ xa của GitHub (`https://api.githubcopilot.com/mcp/`) không hoàn tất được trên 0.29.0: việc phát hiện lại DCR cắt issuer kiểu cũ về origin của nó, và không có clientId tĩnh cho server httpUrl ([#18694](https://github.com/QwenLM/qwen-code/issues/18694), 4 bình luận). Dữ liệu chưa có bản sửa.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/BuhDuy256/agents-radar) tự động tạo.*