# Báo cáo theo dõi nội dung chính thức của AI 2026-12-03

> Cập nhật hôm nay | Nội dung mới: 40 bài | Tạo lúc: 2026-12-02 21:34 UTC

Nguồn dữ liệu:
- Anthropic: [anthropic.com](https://www.anthropic.com) — 36 bài mới (sitemap tổng: 507)
- OpenAI: [openai.com](https://openai.com) — 4 bài mới (sitemap tổng: 1156)

---

# Báo cáo cập nhật AI — 2026-12-03

## Thay đổi gì

- **Anthropic công bố nghiên cứu trên ~2.000 người dùng Claude về sức khỏe tinh thần và việc dùng AI.** Công ty cho biết cách mọi người dùng Claude (dùng có chủ đích so với dùng vì áp lực) gắn với sức khỏe tinh thần chặt hơn mức độ dùng, kèm theo một khảo sát theo dõi dọc trên ~600 người dùng. Đây là nghiên cứu, không phải thay đổi sản phẩm.
- **Anthropic mô tả cách dùng LLM để tìm lỗi logic mà không cần bug oracle tổng quát.** Nhóm tạo một benchmark gồm 21 lỗi logic lịch sử từ lịch sử thay đổi của mã nguồn mở và nhận thấy các phương pháp đơn giản hơn, như agent review code, cho kết quả tốt nhất. Đáng chú ý nếu nhóm bạn dựa vào Claude Code để review.
- **Cyber Verification Program của Anthropic được mở rộng thành ba mức truy cập.** Các chuyên gia bảo mật đủ điều kiện có thể đăng ký để được giảm bộ phân loại chặn và truy cập các model mạnh nhất, gồm Claude Opus 5.5, Sonnet 5.5 và Mythos 5.1. Điều kiện: phải được phê duyệt.
- **Anthropic công bố Enterprise Frontier Safeguards (EFS).** EFS lưu dữ liệu trong hạ tầng cloud do khách hàng kiểm soát thay vì của Anthropic, kết hợp lưu trữ dữ liệu bằng không với phát hiện lạm dụng. Khách hàng đủ điều kiện được ZDR trên Fable 5 và Fable 5.1 cho đến khi EFS sẵn sàng. Hỗ trợ trên Claude Code, Claude Enterprise, Claude Platform, Amazon Bedrock, Google's Agent Platform và Microsoft Foundry.
- **Claude Fable 5 được triển khai lại sau khi Mỹ dỡ bỏ kiểm soát xuất khẩu.** Fable 5 có mặt toàn cầu trên Claude Platform, Claude.ai, Claude Code và Claude Cowork; các gói Pro, Max, Team và một số gói Enterprise được dùng tối đa 50% hạn mức sử dụng hàng tuần đến ngày 7 tháng 7, sau đó dùng qua usage credit.

## OpenAI (chỉ metadata, không có nội dung bài)

- [OpenAI AWS re:Invent 2026](https://openai.com/index/openai-aws-reinvent-2026/) — index
- [Expanding our Salesforce partnership](https://openai.com/index/expanding-our-salesforce-partnership/) — index
- [Bringing Dots to more people in ChatGPT](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/) — index
- [Guide parentalité IA ChatGPT — Internet sans crainte](https://openai.com/index/guide-parentalite-ia-chatgpt-internet-sans-crainte/) — index

## Giá, hạn mức và truy cập

- Không có trang giá, hạn mức hay truy cập nào thay đổi kể từ lần chạy trước. Lần chạy này không ghi nhận baseline nào.

## Nên làm gì

- Nếu nhóm bạn làm bảo mật, hãy kiểm tra xem có đủ điều kiện cho các mức Cyber Verification Program mở rộng không; truy cập cần được phê duyệt qua form đăng ký trong [thông báo](https://www.anthropic.com/news/cyber-verification-program).
- Nếu tổ chức bạn cần lưu trữ dữ liệu bằng không kèm phát hiện lạm dụng, hãy xem điều kiện EFS; nó triển khai theo giai đoạn, trong lúc chờ thì có ZDR trên Fable 5 và Fable 5.1. Xem [Enterprise Frontier Safeguards](https://www.anthropic.com/news/enterprise-frontier-safeguards).
- Nếu bạn dùng Fable 5 trên gói Pro, Max, Team hoặc Enterprise, lưu ý việc tính vào 50% hạn mức sử dụng hàng tuần sẽ kết thúc sau ngày 7 tháng 7; hãy tính trước việc dùng usage credit. Xem [Redeploying Fable 5](https://www.anthropic.com/news/redeploying-fable-5).

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/BuhDuy256/agents-radar) tự động tạo.*