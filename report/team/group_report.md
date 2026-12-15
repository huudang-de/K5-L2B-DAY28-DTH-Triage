# Báo cáo gửi đội mô hình — Nhóm DTH (`K5-L2B-DTH`)

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Recall gộp 5 sequence giảm từ `83,4%` (`5683/6816`) ở v1 xuống `79,8%` (`5438/6816`) ở v2 (`−3,6` điểm %, mất `245` TP), đồng thời IDSW tăng gần gấp đôi từ `49` lên `94` (`+45` lần, `+91,8%`). Phân tích cắt lát cho thấy suy giảm của v2 tập trung vào lỗi mô hình (`MDL`) ở **Class 5** (`84,5% → 44,3%`, mất `210/245 = 85,7%` tổng TP bị mất) và ở nhóm hộp đủ điểm LiDAR (`≥ 8 điểm`: mất `243/245 = 99,2%` TP), trong khi các đoạn sụp recall chung ở cả hai bản gắn với hộp `< 8 điểm` (`SNS`/`LBL`) và đoạn sau khoảng đứt `f=21` của `sequence_03` (`PRC`).

## Suy giảm recall và phân loại nguyên nhân

- **Recall gộp:** v1 = `83,4%` (`5683 / 6816`), v2 = `79,8%` (`5438 / 6816`). Chênh lệch = **`−3,6` điểm %** (chính xác `−3,59` điểm %, mất `245` TP).
- **Precision gộp:** v1 = `96,8%` (`5683 / 5869`) → v2 = `95,9%` (`5438 / 5673`) (`−0,97` điểm %).
- **IDSW & Frag:** IDSW tăng từ `49` → `94` (`+45` lần, `+91,8%`; theo `--consecutive-idsw`: `27` → `51`, `+24` lần); Frag tăng `207` → `225` (`+18` lần).
- **Độ nhạy giao thức:** Tái lập khớp 100% số công bố ở BEV IoU ≥ `0,3`; đổi sang IoU ≥ `0,5` Recall vẫn giảm `−3,5` điểm % (`82,1% → 78,6%`); nếu khớp có xét class (`class-aware`) Recall giảm sâu hơn `−4,2` điểm % (`83,1% → 78,9%`) do cặp khớp lệch class tăng `41 → 81` (riêng Class 1 tăng `12 → 52`).

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | ---: | ---: |
| MDL | `19` (`47,5%`) | `40` |
| LBL | `10` (`25,0%`) | `40` |
| SNS | `8` (`20,0%`) | `40` |
| PRC | `3` (`7,5%`) | `40` |

**Giới hạn quy phần chênh lệch recall:** **Chưa đủ chứng cứ để quy phần chênh lệch recall tuyệt đối cho từng nguyên nhân chỉ từ mẫu 40 episode v2**, vì (1) mẫu 40 được bốc từ `1009` episode lỗi của v2 nên không trực tiếp đo phần lỗi nền có sẵn ở v1, (2) nhiều frame ở `sequence_04` có hiện tượng đồng thời `0` điểm LiDAR (`SNS`) và nhãn nhảy hướng/kích thước (`LBL`), và (3) đối chiếu trực tiếp giữa v1 và v2 trên cùng tập `6816` hộp nhãn cho thấy `243/245 (99,2%)` TP bị mất rơi vào nhóm `≥ 8 điểm` (trong đó Class 5 chiếm `210/245 = 85,7%`).

## Căn cứ sửa nhãn

Nhóm đã nộp `ket-qua/fixes.csv` (tag `fixes-d28`) gồm **3 thao tác `delete_label`** (trong giới hạn ≤ 30 thao tác):
1. Dòng 1 (`sequence_03`, track `1293`, `f=20–33`): xóa nhãn hộp không có điểm LiDAR (`0` điểm ở cả `2` frame tại `27,14–32,35 m`).
2. Dòng 2 (`sequence_04`, track `1201`, `f=8–12`): xóa nhãn ảo `0` điểm LiDAR ở cả `5` frame tại `15,06–28,87 m`.
3. Dòng 3 (`sequence_04`, track `1242`, `f=16–21`): xóa đoạn nhãn bất thường (`6` frame tại `14,63–75,74 m`, `max 528` điểm).

*(Phần tỷ lệ chất lượng nhãn khôi phục sẽ bổ sung khi coach trả kết quả chấm `fixes-d28`.)*

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | **MDL** — Suy giảm Class 5 & tracker v2 | Recall Class 5 tụt `84,5% (441/522) → 44,3% (231/522)` (`−40,2` điểm %); ở `10–20 m` tụt `91,5% → 18,6%`. Hộp `≥ 8 điểm` mất `243/245 (99,2%)` TP. IDSW tăng `49 → 94` (`84/94 = 89,4%` ngoài `±2` frame quanh gap). | Kiểm tra lại đầu ra/ngưỡng Class 5 và bộ liên kết track của v2 trước khi phát hành. | **Cao** |
| 2 | **PRC** — Sự cố đồng bộ sau gap `sequence_03` | Ngay sau gap `f=21`, đoạn `f=22–30` ở `sequence_03` sụp đồng loạt cả v1 & v2 về `7,6% (9/118)` và sinh `130` (v1) / `126` (v2) FP, rồi hồi về `100% (11/11)` tại `f=31`. | Rà quy trình đồng bộ timestamp/ego-pose sau mất gói dữ liệu ở pipeline thu thập. | **Cao** |
| 3 | **SNS / LBL** — Hộp `< 8 điểm` và nhãn ảo | Nhóm `< 8 điểm` (`888` hộp) có recall chỉ `8,2% (73/888)` ở v1 và `8,0% (71/888)` ở v2; tách bỏ nhóm này thì v1 đạt `94,6% (5610/5928)`. Tại `sequence_04`, vừa có cụm hộp `0 điểm` hàng loạt (`f=10–15`, `f=21–24`) vừa có nhãn ảo `0 điểm` đơn lẻ (`L1347`, `1/20` ở `f=28`) và nhảy góc `174,6°` (`L1210`). | Sửa các track `LBL` có bằng chứng LiDAR rõ trong `fixes.csv` (≤ 30 thao tác); áp dụng ngưỡng lọc điểm tối thiểu khi đánh giá `SNS`. | **Trung bình** |

## Recall có trọng số theo class

Bộ trọng số dương áp dụng chung cho v1 và v2 (cùng giao thức BEV IoU ≥ `0,3`, greedy, class-agnostic): **trọng số `2`** cho **Class 4 và Class 5** (nhóm đối tượng kích thước nhỏ / dễ tổn thương hơn, ưu tiên an toàn cao hơn) và **trọng số `1`** cho **Class 1, Class 2 và Class 3**.

- Chi tiết theo class (`TP / GT`): Class 1 (`w=1`): `3808/4597 (82,8%) → 3787/4597 (82,4%)`; Class 2 (`w=1`): `202/222 (91,0%) → 202/222 (91,0%)`; Class 3 (`w=1`): `125/155 (80,6%) → 125/155 (80,6%)`; Class 4 (`w=2`): `1107/1320 (83,9%) → 1093/1320 (82,8%)`; Class 5 (`w=2`): `441/522 (84,5%) → 231/522 (44,3%)` (`−40,2` điểm %).

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | ---: | ---: | ---: |
| v1 | `7231` | `8658` | **83,5% (`83,52%`)** |
| v2 | `6762` | `8658` | **78,1% (`78,10%`)** |

- **So với recall thường:** Mức chênh lệch v1 → v2 nặng hơn đáng kể, từ `−3,6` điểm % (recall thường: `83,4% → 79,8%`) thành **`−5,4` điểm %** (recall có trọng số: `83,5% → 78,1%`, giảm thêm `1,8` điểm % / gấp ~`1,5` lần) do phần suy giảm của v2 tập trung vào Class 5 vốn mang trọng số `2`.
- **IDSW (báo riêng):** Tăng từ **`49`** lần (v1) lên **`94`** lần (v2), tức **`+45` lần (`+91,8%`)**; trong đó `84/94` lần ở v2 xảy ra ngoài `±2` frame quanh khoảng đứt dữ liệu (`--consecutive-idsw`: `27 → 51`).

## Quyết định: Rework (Mô hình v2) / Hold (Bộ nhãn chờ T5)

Chi tiết trong `ket-qua/decision.md`.
