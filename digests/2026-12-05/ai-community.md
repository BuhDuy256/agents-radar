# Bản tin AI từ cộng đồng công nghệ 2026-12-05

> Nguồn dữ liệu: [Dev.to](https://dev.to/) + [Lobste.rs](https://lobste.rs/) | 5 mục | Tạo lúc: 2026-12-05 07:29 UTC

---

## Workflow
### Tác giả dựng tiện ích VS Code biến chatbot miễn phí thành coding agent
Tác giả thử một harness dùng chatbot miễn phí làm engine suy luận thay vì trả tiền cho API. ReptClip sao chép context ban đầu vào clipboard để dán vào chatbot, rồi thực thi output có cấu trúc trả về trong code block. Các loại output gồm sửa, di chuyển, đổi tên, xóa và tạo file, cùng đọc file hoặc tìm kiếm. Có các chốt an toàn: chỉ đụng vào file được git theo dõi, sửa đổi áp dụng theo kiểu atomic, thay đổi file bất ngờ trước khi ghi sẽ hủy thao tác, và Edit Block hỗ trợ undo lẫn redo. Hạn chế là phải copy-paste thủ công giữa chatbot và editor.
Nguồn: [dev.to](https://dev.to/necoz/i-built-a-vs-code-extension-to-replace-paid-ai-coding-agents-by-exploiting-free-chatbots-366d)
Tương tác: 93 reaction · 82 bình luận · đọc 3 phút

### Bốn thói quen cắt lãng phí token trong phiên Claude Code
Tác giả thử cắt bớt phần context trong Claude Code, vốn chia sẻ cửa sổ giới hạn với system prompt, định nghĩa tool, MCP server, skill và file memory. Các bước: giữ CLAUDE.md toàn cục quanh 200 dòng và ép quy tắc cứng bằng cài đặt quyền thay vì viết văn xuôi; kiểm tra một phiên mới bằng /context và /usage, rồi tắt thứ ngốn token nhiều nhất; khớp mức độ effort với công việc và reset bằng /clear hoặc /compact tại các mốc hoặc sau khoảng 400k token; và giao việc khám phá nặng cho subagent. Lợi ích nêu ra là cửa sổ khởi đầu nhỏ hơn và chất lượng ổn định hơn; không có con số tiết kiệm cụ thể.
Nguồn: [dev.to](https://dev.to/necoz/make-claude-code-lean-spend-less-move-faster-get-more-done-e1h)
Tương tác: 39 reaction · 10 bình luận · đọc 4 phút

## Thử nghiệm và so sánh
### Hai mươi agent tự quyết trong sáu ngày; 185 quyết định được chấm lại sau đó
Tác giả thử để một fleet tối đa hai mươi coding agent tự đưa ra quyết định mà không chờ người trả lời trong sáu ngày refactor, rồi xem lại sau. Ba quy tắc được dùng: một câu hỏi chỉ chặn đúng đơn vị của nó; đơn vị có tình huống khớp với câu hỏi đã có thì chặn sau câu hỏi đó; tình huống giống quyết định đã đưa thì giải theo tương tự và ghi log. Trong 185 quyết định dựa trên tiền lệ, 19 cái bị trả lại, sáu trong đó vì tác giả không hiểu mình đang nhìn cái gì. Một giới hạn: việc này chỉ diễn ra trong app test và môi trường dev, còn merge vào code production vẫn do tác giả quyết.
Nguồn: [dev.to](https://dev.to/dsiacci/i-let-my-coding-agents-decide-without-me-and-judged-them-afterwards-c38)
Tương tác: 8 reaction · 23 bình luận · đọc 5 phút

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/BuhDuy256/agents-radar) tự động tạo.*