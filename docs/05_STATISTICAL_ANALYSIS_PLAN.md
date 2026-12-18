# 05. Kế hoạch phân tích thống kê (SAP)

> Ví dụ đã điền: [05_STATISTICAL_ANALYSIS_PLAN.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/05_STATISTICAL_ANALYSIS_PLAN.md)

| Mục đích | Định trước phân tích để tránh p-hacking |
|---|---|
| Chuẩn đầu ra | CLO3, CLO4, CLO5 |
| Hạn | M2 (tuần 8), **trước** phân tích chính thức; thay đổi ghi ở M3 |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Biến và phương pháp

**Biến kết cục** (tên cột, kiểu, đơn vị)
- Biến kết cục: PHQ_Severity.
- Kiểu biến: biến phân loại thứ bậc (ordinal categorical variable), gồm 5 mức:
1 : Minimal.
2 : Mild.
3 : Moderate.
4 : Moderately severe.
5 : Severe.
- Các mức được sắp xếp theo thứ tự tăng dần về mức độ triệu chứng trầm cảm.
- Biến này không có đơn vị đo riêng; được phân loại dựa trên tổng điểm PHQ-9 theo quy tắc của bộ dữ liệu.
- PHQ-9 là công cụ sàng lọc và đánh giá mức độ triệu chứng, không được xem là chẩn đoán lâm sàng trong nghiên cứu này.
**Biến giải thích và gây nhiễu** (lý do chọn)
Các biến giải thích dự kiến:
| Tên biến | Kiểu biến | Lý do lựa chọn |
| :--- | :--- | :--- |
| `Age` | Định lượng | Xem xét sự khác biệt về mức độ triệu chứng theo độ tuổi. |
| `Gender` | Phân loại | Xem xét mối liên hệ giữa giới tính và mức độ triệu chứng. |
| `Sleep Quality` | Phân loại thứ bậc | Đánh giá mối liên hệ giữa chất lượng giấc ngủ và mức độ triệu chứng. |
| `Study Pressure` | Phân loại thứ bậc | Đánh giá mối liên hệ giữa áp lực học tập và mức độ triệu chứng. |
| `Financial Pressure` | Phân loại thứ bậc | Đánh giá mối liên hệ giữa áp lực tài chính và mức độ triệu chứng. |
- Age và Gender được xem là các yếu tố nhân khẩu học cần đưa vào mô hình để điều chỉnh khi phân tích các yếu tố tâm lý – xã hội.
- Sleep Quality, Study Pressure và Financial Pressure là các yếu tố tâm lý – xã hội được lựa chọn theo mục tiêu nghiên cứu và các biến có sẵn trong bộ dữ liệu.
- Các biến phân loại được mã hóa theo đúng nhãn và thứ tự giá trị trong dữ liệu gốc. Với biến thứ bậc, cần kiểm tra thứ tự mã hóa trước khi đưa vào mô hình.
- Không đưa PHQ_Total và các biến câu hỏi thành phần PHQ1–PHQ9 vào nhóm biến giải thích vì chúng trực tiếp tham gia xác định PHQ_Severity, có thể gây rò rỉ thông tin và làm sai lệch diễn giải.
- Sleep Quality có nội dung liên quan đến triệu chứng ngủ trong câu hỏi PHQ-9. Vì vậy, nhóm sẽ xem xét khả năng chồng lấp nội dung khi diễn giải và thực hiện phân tích độ nhạy khi loại biến này khỏi mô hình.
- Do dữ liệu là dữ liệu quan sát cắt ngang, các kết quả chỉ được diễn giải là mối liên hệ thống kê, không kết luận quan hệ nhân quả.
**Phương pháp chính** (kiểm định hoặc mô hình, cỡ hiệu ứng, khoảng tin cậy)

[ĐIỀN M2: phương pháp chính]

**Giả định và cách kiểm tra** (độc lập, phân phối, phương sai, tỷ lệ nguy cơ)

[ĐIỀN M2: giả định và cách kiểm tra]

## Cỡ mẫu và dự phòng

**Cỡ mẫu và lực kiểm định** (alpha, lực, cỡ hiệu ứng và nguồn; hoặc độ rộng khoảng tin cậy mục tiêu)

[ĐIỀN M2: cỡ mẫu và lực kiểm định]

**Phân tích thay thế và độ nhạy** (phương án khi vi phạm giả định)

[ĐIỀN M2: phân tích thay thế và độ nhạy]

**Đa so sánh** (cách kiểm soát)

[ĐIỀN M2: đa so sánh]

## Thay đổi so với kế hoạch

**Thay đổi và lý do** (ngày, nội dung, lý do; không sửa đè kế hoạch cũ)

[ĐIỀN M3: thay đổi và lý do]

## Tiêu chí đạt

- Phương pháp khớp thiết kế và kiểu dữ liệu.
- Thay đổi sau M2 được ghi riêng.

## Lỗi thường gặp

- Chọn kiểm định sau khi xem p-value.
- Tính lực kiểm định hậu nghiệm từ chính kết quả.
