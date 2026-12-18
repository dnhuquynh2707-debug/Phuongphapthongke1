# 02. Kiểm toán dữ liệu

> Ví dụ đã điền: [02_DATA_AUDIT_TEMPLATE.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/02_DATA_AUDIT_TEMPLATE.md)

| Mục đích | Đánh giá nguồn gốc, quyền sử dụng và chất lượng trước khi phân tích |
|---|---|
| Chuẩn đầu ra | CLO2 |
| Hạn | M2 (tuần 8) |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Danh mục và nguồn gốc

**Danh mục dữ liệu** (tệp, định dạng, dung lượng, số bản ghi, số biến)

[Nhóm sử dụng một tệp dữ liệu chính:

| Thuộc tính | Thông tin |
| :--- | :--- |
| Tên tệp | PHQ-9_Dataset_5th Edition.csv |
| Định dạng | CSV (Comma-Separated Values) |
| Dung lượng | Khoảng 114 KB |
| Số bản ghi | 682 |
| Số biến | 16 |
| Nguồn lưu trữ | Mendeley Data |
| Phiên bản | Version 6 |]
- Dữ liệu gồm các nhóm biến:
    + Nhân khẩu học: Age, Gender.
    + Các câu hỏi thuộc thang đo PHQ-9: 9 biến.
    + Tổng điểm và mức độ triệu chứng: PHQ_Total, PHQ_Severity.
    + Yếu tố tâm lý – xã hội: Sleep Quality, Study Pressure, Financial Pressure.
- Nhóm sử dụng năm biến giải thích gồm tuổi, giới tính, chất lượng giấc ngủ, áp lực học tập và áp lực tài chính; biến kết quả là mức độ triệu chứng trầm cảm (PHQ_Severity).
**Nguồn gốc** (nơi thu thập, thời gian, cách lấy)
- Dữ liệu được lấy từ bộ dữ liệu công khai PHQ-9 Student Depression Dataset, lưu trữ trên nền tảng Mendeley Data.
- Tác giả: Md Abdullah Ibne Aziz Miraz, Snaholata Mondal và Shahriar Ahmed.
- Nền tảng: Mendeley Data.
- Phiên bản sử dụng: Version 6.
- Ngày công bố phiên bản 6: 21/10/2025.
- DOI: 10.17632/kkzjk253cy.6.
- Đường dẫn: https://data.mendeley.com/datasets/kkzjk253cy/6
- Theo mô tả của tác giả, dữ liệu được thu thập thông qua khảo sát sinh viên về các triệu chứng PHQ-9 và một số yếu tố tâm lý – xã hội. Quá trình thu thập được mô tả là có sự giám sát của chuyên gia sức khỏe tâm thần và nhà nghiên cứu lâm sàng.
- Nhóm tải tệp CSV từ trang dữ liệu công khai và sử dụng làm dữ liệu thứ cấp cho nghiên cứu.
- Trang dữ liệu không cung cấp thời gian khảo sát cụ thể. Ngày 21/10/2025 là ngày công bố phiên bản dữ liệu, không được xem là ngày tiến hành khảo sát.
**Giấy phép và quyền phân phối lại** (giấy phép, DUA; khai cả trong data/manifest.yml)
- Bộ dữ liệu được phân phối theo giấy phép Creative Commons Attribution 4.0 International (CC BY 4.0).
- Giấy phép: CC BY 4.0.
- DOI: 10.17632/kkzjk253cy.6.
- Yêu cầu: Ghi nhận tác giả, nguồn dữ liệu và giấy phép khi sử dụng hoặc phân phối lại.
- DUA (Data Use Agreement): Không tìm thấy thỏa thuận sử dụng dữ liệu riêng biệt trên trang dữ liệu; nhóm căn cứ vào điều khoản giấy phép công khai CC BY 4.0.
- Nhóm sử dụng dữ liệu phục vụ mục đích học tập và nghiên cứu thống kê, đồng thời ghi nhận nguồn gốc dữ liệu trong báo cáo.
- Thông tin giấy phép cần được khai báo trong data/manifest.yml:
dataset:
  name: "PHQ-9 Student Depression Dataset"
  version: 6
  file: "PHQ-9_Dataset_5th Edition.csv"
  format: "CSV"
  records: 682
  variables: 16
  doi: "10.17632/kkzjk253cy.6"
  source: "Mendeley Data"
  license: "CC BY 4.0"
  authors:
    - "Md Abdullah Ibne Aziz Miraz"
    - "Snaholata Mondal"
    - "Shahriar Ahmed"
**Tình trạng ẩn danh** (đã loại định danh nào, ai xác nhận)
- Theo mô tả của tác giả trên Mendeley Data, dữ liệu đã loại bỏ toàn bộ thông tin nhận dạng cá nhân (Personally Identifiable Information – PII) nhằm bảo đảm tính ẩn danh của người tham gia.
- Các biến được cung cấp trong tệp dữ liệu bao gồm tuổi, giới tính, câu trả lời PHQ-9 và các yếu tố tâm lý – xã hội. Nhóm không thấy các trường thông tin trực tiếp như họ tên, địa chỉ hoặc số điện thoại trong danh sách biến.
- Tuy nhiên, nhóm không trực tiếp tham gia quá trình thu thập và ẩn danh ban đầu, do đó chỉ ghi nhận tình trạng ẩn danh theo tuyên bố của tác giả bộ dữ liệu, không tự xác nhận quy trình ẩn danh đã được kiểm toán độc lập.
## FAIR
**Findable** (định danh, DOI, mô tả)
- Bộ dữ liệu có định danh DOI riêng biệt: 10.17632/kkzjk253cy.6
- Thông tin mô tả gồm tên bộ dữ liệu, tác giả, phiên bản, ngày công bố, nội dung và giấy phép sử dụng.
- Nguồn truy cập: https://doi.org/10.17632/kkzjk253cy.6
- Nhờ có DOI, bộ dữ liệu có thể được tìm kiếm, trích dẫn và xác định phiên bản sử dụng trong nghiên cứu.
**Accessible** (cách truy cập, điều kiện)
- Dữ liệu được công khai trên nền tảng Mendeley Data.
- Người dùng có thể truy cập trang dữ liệu, xem thông tin mô tả và tải tệp CSV theo điều kiện truy cập của nền tảng.
- Nhóm truy cập dữ liệu thông qua trình duyệt web và tải tệp về máy tính, sau đó đưa lên Google Drive hoặc Google Colab để phân tích.
**Interoperable** (định dạng mở, đơn vị, từ điển biến)
- Dữ liệu được lưu trữ dưới định dạng CSV, là định dạng mở và có thể đọc bằng nhiều phần mềm như Microsoft Excel, Google Sheets, Python và R.
- Các biến có kiểu dữ liệu số hoặc phân loại, thuận tiện cho việc xử lý và phân tích thống kê.
- Nhóm xây dựng quy ước mã hóa thống nhất:

| Biến | Kiểu dữ liệu | Quy ước |
| :--- | :--- | :--- |
| Age | Số liên tục | Tuổi tính bằng năm |
| Gender | Phân loại | Male = 0; Female = 1 |
| PHQ_Severity | Thứ bậc | 1–5, từ Minimal đến Severe |
| Sleep Quality | Thứ bậc | 1–4, từ Good đến Worst |
| Study Pressure | Thứ bậc | 1–4, từ Good đến Worst |
| Financial Pressure | Thứ bậc | 1–4, từ Good đến Worst |

- Các biến thứ bậc được giữ nguyên thứ tự ý nghĩa. Khi xây dựng mô hình, nhóm sẽ xem xét cách mã hóa phù hợp, không mặc định khoảng cách giữa các mức là bằng nhau.

**Reusable** (siêu dữ liệu, điều kiện tái sử dụng)
- Bộ dữ liệu có thể được tái sử dụng cho mục đích nghiên cứu và học tập theo điều kiện của giấy phép CC BY 4.0.
- Nhóm lưu giữ các thông tin cần thiết để tái lập phân tích:
    + Tên và phiên bản bộ dữ liệu.
    + DOI và thông tin tác giả.
    + Tệp dữ liệu gốc.
    + Quy tắc mã hóa biến.
    + Các bước kiểm tra và làm sạch dữ liệu.
    + Notebook Python trên Google Colab.
    + Bảng và biểu đồ được tạo ra trong quá trình phân tích.
    + Các thay đổi do nhóm thực hiện được ghi lại để phân biệt dữ liệu gốc với dữ liệu đã xử lý.
## Chất lượng
**Dữ liệu thiếu** (tỷ lệ theo biến, cơ chế MCAR, MAR, MNAR và căn cứ)
- Qua kiểm tra ban đầu trên 682 quan sát và 16 biến, nhóm không phát hiện giá trị thiếu ở các cột dữ liệu.
- Do không phát hiện giá trị thiếu, nhóm không cần thực hiện phương pháp thay thế dữ liệu thiếu
**Ngoại lai và lỗi thiết bị** (cách phát hiện và quyết định xử lý)
- Đây là dữ liệu khảo sát thứ cấp, không phải dữ liệu đo trực tiếp từ thiết bị y sinh. Vì vậy, nội dung kiểm tra lỗi thiết bị không áp dụng.
- Nhóm tập trung kiểm tra tính hợp lệ của các giá trị:
    + Tuổi: đối chiếu với khoảng tuổi được mô tả trong bộ dữ liệu (17–26 tuổi).
    + Giới tính: kiểm tra các giá trị phân loại hợp lệ.
    + Các câu hỏi PHQ-9: kiểm tra giá trị nằm trong khoảng 0–3.
    + Tổng điểm PHQ-9: kiểm tra giá trị nằm trong khoảng 0–27.
    + Mức độ PHQ_Severity: kiểm tra sự tương ứng giữa tổng điểm và năm nhóm phân loại.
    + Các biến Sleep Quality, Study Pressure và Financial Pressure: kiểm tra các nhóm giá trị hợp lệ.
- Nhóm cũng kiểm tra tính nhất quán bằng cách đối chiếu tổng điểm PHQ-9 với tổng điểm của chín câu hỏi thành phần.
- Qua kiểm tra ban đầu, PHQ_Total khớp với tổng chín câu hỏi PHQ-9 và PHQ_Severity phù hợp với các ngưỡng phân loại đã xác định.
- Không tự động loại bỏ các giá trị chỉ vì chúng nằm ở hai đầu phân bố. Chỉ xem xét xử lý khi phát hiện giá trị không hợp lệ hoặc có căn cứ cho thấy đó là lỗi dữ liệu.
**Nhật ký làm sạch** (mỗi quy tắc, số bản ghi bị ảnh hưởng)
Nhóm thực hiện kiểm tra và ghi nhận các thao tác làm sạch như sau:

| STT | Quy tắc kiểm tra/xử lý | Kết quả ban đầu | Quyết định |
| :---: | :--- | :--- | :--- |
| 1 | Kiểm tra kích thước dữ liệu | 682 dòng, 16 cột | Giữ nguyên |
| 2 | Kiểm tra dữ liệu thiếu | 0 ô thiếu | Không cần thay thế |
| 3 | Kiểm tra bản ghi trùng hoàn toàn | 3 bản ghi trùng | Giữ trong phân tích chính, xem xét phân tích độ nhạy |
| 4 | Kiểm tra độ tuổi | Từ 17 đến 26 | Giữ nguyên |
| 5 | Kiểm tra giá trị Gender | Các giá trị mã hóa hợp lệ | Chuẩn hóa mã hóa |
| 6 | Kiểm tra tổng điểm PHQ-9 | Khớp tổng 9 câu hỏi | Giữ nguyên |
| 7 | Kiểm tra PHQ_Severity | Phù hợp ngưỡng phân loại | Giữ nguyên |
| 8 | Mã hóa biến phân loại và thứ bậc | Chuyển thành mã số theo quy ước | Lưu lại quy tắc mã hóa |
- Ba bản ghi trùng hoàn toàn chưa được tự động loại bỏ vì dữ liệu không có mã định danh người tham gia. Nhóm dự kiến thực hiện phân tích độ nhạy bằng cách so sánh kết quả trên bộ dữ liệu giữ nguyên và bộ dữ liệu loại các bản ghi trùng.
- Các thao tác làm sạch tiếp theo sẽ được thực hiện bằng Python trên Google Colab và lưu trong notebook để có thể truy vết, kiểm tra và tái lập.
## Tiêu chí đạt
- Mọi quyết định làm sạch truy vết được tới mã.
- Từ điển dữ liệu khớp tên cột.
## Lỗi thường gặp
- Xoá ngoại lai không ghi lý do.
- Coi dữ liệu tải được là dữ liệu được phép phân phối lại.
