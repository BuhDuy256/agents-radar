# Bản tin cộng đồng công cụ AI CLI 2026-12-04

> Tạo lúc: 2026-12-04 00:59 UTC | Công cụ theo dõi: 7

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

### mcp-builder: hỗ trợ import HTTP client cho mcp>=2
Sửa lỗi kết nối do việc đổi tên `streamablehttp_client` thành `streamable_http_client` trong `mcp>=2.0.0`, đồng thời chuyển custom headers sang `create_mcp_http_client` / `http_client`. Vẫn đang mở, theo PR #1742 của anthropics/skills.

### webapp-testing: bỏ shell=True khỏi with_server.py
Thay việc spawn server qua shell bằng lệnh gọi trực tiếp, loại bỏ nguy cơ command injection (CWE-78) từ các chuỗi lệnh không được làm sạch. Đang mở, theo PR #1980 của anthropics/skills.

### skill-creator: cô lập trigger evals và sửa lỗi chạy trên Windows
Khắc phục các trường hợp bỏ sót sai và điểm số không hợp lệ trong đánh giá trigger, bao gồm các probe cạnh tranh theo từng worker và lỗi `select()` trên pipe của subprocess trong Windows. Đang mở, theo PR #1298 của anthropics/skills.

**Yêu cầu đang mở**

### Chia sẻ skill toàn tổ chức trong Claude.ai
Người dùng hiện phải tải file `.skill`, gửi qua Slack hoặc Teams, rồi đồng nghiệp tải lên thủ công trong Settings > Capabilities. Đề xuất một thư viện dùng chung hoặc link chia sẻ trực tiếp. Đang mở, theo Issue #228 của anthropics/skills.

---

**Thay đổi gì**

v2.1.336 bổ sung cài đặt do tổ chức quản lý từ Enterprise Admin Console của Anthropic, gồm hooks và status line, cùng các hook đã lưu trong console. Chính sách của admin giờ đi thẳng tới agent, nên cấu hình hook cục bộ của bạn có thể bị ghi đè. Bản này cũng thêm hỗ trợ base URL trên Amazon Bedrock, Mantle và Agent Platform của Google Cloud, điều này quan trọng nếu bạn định tuyến qua proxy hoặc gateway.

**Đáng lưu ý**

Issue #113862 (macOS): xác thực lại connector MCP Google Docs/Drive qua `/mcp` sẽ thu hồi OAuth token vừa lưu, gây vòng lặp 401 "needs sign-in" vĩnh viễn. Dữ liệu chưa có bản sửa.

Issue #113867 (Windows): `claude --bg --resume` với một id không có cuộc hội thoại nào sẽ thoát với mã 0, báo phiên đã chạy nền, rồi job thất bại. Dữ liệu chưa có bản sửa.

Một số issue bị đóng vì stale ngày 2026-12-03 đã được mở lại ngày 2026-12-04 mà không có bản sửa, gồm #113899 (ghi trái phép vào working-tree và git, mở lại của #96426) và #113897 (vị trí đảo ngược khi người dùng phản đối, mở lại của #96425). Người báo cáo nói cả hai vẫn còn với Claude Opus 5.5.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

**Thay đổi gì**

- Mười bản phát hành `rust-v0.175.0-alpha.*` ra mắt trong 24h, từ alpha.19 đến alpha.28. Chỉ có kênh alpha; dữ liệu phát hành không kèm nội dung changelog.
- Đề xuất, chưa phát hành: PR [#65586](https://github.com/openai/codex/pull/65586) thêm `codex exec --cloud`, cho phép script bắt đầu hoặc tiếp tục một lượt Cloud bằng thông tin đăng nhập ChatGPT đã lưu. Đáng chú ý nếu bạn điều khiển Codex từ CI thay vì CLI tương tác.
- Đề xuất, chưa phát hành: PR [#65591](https://github.com/openai/codex/pull/65591) khiến sidebar TUI hiển thị thông báo cụ thể cho file không được hỗ trợ, file host trên Windows và file quá lớn, thay vì một lỗi mở chung chung.

**Đáng chú ý**

- Issue [#43337](https://github.com/openai/codex/issues/43337) (75 bình luận, mở từ 2026-09-07): lỗi "capacity" theo tài khoản trên `gpt-6-astra` và `gpt-5.6-luna` dù vẫn còn hạn mức tuần. Ảnh hưởng người dùng Pro 20x trên Linux CLI và macOS. Dữ liệu chưa có bản sửa.
- Issue [#59546](https://github.com/openai/codex/issues/59546) (34 bình luận, 30 👍, đang mở): hạn chế automation tích hợp của ứng dụng desktop chặn các tác vụ giám sát trong hệ thống web bên ngoài, khác với mô tả trong tài liệu Scheduled tasks.
- Issue [#65474](https://github.com/openai/codex/issues/65474) (đang mở, `codex-cli 0.172.0`): một MCP server không cấp refresh token sẽ biến mất sau khi access token hết hạn mà không có lời nhắc xác thực lại.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

**Thay đổi gì**

Web search giờ có giới hạn thời gian và dừng thử lại khi request bị hủy. PR #30415 nhắm vào lỗi treo được báo trong #29594, khi `google_web_search` có thể chờ một request model bị kẹt trong nhiều phút hoặc vô thời hạn cho đến khi người dùng hủy. Các cherry-pick đã nằm trong pipeline phát hành: PR #30593 tạo v0.72.1 và PR #30598 tạo v0.73.0-preview.3. Điều này quan trọng mỗi khi một tìm kiếm bị kẹt giữa tác vụ.

**Đáng chú ý**

Agent tổng quát có thể treo vô thời hạn ở các tác vụ đơn giản như tạo thư mục, theo issue #21409 (8 bình luận, 8 👍); người báo cho biết nếu yêu cầu model không giao lại cho subagent thì tránh được, và dữ liệu không cho thấy bản sửa nào. Lưu ý đây là báo cáo của người dùng, chưa xác nhận tái hiện được.

Một subagent chạm `MAX_TURNS` báo `status: "success"` và `Termination Reason: "GOAL"` thay vì đánh dấu gián đoạn, theo issue #22323 (14 bình luận). Nếu bạn tin vào trạng thái thành công của subagent, hãy kiểm tra kết quả thực tế.

Browser Agent bỏ qua các override trong `settings.json` như `maxTurns`, theo issue #22267; `AgentRegistry` đọc settings nhưng agent không áp dụng chúng.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

**Những gì đã thay đổi**

`transparentBackground` giờ là một cài đặt trong `/settings`, nên bạn có thể giữ nền và độ trong suốt của terminal khi dùng theme GitHub (v1.0.121-1).

Plugin từ Marketplace giờ có thể cài từ file ZIP qua HTTPS, kèm tùy chọn xác minh SHA-256, giúp bạn phân phối plugin mà không cần marketplace (v1.0.121-0).

`--extension-preload` là một flag lặp lại được, dùng để nạp các module Node.js đáng tin cậy trước khi extension khởi động trong phiên CLI cục bộ (v1.0.120).

**Đáng lưu ý**

Hook `preToolUse` và `permissionRequest` báo giá trị `toolName` khác nhau cho cùng một lệnh gọi tool MCP (`server-tool` so với `server/tool`), nên một matcher không thể bao cả hai sự kiện (Issue #5655).

Một số người dùng cho biết token MCP OAuth cho server HTTP không được tái sử dụng ổn định giữa các phiên, khiến phải đăng nhập lại nhiều lần (Issue #4695, 6 bình luận, 2 👍).

Một người dùng báo rằng yêu cầu tool `edit` tích hợp quảng cáo `path` là đối số bắt buộc duy nhất, trong khi CLI từ chối các lệnh gọi thiếu `old_str` hoặc `new_str`, trên 1.0.120 (Issue #5670).

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

**Những thay đổi**

Đề xuất trong #67909: tệp đính kèm được dán và tải lên chuyển từ SQLite sang blob store dưới dạng tệp thật. Các công cụ của agent có thể mở chúng bằng đường dẫn, và chúng dùng chung API với video được tạo. Chưa phát hành.

Đề xuất trong #68155: lệnh `/sandbox` trong TUI đánh dấu các lệnh shell chạy trong MXC sandbox thử nghiệm từ #68154. Chỉ có trong môi trường phát triển.

Vẫn đang mở: #48579 báo cáo rằng âm thanh cấp quyền vẫn phát ngay cả khi bật tự động chấp thuận (11 bình luận, mở ngày 2026-09-12). Chưa có bản sửa trong dữ liệu.

**Đáng chú ý**

#67809 (13 bình luận): trên macOS desktop v2, nhấn Escape hoặc Stop đưa prompt trở lại ô soạn thảo sau khoảng một giây. Có thể tái hiện, đang mở.

#56605: sau khi nén thủ công, đồng hồ đo ngữ cảnh trên desktop hiển thị `0` cho đến tin nhắn tiếp theo. Ngữ cảnh không bị mất. Đang mở.

#68056: khi nhiều yêu cầu cấp quyền đến trong cùng một phiên, yêu cầu mới thay thế modal đang hiển thị thay vì xếp hàng theo FIFO. Đã mô phỏng tái hiện, đang mở.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

**Đã thay đổi gì**

Pi v1.8.0 bổ sung [MCP 2026-07-28](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/mcp.md#protocol-versions), một bản MCP không trạng thái. Pi giờ hoạt động với các server từ chối `initialize`, hoặc với bất kỳ server nào khi bạn đặt `"protocol": "2026-07-28"`. Điều này quan trọng nếu bạn kết nối tới các MCP server dùng bản revision mới hơn.

URL của schema `mcp.json` trong v1.8.0 trả về 404 ([#12800](https://github.com/earendil-works/pi/issues/12800)), khiến editor không kiểm tra được cấu hình cho những ai thiết lập MCP server theo tài liệu.

Compaction giữ lại quá nhiều token với các model reasoning của OpenAI Responses ([#12803](https://github.com/earendil-works/pi/issues/12803)): `estimateTokens()` tính kích thước thinking block theo `block.thinking.length`, mà giá trị này rỗng khi `store: false`. Vòng lặp thinking chạy hoang cũng gặp trên `deepseek-v4.1-flash` sau 1.5.0 ([#12794](https://github.com/earendil-works/pi/issues/12794)).

**Đáng chú ý**

Script Codemode lỗi trước khi chạy nếu có biến cấp cao nhất tên `tools` ([#11226](https://github.com/earendil-works/pi/issues/11226), đã đóng). Quá nhiều ảnh đầu vào làm dừng tác vụ của agent ([#10162](https://github.com/earendil-works/pi/issues/10162)), vẫn mở với 10 bình luận. JSON không hợp lệ trong `keybindings.json` lỗi âm thầm ([#12739](https://github.com/earendil-works/pi/issues/12739)).

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

**Những gì đã thay đổi**

Web Shell giờ có dòng trạng thái streaming với tooltip ước lượng, nút dừng bấm được, gợi ý hủy bằng Esc rõ ràng hơn, và thời gian đã trôi qua được bản địa hóa ở cả bốn ngôn ngữ ([#18703](https://github.com/QwenLM/qwen-code/pull/18703)). Điều này hữu ích khi bạn cần hủy một phản hồi chạy lâu mà không phải mò phím.

TypeScript SDK `0.1.44` đi kèm CLI `0.29.3`, được publish lên npm bởi lần chạy release gốc. Dùng cặp phiên bản này khi SDK của bạn phải khớp với CLI.

**Đáng chú ý**

Một heredoc lớn trong `run_shell_command` (ví dụ script 18 KB) có thể khiến tiến trình con ACP chạy 100% CPU trong nhiều phút trong `qwen serve` trên v0.29.1, cho đến khi bị SIGKILL do kiểm tra liveness ([#18857](https://github.com/QwenLM/qwen-code/issues/18857), 7 bình luận). Bản sửa được đề xuất trong PR [#18869](https://github.com/QwenLM/qwen-code/pull/18869), chưa phát hành.

Trên Android/Termux, `os.cpus()` trả về 0, khiến tỷ lệ tải thành `Infinity` và liên tục từ chối phiên mới với lỗi 503 ([#18465](https://github.com/QwenLM/qwen-code/issues/18465), 5 bình luận). Không có bản sửa trong dữ liệu.

`extra/qwen-code 0.25.0` của Arch Linux ghim Node 24 và xung đột với Node 26 dù khai báo `engines: >=22` ([#18601](https://github.com/QwenLM/qwen-code/issues/18601)).

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/BuhDuy256/agents-radar) tự động tạo.*