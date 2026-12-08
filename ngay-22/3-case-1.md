# 3 · Case study 1 — Công cụ chấm CV nội bộ của Amazon thiên lệch giới

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Amazon · công cụ machine learning nội bộ để rà soát và xếp hạng CV ứng viên. |
| 2. Thời gian, địa điểm / bối cảnh | Dự án bắt đầu năm 2014 tại nhóm kỹ thuật Amazon ở Edinburgh; đến năm 2015 Amazon nhận ra kết quả không trung lập về giới và giải tán nhóm vào đầu năm 2017. Bối cảnh là thử nghiệm tự động hóa tuyển dụng cho các vị trí kỹ thuật tại Amazon. [1] |
| 3. AI được dùng để làm gì | Đọc CV, học mẫu từ hồ sơ lịch sử, chấm ứng viên từ 1 đến 5 sao và đề xuất những người phù hợp để recruiter xem. [1] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | **Đã xảy ra trong kết quả của công cụ:** hệ thống hạ điểm CV có từ “women’s”, hạ điểm người tốt nghiệp hai trường nữ và thiên về một số động từ thường xuất hiện trong CV của nam kỹ sư. Amazon sửa các từ cụ thể nhưng không bảo đảm loại hết các cách phân biệt khác, sau đó dừng dự án. [1] |
| 5. Số liệu có nguồn | Dữ liệu huấn luyện phản ánh CV gửi tới Amazon trong **10 năm**, phần lớn từ nam giới. Công cụ chấm mỗi CV theo thang **1–5 sao**. Nhóm tạo **500 mô hình** theo vị trí và địa điểm, học khoảng **50.000 thuật ngữ** trong CV. [1] |
| 6. Nguồn | [1] Jeffrey Dastin · “Amazon scraps secret AI recruiting tool that showed bias against women” · Reuters · 10/10/2018 · [bản lưu bài Reuters dạng PDF](https://jlucasmckay.bmi.emory.edu/global/bmi510/Reference/hiring-bias.pdf) |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** theo các nguồn tin Reuters phỏng vấn, công cụ hạ điểm tín hiệu liên quan đến phụ nữ; dữ liệu học trong 10 năm chủ yếu đến từ nam; recruiter có xem khuyến nghị nhưng không chỉ dựa vào xếp hạng. Amazon nói công cụ chưa được recruiter dùng để đánh giá ứng viên. [1] <br> **Nhận định của tôi:** dữ liệu lịch sử lệch giới đã biến đặc điểm liên quan đến nam giới thành tín hiệu “phù hợp”, nên nếu xếp hạng được dùng làm bộ lọc, ứng viên nữ có nguy cơ ít được xem CV hơn. <br> **Chưa có bằng chứng:** nguồn không xác nhận một ứng viên cụ thể đã bị từ chối vì công cụ, không công bố số CV đã được chấm, tỷ lệ sai theo giới hoặc mã và kiến trúc đầy đủ của hệ thống. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | CV được công cụ chấm 1–5 sao và đưa vào danh sách khuyến nghị **trước khi** recruiter quyết định hồ sơ nào đáng xem tiếp. [1] |
| 2. Stakeholder bị ảnh hưởng | Ứng viên nữ và người có tín hiệu liên quan đến phụ nữ trong CV, kể cả khi họ không biết hoặc không trực tiếp dùng công cụ; recruiter; Amazon; các ứng viên khác trong cùng nhóm tuyển dụng. |
| 3. Failure mode | **Thiên lệch (bias / fairness).** Căn cứ: công cụ hạ điểm từ “women’s”, hai trường nữ và ưu tiên ngôn ngữ thường gặp trong CV nam kỹ sư. [1] |
| 4. Layer bắt đầu lỗi | **Chưa đủ dữ liệu về kiến trúc. Giả thuyết: lớp Model**, gồm cách học từ dữ liệu huấn luyện lịch sử, vì Reuters mô tả model học từ 10 năm CV chủ yếu của nam rồi tạo trọng số bất lợi cho tín hiệu liên quan đến phụ nữ. [1] |
| 5. Harm xảy ra là gì? | **Ứng viên nữ:** kết quả xếp hạng bất lợi đã xuất hiện trong hệ thống; mất cơ hội phỏng vấn là **nguy cơ**, vì chưa có bằng chứng ai bị loại. **Recruiter:** nguy cơ nhận danh sách đã lệch và bỏ sót người phù hợp. **Amazon:** dự án đã phải dừng; rủi ro uy tín, pháp lý và bỏ lỡ nhân tài là nguy cơ. **Ứng viên khác:** nguy cơ cạnh tranh trong một quy trình đánh giá không dựa hoàn toàn vào năng lực. [1] |
| 6. Harm lens | Opportunity loss · Dignity loss · Discrimination / fairness loss |
| 7. Severity | **Cao đối với nguy cơ:** công cụ hạ điểm trực tiếp ở bước xếp hạng CV cho cơ hội việc làm, nhưng nguồn không xác nhận hậu quả tuyển dụng đối với cá nhân cụ thể. [1] |
| 8. Scale | Chưa đủ dữ liệu để đánh giá |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Severity được đánh giá cao vì sai lệch xảy ra ở điểm chấm quyết định CV nào có khả năng được recruiter chú ý. Reuters xác nhận mẫu thiên lệch trong output và quy mô kỹ thuật gồm 500 model, khoảng 50.000 thuật ngữ, nhưng không công bố số CV hoặc ứng viên thực tế, tỷ lệ một CV nữ bị hạ điểm hay số lần công cụ được dùng; vì vậy chưa thể suy ra Scale, Probability và Frequency của harm đối với ứng viên. [1] |
