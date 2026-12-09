# Thông tin nhóm

- Tên nhóm: ChillCungAI
- Repo bài nộp (URL): https://github.com/NamhocFPT/K5-L23-DAY07-ChillCungAI-GuidelineQC
- Commit chốt bài (hash): ddec8a5
- Số thành viên: 5  → số người gán mỗi ảnh (K): 3

| STT | MSHV | Họ và tên | Lớp (L2 / L3 / khác) | Tài khoản GitHub |
|---|---|---|---|---|
| 1 | 2A202603186 | Nguyễn Hoài Nam | L2 | https://github.com/NamhocFPT |
| 2 | 2A202603116 | Nguyễn Quang Thức | L2 | https://github.com/QuocThangNguyen-091102 |
| 3 | 2A202603327 | Đinh Đức Hiếu | L2 | https://github.com/hieudd04268 |
| 4 | 2A202603158 | Nguyễn Quốc Thắng | L2 | https://github.com/QuocThangNguyen-091102 |
| 5 | 2A202603255 | Doãn Thị Phương Thảo | L2 | https://github.com/dpthao1810 |

Danh sách trên phải khớp dòng tiêu đề của `README.md` (đã đổi theo [SUBMISSION.md](SUBMISSION.md)) và `--members` đã dùng ở `scripts/split_assign.py`.

## Phân công (mỗi người làm gì ngoài phần gán nhãn)

| MSHV | Phụ trách thêm |
|---|---|
| 2A202603116 | Leader: chạy `split_assign`, phụ trách guideline |
| 2A202603186 - Nguyễn Hoài Nam | Phụ trách QC/report |
| 2A202603327 - Đinh Đức Hiếu | Phụ trách QC/report |
| 2A202603158 - Nguyễn Quốc Thắng | Phụ trách chạy IAA (`qc_compare`), calibration (`build_final`) và đối chiếu bài nộp |
| 2A202603255 - Doãn Thị Phương Thảo | Phụ trách QC/report |

## Kết quả tóm tắt (điền cuối bài)

- Số thành viên / số lần gán mỗi ảnh (K): 5 / 3
- IAA trước calibration: IoU trung bình **0.872**, đồng thuận lớp **95.1%** (mẫu số: **488 cặp box ghép được**; ngưỡng lần lượt 0.85 và 95%). Đây là số sau khi một số thành viên sửa nhãn Pha 3 theo guideline v2.0; lần gán độc lập đầu tiên là IoU 0.863, cùng lớp 88.8% (474 cặp), chưa đạt.
- Số ảnh phải calibration: **37 / 40**.
- Tỉ lệ lỗi sau calibration: **0/322 đối tượng = 0.0%; 0/40 ảnh = 0.0%**, theo biên bản rà soát Canva của cả nhóm.
- **Quyết định:** **Release** — IAA đạt ngưỡng (0.872 / 95.1%) và QC mẫu toàn bộ 40 ảnh không ghi nhận lỗi còn lại.
