# BÀI 1: Phân tích & Lựa chọn (Lựa chọn công cụ tối ưu & Hạn chế chuyển đổi ngữ cảnh)

**Đáp án lựa chọn:** Phương án C

## Phân tích chi tiết tại sao phương án C là tối ưu nhất
Phương án C thể hiện sự phân bổ công cụ AI một cách chính xác dựa trên đặc điểm của từng tác vụ, giúp tối ưu hóa việc quản lý ngữ cảnh dự án và nâng cao năng suất lập trình:

1. **Sử dụng Web Chat để phác thảo tài liệu API:** Việc viết tài liệu đòi hỏi khả năng lập luận ngôn ngữ tự nhiên tốt và không cần truy cập quá sâu vào toàn bộ mã nguồn. Web Chat (như ChatGPT, Claude) là công cụ lý tưởng cho việc tạo ra các đoạn văn bản dài, trình bày rõ ràng như Markdown.
2. **Sử dụng Trợ lý lập trình cấp cao (Agentic/Repository-wide Assistant) để tái cấu trúc (Refactor):** Việc sửa đổi đối tượng `Book` kéo theo sự thay đổi trên nhiều tệp tin phụ thuộc (`Book.java`, `BookService.java`, `BookController.java`, `BookRepository.java`). Trợ lý cấp cao có khả năng đọc hiểu ngữ cảnh toàn bộ dự án (Context Window rộng), giúp phân tích sự phụ thuộc và tự động cập nhật đồng bộ mã nguồn trên cả 4 tệp tin một cách chính xác. Lập trình viên không phải tốn thời gian mở từng file và dò tìm.
3. **Sử dụng Trợ lý lập trình tiêu chuẩn (Inline completion) để sửa lỗi cú pháp nhanh:** Đối với các lỗi nhỏ (thiếu dấu `;` hay sai kiểu dữ liệu) ngay tại dòng mã đang viết, công cụ inline gợi ý sửa ngay tại chỗ. Lập trình viên có thể chấp nhận ngay lập tức mà không cần rời khỏi màn hình hiện tại, loại bỏ hoàn toàn việc chuyển đổi ngữ cảnh (Context Switching), giúp duy trì mạch suy nghĩ (flow).

## Nhược điểm và giới hạn của các phương án còn lại

**Phương án A (Chỉ sử dụng Web Chat cho cả 3):**
- **Tác hại của Context Switching:** Việc liên tục chuyển đổi giữa IDE và trình duyệt web để sao chép/dán mã nguồn sẽ làm gián đoạn luồng suy nghĩ của lập trình viên, gây mất tập trung, tốn thời gian và làm giảm năng suất đáng kể.
- **Rủi ro khi sửa nhiều file:** Khi tái cấu trúc nhiều file, lập trình viên phải copy nhiều đoạn code rời rạc, sau đó cẩn thận dán lại kết quả vào đúng từng file. Context window của Web Chat bị giới hạn ở đoạn mã được copy, thiếu liên kết toàn cục của dự án, và quá trình thủ công này rất dễ sinh ra lỗi đè code sai vị trí.

**Phương án B (Chỉ sử dụng Trợ lý lập trình tiêu chuẩn - Inline Code Assistant):**
- **Giới hạn về Context Window:** Trợ lý inline thường có phạm vi nhận thức ngữ cảnh nhỏ (chỉ file đang mở hoặc các tab lân cận). Nó không có khả năng tự động phân tích cấu trúc toàn bộ dự án để thực hiện thay đổi đồng loạt trên nhiều file cùng lúc, do đó sẽ thất bại hoặc không hoàn thiện được tác vụ tái cấu trúc đối tượng `Book`.
- **Hạn chế sinh văn bản độc lập:** Công cụ inline được thiết kế chuyên biệt để dự đoán và tự động hoàn thành mã nguồn, không tối ưu cho việc tạo lập một tài liệu văn bản (API Guide) dài và có cấu trúc theo dạng prompt-and-response.
