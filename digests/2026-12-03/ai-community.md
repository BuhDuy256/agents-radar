# Bản tin AI từ cộng đồng công nghệ 2026-12-03

> Nguồn dữ liệu: [Dev.to](https://dev.to/) + [Lobste.rs](https://lobste.rs/) | 5 mục | Tạo lúc: 2026-12-02 21:34 UTC

---

## Workflow
### AI lập kế hoạch, compiler viết SQL để mọi bước đều có thể xem lại
Tác giả đề xuất tách việc sinh SQL thành hai phần: model chỉ chuyển yêu cầu ngôn ngữ tự nhiên thành các bước chuẩn, còn một compiler xác định tạo ra SQL cuối cùng. Lý lẽ: chuyển trực tiếp ngôn ngữ tự nhiên sang SQL cho truy vấn phức tạp chỉ đạt khoảng 60% chính xác, và ngay cả ở 90% con người vẫn phải xem lại từng dòng, nên khâu review mới là nút thắt thật sự. SQL khó kiểm tra vì đọc từ trong ra ngoài, che giấu trạng thái trung gian, và các tác vụ ad-hoc không có bộ test. Tách lập kế hoạch khỏi sinh mã đẩy phần bất định vào bản kế hoạch, nơi con người có thể phát hiện bước sai. Áp dụng khi SQL phục vụ báo cáo, đối soát hoặc batch job.
Nguồn: [dev.to](https://dev.to/esproc_spl/ai-written-sql-and-stored-procedures-from-works-to-trusted-30e8)
Tương tác: 11 reactions · 3 comments · 16 min read

### Phân biệt chi phí trả một lần và chi phí trả mỗi lượt trong Claude Code
Tác giả đo một phiên Claude Code thực tế khoảng 82k token trước khi ngắt kết nối bất cứ thứ gì. Tin nhắn chiếm khoảng 60k token (73%); chi phí cố định khoảng 22k, chia cho định nghĩa công cụ MCP (7.7k), skills (6k), file memory (4.2k) và system prompt (2.5k); các connector trì hoãn tốn zero vì schema chỉ tải khi dùng. Các MCP server bị nghi ngờ không phải nguyên nhân. Cách sửa của tác giả: giảm kích thước kết quả tìm kiếm giúp một phản hồi từ hơn 9.000 byte xuống khoảng 1.560 (giảm khoảng 83%), quyết định năm lựa chọn rút gọn thành một dòng mỗi cái, và việc đào sâu dài chuyển sang sub-agent chỉ trả về kết luận.
Nguồn: [dev.to](https://dev.to/michael_chuang_f9e5809d21/where-the-tokens-actually-go-measuring-a-claude-code-session-4kld)
Tương tác: 2 reactions · 3 comments · 5 min read

## Thử nghiệm và so sánh
### Ticket Claude Code của tác giả được làm lại ba lần trong hai giờ
Tác giả lấy log cho một ticket tính năng iOS: lần thử đầu dùng khoảng 99k output token và 21,5 triệu cached input token, lần hai khoảng 47k output và 11,2 triệu cached, lần ba khoảng 61k output và 19,5 triệu cached — tổng cộng khoảng 207k output và 52 triệu cached trong khoảng hai giờ. Hai lần làm lại chiếm khoảng 60% tổng chi phí. Nguyên nhân gốc theo tác giả không phải model: test của dự án không chạy được cục bộ, nên agent không thể tự kiểm tra trước khi bàn giao. Theo tác giả, làm cho test chạy được và rút gọn output của test quan trọng hơn các thủ thuật prompt.
Nguồn: [dev.to](https://dev.to/michael_chuang_f9e5809d21/where-the-tokens-actually-go-measuring-a-claude-code-session-4kld)
Tương tác: 2 reactions · 3 comments · 5 min read

### MCP cho quyền truy cập, Skills cho kiến thức, tác giả lập luận
Tác giả nêu một sự phân biệt thay vì chạy thử nghiệm: MCP (Model Context Protocol) kết nối AI với công cụ và dữ liệu bên ngoài — đọc file, tạo GitHub issue, truy vấn database — còn Skills dạy cách thực hiện một tác vụ, ví dụ review pull request hoặc tuân theo giọng thương hiệu. Tóm tắt một dòng theo tác giả là "MCP = Access, Skills = Know-how." MCP khả dụng ngay khi kết nối; Skills chỉ tải khi liên quan, theo tác giả. Khuyến nghị: bắt đầu với Skills cho các quy trình sẵn có, thêm MCP khi AI cần chạm vào hệ thống thật, và kết hợp cả hai cho công việc cần cả đôi. Đây là ý kiến của tác giả, không phải so sánh có đo lường.
Nguồn: [dev.to](https://dev.to/techwithsam/skills-vs-mcp-whats-the-difference-and-when-to-use-each-51df)
Tương tác: 8 reactions · 6 comments · 3 min read

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/BuhDuy256/agents-radar) tự động tạo.*