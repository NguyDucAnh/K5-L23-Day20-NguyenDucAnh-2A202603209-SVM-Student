# Exit ticket và retro · Day 20

Nếu Coach thu trong repo, sao chép mẫu vào `submission/exit_ticket_retro.md`. Mỗi thành viên điền phần tự chấm dưới tên tài khoản GitHub của mình. Nhóm trả lời retro một lần. Nếu Coach phát form, dùng câu hỏi và nơi nộp do Coach cung cấp.

## Tự chấm (7 điểm)

### zenlylove (A)
1. Chỉ số đồng thuận nào thay đổi rõ nhất từ v0 sang v1? Ghi cả hai giá trị.
2. Quy tắc hoặc ca biên nào khó xử lý nhất? Ghi Rule ID hoặc CR ID và một clip/frame minh họa.
3. Nhóm quyết định Release, Hold hay Rework? Dẫn cỡ mẫu và số liệu QC giải thích quyết định.

### NguyDucAnh (B)
1. F1 micro thay đổi rõ nhất: ở v0, ba cặp có giá trị 0,87–0,98; sang v1, cả ba cặp đạt 1,00. Riêng cặp anh↔hieu tăng từ 0,89 lên 1,00.
2. Ca khó nhất với tôi là `EC-209-08`: `road_curb` #4 ở `clip_174` f11–f27 bị che hoàn toàn rồi xuất hiện lại. Khó ở chỗ phải quyết định duy trì cùng ID qua đoạn che hay tạo track mới. Ca này liên quan `R-TRK-2` và `CR-209-02`, hiện CR còn chờ duyệt.
3. Nhóm quyết định ⏸ Hold. Mẫu kiểm gồm 66 nhãn trên 7/7 clip; có 0 lỗi nặng và 0/66 lỗi chính (0,0%), cùng 3 lỗi nhẹ. Còn 1 ca mơ hồ đang chờ duyệt (`QC-055`, `CR-209-02`), nên chưa thể Release.

### HIEU2460 (C)
1. F1 traffic_sign giữa `anh` và `hieu` thay đổi rõ nhất, từ **0,70** ở v0 lên **1,00** ở v1. Nguyên nhân là hieu bổ sung track `#3` từ f0–f18 trên `clip_086`.
2. Ca khó nhất là `R-TRK-4` / `CR-209-01`: traffic_sign `#3` trên `clip_086`, f0–f18, chỉ khoảng 11×12 px nhưng vẫn đọc được viền đỏ nền xanh. Vòng v1 bổ sung track từ f0.
3. Nhóm quyết định **⏸ Hold**. Mẫu QC có **66 nhãn** trên **7/7 clip**, gồm **0 lỗi nặng**, **0/66 lỗi chính (0,0%)** và **3 lỗi nhẹ**. Nhóm vẫn còn **1 ca mơ hồ QC-055** chờ duyệt theo `CR-209-02`, nên chưa Release.

### Nappleee (D)
1. Chỉ số đồng thuận nào thay đổi rõ nhất từ v0 sang v1? Ghi cả hai giá trị.
2. Quy tắc hoặc ca biên nào khó xử lý nhất? Ghi Rule ID hoặc CR ID và một clip/frame minh họa.
3. Nhóm quyết định Release, Hold hay Rework? Dẫn cỡ mẫu và số liệu QC giải thích quyết định.

### DoThiKimOanhB22DCCN606 (E)
1. Chỉ số đồng thuận nào thay đổi rõ nhất từ v0 sang v1? Ghi cả hai giá trị.
2. Quy tắc hoặc ca biên nào khó xử lý nhất? Ghi Rule ID hoặc CR ID và một clip/frame minh họa.
3. Nhóm quyết định Release, Hold hay Rework? Dẫn cỡ mẫu và số liệu QC giải thích quyết định.

## Retro nhóm (3 điểm)

1. Bước nào trong quy trình nhóm muốn giữ lại? Vì sao?
2. Bước nào khiến nhóm mất thời gian hoặc bất đồng nhiều nhất? Nêu một tình huống cụ thể.
3. Lần sau nhóm sẽ đổi việc gì và ai sẽ phụ trách?
