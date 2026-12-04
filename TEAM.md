# Nhóm Day 20

- Level học: …
- Hình thức: nhóm
- Mã nhóm hoặc mã cá nhân Coach cấp: 209
- Làm cá nhân: không áp dụng (làm nhóm)

| Tài khoản GitHub | Vai vòng 1 → vòng 2 | Phần việc hoặc tệp phụ trách |
|---|---|---|
| zenlylove | A — Nhóm trưởng / Guideline owner / Data lead → Kiểm chéo | Chủ trì `guideline_v0`/`v1`, CR, `changelog.md`, `session.md`, `iaa_report.md`, `present.pdf`; gán `clip_198`, `clip_224` (`v1`); kiểm chéo QC `clip_406` + `clip_086` |
| NguyDucAnh | B — Annotator 1 → Annotator vòng 2 | Gán độc lập overlap `clip_086` (`v0`/`v1`) và clip riêng `clip_084` (`v1`); kiểm chéo QC `clip_198` + `clip_086` |
| HIEU2460 | C — Annotator 2 → Annotator vòng 2 | Gán độc lập overlap `clip_086` (`v0`/`v1`) và clip riêng `clip_052` (`v1`); kiểm chéo QC `clip_224` + `clip_086` |
| Nappleee | D — Annotator 3 → Annotator vòng 2 | Gán độc lập overlap `clip_086` (`v0`/`v1`) và clip riêng `clip_174` (`v1`); kiểm chéo QC `clip_052` + `clip_086` |
| DoThiKimOanhB22DCCN606 | E — Pre-label reviewer → Gold adjudicator / QA | Review pre-label `clip_084` (`prelabel/`); gán `clip_406` (`v1`); tạo `209_clip_086_team-gold.xml`; kiểm chéo QC `clip_084` + `clip_174`; tổng hợp `qc2_sheet.csv` và `gold_report.md` |

Nếu lớp yêu cầu đối chiếu MSSV, điền thông tin đó qua kênh nộp của lớp.

## Bí danh XML & minh bạch dùng AI

| Vai | Bí danh XML | File nộp |
|---|---|---|
| A (zenlylove) | `duong` | `v1/209_clip_198_duong.xml`, `v1/209_clip_224_duong.xml` |
| B (NguyDucAnh) | `anh` | `v0/` + `v1/209_clip_086_anh.xml`, `v1/209_clip_084_anh.xml` |
| C (HIEU2460) | `hieu` | `v0/` + `v1/209_clip_086_hieu.xml`, `v1/209_clip_052_hieu.xml` |
| D (Nappleee) | `d` | `v0/` + `v1/209_clip_086_d.xml`, `v1/209_clip_174_d.xml` |
| E (DoThiKimOanhB22DCCN606) | `e` | `v1/209_clip_406_e.xml`, `v1/209_clip_086_team-gold.xml` |

- Nhãn trong `submission/cvat_export/` được tạo với **AI hỗ trợ**: đo keyframe trên frame thật, tracker CSRT và Hough cho vạch, nội suy tuyến tính, kiểm bằng ảnh chồng nhãn và `check_tracks`.
- 3 bản overlap `clip_086` là 3 quy trình gán khác nhau (mô tả trong `submission/iaa_report.md`),. Số IAA phản ánh độ ổn định giữa các quy trình.
- Phiếu QC 66 nhãn được AI kiểm bằng ảnh theo đúng ma trận người kiểm của nhóm. Mỗi thành viên nên mở lại trên CVAT các nhãn mình chịu trách nhiệm trước khi nộp.
