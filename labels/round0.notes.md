# Ghi chú gán nhãn vòng 0

Nguồn nhãn: Codex hỗ trợ gán và rà soát trực tiếp từng ảnh theo yêu cầu người dùng, theo `docs/GUIDELINE.md` và cùng các quy ước với bộ test. Trạng thái đã duyệt ghi nhận lượt kiểm tra của Codex. Không chạy model để tạo nhãn gợi ý cho vòng 0.

- Giữ nguyên danh sách `selections/round0.txt`: 20 ảnh pool, đúng kết quả `init --seed 42`, trải trên 7 đoạn ghi; đã kiểm tra khoảng cách tối thiểu 3 giây trong cùng đoạn.
- Đã duyệt: 20/20 ảnh.
- Box: 51 (`car`: 39; `truck`: 4; `pedestrian`: 8).
- Ảnh không có vật đạt tiêu chí: `d19_039.jpg`, `d19_155.jpg`, `d19_195.jpg`, `d19_278.jpg`. Vẫn được duyệt với 0 box.
- Đã kiểm tra: đúng danh sách ảnh pool, không dùng ảnh test, lớp hợp lệ, box trong ảnh 480 x 300, chiều cao >= 16 px, không có box gần trùng.

## Trường hợp đã rà

- `d19_007.jpg`, `d19_047.jpg`: không gán rơ-moóc có khung lưới phía trước. Không gán xe kéo khi phần thấy qua khung lưới/thiết bị không đủ để xác định chắc chắn. Xe tải thùng kín bên trái được gán `truck`; pickup thường được gán `car`.
- `d19_056.jpg`, `d19_116.jpg`: đã phóng to kiểm tra người trên vỉa hè và xe sát ngưỡng kích thước; bỏ các xe thấp hơn 16 px.
- `d19_137.jpg`: gán người làm đường nhận ra được; không gán biển báo, cọc tiêu hay rơ-moóc bảng đèn cảnh báo.
- `d19_156.jpg`: bỏ xe shuttle cỡ lớn ở mép trái.
- `d19_180.jpg`: tính cả giá nóc của SUV; gán người làm đường sát mép phải.
- `d19_197.jpg`: với vật bị che một phần, box chỉ bao phần thấy và nhận ra được.
- `d19_247.jpg`: không nhầm thùng rác/cột bên phải với người.
- `d19_249.jpg`: gán người cạnh xe tải, tính cả cánh tay giơ lên; không gộp xe đẩy/đồ vật đứng rời vào box người.

## Số box theo ảnh

| Ảnh | car | truck | pedestrian |
|---|---:|---:|---:|
| d19_002.jpg | 1 | 0 | 0 |
| d19_007.jpg | 2 | 1 | 0 |
| d19_028.jpg | 1 | 0 | 0 |
| d19_039.jpg | 0 | 0 | 0 |
| d19_047.jpg | 3 | 1 | 0 |
| d19_056.jpg | 2 | 0 | 1 |
| d19_064.jpg | 5 | 0 | 0 |
| d19_116.jpg | 3 | 0 | 2 |
| d19_137.jpg | 1 | 0 | 1 |
| d19_155.jpg | 0 | 0 | 0 |
| d19_156.jpg | 2 | 0 | 0 |
| d19_165.jpg | 2 | 0 | 0 |
| d19_180.jpg | 4 | 0 | 1 |
| d19_195.jpg | 0 | 0 | 0 |
| d19_197.jpg | 3 | 0 | 1 |
| d19_234.jpg | 3 | 1 | 0 |
| d19_235.jpg | 4 | 0 | 0 |
| d19_247.jpg | 1 | 0 | 0 |
| d19_249.jpg | 2 | 1 | 2 |
| d19_278.jpg | 0 | 0 | 0 |
