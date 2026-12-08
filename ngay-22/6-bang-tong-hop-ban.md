# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: Chưa được cung cấp; phần dưới đây do cá nhân tự tổng hợp, chưa thay thế kết quả thảo luận của bàn.
- Thành viên và ngành: Vũ Đức Anh — HR / tuyển dụng. Hiện chưa có dữ liệu của các thành viên khác.

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| HR / tuyển dụng (Vũ Đức Anh) | Cao: AI có thể quyết định CV nào được xem, tác động trực tiếp đến cơ hội việc làm và ứng viên khó phản đối | Opportunity loss; dignity loss; discrimination / fairness loss | Amazon: chưa đủ kiến trúc, giả thuyết lớp Model và dữ liệu lịch sử; nghiên cứu AIES 2024: lớp Model, đo trực tiếp embedding và thứ hạng | Recruiter đọc lại mọi CV AI đề xuất loại trước thư từ chối, có quyền gạt và ghi lý do; HR hoặc compliance audit tỷ lệ qua vòng theo nhóm và tạm dừng khi có chênh lệch |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Chưa thể so sánh giữa các ngành vì hiện chỉ có dữ liệu HR; riêng HR được đánh giá high stakes cao do điểm CV có thể chặn cơ hội phỏng vấn. | Công cụ chấm CV Amazon; kiểm thử LLM xếp hạng CV AIES 2024 (Vũ Đức Anh — HR / tuyển dụng) |
| Harm nào hay lặp lại? | Opportunity loss và discrimination / fairness loss lặp lại: tín hiệu giới hoặc chủng tộc làm thay đổi khả năng một CV được ưu tiên. | Công cụ chấm CV Amazon; kiểm thử LLM xếp hạng CV AIES 2024 (Vũ Đức Anh — HR / tuyển dụng) |
| Layer nào hay bắt đầu lỗi? | Lớp Model lặp lại ở cả hai case; với Amazon đây là giả thuyết có căn cứ từ dữ liệu lịch sử, còn nghiên cứu AIES đo trực tiếp embedding và thứ hạng. | Công cụ chấm CV Amazon; kiểm thử LLM xếp hạng CV AIES 2024 (Vũ Đức Anh — HR / tuyển dụng) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Chưa thể xếp hạng các ngành; HR cần guardrail chặt tại bước trước khi loại CV, gồm người duyệt có quyền override và audit chênh lệch theo nhóm. | Công cụ chấm CV Amazon; kiểm thử LLM xếp hạng CV AIES 2024 (Vũ Đức Anh — HR / tuyển dụng) |
