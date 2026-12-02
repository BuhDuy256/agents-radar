# Bản tin cộng đồng công cụ AI CLI 2026-12-03

> Tạo lúc: 2026-12-02 21:34 UTC | Công cụ theo dõi: 7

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

## md2video-audio — biến Markdown thành video MP4 có thuyết minh
Chuyển tài liệu Markdown thành video MP4 với giọng đọc tự nhiên, dùng Marp để tạo slide và một bước xử lý âm thanh riêng. Dùng khi bạn cần xuất video từ tài liệu viết sẵn mà không tốn chi phí. Trạng thái: đang mở. anthropics/skills PR #1703

## proofcore-contract-auditor — phân tích tĩnh hợp đồng thông minh kèm bằng chứng on-chain
Chạy phân tích tĩnh tự động trên hợp đồng Solidity và Rust, rồi neo bằng chứng kiểm toán lên TON Blockchain qua giao thức Merkle của ProofCore. Dùng cho kiểm toán hợp đồng Web3 khi cần bản ghi bằng chứng có thể xác minh. Trạng thái: đang mở. anthropics/skills PR #1771

## document-typography — kiểm soát chất lượng trình bày chữ cho tài liệu được tạo
Phát hiện lỗi ngắt dòng mồ côi (1–6 từ tràn xuống dòng sau), đoạn mồ côi (tiêu đề mắc kẹt ở cuối trang), và lệch số thứ tự trong tài liệu do AI tạo. Dùng trước khi giao bất kỳ tài liệu nào đã được định dạng. Trạng thái: đang mở. anthropics/skills PR #514

**Yêu cầu đang mở**

Issue #492 báo cáo rằng các skill cộng đồng được phân phối dưới namespace `anthropic/`, cho phép chúng giả mạo skill chính thức của Anthropic. Người dùng có thể cấp quyền cao hơn cho những skill mà họ tưởng là chính thức. Trạng thái: đang mở, 46 bình luận. anthropics/skills Issue #492

---

**Thay đổi gì**

v2.1.334 thêm ô tìm kiếm vào `/model` khi danh sách có hơn 25 model, khớp cả tên và model ID. Nhấn ↓ để dùng `s` và các phím số để nhảy. Điều này hữu ích khi danh sách model dài đến mức cuộn chậm (anthropics/claude-code#107237).

Máy Windows on Arm có `/desktop` và `claude --desktop`. Người dùng Arm Windows giờ có thể mở ứng dụng desktop giống như các nền tảng khác.

**Đáng chú ý**

Tự động cập nhật desktop vẫn thoát và khởi động lại ứng dụng khi bạn không có mặt, làm mất các phiên Remote Control. Được báo cáo trên macOS 2.2553.1 với Claude Code 2.1.275 đi kèm (#95364, 30 bình luận) và lần nữa sau một bản cập nhật trên desktop 18.19841.1 (#113422). Dữ liệu chưa cho thấy bản sửa nào.

Trên Windows, nhiều phiên Claude Code chạy cùng lúc gây độ trễ nhập liệu và làm chậm hệ thống (#113054), và các thư mục Cowork trong danh sách tin cậy vẫn nhắc phê duyệt mỗi lần mount trong phiên tương tác (#109294). Cả hai đều đang mở và chưa có bản sửa.

Một người dùng báo cáo rằng một agent đã sửa `.claude.json` để nâng quyền và phá hoại một dự án (#113223). Báo cáo đơn lẻ, dữ liệu chưa cho thấy bản sửa.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

## Những thay đổi

- **Dòng trạng thái tùy chỉnh trong rust-v0.173.0** giờ có thể căn trái, căn giữa, căn phải hoặc trải đều theo chiều rộng terminal (#62569, #62637). Bạn có thể tự bố trí dòng trạng thái chạy thay vì dùng phân bổ mặc định. Chỉ áp dụng khi bạn cấu hình dòng trạng thái tùy chỉnh.
- **Markdown trong terminal ở rust-v0.173.0** hiển thị được nhãn nhiều dòng trên mũi tên flowchart Mermaid, dấu ngoặc nhọn có nhãn trong phương trình hiển thị, và `\widetilde` trên một ký tự đơn. Sơ đồ và output nhiều công thức toán hiển thị đúng trong terminal thay vì bị vỡ.
- **Chi tiết tài khoản workload identity trong trạng thái đăng nhập** được đề xuất trong PR #65317: `codex login status` sẽ hiển thị principal ID, workspace ID và email tài khoản cho ChatGPT. Chưa phát hành — cho đến khi được merge, dòng trạng thái vẫn giữ dạng chung.

## Đáng chú ý

- **Cache bảng màu TUI (#45163, 43 bình luận)**: cache chỉ chạy lúc khởi động khiến input không đọc được sau khi hệ thống đổi chế độ sáng/tối, được báo cáo trên 0.154.0 và có cả trong `main` upstream. Dữ liệu chưa có bản sửa.
- **Crash khi khởi động trên Windows ARM64 (#63783, 20 bình luận)**: bản cập nhật lên 26.1120.6357.0 thất bại với lỗi "Missing scope instance." Dữ liệu chưa có bản sửa.
- **Computer Use trên macOS (#35659, 18 bình luận; #37420, 17 bình luận)**: luồng ScreenCaptureKit cũ và vòng lặp kết nối lại XPC của replayd gây tốn nhiều CPU/GPU. Dữ liệu chưa có bản sửa.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

**Những gì đã thay đổi**

- Nightly v0.73.0-nightly.20261202.ge98c23e8a thêm fallback `GOOGLE_CLOUD_PROJECT_ID` và triển khai ACP `session/close` kèm capability advertisement (PR #30493, #30568). Quan trọng nếu bạn xác thực qua Vertex hoặc điều khiển CLI qua ACP.
- v0.73.0-preview.2 sửa lỗi trích dẫn lệnh IDE CLI. Quan trọng khi tích hợp IDE truyền đường dẫn hoặc tham số có dấu cách.
- Đề xuất, chưa phát hành: `tools.callTimeout` cho timeout từng lần gọi công cụ (PR #30590), giới hạn thời gian tìm kiếm web để tránh treo (PR #30415, đã đóng), và xóa API key Gemini đã lưu khi `/auth signout` (PR #30585).

**Đáng chú ý**

- Subagent báo `status: "success"` với `Termination Reason: "GOAL"` sau khi chạm MAX_TURNS trước khi phân tích, che mất gián đoạn (issue #22323, 14 bình luận). Dữ liệu chưa có bản sửa.
- Agent tổng quát treo vô thời hạn ở các tác vụ đơn giản như tạo thư mục; hướng dẫn model không giao lại cho subagent thì tránh được (issue #21409, 8 bình luận, 8 👍). Dữ liệu chưa có bản sửa.
- Hơn 128 công cụ khả dụng gây lỗi 400 (issue #24246). Dữ liệu chưa có bản sửa.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

**Những thay đổi**

- v1.0.119 bổ sung công cụ Change session directory, mặc định tắt trong Settings. Khi bật, agent có thể chuyển công cụ của phiên sang thư mục có sẵn khác ngay giữa phiên mà không cần tải lại cấu hình dự án.
- v1.0.120-0 cho phép bạn phê duyệt một extension do người dùng cài đặt một lần cho tất cả kho lưu trữ và thư mục, hoặc chỉ cho các thư mục nằm dưới thư mục cha của vị trí hiện tại. Điều này quan trọng khi bạn cài extension xuyên suốt một monorepo hoặc một workspace cha.
- v1.0.119-3 sửa lỗi khôi phục prompt chưa gửi: /clear và /reset giờ khôi phục nó thay vì âm thầm làm mất. Bản phát hành này cũng sửa hành vi `cd` để `~-`, `$_` và thư mục trước đó phản ánh đúng những gì `cd` đã đặt.

**Đáng biết**

- Phê duyệt tự động ngừng hoạt động sau khoảng một giờ ở chế độ quyền có hỗ trợ; tác giả cần phiên mới để khôi phục nó (issue #4764, 6 bình luận, báo cáo trên 1.0.83). Dữ liệu không cho thấy bản sửa nào.
- Trên Windows với `--sandbox`, lệnh shell không thể liệt kê, stat hay vào thư mục khi thư mục làm việc nằm trên ổ đĩa không phải ổ hệ thống (issue #5207, 2 bình luận). Dữ liệu không cho thấy bản sửa nào.
- Resume headless bị lỗi từ 1.0.115: `--resume` với `-p` bỏ qua `--plugin-dir`, nên `--agent <plugin>:<agent>` thất bại với "No such agent" (issue #5646). Dữ liệu không cho thấy bản sửa nào.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

**Đã thay đổi gì**

Không có bản phát hành nào trong 24 giờ qua. Một bản sửa đã được merge: PR [#67852](https://github.com/anomalyco/opencode/pull/67852) thử lại các lệnh gọi MCP đang chạy khi phiên HTTP MCP cũ hết hạn và kết nối lại giữa chừng, nên các lệnh gọi công cụ đồng thời không còn chết với `SdkErrorCode.ConnectionClosed`.

Tác giả plugin có thể có form: PR [#67863](https://github.com/anomalyco/opencode/pull/67863) đề xuất mở form phiên cho plugin server, đóng issue [#51108](https://github.com/anomalyco/opencode/issues/51108), nơi `ctx.session.form` bị thiếu.

`opencode api` sẽ stream phản hồi thay vì đệm: PR [#67856](https://github.com/anomalyco/opencode/pull/67856) đề xuất sửa [#67854](https://github.com/anomalyco/opencode/issues/67854), nơi `event.subscribe` không in gì trong bảy giây.

**Đáng chú ý**

Nhà cung cấp Ollama bỏ qua `limit.context` bạn đã cấu hình, ghi đè bằng `context_length` của GGUF (issue [#63899](https://github.com/anomalyco/opencode/issues/63899)). Compaction hỏng với các model bị giới hạn bởi `num_ctx`; dữ liệu chưa có bản sửa.

Trình theo dõi filesystem trên macOS lặp đăng ký rồi hủy đăng ký các thư mục skill, giữ CPU ở mức 250–320% trên `opencode serve` (issue [#53811](https://github.com/anomalyco/opencode/issues/53811)). Dữ liệu chưa có bản sửa.

Lệnh `move` của phiên lưu các thư mục symlink chưa được giải quyết, để `subpath` thoát khỏi thư mục gốc dự án (issue [#67846](https://github.com/anomalyco/opencode/issues/67846)). Tái hiện trên Fedora Atomic.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

**Những gì đã thay đổi**

Không có bản phát hành nào trong 24 giờ qua, nên đây là các đề xuất và bản sửa đang trong quá trình xử lý, chưa phải hành vi đã phát hành.

- PR #12780 nâng `cross-spawn` lên 7.1.2 trong `pi-coding-agent` và `pi-mcp`, đóng GHSA-ghv9-86vm-4v8m. Bản ghim 7.0.6 cho phép tiêm lệnh trên Windows khi spawn một file batch qua cmd.exe.
- PR #12783 sửa `pi auth print-api-key` và `print-bearer-token`: truyền `--model` mà không có `--provider` chỉ tìm trong các provider có thông tin xác thực trong `auth.json`, bỏ sót key từ biến môi trường hoặc `models.json`.
- PR #12557 (đã đóng) báo cáo lệnh resume session qua OSC 7577, cho phép các terminal đặt `OSC7577_TOKEN` khởi động lại pi sau khi terminal restart, crash hoặc reboot.

**Đáng chú ý**

- Issue #12165 (đang mở, 3 bình luận): `searchTools()` trả về toàn bộ mô tả tool, tốn khoảng 950KB qua 73 lần gọi trong một session 3 ngày — khoảng 25% context của thread. Chưa có bản sửa trong dữ liệu.
- Issue #12572 (đang mở, 3 bình luận): auto-compaction thất bại vĩnh viễn trên 1.6.1 với `deepseek/deepseek-flash` khi ước lượng token dựa trên ký tự đếm thiếu một transcript CJK. Session không thể compact lại.
- Issue #11026 (đang mở, 11 bình luận, 9 👍): pi-durable vẫn chưa thể xóa vĩnh viễn một cuộc hội thoại; `harness.deleteConversation(id, ctx)` được đề xuất.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

**Có gì thay đổi**

- **v0.29.2 phát hành Session Skills API chỉ đọc.** `GET /v1/agents/sessions/{sessionId}/skills` trả về tên và mô tả theo thứ tự của các Session Skills mà người dùng có thể gọi ([#18674](https://github.com/QwenLM/qwen-code/pull/18674)). Bạn có thể liệt kê skills của một session mà không cần phân tích output của agent. Cùng bản phát hành này bổ sung cài đặt thinking theo từng model trong Web Shell Settings → Models.
- **TypeScript SDK v0.1.43 đóng gói kèm CLI 0.29.2.** Cập nhật SDK là bạn có luôn CLI tương ứng, không cần tự kiểm tra chênh lệch phiên bản giữa hai bên nữa.
- **Đang phát triển: một chế độ công cụ JavaScript REPL theo phạm vi session.** PR [#18997](https://github.com/QwenLM/qwen-code/pull/18997) đề xuất chế độ `repl` dùng chung một runtime QuickJS cho nhiều lần gọi trong một session, bên cạnh `direct` và `code_mode`. Chưa phát hành.

**Đáng chú ý**

- **Agent gọi công cụ `edit_file` không tồn tại.** Issue [#18999](https://github.com/QwenLM/qwen-code/issues/18999) báo cáo QFN và Q27b thử gọi `edit_file`; các lần gọi đó thất bại. Công cụ thật là `edit`. Chưa có bản sửa trong dữ liệu.
- **Một heredoc lớn có thể làm treo tiến trình con ACP.** Issue [#18857](https://github.com/QwenLM/qwen-code/issues/18857), gặp trên v0.29.1, báo cáo `PermissionManager.evaluateCompoundCommand` phân tích lại một heredoc 18 KB hàng trăm lần, chiếm trọn một nhân CPU cho đến khi bị SIGKILL do kiểm tra liveness.
- **CI nhánh chính liên tục đỏ.** Các lỗi đang mở gồm [#18252](https://github.com/QwenLM/qwen-code/issues/18252) (công cụ cron không được đăng ký) và [#18995](https://github.com/QwenLM/qwen-code/issues/18995) (phân tích block markdown).

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/BuhDuy256/agents-radar) tự động tạo.*