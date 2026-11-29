# Bản tin AI từ cộng đồng công nghệ 2026-11-29

> Nguồn dữ liệu: [Dev.to](https://dev.to/) + [Lobste.rs](https://lobste.rs/) | 5 mục | Tạo lúc: 2026-11-29 07:09 UTC

---

## Thử nghiệm và so sánh
### MCP server trung vị tốn 4.971 token; một số vượt cửa sổ 200K
Tác giả gửi `initialize` rồi `tools/list` đến 13.658 MCP server đang chạy trong registry chính thức, không dùng thông tin xác thực, và đếm định nghĩa tool trả về với ước lượng một token cho bốn ký tự. Kiểm tra này chạy lại mỗi ngày. Chi phí trung vị là 4.971 token (13 tool); 75% dưới 10.000; 247 server vượt 50.000; ba server vượt 200.000, cao nhất là LeanrIQ với 236.687 token. Chi phí gắn với độ dài mô tả nhiều hơn là số lượng tool: Customermates tốn 3.436 token mỗi tool, so với 310 của Agent Data Tools. Một giới hạn: đây chỉ là định nghĩa tool, đo một lần, và số token là ước lượng.
Nguồn: [dev.to](https://dev.to/serverdex/i-measured-the-context-cost-of-13658-live-mcp-servers-most-are-cheap-a-few-eat-your-whole-window-3kp0)
Tương tác: 5 reaction · 8 bình luận · đọc 5 phút

### AXI báo cáo prompt 620 token giữ nguyên qua 80.000 bước
Tác giả chạy runtime AXI từ kiến trúc của Rajnish Choubey, cách này giữ trạng thái job chính xác trên host và dựng lại prompt ngắn mỗi bước, so với chat history được giữ nguyên. Trên model 7B qua 80.000 bước, trạng thái được giữ khớp với oracle ở mọi bước và prompt giữ quanh 620 token, không bao giờ vượt 660. So với vLLM 0.31.0 có prefix caching qua 108 bước, chat history được giữ tính 1,78 lần token prompt; trong cửa sổ 32.768 token, chat history được giữ dừng ở 108–235 bước trong khi AXI chạy 1.500 bước. Một lần chạy Gemini 3.8 Flash báo cáo $0,0012 mỗi bước đã xác minh so với $0,0052. Mọi số liệu đến từ các trang test do tác giả liên kết và không phải bản sao độc lập.
Nguồn: [dev.to](https://dev.to/shalendra_gaur_ecd0567a49/what-serving-fleets-pay-for-agent-history-and-the-620-token-prompt-that-stays-flat-1edo)
Tương tác: 3 reaction · 0 bình luận · đọc 5 phút

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/BuhDuy256/agents-radar) tự động tạo.*