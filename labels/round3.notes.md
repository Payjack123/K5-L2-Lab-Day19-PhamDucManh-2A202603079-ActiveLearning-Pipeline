# Ghi chú sửa nhãn vòng 3

Nguồn nhãn: pre-label do model vòng 2 sinh. Theo yêu cầu người dùng, Codex xem trực tiếp đủ 15 ảnh gốc, phóng to các vùng khó, sửa nhãn và kiểm lại ảnh có box sau chỉnh sửa. Trạng thái đã duyệt ghi nhận lượt rà của Codex. Áp dụng `docs/GUIDELINE.md` và các quy ước đã dùng ở các vòng trước.

- Giữ nguyên 15 ID trong `selections/round3.txt`, không chọn lại ảnh theo kết quả test.
- Đã duyệt: 15/15 ảnh; trong đó 2 ảnh không có vật đủ tiêu chí gán.
- Nhãn trước sửa: 29 box.
- Nhãn sau sửa: 30 box (`car`: 24; `truck`: 4; `pedestrian`: 2).
- Thống kê công cụ: giữ 14, chỉnh 8, đổi lớp 3, thêm 5, xóa 4. Công cụ ghép box trước/sau bằng IoU; với box trùng khác lớp trên cùng một vật, nó có thể ghép box đã sửa với box `car` thay vì box `truck` ban đầu. Vì vậy số đổi lớp là số ghép tự động, không phải số thao tác nhấp đổi lớp.
- Đã kiểm tra đúng ảnh pool, không trùng 50 ảnh train trước, khoảng cách ít nhất 3 giây trong cùng đoạn ghi, tọa độ trong ảnh 480 x 300, chiều cao >= 16 px và box gần trùng.
- Giữ nguyên bộ test đã chốt, nhãn các vòng 0–2, kết quả các phase trước và model vòng 2. Vòng 3 chưa train khi chốt nhãn này.

## Các trường hợp đã rà

- `d19_014.jpg`: siết cạnh trên/dưới hai xe nhỏ. Không gán người đang đạp xe và xe xa thấp hơn ngưỡng.
- `d19_016.jpg`: giữ box xe ở mép trái; các xe phía xa không đủ chiều cao 16 px.
- `d19_022.jpg`: đổi van thân kín sang `truck` và bổ sung xe tải thùng kín bị sót phía trước. Cột tín hiệu không phải người.
- `d19_027.jpg`: siết cạnh dưới minivan, bỏ phần bóng đường khỏi box.
- `d19_057.jpg`: không có vật đủ tiêu chí; xe đỗ phía xa thấp hơn 16 px trên ảnh gốc. Vẫn đánh dấu đã duyệt.
- `d19_061.jpg`: không có vật đủ tiêu chí; không gán thùng rác và hộp thư. Vẫn đánh dấu đã duyệt.
- `d19_131.jpg`: siết cạnh dưới xe ở mép trái và xe bạc phía phải; thêm SUV tối màu phía sau xe bạc, box ôm phần thấy. Xe đối diện quá xa không đạt ngưỡng.
- `d19_140.jpg`: giữ box SUV sau khi rà toàn ảnh và đo kích thước các xe xa.
- `d19_142.jpg`: sửa box xe bị che bên trái SUV gần nhất, tránh kéo box sang phần thân của xe gần hơn.
- `d19_149.jpg`: siết box xe đỗ phía phải để bỏ nền/tòa nhà khỏi cạnh trên; thêm SUV nhìn thấy một phần phía sau hàng rào. Không suy đoán phần thân bị che.
- `d19_173.jpg`: bỏ box `car` trùng trên pickup lắp thùng chuyên dụng cao hơn cabin; giữ một box `truck` và chỉnh cạnh để bao đủ bánh. Cách xếp lớp theo guideline hiện có.
- `d19_206.jpg`: thêm xe tải thân/thùng kín phía sau hai người; mở box người bên phải đến mép ảnh để bao phần tay nhìn thấy.
- `d19_215.jpg`: bỏ box xe xa có phần thân thực tế thấp hơn 16 px; giữ SUV gần.
- `d19_240.jpg`: bỏ box `car` trên người đang đi xe đạp; không đổi người đang ngồi trên yên thành `pedestrian`.
- `d19_265.jpg`: bỏ box nhận nhầm ở thùng rác sát mép trái. Van có cửa kính được xếp `car`, siết box theo phần thấy; thêm xe có cửa kính ở phía trước van, bị cây/cột che. Không gộp hai xe thành một box.

## Số box sau sửa theo ảnh

| Ảnh | car | truck | pedestrian |
|---|---:|---:|---:|
| d19_014.jpg | 3 | 0 | 0 |
| d19_016.jpg | 1 | 0 | 0 |
| d19_022.jpg | 2 | 2 | 0 |
| d19_027.jpg | 3 | 0 | 0 |
| d19_057.jpg | 0 | 0 | 0 |
| d19_061.jpg | 0 | 0 | 0 |
| d19_131.jpg | 4 | 0 | 0 |
| d19_140.jpg | 1 | 0 | 0 |
| d19_142.jpg | 2 | 0 | 0 |
| d19_149.jpg | 3 | 0 | 0 |
| d19_173.jpg | 0 | 1 | 0 |
| d19_206.jpg | 1 | 1 | 2 |
| d19_215.jpg | 1 | 0 | 0 |
| d19_240.jpg | 1 | 0 | 0 |
| d19_265.jpg | 2 | 0 | 0 |
