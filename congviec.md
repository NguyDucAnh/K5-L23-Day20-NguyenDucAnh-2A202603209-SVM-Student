# Phân công công việc — Lab Day 20 Road/SVM

Tài liệu này giúp nhóm 5 người tổ chức bài lab theo đúng luồng, chia vai và theo dõi các đầu ra cần nộp. Danh sách clip chính thức phải lấy từ `submission/session.md` do script phân theo session code của Coach; không tự chọn clip thay thế.

## 1. Mục tiêu và nguyên tắc

- Hoàn thành quy trình: guideline v0 → pre-label → gán độc lập vòng 1 → IAA v0 → xử lý ca khó và CR → vòng 2 → team-gold, QA và quyết định → trình bày.
- Chọn 4–5 lớp phần tử đường có trong clip và dùng cùng phạm vi lớp cho cả hai vòng. Không gán xe hoặc người.
- Gán đủ 50 frame trên mỗi clip được giao; dùng Track mode trong CVAT.
- Không trao đổi nhãn trên overlap clip trước khi lưu XML độc lập vòng 1.
- Mọi thay đổi guideline phải có CR; chỉ áp dụng CR đã được duyệt và ghi vào changelog.
- Chỉ dùng số liệu do script tính từ XML/phiếu thật. Không tự ước lượng hay bịa số.
- Không đưa video, ảnh có khuôn mặt/biển số rõ, `.env` hoặc dữ liệu cá nhân lên fork public.

## 2. Phân công cho 5 người

| Thành viên | Vai trò chính | Trách nhiệm |
|---|---|---|
| **A — Điều phối, guideline và dữ liệu** | Guideline owner / data lead | Chuẩn bị hồ sơ; viết guideline v0/v1; quản lý Rule ID, CR ID và changelog; kiểm tra session, tên file, cấu trúc thư mục; tổng hợp báo cáo và nhắc hạn. |
| **B — Annotator 1** | Annotator vòng 1 và vòng 2 | Gán độc lập overlap clip và clip riêng theo `session.md`; lưu XML v0/v1; ghi ví dụ bất đồng/ca khó. |
| **C — Annotator 2** | Annotator vòng 1 và vòng 2 | Gán độc lập overlap clip và clip riêng theo `session.md`; lưu XML v0/v1; ghi ví dụ bất đồng/ca khó. |
| **D — Annotator 3** | Annotator vòng 1 và vòng 2 | Gán độc lập overlap clip và clip riêng theo `session.md`; lưu XML v0/v1; ghi ví dụ bất đồng/ca khó. |
| **E — Reviewer và QA** | Pre-label reviewer / gold adjudicator / QA | Review nguồn pre-label Coach cấp; kiểm chéo; tạo team-gold sau khi các bản v1 độc lập đã được lưu; tổ chức lấy mẫu QC và chạy báo cáo Gold. Không tự duyệt nhãn mình đã tạo. |

### Bảng phân clip chính thức — Nhóm 209 (Phiên `b89154a4`, từ `submission/session.md`)

Nhóm có **1 overlap clip** (`clip_086`) và **6 clip riêng bắt buộc** (`clip_052`, `clip_084`, `clip_174`, `clip_198`, `clip_224`, `clip_406`), cùng 2 clip stretch tùy chọn (`clip_164`, `clip_357`). B, C, D cùng gán độc lập overlap clip `clip_086` ở v0 và v1; E phân xử thành `209_clip_086_team-gold.xml`.

| Thành viên | Clip overlap | Clip riêng được phân | Phần việc chính |
|---|---|---|---|
| **A** | — | `clip_198` (`dusk`, `road_curb`), `clip_224` (`day`, `road_curb`) | Gán 2 clip riêng; điều phối guideline v0/v1, CR, changelog, hồ sơ; kiểm chéo `clip_406` ở Task 6 nếu C không kiểm. |
| **B** | `clip_086` (`night`, `lane`) | `clip_084` (`night`, `traffic_light / traffic_sign`, 3 track gợi ý YOLOE-26s-seg) | Gán độc lập `clip_086` (v0/v1) và hoàn thiện `clip_084` (E review pre-label Task 2 trên `clip_084`, B gán lượt cuối). |
| **C** | `clip_086` (`night`, `lane`) | `clip_052` (`day`, `traffic_light`, 1 track gợi ý YOLOE-26s-seg) | Gán độc lập `clip_086` (v0/v1) và `clip_052`; có thể kiểm chéo `clip_406` ở Task 6. |
| **D** | `clip_086` (`night`, `lane`) | `clip_174` (`day`, `road_curb / traffic_sign`, 2 track gợi ý) | Gán độc lập `clip_086` (v0/v1) và `clip_174`. |
| **E** | Phân xử `209_clip_086_team-gold.xml` | `clip_406` (`day`, `road_curb`) | Review pre-label `clip_084` (Task 2); tạo `209_clip_086_team-gold.xml` sau khi B, C, D lưu v1; gán `clip_406` (A hoặc C kiểm chéo ở Task 6 để E không tự duyệt nhãn mình tạo); tổ chức QC và báo cáo Gold. |

- **Stretch (tùy chọn, không tính điểm):** `clip_164`, `clip_357`.
- **Gợi ý phạm vi lớp cho Task 1:** Theo `submission/clip_metadata.csv`, 4 lớp chính xuất hiện trên 7 clip bắt buộc của Nhóm 209 là `lane`, `road_curb`, `traffic_light`, `traffic_sign` (cả nhóm đối chiếu lại trên video thực tế khi chốt `guideline_v0`).

Nếu `session.md` hoặc điều phối thực tế yêu cầu khác, ưu tiên danh sách clip được phân chính thức. Reviewer có thể review pre-label trên một clip riêng được giao; việc review không thay thế lượt gán cuối của annotator phụ trách clip.

## 3. Chuẩn bị trước buổi lab

1. Nhóm trưởng fork repo theo hướng dẫn của lớp, cấp quyền ghi cho thành viên cần push.
2. Cài Git và Python 3.10+; lấy pool clip và `pool.txt` từ Coach, giữ nguyên tên clip.
3. Trên Windows, mở PowerShell tại repo và chạy:

   ```powershell
   py check_setup.py
   py scripts\selftest.py
   ```

4. Đọc `README.md`, `lab/AGENTS.md`, `SUBMISSION.md` và `Rubric.md`.
5. Tạo thư mục đầu ra theo hướng dẫn nộp bài. Không commit clip vào repo.

## 4. Đầu buổi: phân clip chính thức

Chờ Coach thông báo session code và chạy lệnh phân clip cho Nhóm **209** (không ghi mã phiên thô vào tài liệu công khai):

**Windows (PowerShell)**

```powershell
$sessionCode = Read-Host 'Mã phiên'
py -m svmlab.session assign --team 209 --code $sessionCode --pool data/pool.txt --clips-dir data/clips --out submission/session.md
```

**macOS / Linux**

```bash
printf 'Mã phiên: '
read -r session_code
python3 -m svmlab.session assign --team 209 --code "$session_code" --pool data/pool.txt --clips-dir data/clips --out submission/session.md
```

Kiểm tra `submission/session.md` có overlap clip (`clip_086`), 6 clip riêng (`clip_052`, `clip_084`, `clip_174`, `clip_198`, `clip_224`, `clip_406`) và mã băm pool/session (`b89154a4`). Nếu báo lỗi thiếu hoặc thừa clip, đối chiếu `pool.txt` của Coach rồi xử lý theo hướng dẫn; không đoán hoặc dùng lại mã phiên khác.

## 5. Kế hoạch theo task

| Task | Thời lượng | Người phụ trách | Việc cần làm và đầu ra |
|---|---:|---|---|
| **1. Guideline v0** | 20 phút | A chủ trì; cả nhóm góp ý | Chọn 4–5 lớp; viết 5 quy tắc có Rule ID theo mẫu; giải thích lý do chọn lớp; thử áp dụng trên 3 frame; ghi ít nhất 3 edge case ban đầu. |
| **2. Pre-label** | 20 phút | E chủ trì; A lưu hồ sơ | Dùng nguồn Coach cấp trên clip riêng được phân; review tối đa 10 track; giữ XML gốc và XML đã sửa; chạy `svmlab.prelabel_acceptance`; ghi accept/edit/delete/missed cùng tối đa 3 ví dụ. |
| **3. Round 1** | 35 phút | B, C, D gán overlap; từng người gán clip riêng | Gán độc lập, không trao đổi nhãn overlap; giữ ID track và xuất XML video 1.1 vào `submission/cvat_export/v0/`. A theo dõi tên file và sao lưu đúng thư mục. |
| **4. IAA v0** | 20 phút | A chạy script; E và annotators cùng phân tích | Chạy `svmlab.iaa_video` trên XML v0 của B, C, D; xem F1, lệch polyline, kappa, α/CI, ID switch, flicker; mở CVAT xem 3 bất đồng hoặc ghi số thực tế nếu ít hơn. |
| **5. Triage + guideline** | 20 phút | A chủ trì CR; cả nhóm đóng góp | Ghi ít nhất 5 ca, phân loại A/B/C; gửi ít nhất 3 CR có bằng chứng và Rule ID; ghi trạng thái phản hồi; chỉ áp dụng CR đã duyệt; cập nhật guideline v1 và changelog. |
| **6. Round 2 + QA** | 25 phút | B, C, D gán; E phân xử; A quản lý hồ sơ | B, C, D tiếp tục gán overlap theo quy tắc được duyệt và lưu XML v1 trước khi phân xử. E tạo team-gold từ task phân xử riêng. Cả nhóm kiểm ít nhất 60 nhãn QC trên các clip bắt buộc, hoàn thiện QC sheet, gold report và memo. |
| **7. Trình bày + hoàn tất** | Theo lịch Coach | A tổng hợp; mỗi người trình bày phần mình | Làm 5 slide: clip/pre-label; quy trình/phân vai; IAA v0→v1; edge case/CR; quyết định/bài học. Theo lịch lab, phần trình bày mỗi nhóm là 4 phút và 1 phút hỏi đáp. Hoàn thành exit ticket và retro. |

## 6. Hướng dẫn chi tiết đầu ra

### Guideline và CR

- Dùng `templates/guideline_v0.md` để bắt đầu.
- Rule ID phải thống nhất giữa edge case, CR, changelog và QC, theo dạng `R-<GROUP>-<n>`.
- Triage ca khó:
  - **A:** một annotator sai, quy tắc hiện tại đủ rõ.
  - **B:** quy tắc mơ hồ; có thể đề xuất sửa guideline.
  - **C:** frame quá khó, không gán cũng có thể hợp lý; cân nhắc quy tắc “không gán”.
- Mỗi CR cần có mã CR, Rule ID, clip/frame, quy tắc hiện tại và câu chữ đề nghị.
- Ghi trạng thái thực tế (`đã duyệt`, `chờ duyệt`, `từ chối`) và người duyệt/nơi nhận phản hồi. Không tự nhận CR đã duyệt.
- Chỉ CR được duyệt mới được áp dụng vào guideline v1. Nếu chưa có CR được duyệt, giữ quy tắc v0 và ghi rõ trong changelog.

### CVAT và file XML

- Mỗi annotator có task độc lập trên overlap clip.
- Export đúng **CVAT for video 1.1**, giữ đủ 50 frame, tắt Save images nếu có.
- Đặt bí danh nhất quán (chữ thường, số hoặc dấu gạch ngang) ở v0 và v1, ví dụ `209_clip_086_b.xml`, `209_clip_086_c.xml`, `209_clip_086_d.xml` (thay `b`/`c`/`d` bằng bí danh đã chốt của từng người).
- Lưu XML độc lập ở `submission/cvat_export/v0/` và `submission/cvat_export/v1/`.
- Team-gold là một XML riêng, đặt tên `209_clip_086_team-gold.xml`; không ghi đè XML độc lập.
- Ghi ID trong XML khi nêu ca, kèm tên file, lớp và frame, ví dụ `#3 traffic_sign f15`.
- Chạy lệnh scrub theo `SUBMISSION.md` trên bản sao nộp bài để loại metadata cá nhân/nội bộ; giữ bản xuất gốc ở máy.

### IAA, team-gold và QC

- Chạy IAA v0 và v1 trên các bản độc lập của cùng overlap clip; thêm đủ annotator nếu có ba người.
- E phân xử sau khi XML v1 độc lập đã được lưu. Ghi lý do chọn nhãn team-gold và Rule ID cho bất đồng quan trọng.
- QA lấy mẫu ít nhất **60 nhãn hợp lệ** trên overlap clip và các clip riêng bắt buộc; mỗi clip có nhãn phải có ít nhất một nhãn được kiểm.
- Mỗi nhãn QC được xác định bằng `clip, frame, track_id`. Dòng lỗi cần có mã QC, mức độ và Rule ID.
- Quy tắc mức độ theo tài liệu lab: QCV-21, QCV-22, QCV-24 là lỗi chính; QCV-23 là lỗi nhẹ.
- Chạy `check_tracks` và xác nhận cảnh báo trong CVAT trước khi ghi lỗi vào sheet.

### Quyết định cuối

Áp dụng tuần tự:

1. Có ít nhất 1 lỗi nặng hợp lệ → **↻ Rework**.
2. Phiếu QC sai định dạng, thiếu thông tin hoặc dùng clip ngoài phạm vi → sửa phiếu và chạy lại.
3. Mẫu dưới 60 nhãn hoặc thiếu clip bắt buộc có nhãn → kiểm thêm.
4. Lỗi chính trên 5% số nhãn đã kiểm → **↻ Rework**.
5. Có nhãn QC còn mơ hồ do quy tắc đang chờ duyệt → **⏸ Hold**.
6. Nếu không vướng điều kiện trên → **✓ Release**.

Ghi quyết định và số liệu làm căn cứ trong `submission/decision.md`. Viết quyết định dạng biểu tượng kèm từ: `✓ Release`, `⏸ Hold`, hoặc `↻ Rework`; không dùng màu sắc đơn lẻ.

## 7. Danh sách kiểm tra trước khi nộp

- [ ] `TEAM.md` ghi thành viên và phần việc.
- [ ] `submission/session.md` do lệnh assign tạo bằng session code thật.
- [ ] Có guideline v0/v1 PDF, changelog, edge_cases và danh sách/form CR.
- [ ] Có XML pre-label gốc/đã sửa và `prelabel_report.md`.
- [ ] Có XML độc lập v0, XML độc lập v1 và XML team-gold; đủ 50 frame mỗi clip.
- [ ] Có `iaa_report.md` với kết quả hai vòng và phân tích bất đồng.
- [ ] Có `qc2_sheet.csv` hợp lệ, ít nhất 60 nhãn và đủ clip có nhãn.
- [ ] Có `gold_report.md`, `decision.md`, `clip_metadata.csv`.
- [ ] Có `present.pdf` đủ 5 slide và exit ticket/retro theo yêu cầu Coach.
- [ ] Đã chạy scrub XML và kiểm tra không có video, ảnh nhạy cảm, `.env` hoặc dữ liệu cá nhân trong phần chuẩn bị push.
- [ ] Đã chạy selftest và lệnh verify theo `SUBMISSION.md`; sửa mọi lỗi verify rồi chạy lại.
- [ ] Tất cả thành viên nộp cùng link fork public lên LMS theo hướng dẫn.

## 8. Lệnh kiểm tra cuối (Windows và macOS / Linux)

Thay bí danh `b`, `c`, `d` trong tên XML bằng bí danh thật của 3 annotator trên overlap clip `clip_086` (giữ nguyên cho cả v0 và v1). Chạy các lệnh báo cáo cuối theo đúng thứ tự trong `SUBMISSION.md`:

**Windows (PowerShell)**

```powershell
py scripts\selftest.py
py -m svmlab.cvat_video scrub submission
py -m svmlab.iaa_video submission/cvat_export/v0/209_clip_086_b.xml submission/cvat_export/v0/209_clip_086_c.xml submission/cvat_export/v0/209_clip_086_d.xml --v1 submission/cvat_export/v1/209_clip_086_b.xml submission/cvat_export/v1/209_clip_086_c.xml submission/cvat_export/v1/209_clip_086_d.xml --out submission/iaa_report.md
py -m svmlab.gold_compare --gold submission/cvat_export/v1/209_clip_086_team-gold.xml submission/cvat_export/v1/209_clip_086_b.xml submission/cvat_export/v1/209_clip_086_c.xml submission/cvat_export/v1/209_clip_086_d.xml --qc submission/qc2_sheet.csv --qc-exports submission/cvat_export/v1 --team 209 --session-report submission/session.md --out submission/gold_report.md
```

```powershell
$sessionCode = Read-Host 'Mã phiên'
py -m svmlab.session verify --team 209 --code $sessionCode --pool data/pool.txt --submission submission
```

**macOS / Linux**

```bash
python3 scripts/selftest.py
python3 -m svmlab.cvat_video scrub submission
python3 -m svmlab.iaa_video submission/cvat_export/v0/209_clip_086_b.xml submission/cvat_export/v0/209_clip_086_c.xml submission/cvat_export/v0/209_clip_086_d.xml --v1 submission/cvat_export/v1/209_clip_086_b.xml submission/cvat_export/v1/209_clip_086_c.xml submission/cvat_export/v1/209_clip_086_d.xml --out submission/iaa_report.md
python3 -m svmlab.gold_compare --gold submission/cvat_export/v1/209_clip_086_team-gold.xml submission/cvat_export/v1/209_clip_086_b.xml submission/cvat_export/v1/209_clip_086_c.xml submission/cvat_export/v1/209_clip_086_d.xml --qc submission/qc2_sheet.csv --qc-exports submission/cvat_export/v1 --team 209 --session-report submission/session.md --out submission/gold_report.md
```

```bash
printf 'Mã phiên: '
read -r session_code
python3 -m svmlab.session verify --team 209 --code "$session_code" --pool data/pool.txt --submission submission
```

Chỉ stage `TEAM.md` và `submission/`. Trước commit/push, kiểm tra danh sách file staged và xác nhận không chứa clip, thông tin cá nhân hay dữ liệu không được phép công khai.
