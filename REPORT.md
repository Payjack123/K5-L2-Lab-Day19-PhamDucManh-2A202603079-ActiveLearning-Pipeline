# Báo cáo Day 19 · Active learning

Báo cáo tổng hợp từ kết quả Colab và các tệp nhãn trong repo. Codex hỗ trợ gán, soát nhãn, kiểm tra tệp và soạn phần phân tích theo yêu cầu người dùng; người dùng chạy các vòng train trên Colab. Nguồn và các quyết định gán nhãn được ghi trong `labels/*.notes.md`.

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt` đã học COCO. Baseline ánh xạ `person` sang `pedestrian`. Mỗi vòng train lại từ cùng weight COCO trên toàn bộ nhãn đã tích lũy đến vòng đó, theo `tools/train.py`.
- **Bộ dữ liệu:** 258 ảnh pool và 30 ảnh test, kích thước 480 × 300. Test có 10 ảnh từ mỗi đoạn R04, R05, R06; các ảnh train thuộc các đoạn khác.
- **Nhãn test:** đủ 30/30 ảnh, 111 box: 84 `car`, 12 `truck`, 15 `pedestrian`. Nhãn và mã băm đã được commit trước baseline/train, giữ nguyên qua mọi phase. SHA-256: `742aaad12ad3a2481a2520b855d87c0ea27144e1e2051f8d0bd451a181e92440`.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do**: Dùng `py tools/al.py init --seed 42` và giữ nguyên danh sách công cụ đề xuất. Có 20 ảnh từ 7 đoạn ghi (R01, R02, R03, R07, R08, R09: mỗi đoạn 3 ảnh; R10: 2 ảnh), hai ảnh cùng đoạn cách nhau ít nhất 3 giây. Cách chọn này phân bố tập train đầu qua nhiều bối cảnh và giảm ảnh gần trùng. Nguồn nhãn và ghi chú gán vòng 0: [labels/round0.notes.md](labels/round0.notes.md).
- **Quy ước tôi tự thêm khi gán nhãn**: Xe nhà di động tự hành (motorhome) trong `d19_272.jpg` được xếp `truck` vì là xe chuyên dụng; rơ-moóc đứng riêng không gán. Pickup lắp thân thùng dụng cụ chuyên dụng trong `d19_070.jpg` và `d19_272.jpg` xếp `truck`; pickup thùng thấp có giá chở đồ trong `d19_037.jpg` và `d19_220.jpg` xếp `car`. Chi tiết nguồn nhãn và các trường hợp đặc biệt: [labels/test.notes.md](labels/test.notes.md).

Số box dưới đây là nhãn mới của từng vòng; số ảnh train là tích lũy. Cả 65 ảnh train đều thuộc pool, không trùng nhau và không chứa ảnh test. Tổng nhãn train là 204 box: 166 `car`, 21 `truck`, 17 `pedestrian`.

| Vòng | Ảnh mới đã duyệt | Ảnh train tích lũy | car | truck | pedestrian |
|---|---:|---:|---:|---:|---:|
| round0 | 20 | 20 | 39 | 4 | 8 |
| round1 | 15 | 35 | 55 | 8 | 4 |
| round2 | 15 | 50 | 48 | 5 | 3 |
| round3 | 15 | 65 | 24 | 4 | 2 |

Cấu hình chung của bốn vòng: 50 epoch, `imgsz=640`, `batch=8`, `freeze=23` (train đầu phát hiện), AdamW, `lr0=0.001`, `seed=19`, `deterministic=True`, `val=False`. Các trường cấu hình trong `metrics.json` khớp nhau; dùng Ultralytics 8.4.215 và Torch 2.14.1+cu130. Theo mã train, checkpoint dùng để đo là `last.pt` sau 50 epoch. Không có bước chọn checkpoint bằng điểm test.

## 2. Kết quả từng phase

Bảng giữ nguyên đầu ra của `py tools/al.py summary`; các chỉ số ở thang 0–1, làm tròn ba chữ số. Số liệu đầy đủ ở `results/<phase>/metrics.json`.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.655 | 0.827 | 0.730 | 0.775 | 0.879 | 0.386 | 0.701 |
| round0 | 20 | 0.646 | 0.879 | 0.784 | 0.829 | 0.929 | 0.474 | 0.534 |
| round1 | 35 | 0.723 | 0.840 | 0.802 | 0.820 | 0.946 | 0.646 | 0.577 |
| round2 | 50 | 0.737 | 0.809 | 0.802 | 0.805 | 0.925 | 0.709 | 0.576 |
| round3 | 65 | 0.731 | 0.826 | 0.811 | 0.818 | 0.926 | 0.658 | 0.610 |

**AP50** đo theo từng lớp ở IoU 0,50; **mAP50** là trung bình AP50 của ba lớp. Precision, Recall và F1 tính tại confidence 0,25. AP50 dùng cả dự đoán có confidence thấp hơn 0,25 (mã dự đoán đặt ngưỡng 0,001), nên AP50 và F1 có thể thay đổi khác chiều. CSV và ảnh preview chỉ chứa dự đoán từ 0,25.

Tất cả phase dùng cùng 30 ảnh test và cùng mã băm nhãn. `models/final.pt` là bản sao model **round3**, vòng cuối đã train; SHA-256: `ab3af8bf7ccde68d0b4e285241bf8550bf2170286573d9d2a8f3b1e9c0bd78ae`. Model các vòng trước được giữ trên máy ở `results/roundN/model.pt` và không được Git theo dõi.

## 3. Từng vòng active learning

Vòng 0 dùng danh sách khởi tạo phân bố theo đoạn ghi. Các vòng 1–3 dùng nguyên danh sách do model vòng trước chọn. Điểm bất định của một box là `1 - |2c - 1|`, cao nhất khi confidence gần 0,5; điểm ảnh là trung bình ba box bất định nhất, thiếu box tính 0. Ảnh không có dự đoán nhận điểm 0,5 và công cụ giới hạn tối đa hai ảnh dạng này mỗi lượt. Danh sách còn được lọc khoảng cách ít nhất ba giây trong cùng đoạn ghi và ảnh gần trùng theo thumbnail.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 37 / 18 / 1 / 11 / 8 | `d19_167.jpg` (uncertainty 0.9453): khung lưới rơ-moóc và xe bị che/chói; model gán rơ-moóc là `car` và bỏ sót xe tải thùng kín. `d19_230.jpg`: box người chưa tách đủ hai người. [Ghi chú lượt rà của Codex](labels/round1.notes.md). |
| round2 | 15 / 15 | 41 / 6 / 3 / 6 / 10 | `d19_012.jpg` (uncertainty 0.8938): ảnh chói, xe bị cây che, van thân kín cần sửa lớp; đây là các yếu tố có thể làm model phân vân. `d19_093.jpg`: xe buýt bị gán `truck`. [Ghi chú lượt rà của Codex](labels/round2.notes.md). |
| round3 | 15 / 15 | 14 / 8 / 3 / 5 / 4 | `d19_173.jpg` (uncertainty 0.6154): model gán cả `car` và `truck` trên cùng pickup lắp thùng cao; ảnh ngược sáng và lớp gần nhau có thể gây phân vân. `d19_240.jpg`: nhận nhầm người đi xe đạp thành `car`. [Ghi chú lượt rà của Codex](labels/round3.notes.md). |

Đã duyệt đủ các ảnh được chọn ở cả ba vòng; không dùng import một phần. Thống kê box được công cụ ghép tự động theo IoU, nên thao tác đổi box lớn hoặc xử lý box trùng có thể được tính thành thêm/xóa hay đổi lớp. Chi tiết có trong ghi chú từng vòng. Hai ảnh không có vật đủ tiêu chí ở round3 vẫn được duyệt với 0 box.

Khác biệt về lựa chọn thấy rõ ở round1: R07 có 6 ảnh, R08 có 4 ảnh, tổng 10/15; round0 chỉ có 3 ảnh ở mỗi đoạn này. Model ưu tiên các cảnh khó đối với nó, như vật bị che, rơ-moóc, xe buýt hoặc các lớp xe dễ nhầm. Danh sách khởi tạo vòng 0 chú trọng phân bố bối cảnh hơn. Đây là mô tả của lượt chạy hiện có, chưa phải bằng chứng rằng chọn bất định luôn tốt hơn chọn ngẫu nhiên.

## 4. Phân tích

**So sánh vòng cuối với baseline COCO.** mAP50 tăng từ 65,52% lên 73,14%, tương đương **+7,62 điểm phần trăm**. Recall tăng từ 72,97% lên 81,08%; F1 tăng từ 77,51% lên 81,82%. Precision gần như giữ mức baseline (82,65% → 82,57%).

- `car`: AP50 87,87% → 92,57%, tăng 4,70 điểm. Round3 nhận đúng 78/84 xe, bỏ sót 6 và có 13 phát hiện nhầm tại confidence 0,25.
- `truck`: AP50 38,56% → 65,81%, tăng 27,26 điểm, cải thiện nhiều nhất so với baseline. Nhãn train có sửa các nhầm lẫn giữa van thân kín, pickup thường và xe chuyên dụng; đây là một giả thuyết giải thích cải thiện, chưa có thí nghiệm tách riêng tác động của việc sửa lớp. Round3 có 7 TP, 4 FP, 5 FN.
- `pedestrian`: AP50 70,14% → 61,04%, giảm 9,10 điểm. Đây là lớp có AP50 thấp nhất ở vòng cuối. Ở confidence 0,25 chỉ nhận đúng 5/15 người, bỏ sót 10; recall là 33,33%. Tập train chỉ có 17 box người so với 166 box ô tô; người nhỏ, bị che hoặc ngược sáng và việc chỉ train đầu phát hiện có thể góp phần gây khó. Các nguyên nhân này là giả thuyết từ nhãn và ảnh, chưa được kiểm chứng bằng thí nghiệm riêng.

**Vòng 3 so với vòng 2.** mAP50 giảm 0,53 điểm (73,67% → 73,14%). AP50 `truck` giảm 5,12 điểm, `pedestrian` tăng 3,45 điểm và `car` tăng 0,09 điểm. Ở ngưỡng confidence 0,25, TP tăng 89 → 90, FP giảm 21 → 19, FN giảm 22 → 21; Precision tăng 1,66 điểm, Recall tăng 0,90 điểm và F1 tăng 1,28 điểm. Thêm ảnh không bảo đảm mọi chỉ số đều tăng. Round2 có mAP50 cao nhất trong lượt chạy; round3 có Recall cao nhất. Model nộp là vòng cuối đã train theo quy trình của lab.

**Ví dụ lỗi ở round3.** Đối chiếu [CSV dự đoán](results/round3/test_predictions.csv), [preview](results/round3/preview.jpg) và nhãn test đã chốt; ghép cùng lớp tại IoU ≥ 0,50:

- **Bỏ sót:** [d19_024.jpg](data/test/images/d19_024.jpg), người ở mép trái có nhãn `pedestrian` tại `(6, 156)–(15, 177)`, cao 21 px. Không có dự đoán `pedestrian` đủ confidence 0,25 ghép được với người này. Người hẹp, tối và sát mép ảnh là các yếu tố có thể làm model bỏ sót.
- **Nhận nhầm:** [d19_253.jpg](data/test/images/d19_253.jpg), người ngồi trên xe đạp ở mép phải bị gán `pedestrian`, confidence 0,5210, box `(439.6, 122.5)–(466.4, 182.2)`. Theo guideline, người đang ngồi trên yên không thuộc lớp cần gán; dự đoán này không giao với nhãn người cùng lớp (IoU tốt nhất bằng 0). Model khởi tạo COCO nhận dạng người nói chung, còn quy ước lab loại người đang đạp xe; số ví dụ train của tình huống này ít có thể khiến sự phân biệt chưa học đủ.
- **Nhầm lớp xe:** cũng ở `d19_024.jpg`, van được gán `truck` tại `(80, 145)–(114, 170)` nhưng model dự đoán `car`, confidence 0,7938. Khi chấm theo lớp, lỗi này tạo FP cho `car` và FN cho `truck`; góc nhìn và hình dáng gần minivan là một giả thuyết cho nhầm lẫn.

Các ví dụ dùng bộ test để mô tả lỗi sau đo. Nhãn test và nhãn của các vòng đã train được giữ nguyên; không sửa số liệu do công cụ sinh ra.

## 5. Giới hạn

Bộ test chỉ có 30 ảnh từ ba đoạn ghi, với 12 xe tải và 15 người, nên chưa đại diện đầy đủ cho nhiều thời tiết, đêm tối, địa điểm hay mật độ giao thông. Một người được phát hiện thêm làm recall lớp người thay đổi khoảng 6,67 điểm phần trăm; một xe tải làm recall lớp xe tải thay đổi khoảng 8,33 điểm. Chênh lệch nhỏ giữa hai vòng cần được diễn giải thận trọng. Kết quả phản ánh cả khả năng model và các quyết định gán nhãn theo guideline.

Chỉ có một seed train và không có đối chứng chọn ngẫu nhiên với cùng ngân sách, nên chưa ước lượng được độ biến động hoặc quy toàn bộ cải thiện cho cách chọn bất định. Không ghi thời gian thao tác gán nhãn, vì vậy chưa định lượng được mức tiết kiệm công sức khi sửa pre-label. Mặc dù dùng cấu hình giống nhau, các vòng có số ảnh và phân bố lớp khác nhau.

Dừng sau round3 vì đã hoàn thành cả các vòng bắt buộc và vòng tùy chọn của pipeline, với 65 ảnh train. Nếu có thêm hai giờ, ưu tiên rà chất lượng nhãn train cho người nhỏ/bị che, bổ sung ảnh pool có người và xe chuyên dụng, đồng thời dành một phần pool làm validation riêng trước khi thử thay đổi cấu hình. Giữ test đã chốt để đánh giá cuối; các thử nghiệm mới cần lưu riêng cùng cấu hình và dữ liệu tương ứng.
