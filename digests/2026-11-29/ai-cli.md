# Bản tin cộng đồng công cụ AI CLI 2026-11-29

> Tạo lúc: 2026-11-29 07:09 UTC | Công cụ theo dõi: 7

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

### mcp-builder: sửa import `streamable_http_client` cho mcp>=2
Dùng cái này khi build MCP server với `mcp>=2.0.0`, khi đó `streamablehttp_client` được đổi tên thành `streamable_http_client` và custom HTTP header chuyển sang `create_mcp_http_client` / `http_client` thay vì truyền trực tiếp qua kwarg. Đang mở — anthropics/skills PR #1742.

### skill-creator: cô lập trigger eval và xử lý Windows
Sửa lỗi bỏ sót sai trong đánh giá trigger, khi các lệnh probe chạy song song theo từng worker, `select()` trên pipe của subprocess lỗi trên Windows, và các tool không liên quan làm dừng quá trình quét có thể báo không trigger và để các ví dụ âm lọt qua. Đang mở — anthropics/skills PR #1298.

**Yêu cầu đang mở**
Issue #492 báo cáo các skill cộng đồng được phân phối dưới namespace `anthropic/`, người báo cáo nói rằng điều này khiến người dùng cấp quyền cao hơn cho các skill mà họ tưởng là chính thức.

---

**Có gì thay đổi**

Không có bản phát hành nào trong 24 giờ qua. Một bản sửa lỗi đã được đưa vào: MCP server `timeout` bị bỏ qua trong `~/.claude.json` và `.mcp.json` của dự án, bị giới hạn cứng ở 30 giây kể cả khi cấu hình cao hơn. Issue #108288 giờ đã đóng, nên các MCP server cần thời gian khởi động lâu hơn có thể kết nối khi bạn dùng bản build có bản sửa này. Điều này quan trọng nếu bạn chạy các MCP server stdio với khởi động nguội chậm.

Hai thay đổi đề xuất cho auto-triage đang được phát triển, chưa phát hành: PR #112436 ngừng đánh dấu stale các issue `has repro` và `high-priority`, và PR #112684 đăng bình luận khi đợt quét thêm nhãn stale, giới hạn 100 issue mỗi lần chạy.

**Đáng chú ý**

Issue #103442 (đang mở, có repro): sau mỗi lần auto-compaction, task reminder chèn lại toàn bộ mọi task mà không có giới hạn. Tác giả đo được 14 bản ghi `compact_boundary` trong một phiên trên 2.1.299, compact lại khoảng 11 phút một lần. Dữ liệu chưa có bản sửa.

Issue #111336 (đang mở): safeguard `reasoning_extraction` báo động nhầm, chặn công việc dev thông thường, 78 request bị chặn từ 2026-11-13 đến 2026-11-20 trên Fable 5.2, Opus 5.5 và Sonnet 5.5. Dữ liệu chưa có bản sửa.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

**Có gì thay đổi**

Không có bản phát hành nào trong 24 giờ qua. Hai pull request đã đóng ngày 2026-11-29, đều do bot tạo và chưa được xác nhận là đã phát hành. PR #64540 giới hạn bộ đệm theo từng luồng trong Noise relay, để một luồng bị treo không lấp đầy hàng đợi gửi đi và ngắt các luồng hiện có. PR #64527 thêm bộ lọc `connectorId` tùy chọn vào các công cụ trạng thái MCP server, cho phép client yêu cầu công cụ của một connector thay vì tự lọc từ kho dùng chung. Hãy coi cả hai là đề xuất cho đến khi chúng xuất hiện trong một bản phát hành.

Issue #62700, lỗi hồi quy trên macOS ở phiên bản 26.1117.31558 khiến các local skill đã bật biến mất khỏi slash menu, nay đã đóng. Issue #29546, nơi `gpt-5.5` trả về 404 Model not found trong khi `gpt-5.4` vẫn hoạt động, cũng đã đóng.

**Đáng chú ý**

Giới hạn sử dụng tháng 12 chiếm phần lớn hàng đợi đang mở. Issue #58530 (60 bình luận, 92 👍) yêu cầu OpenAI giữ quyền truy cập ChatGPT High và Codex/Work trên gói Plus; Issue #58655 (8 bình luận) phản đối việc gộp hạn mức ChatGPT Web và Codex. Cả hai là yêu cầu của người dùng, không phải thay đổi đã được xác nhận. Dữ liệu không có bản sửa lỗi nào.

Người dùng Windows báo cáo nhiều vấn đề chưa được giải quyết: lỗi `CreateProcessAsUserW` trong sandbox (#44783), đường dẫn AppData bị MSIX ảo hóa (#41665), và breadcrumb đường dẫn tệp nhấp nháy ở một số độ rộng cửa sổ nhất định (#62669, 22 bình luận).

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

**Thay đổi gì**

Không có bản phát hành nào trong 24 giờ qua. Hai bản sửa đề xuất ảnh hưởng đến hành vi hằng ngày:

- **Chẩn đoán MCP không giao diện** (#30527) sẽ hiển thị lỗi gốc thay vì gợi ý lệnh tương tác `/mcp list` khi chạy phi tương tác. Đã hợp nhất nhưng chưa có bản phát hành.
- **Kết quả công cụ Stream-JSON** (#30521) sẽ báo `status: error` kèm mã thoát khác 0 cho các lệnh `run_shell_command` thất bại. Hiện tại chúng báo `success` mà không có đối tượng lỗi.
- **Cài đặt npm 12** (#30526, issue #30525): thay đổi `.npmrc` đề xuất đặt `allow-remote=all`; hiện tại `npm ci` thất bại với `EALLOWREMOTE` trên npm 12.0.2.

**Đáng chú ý**

- **Agent đa dụng bị treo** (#21409, 8 bình luận, 👍 8): agent chờ vô thời hạn ở các tác vụ đơn giản như tạo thư mục. Yêu cầu nó không chuyển sang subagent là cách xử lý tạm; vẫn mở.
- **Hơn 128 công cụ** (#24246): lỗi 400 xuất hiện khi vượt số lượng đó, theo báo cáo. Vẫn mở, chưa có cách sửa trong dữ liệu.
- **Báo cáo giới hạn lượt của subagent** (#22323, 14 bình luận): subagent báo `status: "success"` sau khi chạm MAX_TURNS. Vẫn mở, được đánh dấu cần kiểm thử lại.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

## Có gì thay đổi

Không có bản phát hành hay pull request nào trong 24 giờ qua, nên không có gì được ship. Tất cả mục dưới đây là yêu cầu tính năng đang mở, không phải thay đổi đã hoàn thành.

- **Lưu lại các thư mục `/add-dir`** ([#2284](https://github.com/github/copilot-cli/issues/2284)): được yêu cầu để các thư mục được phép tồn tại qua phiên làm việc. Hiện tại chúng chỉ có phạm vi trong phiên. Một yêu cầu liên quan ([#1740](https://github.com/github/copilot-cli/issues/1740)) về việc lưu `/cwd` và `/add-dir` vào file cấu hình đã đóng.
- **Tắt xóa prompt bằng Esc-Esc** ([#5610](https://github.com/github/copilot-cli/issues/5610)): người dùng chế độ vim nhấn Esc hai lần để vào normal mode sẽ mất prompt chưa gửi.
- **Chọn model phê duyệt có thể cấu hình cho assisted approval** ([#5608](https://github.com/github/copilot-cli/issues/5608)): yêu cầu một model nhẹ hơn cho việc xem xét quyền, được báo cáo khoảng 0.1 AI credit mỗi lần gọi.

## Đáng chú ý

- **Giới hạn quyền có thể bị vượt qua** ([#5614](https://github.com/github/copilot-cli/issues/5614)): tác giả báo cáo `--deny-tool`, ranh giới thư mục làm việc và plan mode chặn được đường thông thường nhưng không chặn được các đường khác. Dữ liệu chưa có bản sửa.
- **`sandbox` và `disabledSkills` bị bỏ qua** ([#5615](https://github.com/github/copilot-cli/issues/5615)): tác giả báo cáo các phiên SDK bỏ qua những cài đặt này, và hook `preToolUse` chặn bị fail open khi hết thời gian chờ. Dữ liệu chưa có bản sửa.
- **Thay đổi kích thước trên Windows đóng phiên** ([#5616](https://github.com/github/copilot-cli/issues/5616)): kéo cột chat có thể kết thúc phiên đang hoạt động trên Windows. Dữ liệu chưa có bản sửa.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

**Những gì đã thay đổi**

`opencode run` và `opencode mini` giờ lấy thư mục từ thư mục làm việc của tiến trình thay vì biến môi trường `PWD` được kế thừa. Điều này sửa lỗi cho các caller như systemd `WorkingDirectory` và `subprocess(cwd=...)` khi khởi tạo mà không cập nhật `PWD` (issue #56386, PR #67047).

Kết nối MCP giờ tự động chuyển về giao thức cũ khi một stdio server chậm từ chối `initialize` trong cửa sổ thăm dò 5 giây. Đề xuất trong PR #66595, thay đổi này xử lý các lỗi hồi quy do #65282 gây ra.

Tìm kiếm web với `"provider": "random"` đã được sửa để xoay provider khi hết quota và các lỗi provider khác, không chỉ khi gặp HTTP 429. Được báo cáo tại #60176, giải quyết trong PR #66881.

**Đáng chú ý**

Dịch vụ OpenCode Desktop khởi động lại ở trạng thái idle rò rỉ khoảng 16 MiB heap mỗi lần tải lại file plugin cục bộ (issue #66944, 18 bình luận). Mức tăng này không phụ thuộc vào timeout dọn dẹp plugin, nên tác giả plugin không thể xử lý vòng.

Trên Linux, các MCP HTTP handler có thể đọc registry rỗng trên thư mục lạnh, khiến lệnh `opencode mcp list` đầu tiên báo "No MCP servers configured" (issue #54192, 9 bình luận).

Trên Windows, các lệnh công cụ `bash` bị timeout hoặc hủy vẫn còn sống dưới daemon `opencode-pty.exe` (issue #66617, 8 bình luận).

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/earendil-works/pi">earendil-works/pi</a></summary>

**Có gì thay đổi**

MCP `2026-07-28`, bản sửa đổi giao thức không trạng thái, được thêm vào `pi-mcp` và extension MCP của Pi trong PR #12652 (đã đóng). Các server ở phiên bản cũ hơn vẫn hoạt động như trước, nên điều này chỉ quan trọng khi bạn kết nối tới server đã nói được bản sửa đổi mới.

`/reload` hoặc resume không còn sắp xếp lại danh sách tool trong system prompt khi một extension đăng ký tool muộn, đã sửa trong PR #12662 cho issue #12547. Thay đổi thứ tự đó khiến request Anthropic kế tiếp bỏ lỡ prompt cache. Bản sửa này quan trọng nếu bạn reload code giữa phiên với các extension đăng ký tool sau một await.

Codemode không còn crash với `guidelines.flatMap is not a function` khi một MCP tool cung cấp `promptGuidelines` không phải mảng; đã chặn trong PR #12659 cho issue #12660.

**Đáng chú ý**

Issue #12150 (đang mở, 5 bình luận): một lệnh gọi `codemode` sai định dạng với tham số rỗng `{"":""}` làm hỏng phiên. Pi từ chối lệnh gọi ngay tại chỗ, nhưng báo cáo nói rằng phiên vẫn bị ảnh hưởng. Một bản sửa được đề xuất trong #12521, đang chờ maintainer duyệt.

Issue #12588 (đang mở): `pi auth check --no-refresh` báo `ready` và thoát với mã 0 cho một OAuth access token đã hết hạn khi có refresh token được lưu, nên script có thể tin vào một credential cũ. Báo cáo trên 1.6.0; dữ liệu không có bản sửa.

Issue #12572 (đang mở): auto-compaction thất bại vĩnh viễn khi ước lượng token theo ký tự đếm thiếu, báo cáo trên 1.6.1 với một transcript CJK.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

**Điều gì đã thay đổi**

Hosted Harness giờ khôi phục các Turn bị gián đoạn sau khi Broker chuyển đổi dự phòng, tiếp tục Turn gốc một khi kết quả và checkpoint của nó được xác minh ([PR #18455](https://github.com/QwenLM/qwen-code/pull/18455)). Điều này quan trọng khi Broker chết giữa Turn và bạn cần Turn hoàn tất thay vì khởi động lại.

v0.29.0 đã phát hành, và SDK TypeScript v0.1.40 đi kèm CLI phiên bản 0.29.0. Cập nhật cả hai cùng lúc nếu bạn phụ thuộc vào CLI khớp phiên bản trong SDK.

Trình chọn model `/advisor` làm hỏng `advisorModel` trong `settings.json` bằng cách thêm một null byte và URL (issue [#18562](https://github.com/QwenLM/qwen-code/issues/18562), 4 bình luận, báo cáo trên 0.28.7). Dữ liệu không cho thấy bản sửa nào; nếu bạn dùng `/advisor`, hãy kiểm tra giá trị sau khi chọn.

**Đáng chú ý**

Gemini 2.5 Pro, Flash và Flash-Lite bị giới hạn ở 8K output token thay vì 64K, vì bảng output chỉ liệt kê Gemini 3 và 4 (issue [#18629](https://github.com/QwenLM/qwen-code/issues/18629)). Báo cáo của người dùng nói rằng điều này ghi đè catalog đi kèm. Dữ liệu không có bản sửa.

Các tên K3 trần của Kimi Code (`k3.1-pro`, `k3.1-pro-highspeed`, `k3-256k`) nhận giới hạn output 32K thay vì 128K (issue [#18627](https://github.com/QwenLM/qwen-code/issues/18627)). Dữ liệu không có bản sửa.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/BuhDuy256/agents-radar) tự động tạo.*