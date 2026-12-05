# Bản tin cộng đồng Hacker News AI 2026-12-05

> Nguồn dữ liệu: [Hacker News](https://news.ycombinator.com/) | 8 tin | Tạo lúc: 2026-12-05 07:29 UTC

---

### Cảnh báo của NSA nhắc lại một điểm yếu ECC đã biết từ lâu mà giờ đây các model AI có thể tái tạo
NSA công bố "những khám phá gần đây" liên quan đến mật mã đường cong elliptic (ECC), và một phân tích được đọc rộng rãi cho rằng đây nhiều khả năng là sự tái phát hiện một điểm yếu đã được biết từ ít nhất năm 2015. Tác giả lưu ý rằng CNSA 1.0, ra mắt năm 2015, đã tách riêng ECC cho mức bảo mật 192-bit (P-384) trong khi chỉ cho phép RSA và DH ở mức 128 bit. Hàm ý cho lập trình viên là các đường cong 256-bit như Curve25519 — đến nay vẫn là mặc định trong Chrome, Firefox, WireGuard, Signal và WhatsApp — có thể cần chuyển sang P-384 hoặc các cấu hình hậu lượng tử. Giới hạn: tác giả gọi đây là một giả thuyết, và NSA chưa xác nhận một cuộc tấn công cụ thể hay chi phí của nó.
Nguồn: [an.dywa.ng](https://an.dywa.ng/ecc.html) · [HN](https://news.ycombinator.com/item?id=50762585)
858 điểm · 596 bình luận

### Anthropic công bố đường cong loss pretraining và cho rằng chỉ loss thì không thể dẫn dắt biên giới
Anthropic công bố xu hướng loss pretraining của mình bên cạnh của OpenAI, và đồng sáng lập Jared Kaplan lập luận loss có ba nhược điểm khi dùng làm giới hạn an toàn: nó bỏ qua các tiến bộ năng lực từ reinforcement learning, dễ bị lách, và nếu chỉ giới hạn pretraining thì sẽ đẩy các lab tăng quy mô RL thay vào đó. Ông ủng hộ dùng loss như một công cụ nghiên cứu và dự báo, nhưng nói rằng một cơ chế dẫn dắt an toàn cần đo năng lực trực tiếp nữa. Với các nhóm theo dõi tiến bộ biên giới, điểm thực tế là các loss pretraining gần như giống nhau có thể che giấu khác biệt năng lực lớn — Claude 3.5, 3.6 và 3.7 Sonnet có loss gần như giống nhau nhưng điểm AECI là 130, 133 và 140. Giới hạn: công ty cho biết thang loss của họ không so sánh được với của OpenAI vì mỗi lab đo trên codebase riêng.
Nguồn: [anthropic.com](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) · [HN](https://news.ycombinator.com/item?id=50765700)
165 điểm · 81 bình luận

### MiniMax-M4 ra mắt dưới dạng MoE trọng số mở 2,74T tham số với ngữ cảnh 1M token
MiniMax công bố MiniMax-M4, một model Mixture-of-Experts đa phương thức gốc, trọng số mở, với tổng 2,74T tham số, 66B tham số hoạt động mỗi token, và cửa sổ ngữ cảnh 1M token. Công ty cho biết model dùng thiết kế nhận biết phần cứng để đẩy training và inference tới giới hạn công suất phần cứng, cùng MiniMax Sparse Attention 2 (MSA2) và MFlashKV để đẩy KV cache lúc chạy sang SSD mà không làm tăng độ trễ. Reinforcement learning được mở rộng trên nhiều cluster rồi hợp nhất thành một model bằng multi-teacher on-policy distillation (MOPD). Công ty báo cáo rằng trên accelerator Ascend 950DT, M4 đạt thông lượng cao hơn và độ trễ thấp hơn nhiều model trọng số mở nhỏ hơn chạy trên GB300. Giới hạn: công ty nói trọng số sẽ sớm được phát hành, nên hiện chưa có sẵn.
Nguồn: [github.com](https://github.com/MiniMax-AI/MiniMax-M4) · [HN](https://news.ycombinator.com/item?id=50747624)
564 điểm · 203 bình luận

### OpenAI Dot của một người dùng cải thiện một cận code trọng số hằng mà không được yêu cầu
Tác giả cho biết OpenAI Dot của mình tự động tìm kiếm và tìm ra một code 633 từ cho A(32,12,15), cao hơn ba so với 630 trong bảng của Brouwer, sau khi Dot nhận thấy một seed 630 từ mới được gửi qua email hai ngày trước đó. Dot báo cáo rằng nó đã liệt kê 2^20 từ trong affine span của seed, giữ lại 285.139 từ có trọng số 15, và dùng "three-out, four-in swap" để đạt 633, chạy trên CPU thông thường trong runtime JavaScript được host trong khoảng 12 giây cho lượt tìm và 17 giây cho lượt xác minh. Tác giả đã dựng lại và xác minh độc lập code này. Giới hạn: đây là một cận dưới được cải thiện, không phải chứng minh rằng 633 là tối ưu, và tác giả nói ông không thể biết liệu những prompt từ nhiều tháng trước có thúc đẩy sáng kiến này hay không.
Nguồn: [echo.ls](https://echo.ls/dots-cwc/) · [HN](https://news.ycombinator.com/item?id=50768834)
478 điểm · 200 bình luận

### Anthropic nói Claude vẫn dính các exploit jailbreak cũ
Một bài viết khách mời trên IEEE Spectrum của nhà nghiên cứu an ninh mạng David Kuszmar nói Claude của Anthropic vẫn dính các exploit jailbreak hiện có và công ty dường như không phản hồi trước các báo cáo về những lỗ hổng này. Bài viết dài khoảng 3 phút đọc, không có kết quả, ngày tháng hay chi tiết exploit nào trong phần văn bản thu được. Chỉ một phần của bài viết có thể được lấy về.
Nguồn: [spectrum.ieee.org](https://spectrum.ieee.org/anthropic-ipo-security) · [HN](https://news.ycombinator.com/item?id=50764475)
345 điểm · 195 bình luận

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/BuhDuy256/agents-radar) tự động tạo.*