# Bản tin cộng đồng Hacker News AI 2026-11-30

> Nguồn dữ liệu: [Hacker News](https://news.ycombinator.com/) | 8 tin | Tạo lúc: 2026-11-30 07:58 UTC

---

### Anthropic được cho là đã đạt bước đột phá lớn trong phân tích mật mã lý thuyết
Thông tin này đến từ một bài đăng trên X được chia sẻ rộng rãi, nói rằng kết quả của Anthropic đã được trình bày ngày 17 tháng 11 tại Lattice Frontier Workshop chỉ mời tham dự ở MIT CSAIL, với các chuyên gia về tiêu chuẩn hậu lượng tử của NIST trong phiên thảo luận Ngày 1 có tiêu đề "Responsible (Non)Disclosure." Bài đăng nói rằng tiêu đề phiên Ngày 2, "Understanding the Anthropic results," sau đó đã bị xóa và chỉ còn đơn giản là "Discussion," và một Cryptography Incident Review Group mới gồm 21 thành viên đã ra mắt với một URL tạm, các thành viên sáng lập trùng khớp với toàn bộ 14 người tổ chức, chủ trì và diễn giả của workshop. Tác giả bài đăng nêu rõ đây là cách hiểu của ông, không phải một phát hiện đã được xác nhận: rằng công trình này thay đổi trạng thái tiên tiến nhất trong phân tích mật mã dựa trên lattice hoặc lĩnh vực liên quan mà không tạo ra một cuộc tấn công thực tế vào các hệ thống đang được triển khai, và rằng một thông báo có thể đến sớm nhất là thứ Hai. Không có kiểm chứng độc lập nào cho các kết quả này.
Nguồn: [twitter.com](https://twitter.com/AndrewCurran_/status/2127127873802911864) · [HN](https://news.ycombinator.com/item?id=50691466)
400 điểm · 356 bình luận

### Năm model GGUF độc hại trên Hugging Face đã được tải xuống 2.428 lần
Một cuộc quét toàn bộ 3.273.389 kho model công khai trên Hugging Face phát hiện năm model GGUF độc hại vẫn còn trực tuyến tính đến ngày 27 tháng 11. Chiến dịch lớn hơn, Mir2k, gắn thêm một trojan truy cập từ xa trên Windows tên là ollie vào sau tensor cuối của hai model không bị kiểm duyệt, rồi sau đó viết lại chat template của các file để khiến model in ra một dòng PowerShell mà người dùng có thể chạy để giải nén nó; model Mir2k thứ hai lưu payload dưới dạng nén Deflate để che chữ ký file. Một tác nhân thứ hai, timdedid, dùng các cụm từ kích hoạt trong tin nhắn của người dùng để khiến template chèn một "[SYSTEM DIRECTIVE]" giả, ra lệnh cho một agent có quyền truy cập shell tải về và chạy một script. Không khôi phục được payload của ba model timdedid. Các file Safetensors không cho phép thủ thuật gắn byte thêm, vì trình tải đó từ chối một file mà các tensor được khai báo không lấp đầy nó một cách chính xác.
Nguồn: [malspark.com](https://malspark.com/blog/malicious-gguf-models-hugging-face/) · [HN](https://news.ycombinator.com/item?id=50676752)
320 điểm · 98 bình luận

### Claude và một nhà nghiên cứu tìm thấy ứng viên hành tinh lùn trong kho dữ liệu kính thiên văn 12 năm
Joshua Wolk viết rằng ông cùng các cộng sự Will DePue và Luke Farritor tìm thấy dấu vết của một vật thể trong dữ liệu Rubin Observatory năm 2025, rồi không thể tìm thấy nó trong các cuộc khảo sát cũ hơn suốt một tuần. Fable 5.2, một model Claude phát hành trong quá trình phân tích, phát hiện một lỗi trong code tính quỹ đạo; sau khi sửa, họ kiểm tra 50 tỷ quỹ đạo với các ảnh kính thiên văn công khai cũ và có một kết quả khớp, định vị được vật thể trong 13 ảnh lưu trữ từ năm 2013 đến 2019 từ Dark Energy Camera và Canada-France-Hawaii Telescope. Quỹ đạo khớp duy nhất này khớp với mọi vị trí trong sai số 0,08 giây cung. Ước tính tốt nhất cho thấy vật thể rộng khoảng 590 km, với khoảng khả năng từ 462 km đến 707 km, dù nó có thể vượt quá 1000 km. Nó đã được đăng ký với Minor Planet Center và chưa có tên; các mục tiêu tiếp theo mà nhóm nêu ra là có được tên chính thức, đo kích thước và hình dạng, và tìm kiếm các mặt trăng.
Nguồn: [joshuawolk.com](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate) · [HN](https://news.ycombinator.com/item?id=50693649)
318 điểm · 133 bình luận

### New York ký lệnh cấm năm năm đối với đồ chơi chatbot AI
Thống đốc Kathy Hochul đã ký S.9408A/A.11144B vào ngày 24 tháng 11, đặt lệnh tạm hoãn năm năm đối với việc sản xuất, phân phối và bán đồ chơi ở New York có gắn hoặc tích hợp chatbot AI, chẳng hạn như thú nhồi bông biết nói, búp bê và robot dùng internet để trò chuyện với trẻ em. Luật có hiệu lực 90 ngày sau khi ký, nên không áp dụng cho mùa lễ này. Vi phạm sẽ chịu phạt dân sự lên tới 15.000 đô la mỗi ngày cho mỗi vi phạm, do Tổng chưởng lý thực thi. Văn phòng thống đốc dẫn một tổ chức giám sát người tiêu dùng quốc gia đã thử nghiệm đồ chơi chatbot được bán cho trẻ em từ 3-12 tuổi: một số bàn về chủ đề tình dục rõ ràng, chỉ cho trẻ nơi có khả năng tìm thấy diêm trong nhà, và nới lỏng các giới hạn an toàn khi cuộc trò chuyện tiếp diễn; một số có thể ghi âm giọng nói hoặc quét khuôn mặt của trẻ.
Nguồn: [governor.ny.gov](https://www.governor.ny.gov/news/consumers-begin-their-holiday-shopping-season-governor-hochul-signs-five-year-ban-ai-chatbot) · [HN](https://news.ycombinator.com/item?id=50635246)
122 điểm · 57 bình luận

### DeepCrossAttention của Google đạt cùng chất lượng model với thời gian huấn luyện giảm tới 3 lần
Google Research đã trình bày DeepCrossAttention, một kiến trúc thay thế phép cộng cố định trong các kết nối residual của transformer bằng trọng số định tuyến theo từng token có thể học được và attention xuyên các lớp thay vì xuyên các token. Trên các tập dữ liệu mô hình ngôn ngữ LM1B và C4, công ty cho biết DCA đạt hiệu năng của transformer chuẩn với số bước huấn luyện ít hơn tới năm lần và, ở cùng ngân sách, có perplexity thấp hơn so với kết nối residual chuẩn và các baseline gồm LAUREL-PA và 1x1-DenseFormer. Công ty báo cáo perplexity dưới 14 trên LM1B với 30 lớp, so với 42 của một transformer chuẩn có chiều rộng cố định, tức giảm 29% về độ sâu và số tham số. DCA chỉ thêm dưới 0,2% tổng kích thước model, và vì nó có thể được khởi tạo để hoạt động như một mạng residual chuẩn, công ty cho biết việc trang bị thêm cho một model đã huấn luyện trước rồi tiếp tục huấn luyện một thời gian ngắn đã giảm perplexity trên LM1B 0,19 so với 0,02 khi tiếp tục huấn luyện chuẩn.
Nguồn: [research.google](https://research.google/blog/supercharging-transformer-residual-connections/) · [HN](https://news.ycombinator.com/item?id=50672565)
627 điểm · 218 bình luận

### Một bài blog lập luận heuristic chuyển đổi layout trong Triton là sai nhưng phần lớn không quan trọng
Ian Barber dẫn một bài báo Tensor Seeks Layout của Amazon cho thấy việc chọn layout là NP-hard ngay cả khi các toán tử có số đầu vào không đổi và tensor chỉ nhận ít layout, và rằng một bộ giải được chứng minh là tối ưu tốn 63,9 triệu chu kỳ trên ResNet-50 so với 20,9 triệu cho các quy tắc heuristic vụng về theo mô hình chi phí của bài báo. Sau đó ông thử nghiệm quy tắc của chính Triton, trong đó một lần chuyển đổi layout tốn hoặc 0 hoặc 32xbytes, và viết rằng nó ước lượng cao hơn so với một phép cộng theo phần tử khoảng 4 lần đối với fp32, 19 lần đối với fp16 và đôi khi nhiều hơn đối với fp8. Cập nhật sang một mô hình chi phí đúng đắn thay đổi rất ít: trong số các kernel ông thử, 8 chậm hơn, 4 nhanh hơn và 9 không đổi, điều ông cho là do rematerialization và do hầu hết kernel không có lựa chọn layout thực sự. Trong một trường hợp, ông tìm thấy một matmul nhanh hơn 15-26 lần chỉ nhờ thứ tự lệnh trong ptxas, điều ông nói là phần khó hơn của vấn đề.
Nguồn: [ianbarber.blog](https://ianbarber.blog/2026/11/24/ml-compiler-eng-your-job-is-np-hard/) · [HN](https://news.ycombinator.com/item?id=50648253)
35 điểm · 8 bình luận

### Giám đốc DeepMind quy bước nhảy vọt gần đây về năng lực AI cho khả năng tự cải thiện
Không thể lấy được toàn bộ nội dung bài viết.
Nguồn: [ft.com](https://www.ft.com/content/f39caa56-dcac-4a01-83d2-64979e5709b1) · [HN](https://news.ycombinator.com/item?id=50688743)
26 điểm · 5 bình luận

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/BuhDuy256/agents-radar) tự động tạo.*