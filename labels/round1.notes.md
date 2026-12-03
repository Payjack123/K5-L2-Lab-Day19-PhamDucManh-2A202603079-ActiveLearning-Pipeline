# Ghi chú sửa nhãn vòng 1

Nguồn nhãn: pre-label từ model vòng 0. Codex hỗ trợ xem toàn ảnh, giữ box đúng, sửa lớp/tọa độ, bổ sung vật bị sót và rà lại các box sau chỉnh sửa theo yêu cầu người dùng. Trạng thái đã duyệt ghi nhận lượt kiểm tra của Codex. Áp dụng `docs/GUIDELINE.md` và các quy ước đã dùng cho bộ test.

- Giữ nguyên 15 ID ảnh do model chọn trong `selections/round1.txt`.
- Đã duyệt: 15/15 ảnh.
- Nhãn trước sửa: 64 box.
- Nhãn sau sửa: 67 box (`car`: 55; `truck`: 8; `pedestrian`: 4).
- Thống kê theo `al.py import`: giữ 37, chỉnh 18, đổi lớp 1, thêm 11, xóa 8. Thống kê được tính tự động bằng cách ghép box trước/sau; box thay đổi mạnh hoặc tách/gộp có thể được tính là xóa và thêm.
- Đã kiểm tra: đúng danh sách pool, khoảng cách thời gian, lớp hợp lệ, tọa độ trong ảnh 480 x 300, chiều cao >= 16 px và box gần trùng.

## Các trường hợp đã rà

- `d19_060.jpg`: bổ sung pickup ở gần bên trái; tách box gộp xe tải và xe con, sửa box xe tải thùng kín. Pickup thùng thường là `car`.
- `d19_089.jpg`: sửa lớp xe thân thùng kín từ `car` sang `truck`.
- `d19_117.jpg`: bỏ box trên xe có phần thấy thấp hơn 16 px; bổ sung xe tải thùng kín phía phải.
- `d19_167.jpg`: bỏ box trên rơ-moóc khung lưới; bỏ xe thấp hơn ngưỡng; bổ sung xe tải thùng kín. Không suy đoán xe kéo bị che.
- `d19_177.jpg`: bổ sung xe con bị sót giữa dãy xe đỗ.
- `d19_188.jpg`: bổ sung xe có thân thùng dụng cụ chuyên dụng bên phải, xếp `truck` theo quy ước hiện có.
- `d19_193.jpg`, `d19_207.jpg`, `d19_229.jpg`, `d19_271.jpg`: chỉnh cạnh box, bỏ phần bóng/đường và bổ sung xe còn nhận ra được; bỏ vật nhỏ hơn ngưỡng.
- `d19_230.jpg`: bỏ rơ-moóc, tách thành hai box người đi bộ trên vỉa hè trái.
- `d19_238.jpg`: chỉnh box ô tô phía trước và bên trái, mở box SUV bị cột che để bao phần thấy hai phía, bổ sung xe tải sàn phía phải; phần thùng trắng phía sau chỉ thấy phần nhỏ không được suy đoán thành cả xe.
- `d19_264.jpg`: sửa box gộp/trùng xe và tách các xe còn nhận ra được.

## Số box sau sửa theo ảnh

| Ảnh | car | truck | pedestrian |
|---|---:|---:|---:|
| d19_060.jpg | 3 | 1 | 0 |
| d19_089.jpg | 5 | 1 | 0 |
| d19_097.jpg | 6 | 0 | 0 |
| d19_117.jpg | 3 | 1 | 0 |
| d19_121.jpg | 4 | 0 | 1 |
| d19_167.jpg | 2 | 1 | 0 |
| d19_177.jpg | 5 | 0 | 0 |
| d19_188.jpg | 4 | 1 | 0 |
| d19_193.jpg | 3 | 0 | 0 |
| d19_207.jpg | 4 | 0 | 0 |
| d19_229.jpg | 3 | 1 | 0 |
| d19_230.jpg | 1 | 0 | 2 |
| d19_238.jpg | 4 | 1 | 1 |
| d19_264.jpg | 3 | 1 | 0 |
| d19_271.jpg | 5 | 0 | 0 |
