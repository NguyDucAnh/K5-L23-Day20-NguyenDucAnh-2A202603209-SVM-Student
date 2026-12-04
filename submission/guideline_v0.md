# Guideline v0 · Road v2.0 (Nhóm 209)

**Mã nhóm:** 209 · **Phiên:** `b89154a4` · **Ngày lab:** 2026-12-04 · **7 clip bắt buộc:** overlap `clip_086`; riêng `clip_052`, `clip_084`, `clip_174`, `clip_198`, `clip_224`, `clip_406`

> Chỉ gán phần tử đường; bỏ qua xe, người và các lớp ngoài phạm vi. Gán đủ **50 frame/clip** (10 s, 5 fps, Track mode) và giữ cố định **4 lớp** dưới đây cho cả hai vòng.

## 1. Phạm vi 4 lớp chốt và lý do lựa chọn

Dựa trên `submission/session.md` và `submission/clip_metadata.csv`, 4 lớp được chọn gồm **`lane`**, **`road_curb`**, **`traffic_light`**, **`traffic_sign`**:
- **Độ phủ metadata 7/7 (100%) clip bắt buộc:** `road_curb` (4/7 clip: `clip_174`, `clip_198`, `clip_224`, `clip_406`), `traffic_light` (2/7 clip: `clip_052`, `clip_084`), `traffic_sign` (2/7 clip: `clip_084`, `clip_174`), `lane` (1/7 clip: overlap `clip_086`).
- **Các lớp còn lại (`crosswalk`, `road_arrow`, `stop_line`, `drivable`, `road_text`):** xuất hiện **0/7** trong `main_elements` của 7 clip bắt buộc nên không đưa vào phạm vi để tập trung đồng thuận.
- **Phân bố ánh sáng:** 4/7 ban ngày (`clip_052`, `clip_174`, `clip_224`, `clip_406`), 2/7 ban đêm (`clip_086`, `clip_084`), 1/7 chạng vạng (`clip_198`).

| Lớp | Hình học | Thuộc tính hợp lệ (mutable **in đậm**) | Quy ước vẽ và gán thuộc tính |
|---|---|---|---|
| `lane` | Polyline | `position`: L1/R1/L2/R2/other; `style`: solid/dashed; `color`: white/yellow/other; `kind`: single/double | Vẽ theo tim vạch sơn, thêm điểm tại chỗ đổi hướng; không vẽ dọc mép xe, bóng đổ hay bó vỉa. Vạch đứt cùng đường dùng chung 1 track. Vạch đôi (`double`) vẽ 1 polyline ở giữa cặp vạch. |
| `road_curb` | Polyline | — | Vẽ đường tiếp giáp mặt đường với chân bó vỉa nhìn thấy; không lấy mép trên bó vỉa, lan can cầu hay ranh bóng tối. Không kéo xuyên xe/vùng mờ (áp dụng R-TRK-2 khi mất dấu). |
| `traffic_light` | Rectangle | **color**: red/yellow/green/off/unknown; `type`: vehicle/pedestrian/beacon | Khoanh sát vỏ cụm đầu đèn (bỏ cột và cần treo); không chỉ khoanh bóng sáng và không gộp các đầu đèn tách biệt. Ban đêm không nới hộp theo quầng sáng; đổi `color` theo R-LIGHT-1. |
| `traffic_sign` | Rectangle | `group`: prohibitory/mandatory/warning/information/supplementary/other | Khoanh sát mặt biển, bỏ cột; biển chính và biển phụ tách mặt thì dùng track riêng. Không đoán `group` khi mặt biển không đọc được; không mặc định mặt sau biển là `other`. |

*(Nguồn schema: `svmlab/taxonomy.py` — Road v2.0. `pedestrian` là loại đèn giao thông, không phải lớp người.)*

## 2. Năm quy tắc video (v0)

1. **[R-TRK-1] ID ổn định:** Giữ 1 track ID cho cùng phần tử qua các frame liên tiếp dù kích thước/vị trí đổi theo phối cảnh; không tráo ID sang phần tử khác (mục tiêu 0 lần tách/tráo sai).
2. **[R-TRK-2] Che khuất:** Bị che một phần vẫn giữ ID, không suy diễn hình học qua vùng bị che. Che hoàn toàn thì bật `outside`; chỉ phục hồi ID cũ khi có bằng chứng cùng phần tử (ca chưa chắc ghi log, không tự nối).
3. **[R-TRK-3] Kết thúc track:** Kết thúc hiện diện tại frame cuối còn quan sát được; bật `outside` tại frame đầu phần tử ra khỏi ảnh nếu frame đó thuộc clip (mục tiêu 0 frame thừa sau khi ra khỏi ảnh).
4. **[R-TRK-4] Bắt đầu track:** Chỉ tạo track mới từ frame đầu phần tử đủ rõ để xác định lớp và hình học; không kéo nhãn ngược về frame chưa có bằng chứng.
5. **[R-LIGHT-1] Thuộc tính theo thời gian:** Khi đèn đổi màu thật, giữ ID và đổi `traffic_light.color` tại frame đầu thấy màu mới (`unknown`: không rõ; `off`: đèn tắt). Không xóa thay đổi thật chỉ vì ngắn hơn 3 frame; chỉ `color` là mutable.

## 3. Gán thử 3 frame & kiểm soát thay đổi

| Rule ID | Ví dụ dương — đúng rule (`clip`, `frame`, `#track`) | Ví dụ âm — vi phạm rule (`clip`, `frame`, `#track`) |
|---|---|---|
| `R-TRK-1` | [điền sau gán thử 3 frame trên CVAT] | [điền sau gán thử 3 frame trên CVAT] |
| `R-TRK-2` | [điền sau gán thử 3 frame trên CVAT] | [điền sau gán thử 3 frame trên CVAT] |
| `R-TRK-3` | [điền sau gán thử 3 frame trên CVAT] | [điền sau gán thử 3 frame trên CVAT] |
| `R-TRK-4` | [điền sau gán thử 3 frame trên CVAT] | [điền sau gán thử 3 frame trên CVAT] |
| `R-LIGHT-1` | [điền sau gán thử 3 frame trên CVAT] | [điền sau gán thử 3 frame trên CVAT] |

- Sau khi gán thử 3 frame trên CVAT, ghi tối thiểu 3 ca thực tế đầu tiên vào `submission/edge_cases.csv` (kèm clip, frame, `#track_id`, Rule ID).
- Sau khi chốt v0, mọi đề xuất đổi quy tắc phải gửi qua `submission/cr_form.csv`; chỉ áp dụng CR **đã duyệt** vào `guideline_v1` và `submission/changelog.md`. Không tự bịa số liệu IAA/QC khi chưa chạy script trên export thật.
