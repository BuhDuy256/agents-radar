# Bản tin cộng đồng Hacker News AI 2026-12-04

> Nguồn dữ liệu: [Hacker News](https://news.ycombinator.com/) | 8 tin | Tạo lúc: 2026-12-04 00:59 UTC

---

### MiniMax ra mắt model mở M4 với 2,74T tham số và ngữ cảnh 1 triệu token
MiniMax công bố MiniMax-M4, một model Mixture-of-Experts đa phương thức gốc, mở trọng số, với tổng 2,74T tham số, 66B tham số hoạt động mỗi token và cửa sổ ngữ cảnh 1 triệu token. Công ty cho biết sẽ sớm phát hành trọng số. Model dùng MiniMax Sparse Attention 2 và MFlashKV để đẩy KV cache runtime ra SSD, kèm chiến lược RL scale-out-rồi-scale-in với distillation on-policy đa teacher. MiniMax tuyên bố M4 đạt kết quả cạnh tranh trên các tác vụ coding dài hơi và agentic, và throughput cao hơn nhiều model mở nhỏ hơn trên phần cứng Ascend 950DT. Tài liệu không đưa bảng benchmark.
Nguồn: [github.com](https://github.com/MiniMax-AI/MiniMax-M4) · [HN](https://news.ycombinator.com/item?id=50747624)
395 điểm · 144 bình luận

### Các nhóm agent của DeepMind cắt chi phí mạch lượng tử, được Lean kiểm chứng
Google DeepMind dùng các nhóm agent Gemini 4 để cải thiện thuật toán lượng tử đã biết, rồi chứng minh từng kết quả bằng Lean. Kết quả công bố gồm mức giảm chi phí 11,8× cho một phép tính nhiệt hạch giam giữ quán tính, mô phỏng rẻ hơn 8× cho một phân tử nhạy sáng, và cải thiện 2,5× cho Cytochrome P450, với bộ nhớ giảm từ 481 xuống 333 qubit. Các nhóm cũng báo cáo tăng tốc 2,57× cho một cài đặt thuật toán Grover và 290× cho arcsin. DeepMind mở mã thư viện Lean, đặc tả bài toán và các lời giải đã kiểm chứng. Hạn chế: những mạch này vẫn cần nhiều tài nguyên hơn mức mà máy tính lượng tử sửa lỗi thời kỳ đầu có thể cung cấp.
Nguồn: [deepmind.google](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/) · [HN](https://news.ycombinator.com/item?id=50731215)
139 điểm · 24 bình luận

### Harness ext cho agent tự viết chính sách thực thi, được kiểm chứng trước khi nạp
Các nhà nghiên cứu tại UT Austin giới thiệu ext, một harness cho agent lấy cảm hứng từ eBPF. Agent viết chính sách thực thi qua các hook có kiểu trong một ngôn ngữ hạn chế, và một bộ kiểm chứng SMT dùng Z3 chứng minh từng chính sách thỏa các quy tắc có sẵn và quy tắc của người vận hành trước khi nạp. Harness nắm cơ chế và thực thi các bất biến. Trong thử nghiệm ban đầu, ext báo cáo không có vi phạm quy tắc nào trên hơn 550 lần chạy, giữ ngân sách 0,30 USD trong cả sáu lần chạy một tác vụ QA log sự cố 1,2 triệu token, và đạt 199/204 rồi 204/204 trên một bài kiểm tra sự cố cửa sổ 200K, nơi Sonnet 4.6 bản gốc hủy cả hai lần chạy. Nhóm tác giả cho biết ext đang được phát triển tích cực và mã sẽ sớm được phát hành.
Nguồn: [ut-infraai.github.io](https://ut-infraai.github.io/2026/12/01/agent-harnesses-need-their-ebpf/) · [HN](https://news.ycombinator.com/item?id=50740535)
282 điểm · 82 bình luận

### Black Forest Labs ra mắt FLUX 3.1 Image, tạo ảnh trong 3 giây
Black Forest Labs công bố FLUX 3.1 Image, công ty cho biết tạo và chỉnh ảnh trong 3 giây và đạt điểm cao hơn Nano Banana 2.1 trong bảng xếp hạng Elo của bên thứ ba. Model hỗ trợ chỉnh sửa bằng mask, chỉ định màu theo mã hex, bounding box, nhất quán đa tham chiếu, và đầu ra tới 16 MP trong dưới 15 giây. Hai chế độ có giá 0,015 USD cho mỗi ảnh 1 MP ở chế độ nhanh và 0,030 USD ở chế độ chất lượng, đã gồm ảnh đầu vào. Công ty cho biết doanh nghiệp có thể mua bản quyền trọng số và tinh chỉnh trên dữ liệu riêng. Model có trong Image Studio và qua API BFL.
Nguồn: [bfl.ai](https://bfl.ai/blog/flux-3-1) · [HN](https://news.ycombinator.com/item?id=50750293)
96 điểm · 25 bình luận

### Nguyên mẫu Truss nhắm tới phần mềm do agent viết, được kiểm chứng hình thức
Bret Taylor công bố Truss, một ngôn ngữ nguyên mẫu với đơn vị nguyên tử là hợp đồng quy định cấu trúc dữ liệu, hàm và các hành vi được kiểm chứng hình thức. Nhà cung cấp triển khai hợp đồng và gửi kèm chứng minh tuân thủ, nên bên dùng chỉ tin vào tuyên bố trong hợp đồng thay vì tự kiểm chứng lại từng nhà cung cấp. Trình biên dịch tạo chứng minh tính đúng đắn và dùng bằng chứng được cung cấp để xác nhận các ràng buộc. Thư viện chuẩn có ví dụ cho sort, SHA-256, đóng khung phản hồi HTTP, giải nén ZIP, chuỗi JSON, CRC-32 và byte buffer. Tác giả nói Truss chỉ là nguyên mẫu và xem nó như gợi ý mở đầu cho thảo luận về nền tảng cho phần mềm do agent viết, không phải một ngôn ngữ hoàn chỉnh.
Nguồn: [github.com](https://github.com/finiteloop/truss) · [HN](https://news.ycombinator.com/item?id=50733838)
129 điểm · 100 bình luận

### Dwarkesh Patel đề xuất triển khai công khai 90 ngày trước khi dùng cho RSI
Dwarkesh Patel đề xuất sửa đổi bài luận về nhịp độ của Dario Amodei: một model phải được triển khai công khai ít nhất 90 ngày trước khi có thể dùng để xây dựng model kế nhiệm. Ông lập luận rằng nếu một model quá nguy hiểm để phát hành, thì dùng nó cho tự cải thiện đệ quy trong data center còn nguy hiểm hơn. Ông cũng dự đoán khoảng cách năng lực giữa model nội bộ và bên ngoài sẽ tăng, dẫn các ước tính bị rò rỉ rằng khoảng một phần ba mức dùng Claude là của chính Anthropic và hơn 70% compute của họ dành cho huấn luyện, thử nghiệm hoặc dùng nội bộ. Bài luận không đưa bằng chứng rằng các lab đã áp dụng chính sách này.
Nguồn: [dwarkesh.com](https://www.dwarkesh.com/p/no-internal-external-gap) · [HN](https://news.ycombinator.com/item?id=50735572)
852 điểm · 554 bình luận

### Báo cáo Goldman Sachs chỉ ra dấu hiệu sớm AI ảnh hưởng việc làm ở Mỹ
Goldman Sachs đang thấy những dấu hiệu đầu tiên của việc AI lấy việc làm của người Mỹ, theo một báo cáo của Yahoo Finance. Không lấy được nội dung bài viết, nên không xác nhận được số liệu, ngành hay khoảng thời gian nào từ tài liệu.
Nguồn: [finance.yahoo.com](https://finance.yahoo.com/markets/article/goldman-sachs-is-seeing-the-first-signs-of-ai-taking-american-jobs-191438734.html) · [HN](https://news.ycombinator.com/item?id=50749819)
103 điểm · 88 bình luận

Không lấy được toàn bộ nội dung bài viết.

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/BuhDuy256/agents-radar) tự động tạo.*