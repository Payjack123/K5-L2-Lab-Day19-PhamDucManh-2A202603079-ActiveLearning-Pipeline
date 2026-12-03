# Ghi chú sửa nhãn vòng 2

Nguồn nhãn: pre-label do model vòng 1 sinh. Codex hỗ trợ xem trực tiếp cả 15 ảnh, giữ box đúng, sửa sai lớp/tọa độ, thêm vật bị sót và rà lại ảnh có box theo yêu cầu người dùng. Trạng thái đã duyệt ghi nhận lượt kiểm tra của Codex. Áp dụng `docs/GUIDELINE.md` và các quy ước đã dùng ở các vòng trước.

- Giữ nguyên 15 ID model chọn trong `selections/round2.txt`.
- Đã duyệt: 15/15 ảnh.
- Nhãn trước sửa: 60 box.
- Nhãn sau sửa: 56 box (`car`: 48; `truck`: 5; `pedestrian`: 3).
- Thống kê của công cụ: giữ 41, chỉnh 6, đổi lớp 3, thêm 6, xóa 10. Việc ghép box trước/sau được tính tự động; thay đổi box lớn có thể được đếm là xóa và thêm.
- Đã kiểm tra đúng ảnh pool, khoảng cách thời gian giữa ảnh cùng đoạn, tọa độ trong ảnh 480 x 300, chiều cao >= 16 px, lớp hợp lệ và box gần trùng.

## Các trường hợp đã rà

- `d19_008.jpg`: sửa van chở hàng thân kín sang `truck`, thêm người bị sót giữa các xe; kéo cạnh dưới box SUV để bao đủ bánh và sửa box xe bị che sát mép phải.
- `d19_012.jpg`: chỉnh box SUV bị cây chia đôi để bao các phần thấy, sửa van thân kín sang `truck`.
- `d19_017.jpg`: bỏ box `truck` trên mặt tiền tòa nhà; thêm van thương mại thân kín đỗ phía phải.
- `d19_019.jpg`: sửa lớp và box van chở hàng phía sau SUV.
- `d19_032.jpg`: thêm người bị sót bên trái người đã có box; chỉnh box xe ở mép phải.
- `d19_045.jpg`: thêm van chở người có cửa kính dọc thân ở mép phải, xếp `car`.
- `d19_093.jpg`: bỏ xe buýt và box `truck` thừa chồng xe/tòa nhà ở mép trái.
- `d19_101.jpg`: mở cạnh trái box SUV để bao phần nhìn thấy.
- `d19_129.jpg`: thêm xe tải có sàn/thân chở dụng cụ ở mép trái, xếp `truck`; pickup thùng thấp ở giữa vẫn là `car`.
- `d19_166.jpg`, `d19_189.jpg`: bỏ box trên xe có phần nhìn thấy thấp hơn 16 px.
- `d19_211.jpg`: bỏ box `truck` trên mặt tiền tòa nhà; chỉnh cạnh trên box pickup.
- `d19_219.jpg`: bỏ box trên rơ-moóc có khung lưới; không suy đoán xe kéo bị che.
- `d19_237.jpg`: bỏ box gán vào hàng cây/ghép một phần pickup và bỏ mảnh box sát mép trái không đủ rõ; chỉnh cạnh box pickup.
- `d19_277.jpg`: giữ các box đúng sau khi kiểm tra cạnh và kích thước.

## Số box sau sửa theo ảnh

| Ảnh | car | truck | pedestrian |
|---|---:|---:|---:|
| d19_008.jpg | 6 | 1 | 1 |
| d19_012.jpg | 3 | 1 | 0 |
| d19_017.jpg | 2 | 1 | 0 |
| d19_019.jpg | 1 | 1 | 0 |
| d19_032.jpg | 3 | 0 | 2 |
| d19_045.jpg | 4 | 0 | 0 |
| d19_093.jpg | 5 | 0 | 0 |
| d19_101.jpg | 2 | 0 | 0 |
| d19_129.jpg | 6 | 1 | 0 |
| d19_166.jpg | 1 | 0 | 0 |
| d19_189.jpg | 1 | 0 | 0 |
| d19_211.jpg | 2 | 0 | 0 |
| d19_219.jpg | 2 | 0 | 0 |
| d19_237.jpg | 6 | 0 | 0 |
| d19_277.jpg | 4 | 0 | 0 |
