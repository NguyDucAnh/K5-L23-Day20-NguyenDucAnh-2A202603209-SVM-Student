# Hướng dẫn & Phân công công việc — Lab Day 20 Road/SVM (Nhóm 209)

> **Mã nhóm:** `209` · **Phiên:** `b89154a4` (pool 30 clip, `data/pool.txt`) · **7 clip bắt buộc:** overlap `clip_086` + riêng `clip_052`, `clip_084`, `clip_174`, `clip_198`, `clip_224`, `clip_406` (lấy từ [submission/session.md](submission/session.md)).

Tài liệu này gom đầy đủ quy tắc, tên tệp, thao tác CVAT, ma trận kiểm chéo QC và lệnh chạy từ đầu tới lúc nộp bài để 5 thành viên làm việc đồng bộ, không thiếu bước và không tự ý đổi quy trình.

---

## 1. Quy tắc bắt buộc & phạm vi lớp

1. **4 lớp cố định cho cả 2 vòng (đã chốt trong `submission/guideline_v0.pdf`):**
   - `lane` (polyline)
   - `road_curb` (polyline)
   - `traffic_light` (rectangle, thuộc tính `color` là mutable)
   - `traffic_sign` (rectangle)
   - **Tuyệt đối không gán** xe (`car`, `motorbike`, `truck`, `bus`) hoặc người (`pedestrian`, `cyclist`), và bỏ qua các lớp Road v2.0 ngoài 4 lớp đã chốt (`crosswalk`, `road_arrow`, `stop_line`, `drivable`, `road_text`).
2. **Đủ 50 frame/clip (10 s, 5 fps) ở Track mode:** dùng clip đã làm mờ của Coach; không dùng clip tự cắt từ YouTube để nộp chính thức.
3. **Độc lập ở Vòng 1:** B, C, D không trao đổi nhãn trên `clip_086` trước khi lưu XML vào `submission/cvat_export/v0/`.
4. **Đổi quy tắc phải qua CR:** không sửa guideline miệng (−5 điểm); chỉ áp dụng CR có trạng thái `đã duyệt` vào `guideline_v1` và `submission/changelog.md`.
5. **Số liệu thật 100%:** chỉ dùng số liệu do script tính từ XML/phiếu thật; mọi kết luận phải có số liệu đi kèm (−5 điểm mỗi kết luận thiếu số, tối đa −10).
6. **Không đưa dữ liệu nhạy cảm / bí mật lên GitHub public:** không commit/push video `.mp4`/`.mov`/`.avi`/`.mkv`, file `.zip`, ảnh có khuôn mặt/biển số rõ, `.env`, MSSV, email cá nhân hoặc **mã phiên thô**. Không thêm `*.xml` vào `.gitignore`.

---

## 2. Phân công 5 thành viên & chia 7 clip chính thức

| Vai & GitHub | Bí danh XML đề xuất | Vai vòng 1 → vòng 2 | Clip overlap | Clip riêng phụ trách | Trách nhiệm chính |
|---|---|---|---|---|---|
| **A — `zenlylove`** | `duong` | Nhóm trưởng / Guideline owner / Data lead → Kiểm chéo | — | `clip_198` (`dusk`, `road_curb`), `clip_224` (`day`, `road_curb`) | Chủ trì `guideline_v0`/`v1`, CR, `changelog.md`, `session.md`, `iaa_report.md`, `present.pdf`; gán `clip_198`, `clip_224`; kiểm chéo QC `clip_406` + `clip_086`. |
| **B — `NguyDucAnh`** | `anh` | Annotator 1 → Annotator vòng 2 | `clip_086` (`night`, `lane`) | `clip_084` (`night`, `traffic_light / traffic_sign`, 3 track gợi ý YOLOE-26s-seg) | Gán độc lập `clip_086` (v0/v1); hoàn thiện `clip_084` (sau khi E review pre-label Task 2); kiểm chéo QC `clip_198` + `clip_086`. |
| **C — `HIEU2460`** | `hieu` | Annotator 2 → Annotator vòng 2 | `clip_086` (`night`, `lane`) | `clip_052` (`day`, `traffic_light`, 1 track gợi ý YOLOE-26s-seg) | Gán độc lập `clip_086` (v0/v1); gán `clip_052`; kiểm chéo QC `clip_224` + `clip_086`. |
| **D — `[điền GitHub — D]`** | `d` | Annotator 3 → Annotator vòng 2 | `clip_086` (`night`, `lane`) | `clip_174` (`day`, `road_curb / traffic_sign`, 2 track gợi ý) | Gán độc lập `clip_086` (v0/v1); gán `clip_174`; kiểm chéo QC `clip_052` + `clip_086`. |
| **E — `[điền GitHub — E]`** | `e` | Pre-label reviewer → Gold adjudicator / QA | Phân xử `team-gold` | `clip_406` (`day`, `road_curb`) | Review pre-label `clip_084` (Task 2); tạo `209_clip_086_team-gold.xml` sau khi B, C, D nộp v1; gán `clip_406`; kiểm chéo QC `clip_084` + `clip_174`; tổng hợp `qc2_sheet.csv` và `gold_report.md`. |

- **Stretch (tùy chọn, không tính điểm):** `clip_164`, `clip_357`. Nếu làm thêm chỉ lưu riêng ngoài mẫu QC bắt buộc; không bỏ nhầm vào v1 nếu chưa hoàn chỉnh.
- **Lưu ý về review pre-label:** E review pre-label trên `clip_084` ở Task 2, nhưng **B** vẫn là người gán lượt cuối nộp `v1/` cho `clip_084`; ở Task 6, **A** kiểm chéo `clip_406` của E nên không ai tự duyệt nhãn mình tạo.

---

## 3. Danh mục tệp nộp & quy tắc đặt tên XML chống lỗi `verify`

### Quy tắc đặt tên XML bắt buộc (`svmlab/session.py` & `svmlab/gold_compare.py`)

- Định dạng tên file: **`209_<clip>_<bi-danh>.xml`** (ví dụ: `209_clip_086_anh.xml`, `209_clip_052_hieu.xml`).
- **Bí danh (`<bi-danh>`):** chỉ gồm chữ thường `a-z`, số `0-9` và dấu gạch ngang `-` (khớp `[a-z0-9][a-z0-9-]*`, không dùng dấu `_` trong phần bí danh).
- **Cùng một người phải dùng đúng 1 bí danh giống hệt nhau ở `v0/` và `v1/`.**
- **Cấm tuyệt đối trong `submission/`:**
  - Không để `.zip`, `.mp4`, `.mov`, `.avi`, `.mkv` trong `submission/`.
  - `submission/prelabel/`: **đúng 2 file XML** (`209_clip_084_model.xml` gốc và `209_clip_084_review.xml` đã sửa).
  - `submission/cvat_export/v0/`: **chỉ chứa 2–3 XML độc lập của overlap `clip_086`** (`209_clip_086_anh.xml`, `209_clip_086_hieu.xml`, `209_clip_086_d.xml`). Không đưa clip riêng vào `v0/`.
  - `submission/cvat_export/v1/`:
    - Đúng 2–3 XML độc lập của `clip_086` (cùng bí danh với `v0/`) + **đúng 1** `209_clip_086_team-gold.xml`.
    - **Mỗi clip riêng bắt buộc (`clip_052`, `clip_084`, `clip_174`, `clip_198`, `clip_224`, `clip_406`) chỉ được có ĐÚNG 1 XML cuối duy nhất** (ví dụ `209_clip_052_hieu.xml`, `209_clip_084_anh.xml`, `209_clip_174_d.xml`, `209_clip_198_duong.xml`, `209_clip_224_duong.xml`, `209_clip_406_e.xml`). Nếu để 2 XML trùng cùng 1 clip riêng, `gold_compare` sẽ báo lỗi.
  - Mọi file XML đều phải xuất đủ **50 frame** và chạy `svmlab.cvat_video scrub submission` để xóa metadata cá nhân trước khi nộp.

### Danh mục đầy đủ tệp trong `TEAM.md` và `submission/`

| Tệp | Người phụ trách | Trạng thái / Ghi chú |
|---|---|---|
| `TEAM.md` | A tổng hợp, cả nhóm điền | Điền đủ `Level học`, GitHub D/E và bí danh XML |
| `submission/session.md` | A (đã tạo) | Đã khớp nhóm `209`, phiên `b89154a4`, 30 clip `data/pool.txt` |
| `submission/clip_metadata.csv` | A (đã tạo) | 30 clip nguồn YouTube CC BY 3.0 & ghi chú làm mờ |
| `submission/guideline_v0.md`, `submission/guideline_v0.pdf` | A chủ trì, cả nhóm chốt | Đã có bản 1 trang A4; cập nhật bảng ví dụ 3 frame thật nếu kịp |
| `submission/guideline_v1.pdf`, `submission/changelog.md` | A | Chỉ cập nhật thay đổi từ CR **đã duyệt**; nếu chưa có CR duyệt, giữ nội dung v0 và giữ dòng `Chưa áp dụng thay đổi` |
| `submission/prelabel/` (`209_clip_084_model.xml`, `209_clip_084_review.xml`) & `submission/prelabel_report.md` | E | Sinh bằng `svmlab.prelabel_acceptance` |
| `submission/cvat_export/v0/` | B, C, D | 2–3 XML độc lập của `clip_086` |
| `submission/cvat_export/v1/` | B, C, D, A, E | 2–3 XML độc lập `clip_086` + 1 `team-gold` + 6 XML riêng (mỗi clip 1 file) |
| `submission/iaa_report.md` | A chạy, B/C/D/E phân tích | Chạy 2 vòng `iaa_video ... --v1 ...` + điền mục **Phân tích bất đồng** (tối đa 3 ca) |
| `submission/edge_cases.csv` | Cả nhóm ghi, A tổng hợp | Tối thiểu **5 ca** có `clip`, `frame`, `triage` (A/B/C), `rule_id`, `cr_id` |
| `submission/cr_form.csv` | A gửi & theo dõi | Tối thiểu **3 CR** (cần ≥ 1 CR `đã duyệt`), ghi rõ bằng chứng phản hồi |
| `submission/qc2_sheet.csv` | E tổ chức, cả nhóm kiểm | Tối thiểu **60 nhãn** (kế hoạch 66 nhãn) trên đủ 7/7 clip bắt buộc |
| `submission/gold_report.md` | E | Sinh bằng `svmlab.gold_compare --gold ... --qc ...` |
| `submission/decision.md` | E + A | Memo 5 dòng, khớp số liệu & kết luận với `gold_report.md` |
| `submission/present.pdf` | Cả nhóm (A ghép) | Đủ 5 slide có số liệu cụ thể |
| `submission/exit_ticket_retro.md` | Cả nhóm | Điền 3 câu tự chấm theo từng GitHub + 3 câu retro chung (hoặc form Coach) |

---

## 4. Quy trình từng bước từ đầu đến cuối

### Bước 0 — Chuẩn bị máy & xác nhận clip trên máy từng thành viên

1. **Đặt Git email cục bộ (tránh lộ email cá nhân khi commit/push lên fork public):**

   ```bash
   git config --local user.name "TEN-TAI-KHOAN-GITHUB"
   git config --local user.email "DIA-CHI-NOREPLY-GITHUB"
   ```

2. **Kéo code mới nhất và kiểm tra môi trường:**

   **Windows (PowerShell)**
   ```powershell
   git pull origin main
   py check_setup.py
   py scripts\selftest.py
   ```

   **macOS / Linux**
   ```bash
   git pull origin main
   python3 check_setup.py
   python3 scripts/selftest.py
   ```

3. **Chép 30 clip đã làm mờ của Coach vào `data/clips/`** (giữ nguyên tên file, không commit `data/clips/`). Chạy đối chiếu với `data/pool.txt` đã có sẵn trong repo:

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

---

### Task 1 — Chốt Guideline v0 (20 phút · A chủ trì, cả nhóm góp ý)

- Sử dụng [submission/guideline_v0.md](submission/guideline_v0.md) và [submission/guideline_v0.pdf](submission/guideline_v0.pdf) (đã chốt 4 lớp `lane`, `road_curb`, `traffic_light`, `traffic_sign` phủ 7/7 clip bắt buộc).
- Cả nhóm mở clip trên CVAT gán thử **3 frame**, bổ sung ví dụ dương/âm thật (`clip`, `frame`, `#track_id`) vào bảng bằng chứng (nếu cập nhật thì xuất lại `guideline_v0.pdf` giữ đúng 1 trang) và ghi ít nhất **3 ca đầu** vào `submission/edge_cases.csv`.

---

### Task 2 — Review Pre-label trên `clip_084` (20 phút · E chủ trì, A lưu hồ sơ)

1. E lấy XML pre-label Coach cấp cho `clip_084` (lưu bản gốc thành `submission/prelabel/209_clip_084_model.xml`).
2. Tạo task CVAT cho `clip_084`, chọn **Actions → Upload annotations → CVAT for video 1.1** để nạp `209_clip_084_model.xml`.
3. Mở danh sách track theo thứ tự ID và review **tối đa 10 track đầu** (giữ nguyên = accept, sửa = edit, xóa = delete, thêm đối tượng bị sót = missed). Giữ nguyên các track chưa review.
4. Export bản đã sửa (CVAT for video 1.1, tắt Save images), đổi tên thành `submission/prelabel/209_clip_084_review.xml`.
5. Lấy danh sách ID đã review từ **XML gốc `209_clip_084_model.xml`** (không lấy số thẻ trên giao diện CVAT) rồi chạy:

   **Windows (PowerShell)**
   ```powershell
   py -m svmlab.prelabel_acceptance --prelabel submission/prelabel/209_clip_084_model.xml --corrected submission/prelabel/209_clip_084_review.xml --model "Nguồn Coach cấp" --reviewed-ids "0,1,2" --out submission/prelabel_report.md
   ```

   **macOS / Linux**
   ```bash
   python3 -m svmlab.prelabel_acceptance --prelabel submission/prelabel/209_clip_084_model.xml --corrected submission/prelabel/209_clip_084_review.xml --model "Nguồn Coach cấp" --reviewed-ids "0,1,2" --out submission/prelabel_report.md
   ```

   *(Nếu đã review toàn bộ track, bỏ `--reviewed-ids`.)* Mở `submission/prelabel_report.md`, ghi thêm tối đa **3 ví dụ missed** (kèm clip, frame) giải thích nguyên nhân.

---

### Task 3 — Gán Vòng 1 trên CVAT (35 phút)

#### Hướng dẫn thao tác CVAT chuẩn cho cả 5 thành viên

1. **Tạo Project & nhập nhãn:** vào **Project → Labels → Raw**, dán toàn bộ nội dung [cvat/labels.json](cvat/labels.json) rồi lưu.
2. **Bật hiển thị thuộc tính:** bấm `F2` (Settings) → **Workspace** → bật **Always show object details**, tích **Label** và **Attributes** để thấy rõ màu đèn (`red/yellow/green/off/unknown`).
3. **Tạo Task:**
   - Đặt tên task đúng mã clip (ví dụ `clip_086`, hoặc `209_clip_086_anh`).
   - Upload đúng video 50 frame đã làm mờ từ Coach.
   - B, C, D mỗi người tạo **1 task độc lập** trên `clip_086` (**không trao đổi** nhãn trước khi lưu v0).
4. **Gán nhãn đúng quy tắc:**
   - Dùng **Track mode** để 1 đối tượng giữ xuyên suốt 1 track ID qua các frame.
   - Gán đủ **50 frame** (từ frame 0 đến frame 49).
   - Khi đối tượng bị che hoàn toàn hoặc ra khỏi khung hình, bật `outside` theo `R-TRK-2` / `R-TRK-3`.
   - Khi `traffic_light` đổi màu thật, giữ nguyên track ID và chỉ đổi thuộc tính `color` tại frame đầu thấy màu mới (`R-LIGHT-1`).
5. **Export Vòng 1 (`v0`) cho `clip_086`:**
   - Chọn **Actions → Export task dataset**, định dạng **CVAT for video 1.1**, tắt **Save images**.
   - Giải nén file ZIP tải về, lấy `annotations.xml` đổi tên thành `209_clip_086_<bi-danh>.xml` đặt vào `submission/cvat_export/v0/`.
   - Chạy `check_tracks` trước khi gửi lên repo để tự sửa các lỗi ID/flicker/nhảy khung hình:

     ```bash
     python3 -m svmlab.check_tracks submission/cvat_export/v0/209_clip_086_<bi-danh>.xml
     ```
   - Song song đó, từng thành viên tiếp tục gán clip riêng của mình (`A: clip_198, clip_224`; `B: clip_084`; `C: clip_052`; `D: clip_174`; `E: clip_406`) để chuẩn bị xuất ở `v1/`.

---

### Task 4 — Đo IAA Vòng 1 (`v0`) & Soi bất đồng (20 phút · A chạy, B/C/D/E phân tích)

1. A chạy `iaa_video` trên 2–3 bản v0 của `clip_086`:

   ```bash
   python3 -m svmlab.iaa_video submission/cvat_export/v0/209_clip_086_anh.xml submission/cvat_export/v0/209_clip_086_hieu.xml submission/cvat_export/v0/209_clip_086_d.xml --out out/iaa_v0.md
   ```

2. **Bảng ngưỡng đọc chỉ số:**

   | Chỉ số | Ngưỡng đánh giá |
   |---|---|
   | F1 theo lớp | Box/polygon khớp ở IoU ≥ 0,5 (Hungarian); polyline khớp ở độ lệch ≤ 20 px |
   | Độ lệch polyline | ≤ 5 px là đạt (Day 11) |
   | Cohen's kappa | ≥ 0,8 tốt · < 0,6 quy tắc cần sửa |
   | Krippendorff α (CI 95%) | ≥ 0,800 tin dùng · 0,667–0,800 chỉ thăm dò · < 0,667 không dùng |
   | ID switch | Tách track = 1, tráo track = 2 (chuẩn hóa theo `/100 track-frame`) |
   | Flicker | Đổi thuộc tính không thật (nhấp nháy 1 frame = 2 lần đổi) |

3. B, C, D, E mở lại cùng frame trên CVAT, chọn tối đa **3 ca bất đồng** (ví dụ `#3 traffic_sign f15`), ghi rõ ai gán gì và khác biệt cụ thể.

---

### Task 5 — Triage ca khó, gửi CR & chốt Guideline v1 (20 phút · A chủ trì)

1. Ghi ít nhất **5 ca khó** vào `submission/edge_cases.csv` (có `ec_id, clip, frame, description, choices, triage, rule_id, cr_id, status`), phân loại:
   - **A:** 1 người gán sai, rule đã rõ (không gửi CR sửa rule).
   - **B:** rule mơ hồ, hiểu khác nhau → đề xuất CR sửa câu chữ.
   - **C:** frame quá khó, không gán cũng hợp lý → cân nhắc CR quy tắc “không gán”.
2. Đầu Task 5, A gửi ít nhất **3 đề xuất (CR)** theo kênh/form Coach quy định (phấn đấu ≥ 1 CR được duyệt theo Rubric), đồng thời lưu đầy đủ vào `submission/cr_form.csv` với các cột: `cr_id, team, proposer, evidence, rule_id, current_rule, problem, proposed_rule, impact, status, coach_note`.
3. Trước Vòng 2, A cập nhật trạng thái thực tế (`đã duyệt`, `chờ duyệt`, `từ chối`) + bằng chứng người duyệt/kênh phản hồi:
   - **Chỉ áp dụng CR có trạng thái `đã duyệt`** vào `submission/changelog.md` và xuất `submission/guideline_v1.pdf`.
   - Nếu CR còn `chờ duyệt`, giữ nguyên quy tắc v0 tương ứng (nếu chưa có CR nào duyệt, giữ nội dung v0 cho `guideline_v1.pdf` và giữ dòng `Chưa áp dụng thay đổi` trong `submission/changelog.md`).

---

### Task 6 — Vòng 2 (`v1`), Team-gold & Ma trận QC chéo 66 nhãn (25 phút)

1. **Xuất XML Vòng 2 (`v1`):**
   - B, C, D chỉnh sửa `clip_086` theo các CR đã duyệt, **giữ nguyên bí danh như v0**, export vào `submission/cvat_export/v1/209_clip_086_<bi-danh>.xml` **trước khi E phân xử**.
   - A, B, C, D, E xuất đủ **6 clip riêng** (mỗi clip **đúng 1 file XML duy nhất**) vào `submission/cvat_export/v1/`:
     `209_clip_198_duong.xml`, `209_clip_224_duong.xml`, `209_clip_084_anh.xml`, `209_clip_052_hieu.xml`, `209_clip_174_d.xml`, `209_clip_406_e.xml`.
   - Mọi người chạy `check_tracks` cho từng file XML v1 của mình và xử lý hết cảnh báo thật trong CVAT trước khi chuyển sang QA.

2. **Tạo `team-gold` trên `clip_086` (E phụ trách):**
   - Sau khi đủ XML v1 độc lập của B, C, D, E tạo **1 task CVAT mới** cho `clip_086` (đủ 50 frame).
   - Chọn **Actions → Upload annotations → CVAT for video 1.1**, nạp 1 XML v1 làm nền.
   - Đối chiếu các bản v1 của B, C, D ở từng frame theo guideline v1 để phân xử; ghi các bất đồng quan trọng vào `submission/edge_cases.csv` (kèm clip, frame, Rule ID, lý do chọn).
   - Export thành `submission/cvat_export/v1/209_clip_086_team-gold.xml`.

3. **Ma trận kiểm chéo QC (tổng 66 nhãn ≥ 60, phủ 7/7 clip, không ai tự kiểm clip mình):**

   | Người kiểm | Clip riêng được kiểm chéo (từ bản v1) | Mẫu trên `clip_086` (`team-gold`) | Tổng nhãn kiểm |
   |---|---|---|---:|
   | **A (`zenlylove`)** | 9 nhãn trên `clip_406` (của E) | 3 nhãn | 12 |
   | **B (`NguyDucAnh`)** | 9 nhãn trên `clip_198` (của A) | 3 nhãn | 12 |
   | **C (`HIEU2460`)** | 9 nhãn trên `clip_224` (của A) | 3 nhãn | 12 |
   | **D** | 9 nhãn trên `clip_052` (của C) | 3 nhãn | 12 |
   | **E** | 9 nhãn trên `clip_084` (của B) + 9 nhãn trên `clip_174` (của D) | — | 18 |
   | **Tổng cả nhóm** | **54 nhãn trên 6 clip riêng** | **12 nhãn trên overlap** | **66 nhãn** |

   - Chia đều mẫu ở các đoạn **đầu, giữa, cuối** của mỗi clip (ví dụ frame 0–15, 16–33, 34–49). Nếu clip nào ít nhãn hơn, lấy hết số hiện có và bù từ clip bắt buộc khác (mỗi clip có nhãn phải có ít nhất 1 nhãn được kiểm).
   - **Cách điền `submission/qc2_sheet.csv`:**
     - Khóa định danh mỗi nhãn là bộ **`clip, frame, track_id`** (dùng **ID track trong file XML v1**, không dùng số thứ tự giao diện nếu khác nhau).
     - Nhãn **đạt**: để trống `qc_code`, `severity`, `rule_id`.
     - Nhãn **có lỗi**: điền đủ `qc_code`, `severity`, `rule_id` (`QCV-21`, `QCV-22`, `QCV-24` → mức `chính`; `QCV-23` → mức `nhẹ`; dùng `QC1-01..12` hoặc `QC2-13..20` theo bảng Day 11 nếu áp dụng). Nếu 1 nhãn có nhiều lỗi, dùng chung `label_id` và bộ `(clip, frame, track_id)` trên từng dòng lỗi.
     - `ambiguous_pending`: ghi `yes` nếu nhãn đang kiểm còn bất đồng vì quy tắc đang `chờ duyệt`; còn lại ghi `no` hoặc để trống.

4. **Quy tắc quyết định cuối (áp đúng thứ tự trong `decision.md`):**
   1. Có ≥ 1 lỗi nặng hợp lệ → **`↻ Rework`**
   2. Phiếu QC sai định dạng/thiếu thông tin/ngoài phạm vi → sửa phiếu và chạy lại
   3. Mẫu < 60 nhãn hoặc thiếu clip bắt buộc có nhãn → kiểm thêm
   4. Lỗi chính > 5% số nhãn đã kiểm → **`↻ Rework`**
   5. Còn nhãn QC `ambiguous_pending=yes` → **`⏸ Hold`**
   6. Không vướng các điều kiện trên → **`✓ Release`**
   - Dòng `Quyết định:` trong `submission/decision.md` ghi **đúng một** kết luận kèm biểu tượng + chữ (`✓ Release`, `⏸ Hold` hoặc `↻ Rework`) khớp `submission/gold_report.md`.

---

### Task 7 — Sinh báo cáo cuối, Slide, Exit ticket, Verify & Nộp LMS

1. **Chạy trọn bộ lệnh kiểm tra & xuất báo cáo cuối (thay bí danh `anh`, `hieu`, `d` bằng bí danh thật trong `v0/` và `v1/`):**

   **Windows (PowerShell)**
   ```powershell
   py scripts\selftest.py
   py -m svmlab.cvat_video scrub submission
   py -m svmlab.iaa_video submission/cvat_export/v0/209_clip_086_anh.xml submission/cvat_export/v0/209_clip_086_hieu.xml submission/cvat_export/v0/209_clip_086_d.xml --v1 submission/cvat_export/v1/209_clip_086_anh.xml submission/cvat_export/v1/209_clip_086_hieu.xml submission/cvat_export/v1/209_clip_086_d.xml --out submission/iaa_report.md
   py -m svmlab.gold_compare --gold submission/cvat_export/v1/209_clip_086_team-gold.xml submission/cvat_export/v1/209_clip_086_anh.xml submission/cvat_export/v1/209_clip_086_hieu.xml submission/cvat_export/v1/209_clip_086_d.xml --qc submission/qc2_sheet.csv --qc-exports submission/cvat_export/v1 --team 209 --session-report submission/session.md --out submission/gold_report.md
   ```

   **macOS / Linux**
   ```bash
   python3 scripts/selftest.py
   python3 -m svmlab.cvat_video scrub submission
   python3 -m svmlab.iaa_video submission/cvat_export/v0/209_clip_086_anh.xml submission/cvat_export/v0/209_clip_086_hieu.xml submission/cvat_export/v0/209_clip_086_d.xml --v1 submission/cvat_export/v1/209_clip_086_anh.xml submission/cvat_export/v1/209_clip_086_hieu.xml submission/cvat_export/v1/209_clip_086_d.xml --out submission/iaa_report.md
   python3 -m svmlab.gold_compare --gold submission/cvat_export/v1/209_clip_086_team-gold.xml submission/cvat_export/v1/209_clip_086_anh.xml submission/cvat_export/v1/209_clip_086_hieu.xml submission/cvat_export/v1/209_clip_086_d.xml --qc submission/qc2_sheet.csv --qc-exports submission/cvat_export/v1 --team 209 --session-report submission/session.md --out submission/gold_report.md
   ```

   - Mở `submission/iaa_report.md`, điền tối đa **3 bất đồng** vào mục **Phân tích bất đồng**.
   - Mở `submission/gold_report.md`, cập nhật toàn bộ số liệu thật & kết luận vào `submission/decision.md`.

2. **Chuẩn bị 5 slide `submission/present.pdf` (4 phút trình bày + 1 phút hỏi đáp):**
   - **Slide 1 (E):** Tổng quan 7 clip & kết quả pre-label `clip_084` (accept/edit/delete/missed + ví dụ).
   - **Slide 2 (A):** Quy trình 7 bước, 4 lớp chốt, phân vai & kiểm soát thay đổi.
   - **Slide 3 (B):** Đồng thuận `v0 → v1` trên `clip_086` (F1, lệch polyline, kappa, α/CI, ID switch, flicker) + F1/kappa từng người so với `team-gold`.
   - **Slide 4 (C & D):** 2 ca khó nổi bật (clip, frame, `#track_id`, triage) + form CR và trạng thái duyệt từ Coach.
   - **Slide 5 (A & E):** Số liệu QC 66 nhãn, quyết định cuối (`✓ Release` / `⏸ Hold` / `↻ Rework`) + 1 bài học rút ra.

3. **Hoàn thành Exit ticket & Retro:**
   - Mỗi thành viên điền 3 câu tự chấm dưới đúng mục tên GitHub của mình trong `submission/exit_ticket_retro.md` (hoặc trên form nếu Coach thu qua form), nhóm thống nhất 3 câu retro.

4. **Kiểm hồ sơ hoàn chỉnh trước khi đẩy bài cuối:**

   **Windows (PowerShell)**
   ```powershell
   $sessionCode = Read-Host 'Mã phiên'
   py -m svmlab.session verify --team 209 --code $sessionCode --pool data/pool.txt --submission submission
   ```

   **macOS / Linux**
   ```bash
   printf 'Mã phiên: '
   read -r session_code
   python3 -m svmlab.session verify --team 209 --code "$session_code" --pool data/pool.txt --submission submission
   ```
   *(Nếu Coach thu exit ticket qua form ngoài, thêm `--exit-ticket-in-form`.)*

5. **Đẩy bài sạch & nộp LMS (trước 23:59 ICT cùng ngày):**
   - Chỉ stage `TEAM.md` và `submission/` (`git add -- TEAM.md submission/`), kiểm tra `git diff --cached --name-only` xác nhận không có video/ảnh nhạy cảm/`.env`/mã phiên thô.
   - Mở fork public trên trình duyệt ẩn danh kiểm tra hiển thị đầy đủ `TEAM.md` và `submission/` trên nhánh `main`.
   - **Cả 5 thành viên** đăng nhập LMS bằng tài khoản cá nhân và dán **cùng link fork public của nhóm** trước hạn.
