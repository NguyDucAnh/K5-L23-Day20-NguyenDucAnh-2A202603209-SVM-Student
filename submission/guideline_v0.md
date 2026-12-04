# Guideline v0 · Road v2.0

**Mã Coach cấp:** 209 · **Ngày lab:** 2026-12-04 · **Clip:** Overlap clip_086; Riêng: clip_052, clip_084, clip_174, clip_198, clip_224, clip_406 (theo submission/session.md)

> Bản nháp dựa trên `data/clip_metadata.csv` và `svmlab/taxonomy.py`; chưa quan sát video. Quy ước hình học bên dưới cần người làm bài xác nhận khi gán thử. Bản nộp v0 tối đa 1 trang: chỉ giữ 4–5 lớp đã chốt.

## 1. Phạm vi và hướng dẫn từng phần tử

Chỉ gán phần tử đường; bỏ qua xe, người và lớp ngoài phạm vi. Gán đủ 50 frame/clip (10 s, 5 fps), dùng cùng 4–5 lớp đã chốt cho cả 2 vòng. **Lớp được chọn sau khi đối chiếu session.md: [điền 4–5 lớp].** Metadata của pool không thay thế danh sách clip được phân.

Metadata có 30 clip: 21 ban ngày, 7 ban đêm, 2 chạng vạng; 6 loại phần tử chính. Số bên dưới là số clip có tên lớp trong `main_elements`, không phải số đối tượng đã kiểm hoặc kết quả gán nhãn.
Riêng 7 clip bắt buộc của Nhóm 209 có `main_elements` trong `submission/clip_metadata.csv`: `lane` (1 clip: `clip_086`), `road_curb` (4 clip: `clip_174, clip_198, clip_224, clip_406`), `traffic_light` (2 clip: `clip_052, clip_084`), `traffic_sign` (2 clip: `clip_084, clip_174`).

| Lớp | Hình học | Thuộc tính và giá trị hợp lệ | Căn cứ lựa chọn từ metadata |
|---|---|---|---|
| lane | Polyline | position: L1/R1/L2/R2/other; style: solid/dashed; color: white/yellow/other; kind: single/double | 1 clip: clip_086, ban đêm; kiểm vạch làn và màu dưới ánh sáng yếu |
| road_curb | Polyline | Không có | 11 clip, ví dụ clip_126 (chạng vạng), clip_152 (đêm); kiểm biên bó vỉa |
| crosswalk | Polygon | Không có | 1 clip: clip_233, ban ngày; kiểm vùng vạch qua đường |
| road_arrow | Polygon | direction: straight/left/right/straight_left/straight_right/u_turn/other | 2 clip: clip_011, clip_357; kiểm hướng mũi tên trên mặt đường |
| traffic_light | Rectangle | color: red/yellow/green/off/unknown; type: vehicle/pedestrian/beacon | 10 clip, ví dụ clip_023, clip_002; kiểm màu đèn ngày/đêm |
| traffic_sign | Rectangle | group: prohibitory/mandatory/warning/information/supplementary/other | 11 clip, ví dụ clip_083, clip_084; kiểm phân nhóm biển ngày/đêm |

Nguồn schema: `svmlab/taxonomy.py` (Road v2.0). `pedestrian` ở đây là loại đèn, không phải lớp người.

**Quy ước hình học đề xuất cho 6 phần tử:**

- **lane:** vẽ polyline theo tim vạch sơn, thêm điểm tại chỗ đổi hướng; không vẽ dọc mép xe, bóng đổ hoặc bó vỉa. Vạch đứt thuộc cùng đường vạch dùng cùng track; không tạo track mới cho từng nét sơn. Với `double`, đề xuất 1 polyline ở giữa cặp vạch và `kind=double`. Chốt cách hiểu L1/R1/L2/R2 theo làn xe camera trước khi gán; ca chuyển làn hoặc đổi loại vạch cần ghi log vì các thuộc tính lane là immutable.
- **road_curb:** vẽ polyline theo đường tiếp giáp mặt đường với chân bó vỉa nhìn thấy; không lấy mép trên bó vỉa, lan can cầu hoặc ranh bóng tối làm đường chuẩn. Không kéo đường xuyên xe hay vùng làm mờ; trường hợp mất dấu biên áp dụng R-TRK-2. Đối chiếu quy ước này ở clip_126 và clip_152 nếu được phân.
- **crosswalk:** đề xuất 1 polygon bao vùng của cùng một cụm vạch qua đường, gồm khoảng trống giữa các sọc; không tạo 1 polygon riêng cho mỗi sọc. Bám các đầu mút và biên ngoài quan sát được; không gộp vạch dừng hoặc mũi tên vào vùng. Clip tham chiếu metadata: clip_233.
- **road_arrow:** vẽ polygon ôm đường bao phần sơn mũi tên trên mặt đường, theo phối cảnh; không bao cả làn xe. Gán hướng theo hình mũi tên: thẳng, trái, phải, thẳng-trái, thẳng-phải, quay đầu hoặc other. `other` dùng cho hướng xác định được nhưng ngoài danh sách; không dùng để che việc chưa đọc được hướng. Không gán mũi tên trên biển báo vào lớp này. Clip tham chiếu: clip_011, clip_357.
- **traffic_light:** đề xuất 1 rectangle sát cụm đầu đèn, bao vỏ cụm đèn nhưng bỏ cột và cần treo; không chỉ khoanh bóng đang sáng và không gộp các đầu đèn riêng biệt. Gán `type` theo đối tượng điều khiển; cập nhật `color` theo R-LIGHT-1. Với clip đêm (ví dụ clip_002), không nới hộp theo quầng sáng; không suy màu từ hướng xe đang chạy.
- **traffic_sign:** đề xuất 1 rectangle sát mặt biển, không bao cột; các biển chính/phụ có mặt biển tách biệt dùng track riêng. Chọn group theo nội dung nhận diện được: cấm, bắt buộc, cảnh báo, thông tin, phụ hoặc khác. Không đoán nhóm chỉ từ màu/hình khi mặt biển không đọc được; không coi mặt sau biển là `other` mặc định. Ca không rõ nhóm ghi log. Clip tham chiếu: clip_083, clip_084.

Các clip trên chỉ là tham chiếu metadata, chưa phải ví dụ đúng/sai đã quan sát. Không lấy số “track gợi ý” trong metadata làm số nhãn đúng; review pre-label trên video trước khi sử dụng.

## 2. Năm quy tắc video — phiên bản v0 đề xuất

1. **[R-TRK-1] ID ổn định.** Khi nhận diện được cùng phần tử qua các frame, giữ 1 track ID dù kích thước hoặc vị trí thay đổi theo phối cảnh; không gán ID đó cho phần tử khác. Kiểm từng cặp frame liên tiếp: mục tiêu 0 lần tách/tráo ID sai.
2. **[R-TRK-2] Che khuất.** Khi bị che một phần, giữ ID nếu còn xác định được cùng phần tử; không suy diễn hình học qua vùng không quan sát được. Khi bị che hoàn toàn, đánh dấu `outside`; chỉ phục hồi ID cũ khi có bằng chứng nhận diện cùng phần tử. Ca không chắc ghi vào edge-case log, không tự nối track.
3. **[R-TRK-3] Kết thúc track.** Khi phần tử ra khỏi ảnh, kết thúc phần hiện diện tại frame cuối còn quan sát được; đặt `outside` tại frame đầu không còn hiện diện nếu frame đó thuộc clip. Mục tiêu 0 frame có nhãn hiện diện sau khi phần tử đã ra khỏi ảnh.
4. **[R-TRK-4] Bắt đầu track.** Khi phần tử mới đủ rõ để xác định lớp và hình học, tạo track từ frame đầu đáp ứng điều kiện; không kéo nhãn ngược vào frame chưa có bằng chứng. Dùng 1 ID mới cho mỗi phần tử mới; trường hợp tái xuất hiện áp dụng R-TRK-2.
5. **[R-LIGHT-1] Thuộc tính theo thời gian.** Khi đèn đổi màu thật, giữ ID và đổi `traffic_light.color` tại frame đầu thấy màu mới. `unknown`: không xác định được màu; `off`: quan sát được đèn tắt. Kiểm tối đa 3 frame quanh điểm đổi, không xóa thay đổi thật chỉ vì kéo dài dưới 3 frame. Chỉ màu đèn là mutable; các thuộc tính khác trong bảng không đổi trong cùng track.

**Nguồn đối chiếu:** README mục “Nhãn CVAT”, “Đọc chỉ số”; `svmlab/taxonomy.py` mục LABELS. Đây là nguồn schema và phép đo; cách xử lý che khuất/lifecycle ở trên là quy ước v0 đề xuất cần người làm bài thống nhất.

**Bằng chứng thực tế cho từng rule** (clip + frame; không dùng ví dụ giả):

| Rule ID | Ví dụ dương — đúng rule | Ví dụ âm — vi phạm rule |
|---|---|---|
| R-TRK-1 | [điền] | [điền] |
| R-TRK-2 | [điền] | [điền] |
| R-TRK-3 | [điền] | [điền] |
| R-TRK-4 | [điền] | [điền] |
| R-LIGHT-1 | [điền] | [điền] |

## 3. Ca chưa rõ và kiểm soát thay đổi

Gán thử 3 frame; ghi ít nhất 3 ca thực tế vào `edge_cases.csv`. Câu hỏi cần kiểm tra: cách nối ID sau che khuất; ranh giới hình học khi bị che; phân biệt đèn tắt với màu không rõ. Đây là câu hỏi dự kiến, chưa phải ca đã quan sát.

Mỗi ca ghi clip/frame, track ID trong XML, Rule ID và bằng chứng. Sau khi chốt v0, chỉ đổi rule bằng CR đã duyệt; giữ Rule ID đồng nhất trong edge case, CR, changelog và QC. Lưu riêng v0/v1; không ghi số liệu IAA hoặc QC khi chưa đo từ export thật.
