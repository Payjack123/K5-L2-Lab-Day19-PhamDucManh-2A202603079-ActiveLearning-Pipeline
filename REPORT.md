# Báo cáo Day 19 · Active learning

Giữ các đề mục và điền nội dung vào từng chỗ trống. Nếu chưa có dữ liệu, điền `N/A` và lý do. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo** …
- **Số ảnh test và số box theo từng lớp** (`car`, `truck`, `pedestrian`) …
- **Cách tôi chọn 20 ảnh vòng 0 và lý do**: Dùng `py tools/al.py init --seed 42` và giữ nguyên danh sách công cụ đề xuất. Có 20 ảnh từ 7 đoạn ghi (R01, R02, R03, R07, R08, R09: mỗi đoạn 3 ảnh; R10: 2 ảnh), hai ảnh cùng đoạn cách nhau ít nhất 3 giây. Cách chọn này phân bố tập train đầu qua nhiều bối cảnh và giảm ảnh gần trùng. Nguồn nhãn và ghi chú gán vòng 0: [labels/round0.notes.md](labels/round0.notes.md).
- **Quy ước tôi tự thêm khi gán nhãn**: Xe nhà di động tự hành (motorhome) trong `d19_272.jpg` được xếp `truck` vì là xe chuyên dụng; rơ-moóc đứng riêng không gán. Pickup lắp thân thùng dụng cụ chuyên dụng trong `d19_070.jpg` và `d19_272.jpg` xếp `truck`; pickup thùng thấp có giá chở đồ trong `d19_037.jpg` và `d19_220.jpg` xếp `car`. Chi tiết nguồn nhãn và các trường hợp đặc biệt: [labels/test.notes.md](labels/test.notes.md).

## 2. Kết quả từng phase

Dán bảng từ `results/summary.md` sau khi chạy `python3 tools/al.py summary`.

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

…

## 3. Từng vòng active learning

Dùng số ảnh trong `selections/roundN.txt` làm mẫu số. Lấy số box từ `labels/roundN.edits.json`. Nếu còn ảnh chưa duyệt, ghi lý do.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 37 / 18 / 1 / 11 / 8 | `d19_167.jpg` (uncertainty 0.9453): khung lưới rơ-moóc và xe bị che/chói; model gán rơ-moóc là `car` và bỏ sót xe tải thùng kín. `d19_230.jpg`: box người chưa tách đủ hai người. [Ghi chú lượt rà của Codex](labels/round1.notes.md). |
| round2 | 15 / 15 | 41 / 6 / 3 / 6 / 10 | `d19_012.jpg` (uncertainty 0.8938): ảnh chói, xe bị cây che, van thân kín cần sửa lớp; đây là các yếu tố có thể làm model phân vân. `d19_093.jpg`: xe buýt bị gán `truck`. [Ghi chú lượt rà của Codex](labels/round2.notes.md). |

| round3 | 15 / 15 | 14 / 8 / 3 / 5 / 4 | `d19_173.jpg` (uncertainty 0.6154): model gán cả `car` và `truck` trên cùng pickup lắp thùng cao; ảnh ngược sáng và lớp gần nhau có thể gây phân vân. `d19_240.jpg`: nhận nhầm người đi xe đạp thành `car`. [Ghi chú lượt rà của Codex](labels/round3.notes.md). |

Nếu đã hoàn thành vòng 3, thêm một dòng vào bảng.

## 4. Phân tích

- **So sánh model sau train với baseline COCO** (dùng AP50 theo từng lớp nếu có) …
- Lớp nào cải thiện nhiều nhất, lớp nào kém nhất và vì sao? …
- **Lỗi theo ID ảnh** (một ví dụ bỏ sót và một ví dụ nhận nhầm nếu có, kèm giả thuyết cho từng lỗi) …
- Ảnh model chọn khác gì so với ảnh tôi tự chọn ở vòng 0? …

Tìm dự đoán theo ID trong `results/roundN/test_predictions.csv`. Trong `preview.jpg`, box xanh là nhãn test và box đỏ là dự đoán. CSV và preview chỉ hiện dự đoán có độ tin cậy từ 0,25. AP50 còn tính dự đoán dưới ngưỡng này.

Nếu `fn = 0` (bỏ sót) hoặc `fp = 0` (nhận nhầm) trong `metrics.json`, ghi `N/A` cho loại lỗi tương ứng, ví dụ `N/A (FP = 0)`.

## 5. Giới hạn

- Bộ test 30 ảnh từ ba đoạn ghi giới hạn cách tôi diễn giải kết quả như thế nào? …
- Tôi dừng ở vòng nào, vì sao và sẽ làm gì nếu có thêm hai giờ? …
