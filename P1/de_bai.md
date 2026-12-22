## P1. Ba biểu mẫu của phòng công tác sinh viên

- Mức: Phân tích (nâng cao, bắt buộc khi được giao)
- Mức AI: AI-0
- Kiến thức: GET và POST, tên trường, dữ liệu nào được gửi (Lesson 01, 02)

**Bối cảnh.** Trang của phòng công tác sinh viên có ba biểu mẫu. Giấy xác nhận in ra thiếu lớp; có bạn kêu thư điện tử của mình nằm trong lịch sử máy tính ở thư viện. Không ai biết mỗi biểu mẫu thật sự gửi gì.

**Yêu cầu.** Đọc `ba-bieu-mau.html`, chưa mở trình duyệt:

1. Với dữ liệu dưới đây, dự đoán máy chủ nhận gì: phương thức, đường dẫn, các cặp tên = giá trị nằm trên địa chỉ hay trong thân yêu cầu (viết chữ có dấu, không cần mã `%`).
2. Chỉ ra dữ liệu đã gõ hoặc đã chọn mà không được gửi, giải thích bằng mã.
3. Phương thức của từng biểu mẫu: giữ hay đổi, vì sao.
4. Tự kiểm biểu mẫu 1 và 3: mở tệp, gõ dữ liệu, bấm gửi, chép phần sau dấu `?` trên thanh địa chỉ (trang báo không tìm thấy tệp là bình thường).

Tệp phát: `P1.zip` (link sẽ gắn trên LMS).

**Đầu vào.** `ba-bieu-mau.html` và dữ liệu:

| Biểu mẫu | Dữ liệu gõ |
|---|---|
| 1. Tra điểm rèn luyện | Mã sinh viên `SV240117`; chọn Học kỳ 2 |
| 2. Xin giấy xác nhận | Họ tên "Đào Minh Khuê"; Lớp `CNTT2`; chọn Vay vốn học tập; không đánh dấu Kèm bản tiếng Anh |
| 3. Góp ý | Thư điện tử `khue@example.com`; nội dung "Phòng chờ thiếu ghế" |

**Đầu ra.** Tệp `tra_loi.md` gồm bảng dưới (đã điền một ô làm mẫu) và câu trả lời ý 2, 3, 4.

| Biểu mẫu | Phương thức, đường dẫn | Các cặp trên địa chỉ | Các cặp trong thân yêu cầu |
|---|---|---|---|
| 1 | `GET /tra-diem` | ... | ... |
| 2 | ... | ... | ... |
| 3 | ... | ... | ... |
