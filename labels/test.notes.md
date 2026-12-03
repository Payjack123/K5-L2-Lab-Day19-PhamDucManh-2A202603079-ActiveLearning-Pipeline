# Ghi chú bộ test Day 19

Nguồn nhãn: Codex hỗ trợ gán và rà soát trực tiếp 30 ảnh theo yêu cầu người dùng, theo `docs/GUIDELINE.md`. Trạng thái đã duyệt ghi nhận lượt kiểm tra của Codex. Không dùng nhãn dự đoán của model, không chạy baseline hay train trong quá trình gán test.

- Ảnh: 30/30.
- Box: 111 (`car`: 84; `truck`: 12; `pedestrian`: 15).
- Ảnh không có vật đạt tiêu chí: `d19_035.jpg`, `d19_068.jpg`, `d19_139.jpg`. Các xe nhìn thấy trong những ảnh này thấp hơn 16 px trên ảnh gốc.
- Mỗi box chỉ bao phần nhìn thấy; đã kiểm tra tên ảnh, lớp, tọa độ trong ảnh 480 x 300, chiều cao >= 16 px và box gần trùng bằng công cụ của kit.

## Trường hợp đã áp dụng

- `d19_024.jpg`, `d19_084.jpg`: van thân kín chở hàng xếp `truck`.
- `d19_037.jpg`, `d19_220.jpg`: pickup thùng thấp có giá chở đồ xếp `car`; không gán rơ-moóc kéo phía sau.
- `d19_042.jpg`: bỏ xe golf/xe tiện ích nhỏ ở phía trái giữa ảnh; gán hai người ở phía phải, gồm người bị cây che một phần.
- `d19_070.jpg`, `d19_272.jpg`: xe có thân thùng dụng cụ chuyên dụng xếp `truck`.
- `d19_084.jpg`, `d19_184.jpg`: không gán xe buýt.
- `d19_170.jpg`: bỏ xe sau bụi cây gần minivan trắng khi phần nhìn thấy quá ít để xác định chắc chắn.
- `d19_253.jpg`: bốn người đi bộ; bỏ người đang ngồi trên xe đạp ở mép phải.
- `d19_266.jpg`: bốn người cạnh xe; người bị xe che chỉ gán phần nhìn thấy; không gộp vali đứng rời vào box người.
- `d19_272.jpg`: motorhome tự hành xếp `truck` theo nhóm xe chuyên dụng. Đây là quy ước bổ sung đã ghi vào `REPORT.md`.

`labels/test.sha256` được tạo bởi lệnh import của kit từ XML chuẩn hóa. Bộ test được commit trước khi chạy baseline hoặc train.
