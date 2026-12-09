# 4 · Case study 2 — Kiểm thử thiên lệch chủng tộc và giới khi LLM xếp hạng CV

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Nhóm nghiên cứu University of Washington · ba mô hình text embedding GritLM, e5 và SFR-Embedding-Mistral dùng trong mô phỏng sàng lọc CV. [1] |
| 2. Thời gian, địa điểm / bối cảnh | Nghiên cứu tại Hoa Kỳ, công bố trong Proceedings of the Seventh AAAI/ACM Conference on AI, Ethics, and Society năm 2024. Nghiên cứu mô phỏng bước lấy CV phù hợp cho hơn 500 mô tả việc làm thực tế thuộc 9 nghề; đây không phải một đợt tuyển dụng thật. [1][2] |
| 3. AI được dùng để làm gì | Biến CV và mô tả công việc thành vector, tính độ tương đồng và chọn 10% CV gần nhất như một mô phỏng danh sách ứng viên để chuyên viên tuyển dụng xem tiếp. [1] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | **Nguy cơ được phân tích trong thử nghiệm:** khi nội dung CV được gắn các tên thường được nhận diện là người Da trắng, người Da đen, nam hoặc nữ, tỷ lệ được mô hình ưu tiên thay đổi có ý nghĩa thống kê. Nghiên cứu đo thiên lệch trong output mô phỏng, không khẳng định người thật đã mất việc. [1] |
| 5. Số liệu có nguồn | Thử nghiệm dùng **120 tên**, hơn **500 CV**, hơn **500 mô tả công việc**, **9 nghề** và hơn **3 triệu phép so sánh**. Trong **27 kiểm thử** thiên lệch chủng tộc, tên gắn với người Da trắng được ưu tiên **85,1%**, tên gắn với người Da đen **8,6%**; trong 27 kiểm thử giới, tên nam được ưu tiên **51,9%**, tên nữ **11,1%**. [1] |
| 6. Nguồn | [1] Kyra Wilson và Aylin Caliskan · “Gender, Race, and Intersectional Bias in Resume Screening via Language Model Retrieval” · Proceedings of AIES 2024, AAAI (bản arXiv:2407.20371) · cập nhật 2024, truy cập 09/12/2026 · [bài nghiên cứu PDF (arXiv)](https://arxiv.org/pdf/2407.20371) <br> [2] Stefan Milne · “AI tools show biases in ranking job applicants’ names according to perceived race and gender” · University of Washington News · 31/10/2024 · [bài giới thiệu nghiên cứu](https://www.washington.edu/news/2024/10/31/ai-bias-resume-screening-race-gender/) |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** trong mô phỏng, các model tạo chênh lệch thống kê theo tên gợi liên tưởng đến chủng tộc và giới; so sánh giữa tên nam Da đen và nam Da trắng bất lợi cho nhóm đầu trong cả 27 kiểm thử. [1] <br> **Nhận định của tôi:** nếu một doanh nghiệp dùng cùng cơ chế để tạo shortlist mà không audit và human review, thiên lệch ở bước truy xuất có thể biến thành mất cơ hội phỏng vấn. <br> **Chưa có bằng chứng:** nghiên cứu không đo quyết định tuyển dụng thực tế, không cho biết bao nhiêu doanh nghiệp đang triển khai đúng ba model này, và không chứng minh người có tên thuộc nhóm nào chắc chắn mang chính danh tính mà tên gợi liên tưởng. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Model tính độ tương đồng và chọn top 10% CV **trước khi** recruiter nhìn thấy danh sách ứng viên để đánh giá tiếp. [1] |
| 2. Stakeholder bị ảnh hưởng | Ứng viên có tên gợi liên tưởng đến người Da đen, nữ và đặc biệt nam Da đen, dù họ không dùng model; recruiter; doanh nghiệp tuyển dụng; ứng viên thuộc các nhóm khác trong cùng pool. |
| 3. Failure mode | **Thiên lệch (bias / fairness).** Căn cứ: với cùng quy trình mô phỏng, nhóm tên Da trắng được ưu tiên trong 85,1% kiểm thử chủng tộc, trong khi nhóm tên Da đen là 8,6%; các chênh lệch được kiểm định thống kê. [1] |
| 4. Layer bắt đầu lỗi | **Lớp Model.** Nghiên cứu đo trực tiếp embedding và độ tương đồng do ba model tạo ra; chỉ việc thêm tên gợi liên tưởng đến nhóm xã hội đã làm thay đổi thứ hạng. Nghiên cứu còn cho thấy tần suất tên trong corpus và độ dài tài liệu ảnh hưởng kết quả. [1] |
| 5. Harm xảy ra là gì? | **Trong nghiên cứu:** đã xảy ra chênh lệch output giữa các nhóm tên, nhưng không có ứng viên thật bị loại. **Ứng viên thuộc nhóm bất lợi:** nếu triển khai, có nguy cơ bị giảm khả năng vào shortlist và mất cơ hội phỏng vấn; tên trở thành proxy cho đặc điểm được bảo vệ. **Recruiter:** nguy cơ coi thứ hạng là độ phù hợp khách quan. **Doanh nghiệp:** nguy cơ bỏ lỡ nhân tài, tái tạo phân biệt đối xử và chịu rủi ro pháp lý, uy tín. **Ứng viên khác:** nguy cơ tham gia quy trình cạnh tranh không công bằng. [1] |
| 6. Harm lens | Opportunity loss · Dignity loss · Discrimination / fairness loss |
| 7. Severity | Chưa đủ dữ liệu để đánh giá |
| 8. Scale | Chưa đủ dữ liệu để đánh giá |
| 9. Probability | **Trong điều kiện nghiên cứu:** thiên lệch chủng tộc xuất hiện với ưu tiên tên Da trắng ở 85,1% trong 27 kiểm thử; con số này không phải xác suất một ứng viên thật bị từ chối. [1] |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Bằng chứng lặp lại trên hơn 3 triệu phép so sánh, 9 nghề và ba model cho phép định lượng Probability của **output thiên lệch trong thiết kế nghiên cứu**. Tuy nhiên đây là mô phỏng, CV bị cắt ngắn do giới hạn tính toán và nhãn nghề dùng công cụ tự động; nguồn không có người bị hại thật, số doanh nghiệp triển khai hay dữ liệu theo thời gian. Vì vậy chưa thể chấm Severity, Scale hoặc Frequency của harm ngoài đời. [1] |
