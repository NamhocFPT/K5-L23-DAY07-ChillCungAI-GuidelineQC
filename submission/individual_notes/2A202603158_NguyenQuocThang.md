# Ghi chú cá nhân — 2A202603158 - NguyenQuocThang

## 1. Pha 1: ba ca khó tôi tìm ra trong 40 ảnh
| Ảnh | v0 không trả lời được gì | Quyết định ban đầu của tôi |
|---|---|---|
| img_004, img_016, img_023 | v0 không có lớp cho tuk-tuk, auto-rickshaw, xích lô; cũng không nói người lái/ngồi trong xe có gán `person` không. | Đề xuất lớp mới `three_wheeler`; tài xế và khách nhìn rõ thì gán `person`. |
| img_009, img_037, img_003 | v0 không có `bus` và `bicycle`, nên minibus và xe đạp không có chỗ xếp. | Đề xuất thêm `bus` (cửa gập, ≥ 5 cửa sổ hông) và `bicycle`. |
| img_017, img_027, img_033 | v0 không nói tượng, ma-nơ-canh, hình in, phản chiếu có gán không, và có dùng `ignore_region` cho chúng không. | Không gán gì, không dùng `ignore_region`; các ảnh này là ảnh 0 box. |

## 2. Pha 2: chỗ tôi bất đồng với nhóm
Nhóm chốt theo `guideline_v2.0_agreed.md`.
- **Lớp mới:** nhóm nhận `bus`, `bicycle` và lớp xe ba bánh, đặt tên `tuktuk` thay cho `three_wheeler` của tôi. Tôi đồng ý.
- **Người trên xe:** bản của tôi gán `person` cho người lái/ngồi trên xe. v2.0 chỉ gán `person` cho người đi bộ hoặc đứng trên đường, người trên xe chỉ gán box phương tiện. Tôi đồng ý vì mục tiêu là xe tự lái: người trên xe di chuyển cùng xe, box phương tiện đã đủ.
- **Vật giả:** v2.0 giống bản của tôi: tượng, poster, đồ chơi, phản chiếu không gán.
- **Ngưỡng đo được:** tôi chưa đồng ý hẳn. Bản của tôi có ngưỡng số: `occluded_level` 0/1/2/3 là ≤ 10% / ≤ 40% / ≤ 70% / > 70%; `truncated = yes` khi ≥ 5% vật ra ngoài khung; vật cao < 20 px hoặc ≥ 5 vật che nhau > 50% thì dùng `ignore_region`. v2.0 chỉ ghi "che ít / che nhiều", "quá nhỏ", nên hai người dễ chọn khác mức.
- **Chưa chốt:** v2.0 chưa nói rõ ô tô trên xe chở ô tô (img_002), songthaew (img_008), vật nhoè chuyển động (img_014, img_015).

## 3. Pha 3: ảnh tôi đã gán
- Số ảnh được giao: **24** (theo `submission/qc/assignments/2A202603158.txt`).
- Bản nộp hiện tại (`submission/labels/2A202603158_NguyenQuocThang.json`, cập nhật theo `guideline_v2.0_agreed.md` trên Task 4 CVAT): **150 box** (`person` 50, `car` 42, `motorcycle` 40, `truck` 6, `tuktuk` 6, `bicycle` 3, `bus` 2, `van` 1, `ignore_region` 0); 1 ảnh để trống (`img_017.jpg`). Số lần tick `can_review`: **0**. Kiểm tra `python scripts/validate_labels.py --all`: **0 lỗi, 0 cảnh báo**.
- *(Ghi nhận quá trình)* Lần nộp nháp đầu tiên của tôi có 178 box (`car` 45, `motorcycle` 41, `person` 84, `truck` 8) tạo bằng YOLO11m trên bộ lớp v0 chưa sửa tay, nên thiếu các lớp mới (`van`, `bus`, `bicycle`, `tuktuk`) và còn nhiều box `person` cho người ngồi trên xe. Sau đó tôi đã cập nhật lại bản Task 4 xuống 150 box cho khớp bộ lớp và quy tắc v2.0.
- Ca tôi lưỡng lự nhất: các ảnh có tuk-tuk và người ngồi trên xe máy/xe đạp (`img_004`, `img_016`, `img_023`, `img_040`), ranh giới `van`/`truck`/`bus` (`img_011`, `img_028`, `img_037`, `img_040`), và các ảnh đông phương tiện/vật nhỏ ở xa (`img_003`, `img_011`, `img_032`, `img_039`) dễ phân vân giữa gán box riêng hay gộp `ignore_region`.

## 4. Pha 4–5: tôi lệch ở đâu
- **IAA của tôi** (theo `submission/qc/iaa_summary.md`, tổng toàn nhóm đạt **IoU TB 0.872**, **cùng lớp 95.1%** trên **488 cặp box ghép**):
  - Với Nam (`2A202603186`): 13 ảnh, 71 cặp box, IoU TB **0.903**, cùng lớp **98.6%** → ĐẠT.
  - Với Hiếu (`2A202603327`): 11 ảnh, 32 cặp box, IoU TB **0.893**, cùng lớp **100.0%** → ĐẠT.
  - Với Thức (`2A202603116`): 13 ảnh, 48 cặp box, IoU TB **0.846**, cùng lớp **95.8%** → sát ngưỡng IoU 0.85.
  - Với Thảo (`2A202603255`): 11 ảnh, 46 cặp box, IoU TB **0.877**, cùng lớp **89.1%** → dưới ngưỡng cùng lớp 95%.
- **Các ca có tên tôi trong `submission/qc/calibration_candidates.csv`**: **259 / 753 ca** (trên 37/40 ảnh bị cờ), phân theo `issue_type`:
  - `bo_sot_thua`: **145 ca** (nhiều nhất là tôi gán mà bạn không gán ở `person` 34, `motorcycle` 33, `car` 30; tôi thiếu so với bạn ở `person` 23, `motorcycle` 9, `bicycle` 9, `bus` 5, `car` 1, `truck` 1).
  - `sai_thuoc_tinh`: **56 ca** (`occluded_level` 39 ca, `truncated` 17 ca).
  - `iou_thap`: **50 ca**.
  - `sai_lop`: **8 ca** (`img_003`, `img_010`, `img_011`, `img_028`, `img_029`, `img_037`, `img_040`: nhầm giữa `person`/`bicycle`/`motorcycle` ở người đi cùng xe, `van`/`car`/`truck`, và `truck`/`bus`).
  - Các ảnh lệch nhiều nhất có tên tôi: `img_003.jpg` (38 ca), `img_032.jpg` (34 ca), `img_011.jpg` (32 ca), `img_006.jpg` (22 ca), `img_039.jpg` (19 ca).
- **Nguyên nhân:**
  - *Do guideline v2.0 còn mơ hồ (cả nhóm cùng lệch):* v2.0 chưa ghi ngưỡng % cụ thể cho `occluded_level` (gây 39/56 ca lệch thuộc tính), chưa lượng hoá rõ ngưỡng vật nhỏ/cụm đông để dùng `ignore_region` (gây phần lớn `bo_sot_thua` ở ảnh đông xe `img_003`, `img_011`, `img_032`, `img_039`), và còn biên mơ hồ giữa `truck`/`van`/`bus` ở một số xe chuyên dụng (`img_037`, `img_040`).
  - *Do người gán áp dụng chưa đều:* còn một số ca lệch giữa người và xe hai bánh (`img_003`, `img_010`, `img_029`), pickup/van (`img_011`, `img_028`), và tôi chưa dùng `ignore_region` (0 box) cũng như chưa tick `can_review` (0 lần) ở các ca biên.
- **Quyết định calibration quan trọng nhất:** chốt ngưỡng % rõ ràng cho `occluded_level` (`0` / `<25%` / `25–75%` / `>75%`), thống nhất box ôm sát phần nhìn thấy (không kéo qua vùng bị che), quy định vật cao `< 20 px` hoặc cụm không tách được gộp vào `ignore_region`, và khẳng định quy tắc không gán `person` cho người lái/ngồi trên xe — các quy tắc này đã được ghi vào `submission/qc/calibration_decisions.csv` (37 dòng cho 37 ảnh bị cờ) và `submission/guidelines/guideline_v1.1_calibrated.md`.

## 5. Dùng AI
- **Claude / trợ lý AI:** soạn nháp guideline cá nhân sau khi tôi xem 40 ảnh; sửa JSON nhãn CVAT (`type: rectangle`, `values` của checkbox); sửa regex trong `validate_labels.py` để nhận MSHV có chữ; hướng dẫn dùng CVAT, `cvat-cli`, chạy `qc_compare.py` / `build_final.py`; tổng hợp số liệu từ `iaa_summary.md` và `calibration_candidates.csv` cho ghi chú này. Tôi kiểm tra bằng cách đọc lại và chạy `validate_labels.py --all`, `check_submission.py`.
- **YOLO11m (Ultralytics):** ở lần thử nháp đầu Pha 3, tôi từng dùng `cvat-cli task auto-annotate` (`conf-threshold` 0.35) ra 178 box trên bộ lớp v0 (`person`, `car`, `truck`, `motorcycle`). Sau đó tôi đã cập nhật lại sang bản Task 4 gồm 150 box theo đủ lớp v2.0. RULES.md dòng 18 không cho dùng mô hình gán box ở Day 07; tôi khai rõ lịch sử này ở đây để minh bạch.
- **Cách kiểm tra:** chạy `validate_labels.py --all` (0 lỗi, 0 cảnh báo), chạy `qc_compare.py` đối chiếu chéo với 4 thành viên khác, và kiểm tra `check_submission.py` (0 lỗi, 0 cảnh báo).

## 6. Bài học
- Guideline phải có ngưỡng đo được (% che, % ra ngoài khung, số px) ngay trong bản thống nhất. Chỉ ghi "che ít / che nhiều" thì mỗi người chọn một mức.
- Chốt bộ lớp trước khi gán, và cập nhật `taxonomy.json` + bộ nhãn CVAT cùng lúc. Nhóm đổi v1.0 → v2.0 giữa Pha 3 nên Task của tôi còn dùng bộ lớp cũ.
- Pre-label giúp nhanh, nhưng nhãn nháp phải được sửa theo guideline. Nếu không, nhãn chỉ là ý kiến của mô hình.
