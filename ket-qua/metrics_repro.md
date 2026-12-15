# Tái lập số liệu — Nhóm DTH (`K5-L2B-DTH`)

Lệnh đã chạy (dán nguyên văn):

```sh
python check_setup.py
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
```

*(Ghi chú môi trường: chạy bằng Python 3.12 có `numpy 2.5.5`; `check_setup.py` in `Sẵn sàng.`)*

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% (`0,8338`) | 83,4% (`83,38%`) | 0,0 điểm % | `5683 / 6816` | Khớp hoàn toàn với `model_report.json` |
| Recall | v2 | 79,8% (`0,7978`) | 79,8% (`79,78%`) | 0,0 điểm % | `5438 / 6816` | Khớp hoàn toàn (v1 → v2 giảm 3,59 điểm %, mất 245 TP) |
| Precision | v1 | 96,8% (`0,9683`) | 96,8% (`96,83%`) | 0,0 điểm % | `5683 / 5869` | Khớp hoàn toàn với `model_report.json` |
| Precision | v2 | 95,9% (`0,9586`) | 95,9% (`95,86%`) | 0,0 điểm % | `5438 / 5673` | Khớp hoàn toàn (v1 → v2 giảm 0,97 điểm %; thẻ tóm tắt làm tròn thành 1,0 điểm %) |
| IDSW | v1 | 49 | 49 | 0 | 49 lần đổi ID (đếm trên mỗi track nhãn khi `pred_id` khớp hiện tại ≠ `pred_id` của lần khớp gần nhất trước đó) | Khớp hoàn toàn |
| IDSW | v2 | 94 | 94 | 0 | 94 lần đổi ID (cùng cách đếm trên mọi track nhãn) | Khớp hoàn toàn (tăng +45 lần, +91,8%) |
| Frag | v1 | 207 | 207 | 0 | 207 lần đứt đoạn (`∑ max(0, số_đoạn_khớp_liên_tiếp − 1)` trên các track nhãn) | Khớp hoàn toàn |
| Frag | v2 | 225 | 225 | 0 | 225 lần đứt đoạn (cùng cách đếm) | Khớp hoàn toàn (tăng +18 lần, +8,7%) |

Recall = `TP / số hộp nhãn`. Precision = `TP / số hộp dự đoán`. IDSW và Frag là số đếm sự kiện theo đúng định nghĩa trong `evalkit/core.py` (`count_seq`).

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% | 98,7% | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% | 100,0% | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% | 86,4% | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% | 98,7% | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% | 98,8% | 9 | 41 |
| **Gộp 5 sequence** | **6816** | **5869** | **5683** | **83,4%** | **96,8%** | **49** | **207** |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% | 98,0% | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% | 98,9% | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% | 85,1% | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% | 97,5% | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% | 98,1% | 16 | 43 |
| **Gộp 5 sequence** | **6816** | **5673** | **5438** | **79,8%** | **95,9%** | **94** | **225** |

**Nhận xét nhanh theo sequence:**
- Cả 5/5 sequence đều khớp tuyệt đối từng số nguyên (`GT`, `Pred`, `TP`, `IDSW`, `Frag`) với `model_report.json`, và v2 đều giảm Recall đồng thời tăng IDSW trên cả 5/5 sequence (mạnh nhất về Recall là `sequence_02`: `−5,2` điểm % và `sequence_01`: `−4,9` điểm %; mạnh nhất về IDSW là `sequence_02`: `0 → 11`, `sequence_03`: `12 → 22`, `sequence_04`: `10 → 20`).
- Riêng `sequence_03` có Precision thấp bất thường ở **cả hai bản** (`86,4%` với `137 FP` ở v1; `85,1%` với `144 FP` ở v2) và Recall thấp nhất cả hai bản (`75,2%` → `71,4%`), gợi ý có sự cố dữ liệu/quy trình ảnh hưởng chung lên cả v1 và v2 (kiểm chứng chi tiết ở `ket-qua/slices.md`).

## Giao thức đã kiểm

- **Ngưỡng IoU:** BEV IoU ≥ `0,3` (bỏ qua `z` và `h`).
- **Cách khớp:** Tham lam (greedy) theo từng frame, ưu tiên cặp có BEV IoU cao nhất trước (`evalkit/core.py: match_boxes`).
- **Có xét class không:** Không (`class-agnostic`).
- **Cách gộp sequence:** Cộng tổng tử số (`TP`, `IDSW`, `Frag`) và mẫu số (`GT`, `Pred`) của 5 sequence rồi mới chia (micro-pooling). Nếu lấy trung bình cộng không trọng số (macro-average) của 5 sequence: Recall v1 = `83,34%`, v2 = `79,69%` (`−3,65` điểm %); Precision v1 = `96,52%`, v2 = `95,51%` (`−1,01` điểm %) — sai khác dưới `0,1` điểm % so với số gộp.
- **Kiểm tra độ nhạy giao thức (đổi từng yếu tố một):**

| Phép thử (đổi 1 yếu tố) | Recall v1 (TP/GT) | Recall v2 (TP/GT) | Chênh lệch Recall | Precision v1 → v2 | IDSW v1 → v2 | Frag v1 → v2 |
| --- | --- | --- | ---: | --- | --- | --- |
| Mặc định (`--iou 0.3`, class-agnostic) | 83,4% (`5683/6816`) | 79,8% (`5438/6816`) | −3,6 điểm % | 96,8% → 95,9% | 49 → 94 (+45) | 207 → 225 (+18) |
| Nới ngưỡng (`--iou 0.2`) | 83,6% (`5695/6816`) | 80,0% (`5450/6816`) | −3,6 điểm % | 97,0% → 96,1% | 50 → 95 (+45) | 207 → 225 (+18) |
| Siết ngưỡng (`--iou 0.5`) | 82,1% (`5598/6816`) | 78,6% (`5359/6816`) | −3,5 điểm % | 95,4% → 94,5% | 48 → 92 (+44) | 221 → 233 (+12) |
| Siết mạnh (`--iou 0.7`) | 70,3% (`4792/6816`) | 66,2% (`4509/6816`) | −4,2 điểm % | 81,7% → 79,5% | 47 → 87 (+40) | 345 → 329 (−16) |
| Chỉ đếm IDSW frame liền kề (`--consecutive-idsw`) | 83,4% (`5683/6816`) | 79,8% (`5438/6816`) | −3,6 điểm % | 96,8% → 95,9% | 27 → 51 (+24) | 207 → 225 (+18) |
| Khớp có xét class (class-aware, IoU ≥ 0,3) | 83,1% (`5665/6816`) | 78,9% (`5380/6816`) | −4,2 điểm % | 96,5% → 94,8% | — | — |

**Kết luận kiểm định giao thức:**
1. Số liệu công bố của đội mô hình được **tái lập chính xác 100%** khi áp đúng giao thức của họ (`BEV IoU ≥ 0,3`, greedy, class-agnostic, micro-pooling).
2. Mức suy giảm của v2 so với v1 **không nhạy với ngưỡng IoU** (ở cả `0,2`, `0,3`, `0,5`, `0,7`, Recall vẫn giảm `3,5–4,2` điểm % và IDSW vẫn tăng gần gấp đôi).
3. Với `--consecutive-idsw`, khoảng một nửa số lần IDSW xảy ra sau một khoảng trống/miss (`22/49` ở v1 và `43/94` ở v2), nhưng ngay cả trên các frame khớp liên tiếp IDSW vẫn tăng gần gấp đôi (`27 → 51`, `+88,9%`).
4. Giao thức `class-agnostic` đang **che bớt lỗi phân loại class** của v2: số cặp đã khớp nhưng lệch class tăng gần gấp đôi từ `41` (v1) lên `81` (v2) (riêng Class 1 tăng từ `12` lên `52`), nên nếu đo `class-aware` thì Recall v2 tụt sâu hơn (`−4,2` điểm % thay vì `−3,6` điểm %).
