# Trả lời bài P1: ba biểu mẫu của phòng công tác sinh viên

## Ý 1. Máy chủ nhận gì

| Biểu mẫu | Phương thức, đường dẫn | Các cặp trên địa chỉ | Các cặp trong thân yêu cầu |
|---|---|---|---|
| 1 | GET /tra-diem | mssv = SV240117; hoc_ky = hk2 | không có |
| 2 | POST /xac-nhan | không có | ho_ten = Đào Minh Khuê; muc_dich = vay_von |
| 3 | GET /gop-y | email = khue@example.com; noi_dung = Phòng chờ thiếu ghế | không có |

Cách đọc từ mã:

- Biểu mẫu 1 (dòng 11): `method="get"` nên các cặp nằm trên địa chỉ, dạng `/tra-diem?mssv=SV240117&hoc_ky=hk2`. Cặp thứ hai lấy `value` của lựa chọn (`hk2`), không lấy chữ hiển thị "Học kỳ 2".
- Biểu mẫu 2 (dòng 26): `method="post"` nên địa chỉ chỉ còn `/xac-nhan`, các cặp nằm trong thân yêu cầu. Cặp `muc_dich` lấy `value="vay_von"` của nút chọn đã bấm (dòng 37), không lấy chữ "Vay vốn học tập".
- Biểu mẫu 3 (dòng 49): `method="get"` nên các cặp nằm trên địa chỉ, dạng `/gop-y?email=khue@example.com&noi_dung=Phòng chờ thiếu ghế`.

## Ý 2. Dữ liệu đã gõ hoặc đã chọn mà không được gửi

1. **Lớp "CNTT2" ở biểu mẫu 2 không được gửi.** Mã ở dòng 33: `<input type="text" id="xn-lop">`. Ô này chỉ có `id`, không có `name`. Trình duyệt chỉ đưa vào dữ liệu gửi những ô có `name`; `id` chỉ để nhãn `for="xn-lop"` gắn với ô, không làm ô được gửi. Đây là lý do giấy xác nhận in ra thiếu lớp. Cách sửa: thêm `name="lop"` cho ô (theo quy ước `name` nối bằng gạch dưới, viết thường).
2. **"Kèm bản tiếng Anh" không được gửi vì không được đánh dấu.** Mã ở dòng 43: `<input type="checkbox" id="ban-tieng-anh" name="ban_in" value="tieng_anh">`. Ô đánh dấu chỉ gửi cặp `ban_in = tieng_anh` khi được đánh dấu; không đánh dấu thì cặp này không có trong dữ liệu. Đây là hành vi đúng, không phải lỗi mã, và ô này không phải dữ liệu "đã chọn". Khi tự kiểm, đánh dấu ô này thì thân yêu cầu có thêm `ban_in=tieng_anh`.

Không có dữ liệu nào bị mất ở biểu mẫu 1 và 3: cả hai ô của mỗi biểu mẫu đều có `name`.

## Ý 3. Phương thức của từng biểu mẫu: giữ hay đổi

- **Biểu mẫu 1, Tra điểm rèn luyện: giữ GET.** Đây là tra cứu, chỉ hỏi xem dữ liệu mà không thay đổi gì trên máy chủ. Với get, địa chỉ có đủ mã sinh viên và học kỳ nên có thể lưu hoặc gửi lại địa chỉ để tra lại. Dữ liệu gửi đi ngắn và ít nhạy cảm (mã sinh viên, học kỳ).
- **Biểu mẫu 2, Xin giấy xác nhận: giữ POST.** Đây là yêu cầu làm giấy, tạo ra một việc mới ở phòng công tác sinh viên, và có họ tên, lớp của sinh viên. Với post, những thông tin này không hiện trên thanh địa chỉ nên không nằm lại trong lịch sử trình duyệt của máy dùng chung.
- **Biểu mẫu 3, Góp ý: đổi GET thành POST** (dòng 49: `method="get"` đổi thành `method="post"`). Lý do:
  1. Đây là gửi nội dung mới lên máy chủ, không phải tra cứu.
  2. Với get, thư điện tử cá nhân và nội dung góp ý nằm trên địa chỉ nên bị lưu vào lịch sử trình duyệt. Đây chính là chuyện bạn sinh viên ở thư viện phản ánh: thư điện tử hiện trong lịch sử máy tính dùng chung.
  3. Nội dung góp ý có thể dài tới 300 ký tự (`maxlength="300"`), đưa hết lên địa chỉ làm địa chỉ rất dài.

  Khi đổi sang post, địa chỉ chỉ còn `/gop-y`, các cặp `email` và `noi_dung` chuyển vào thân yêu cầu.

## Ý 4. Tự kiểm biểu mẫu 1 và 3

Tôi mở tệp `ba-bieu-mau.html` trong Chrome, gõ đúng dữ liệu của đề, bấm gửi và đọc địa chỉ mà trình duyệt chuyển tới (trang báo không tìm thấy tệp vì không có máy chủ, đúng như đề nói). Việc này làm bằng Chrome chạy tự động, sau khi đã dự đoán ở ý 1 từ mã, và tệp gốc không bị sửa.

| Biểu mẫu | Địa chỉ nhận | Phần sau dấu ? chép được |
|---|---|---|
| 1 | /tra-diem | `mssv=SV240117&hoc_ky=hk2` |
| 3 | /gop-y | `email=khue%40example.com&noi_dung=Ph%C3%B2ng+ch%E1%BB%9D+thi%E1%BA%BFu+gh%E1%BA%BF` |

Dòng của biểu mẫu 3 là dạng mã hóa (`%40` là `@`, `+` là khoảng trắng, các nhóm `%..` là chữ có dấu); giải mã ra đúng `email=khue@example.com&noi_dung=Phòng chờ thiếu ghế`, khớp ý 1.

Kết quả khớp dự đoán. Hai kiểm tra thêm để chắc ý 2 và ý 3:

- Biểu mẫu 2 (post): địa chỉ chuyển tới `/xac-nhan` và không có dấu ?. Muốn đọc các cặp, tôi đổi tạm method sang get trên một bản sao (không sửa tệp gốc) và đọc được `ho_ten=Đào Minh Khuê&muc_dich=vay_von`: không có cặp `lop`, không có `ban_in`. Đánh dấu thêm "Kèm bản tiếng Anh" thì có thêm `ban_in=tieng_anh`.
- Biểu mẫu 3 đổi tạm sang post trên bản sao: địa chỉ chỉ còn `/gop-y`, không còn dữ liệu nào trên thanh địa chỉ.
