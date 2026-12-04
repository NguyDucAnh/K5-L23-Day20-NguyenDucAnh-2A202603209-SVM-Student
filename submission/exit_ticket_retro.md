# Exit ticket và retro · Day 20

Nếu Coach thu trong repo, sao chép mẫu vào `submission/exit_ticket_retro.md`. Mỗi thành viên điền phần tự chấm dưới tên tài khoản GitHub của mình. Nhóm trả lời retro một lần. Nếu Coach phát form, dùng câu hỏi và nơi nộp do Coach cung cấp.

## Tự chấm (7 điểm)

### zenlylove (A)
1. Chỉ số đồng thuận nào thay đổi rõ nhất từ v0 sang v1? Ghi cả hai giá trị.
   - F1 micro cặp d↔hieu trên `clip_086` tăng từ **0,87 (v0) lên 1,00 (v1)**, mức tăng lớn nhất trong 3 cặp (anh↔hieu 0,89 → 1,00; anh↔d 0,98 → 1,00).
   - Riêng lớp `traffic_sign`, F1 anh↔hieu tăng từ **0,70 (TP 22, FN 19) lên 1,00**.
   - Kappa `lane.color` giữ 1,00 → 1,00; ID switch 0,00 → 0,00 / 100 track-frame.
2. Quy tắc hoặc ca biên nào khó xử lý nhất? Ghi Rule ID hoặc CR ID và một clip/frame minh họa.
   - **R-TRK-2 / CR-209-02**, `clip_086` f0, track `#0` (lane L1 vàng liền).
   - Vạch đi dưới xe máy phía trước, nên không rõ vẽ polyline liền qua vùng xe che (giữ track, bật `occluded`) hay phải cắt tại mép xe (vì không được suy diễn hình học qua vùng bị che).
   - Rule v0 không có ngưỡng đo được. Nhóm gửi CR-209-02 đề xuất: vẽ liền nếu thấy cả hai đầu và đoạn bị che ≤ 1/3 chiều dài. CR đang chờ duyệt.
3. Nhóm quyết định Release, Hold hay Rework? Dẫn cỡ mẫu và số liệu QC giải thích quyết định.
   - **⏸ Hold.**
   - Mẫu QC: 66 nhãn (≥ 60), phủ đủ 7/7 clip. Kết quả: 0 lỗi nặng; 0 lỗi chính (0,0% ≤ 5%); 3 lỗi nhẹ lệch hình học QCV-23 (QC-001, QC-036, QC-052).
   - Chưa Release vì còn 1 ca mơ hồ `ambiguous_pending=yes` (QC-055, `clip_086` f0 `#0`) phụ thuộc CR-209-02 chưa được duyệt.

### NguyDucAnh (B)
1. F1 micro thay đổi rõ nhất: ở v0, ba cặp có giá trị 0,87–0,98; sang v1, cả ba cặp đạt 1,00. Riêng cặp anh↔hieu tăng từ 0,89 lên 1,00.
2. Ca khó nhất với tôi là `EC-209-08`: `road_curb` #4 ở `clip_174` f11–f27 bị che hoàn toàn rồi xuất hiện lại. Khó ở chỗ phải quyết định duy trì cùng ID qua đoạn che hay tạo track mới. Ca này liên quan `R-TRK-2` và `CR-209-02`, hiện CR còn chờ duyệt.
3. Nhóm quyết định ⏸ Hold. Mẫu kiểm gồm 66 nhãn trên 7/7 clip; có 0 lỗi nặng và 0/66 lỗi chính (0,0%), cùng 3 lỗi nhẹ. Còn 1 ca mơ hồ đang chờ duyệt (`QC-055`, `CR-209-02`), nên chưa thể Release.

### HIEU2460 (C)
1. F1 traffic_sign giữa `anh` và `hieu` thay đổi rõ nhất, từ **0,70** ở v0 lên **1,00** ở v1. Nguyên nhân là hieu bổ sung track `#3` từ f0–f18 trên `clip_086`.
2. Ca khó nhất là `R-TRK-4` / `CR-209-01`: traffic_sign `#3` trên `clip_086`, f0–f18, chỉ khoảng 11×12 px nhưng vẫn đọc được viền đỏ nền xanh. Vòng v1 bổ sung track từ f0.
3. Nhóm quyết định **⏸ Hold**. Mẫu QC có **66 nhãn** trên **7/7 clip**, gồm **0 lỗi nặng**, **0/66 lỗi chính (0,0%)** và **3 lỗi nhẹ**. Nhóm vẫn còn **1 ca mơ hồ QC-055** chờ duyệt theo `CR-209-02`, nên chưa Release.

### Nappleee (D)
1. F1 micro của cặp d↔hieu trên `clip_086` thay đổi rõ nhất: từ **0,87** ở v0 lên **1,00** ở v1. Riêng lớp `lane`, F1 của cặp anh↔d tăng từ 0,97 lên 1,00 sau khi tôi kết thúc track R1 tại f35 thay vì kéo tới f40.
2. Ca khó nhất là `R-TRK-2`, `clip_086` f36–f40, track `#1` (lane R1 trắng đứt). Ở v0 tôi kéo R1 thêm 5 frame dù không còn thấy nét sơn, tức đã suy diễn hình học qua vùng không quan sát được. Lỗi này tạo FP 5 frame. Ở v1 tôi kết thúc track tại f35 (EC-209-03).
3. Nhóm quyết định **⏸ Hold**. Mẫu QC gồm **66 nhãn** trên **7/7 clip**: 0 lỗi nặng, 0/66 lỗi chính (0,0%), 3 lỗi nhẹ. Trong đó có QC-036 trên `clip_052` do tôi kiểm. Còn 1 ca mơ hồ (QC-055) chờ `CR-209-02` nên chưa Release.

### DoThiKimOanhB22DCCN606 (E)
1. Rõ nhất là F1 lớp `traffic_sign` của cặp anh↔hieu trên `clip_086`: từ **0,70** (TP 22, FN 19) ở v0 lên **1,00** ở v1. So với team-gold, cả 3 bản v1 đều đạt F1 1,00 và 0 ID switch.
2. Ca khó nhất khi phân xử team-gold và review pre-label là `R-TRK-2` / `CR-209-02`: `clip_086` f0, track `#0` (L1 vẽ liền qua xe máy che vạch). Ca này được ghi `ambiguous_pending=yes` ở QC-055. Ngoài ra, ở pre-label `clip_084`, YOLOE-26s-seg bỏ sót 2 đèn xanh ~15 px và biển tròn 3,7 m (accept 0%, delete 83%, missed 6).
3. Nhóm quyết định **⏸ Hold**. Phiếu QC tôi tổng hợp có **66 nhãn** (≥ 60) trên **7/7 clip**: 0 lỗi nặng, 0 lỗi chính (0,0% ≤ 5%), 3 lỗi nhẹ QCV-23. Có 1 ca mơ hồ chờ duyệt, nên theo quy tắc quyết định là Hold, chưa Release.

## Retro nhóm (3 điểm)

1. Bước nào trong quy trình nhóm muốn giữ lại? Vì sao?
   - Giữ bước **đo IAA v0 rồi triage bất đồng thành edge case trước khi sửa v1**.
   - Nhờ bước này nhóm tách được 4 ca loại A (lỗi gán, rule đã rõ) khỏi 4 ca loại B (rule mơ hồ, cần CR). Vòng 2 chỉ sửa đúng chỗ sai, F1 micro trên `clip_086` tăng từ 0,87–0,98 lên 1,00 mà không phải đổi rule.
2. Bước nào khiến nhóm mất thời gian hoặc bất đồng nhiều nhất? Nêu một tình huống cụ thể.
   - Bước **thống nhất ngưỡng "đủ rõ" của R-TRK-4**.
   - Tình huống: biển cấm đỗ `#3` trên `clip_086` f0–f18 chỉ khoảng 11×12 px. Bản `hieu` chờ tới f28 mới gán, nên F1 `traffic_sign` của cặp anh↔hieu chỉ còn 0,70 (FN 19). Nhóm phải mở lại từng frame để chốt và gửi CR-209-01.
3. Lần sau nhóm sẽ đổi việc gì và ai sẽ phụ trách?
   - Đưa **ngưỡng đo được** (kích thước px tối thiểu, tỷ lệ đoạn bị che của polyline) vào guideline v0 trước khi gán. Người phụ trách: A (zenlylove, guideline owner).
   - Xin XML pre-label từ Coach ngay đầu buổi để review `clip_084` không bị dồn cuối. Người phụ trách: E (DoThiKimOanhB22DCCN606).

