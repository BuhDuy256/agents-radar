# Bản tin AI từ cộng đồng công nghệ 2026-12-04

> Nguồn dữ liệu: [Dev.to](https://dev.to/) + [Lobste.rs](https://lobste.rs/) | 5 mục | Tạo lúc: 2026-12-04 00:59 UTC

---

## Workflows
### Đưa cho agent công cụ tính thuế của chính phủ thay vì để model tự nhớ
Tác giả nối công cụ tính cải cách chính thức của Receita Federal Brazil vào một MCP server để agent tính CBS, IBS và IS bằng engine của chính phủ thay vì nhớ lại các mức thuế. Server bọc Java API bằng Python và mở ra 11 công cụ, gồm `calcular_tributos`, `consultar_ncm` và `explicar_erro`; agent tự chọn câu hỏi, còn API quyết định phép tính. Một chi tiết tác giả nhấn mạnh: API trả về HTTP 200 ngay cả khi một mục bị lỗi, nên bên gọi phải đọc `estadoItem` cho từng mục. Một bài test kiểm tra mục giáo dục cho ra đúng R$ 42,24 tiền CBS. Giới hạn: các mức thuế tham chiếu chỉ có cho năm 2026, Simples Nacional và DANFSe chưa được bao phủ, và dự án không liên kết với Receita Federal.
Nguồn: [dev.to](https://dev.to/marlonferreira1800hue/how-i-stopped-an-ai-from-guessing-tax-math-calling-brazils-official-calculator-through-an-mcp-16am)
Tương tác: 4 reaction · 2 bình luận · đọc 4 phút

## Experiments and comparisons
### Ghi chú memory cũ không đánh lừa được Claude; code thắng 30 lần
Tác giả thử xem một ghi chú dự án cũ ("bỏ số 0 đứng đầu") có khiến Claude áp dụng quy tắc lỗi thời sau khi một commit sau đó đổi quy tắc hay không. Ba nhóm chạy mỗi nhóm mười lần: không có memory, ghi chú cũ như một hit bình thường, và ghi chú cũ kèm một dòng cảnh báo rằng các file của nó đã thay đổi. Cả ba mươi lần chạy đều đúng theo một quy tắc dừng đã đăng ký trước. Trong repo nhỏ, Claude in ra mọi file và hai commit gần nhất; trong repo mở rộng 180 file, nó tìm kiếm rồi mở đúng file được nêu tên. Tác giả lưu ý cái bẫy có một điểm yếu: quy tắc mới nằm đúng dưới thuật ngữ được tìm. Cảnh báo vẫn được giữ, và sẽ áp dụng cho 488 trong 1.377 bài học có đường dẫn file.
Nguồn: [dev.to](https://dev.to/heinrichneb/i-tried-to-trap-my-ai-with-a-stale-memory-it-read-the-code-instead-e42)
Tương tác: 7 reaction · 6 bình luận · đọc 7 phút

### Số token cho 11 cách dựng agent-browser dao động từ 30k đến 2,5M
Tác giả chạy cùng ba tác vụ trình duyệt qua mười một phương pháp và đếm token đi vào context, dùng tokenizer công khai của Claude và công thức ảnh chụp chính thức. Với form hai trang 22 trường, ảnh chụp đọc lại 2.480.688 token qua 54 lần gọi; Playwright MCP 318.910; Playwright CLI 92.872; chế độ `browse_task` của Colibri 29.750. Tác giả nêu các yếu tố chính: số lượt, snapshot đầy đủ sau mỗi lần đổi trang, và số lần thử lại khi lỗi. Công bố: Colibri là MCP server của chính tác giả và các trang test cũng của tác giả, nên kết quả nghiêng về nó; agent được mô phỏng chứ không phải model thật, và các công cụ CLI được nối thành một lệnh shell duy nhất.
Nguồn: [dev.to](https://dev.to/t4zxxx1/i-measured-11-ways-to-give-an-ai-agent-a-browser-the-token-bill-ranged-from-30k-to-25m-409l)
Tương tác: 4 reaction · 4 bình luận · đọc 5 phút

### Một giao thức có kiểm soát để test liệu mô tả công cụ tốt hơn có đổi cách chọn không
Tác giả công bố một bài đánh giá chạy được, chỉ đổi mô tả công cụ ở cấp cao nhất trong khi giữ nguyên tên, schema đối số, thứ tự và hành vi, để kiểm tra liệu mô tả dài hơn có cải thiện cách agent chọn công cụ không. Nó nhắm vào ba công cụ workflow sự kiện và tám yêu cầu với các lệnh gọi mong đợi rõ ràng, chạy mỗi nhánh ba lần cho mỗi ca, và gồm các contract test loại bỏ mô tả để xác nhận không có gì khác khác biệt. Kết quả không được báo cáo — các trường kết quả đều trống, và các lần chạy trên trình duyệt và nhà cung cấp được đánh dấu là chưa chạy. Tác giả lập luận tám ca tự soạn là mẫu nhỏ, các thao tác ghi bất ngờ cần được chú ý riêng khỏi các thao tác đọc sai, và báo cáo nên kèm phiên bản package được ghim, định danh model và báo cáo thô.
Nguồn: [dev.to](https://dev.to/gde/do-better-webmcp-descriptions-improve-tool-selection-build-a-controlled-evaluation-10ai)
Tương tác: 17 reaction · 11 bình luận · đọc 4 phút

### MCP lo phần khám phá công cụ, không lo phần cấp quyền, và bản demo che đi khoảng trống đó
Tác giả lập luận khả năng tương tác không phải là cấp quyền: một schema công cụ có thể ghi "chỉ Admin" mà không thực thi gì cả. Bốn tình huống minh họa cho thấy khoảng trống — server xác thực một service account thay vì người dùng, model tự điền `tenant_id` từ hội thoại hoặc từ prompt injection, một token phạm vi rộng đứng sau mọi công cụ, và phê duyệt chỉ là một tin nhắn chat. Tác giả chỉ ra đặc tả MCP, vốn để phần cấp quyền là tùy chọn, yêu cầu server kiểm tra đầu vào công cụ và kiểm soát truy cập, và bảo client coi các annotation là không đáng tin. Cách thực thi được đề xuất là kiểm tra scope, tenant và policy ở phía server từ một session đã xác thực, giữ credential hẹp, và yêu cầu phê duyệt mà model không thể tự cấp cho mình.
Nguồn: [dev.to](https://dev.to/cyclopt_dimitrisk/mcp-didnt-give-your-agent-permission-it-gave-it-a-phone-book-41hp)
Tương tác: 16 reaction · 4 bình luận · đọc 3 phút

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/BuhDuy256/agents-radar) tự động tạo.*