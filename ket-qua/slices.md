# Cắt lát và phân tích theo thời gian — Nhóm DTH (`K5-L2B-DTH`)

Mỗi ô recall ghi cả tỉ lệ và tử số / mẫu số (`a/b`) trên cùng tập `6816` hộp nhãn của 5 sequence (BEV IoU ≥ `0,3`, greedy, class-agnostic, `lab_match >= 0`). Lát có mẫu số dưới 30 được ghi rõ là **ít mẫu**. Khoảng cách BEV tính theo `np.hypot(x, y)` (khớp cột `dist` trong `support.csv` sai lệch tối đa `0,006 m`). Số điểm LiDAR lấy theo dòng `src=label`, cột `n_points` trong `support.csv`. Khoảng đứt dữ liệu (`ego = null`) lấy từ `ego.json`: `sequence_01: []`, `sequence_02: [28, 49, 52]`, `sequence_03: [5, 21]`, `sequence_04: [4, 7]`, `sequence_05: [3, 20, 26, 29, 36]`.

## 1. Bảng cắt lát chính

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Chênh lệch (v2 − v1) | Nhận xét |
| --- | --- | --- | --- | ---: | --- |
| **Toàn bộ (gộp 5 sequence)** | Mọi hộp nhãn (`6816` hộp) | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 điểm % | Mốc nền (mất tổng cộng 245 TP) |
| **Khoảng cách 0–10 m** | `dist < 10 m` | 92,3% (492/533) | 91,2% (486/533) | −1,1 điểm % | Cả hai bản đều cao, giảm nhẹ |
| **Khoảng cách 10–20 m** | `10 ≤ dist < 20 m` | 89,2% (1044/1171) | 80,8% (946/1171) | **−8,4 điểm %** | **Giảm mạnh nhất theo khoảng cách** (−98 TP) |
| **Khoảng cách 20–30 m** | `20 ≤ dist < 30 m` | 84,8% (1077/1270) | 79,1% (1004/1270) | **−5,7 điểm %** | Giảm mạnh thứ hai (−73 TP) |
| **Khoảng cách 30–40 m** | `30 ≤ dist < 40 m` | 83,2% (1157/1390) | 78,9% (1097/1390) | **−4,3 điểm %** | Giảm rõ rệt (−60 TP); riêng dải `10–40 m` chiếm 231/245 (94,3%) TP bị mất |
| **Khoảng cách 40–50 m** | `40 ≤ dist < 50 m` | 83,1% (828/996) | 82,5% (822/996) | −0,6 điểm % | Gần như không đổi giữa v1 và v2 |
| **Khoảng cách ≥ 50 m** | `dist ≥ 50 m` | 74,5% (1085/1456) | 74,4% (1083/1456) | −0,1 điểm % | Thấp ở cả hai bản nhưng v2 không tụt thêm |
| **Class 1** | `cls == 1` | 82,8% (3808/4597) | 82,4% (3787/4597) | −0,5 điểm % | Gần như ổn định về Recall (nhưng lệch class trong cặp khớp tăng `12 → 52`) |
| **Class 2** | `cls == 2` | 91,0% (202/222) | 91,0% (202/222) | 0,0 điểm % | Không đổi (29 cặp khớp bị lệch class ở cả v1 & v2) |
| **Class 3** | `cls == 3` | 80,6% (125/155) | 80,6% (125/155) | 0,0 điểm % | Không đổi |
| **Class 4** | `cls == 4` | 83,9% (1107/1320) | 82,8% (1093/1320) | −1,1 điểm % | Giảm nhẹ (−14 TP) |
| **Class 5** | `cls == 5` | **84,5% (441/522)** | **44,3% (231/522)** | **−40,2 điểm %** | **Sụp đổ nặng nhất — chiếm 210/245 (85,7%) tổng TP bị mất của cả bộ dữ liệu; xảy ra trên cả 5/5 sequence** |
| **< 8 điểm LiDAR trong hộp** | `n_points < 8` (`src=label`) | **8,2% (73/888)** | **8,0% (71/888)** | −0,2 điểm % | **Cực thấp ở cả v1 lẫn v2** (trong đó `0 điểm`: v1 `7,1% (46/649)`, v2 `6,9% (45/649)`; `1–7 điểm`: v1 `11,3% (27/239)`, v2 `10,9% (26/239)`) |
| **8–19 điểm LiDAR** | `8 ≤ n_points < 20` | 93,8% (1010/1077) | 91,5% (985/1077) | −2,3 điểm % | v1 rất cao; v2 bắt đầu tụt |
| **20–49 điểm LiDAR** | `20 ≤ n_points < 50` | 91,5% (1353/1479) | 85,3% (1262/1479) | **−6,2 điểm %** | **Giảm mạnh nhất theo mật độ điểm** dù hộp đủ dày điểm LiDAR |
| **≥ 50 điểm LiDAR** | `n_points ≥ 50` | 96,3% (3247/3372) | 92,5% (3120/3372) | −3,8 điểm % | Hộp rất giàu điểm vẫn bị v2 bỏ sót thêm 127 hộp |
| **Gộp đủ điểm (≥ 8 điểm)** | `n_points ≥ 8` | 94,6% (5610/5928) | 90,5% (5367/5928) | **−4,1 điểm %** | **Chiếm 243/245 (99,2%) tổng số TP bị mất của v2** |
| **Đầu sequence (frame 0–19)** | `0 ≤ frame ≤ 19` | 88,0% (2427/2758) | 83,8% (2310/2758) | −4,2 điểm % | Cao hơn mức gộp nhưng v2 giảm rõ |
| **Giữa sequence (frame 20–39)** | `20 ≤ frame ≤ 39` | 83,2% (1808/2174) | 79,2% (1722/2174) | −4,0 điểm % | Chịu ảnh hưởng mạnh từ đoạn sau gap `f=21` của `sequence_03` |
| **Cuối sequence (frame 40–59)** | `40 ≤ frame ≤ 59` | 76,9% (1448/1884) | 74,6% (1406/1884) | −2,2 điểm % | Thấp ở cả v1 & v2 do cụm khung hình nhiều hộp `0 điểm` ở `seq01`, `seq03`, `seq05` |
| **Gần khoảng đứt dữ liệu (±2 frame)** | `min \|frame − gap\| ≤ 2` | 88,5% (1127/1274) | 84,8% (1080/1274) | −3,7 điểm % | Con số gộp che mất hiệu ứng cục bộ vì hầu hết gap ở `seq02/04/05` ít miss, trong khi `seq03` sập kéo dài 9 frame sau gap `f=21` (xem mục 3) |
| **Ngoài khoảng đứt (> 2 frame)** | `min \|frame − gap\| > 2` (gồm cả `seq01`) | 82,2% (4556/5542) | 78,6% (4358/5542) | −3,6 điểm % | Mức tụt v2 giống gần gap; ngoài ra `84/94 (89,4%)` IDSW của v2 xảy ra ngoài `±2 frame` quanh gap |

## 2. Lát cắt chéo làm thay đổi kết luận (Class 5 × Khoảng cách & Mật độ điểm)

| Lát cắt chéo | Recall v1 (a/b) | Recall v2 (a/b) | Chênh lệch | Ý nghĩa |
| --- | --- | --- | ---: | --- |
| **Class 5 · 0–10 m** | 92,9% (13/14) | 92,9% (13/14) | 0,0 điểm % | **Ít mẫu (< 30)**; không giảm |
| **Class 5 · 10–20 m** | **91,5% (108/118)** | **18,6% (22/118)** | **−72,9 điểm %** | **Sụp đổ nghiêm trọng ngay ở cự ly gần** |
| **Class 5 · 20–30 m** | **90,7% (88/97)** | **19,6% (19/97)** | **−71,1 điểm %** | **Sụp đổ nghiêm trọng ở cự ly trung bình** |
| **Class 5 · 30–40 m** | **89,0% (129/145)** | **51,0% (74/145)** | **−37,9 điểm %** | Giảm rất mạnh |
| **Class 5 · ≥ 40 m** | 69,6% (103/148) | 69,6% (103/148) | 0,0 điểm % | Không đổi ở cự ly xa |
| **Class 5 · đủ điểm (≥ 8 điểm)** | **94,5% (433/458)** | **49,1% (225/458)** | **−45,4 điểm %** | Mất 208 TP dù hộp có đủ điểm LiDAR |
| **Class 1–4 · 10–20 m** | 88,9% (936/1053) | 87,7% (924/1053) | −1,1 điểm % | Khi tách Class 5 ra, dải `10–20 m` gần như không giảm |
| **Class 1–4 · đủ điểm (≥ 8 điểm)** | 94,6% (5177/5470) | 94,0% (5142/5470) | −0,6 điểm % | Ổn định trên toàn bộ các class còn lại |
| **Gần (< 20 m) & đủ điểm (≥ 8 điểm)** | 97,4% (1524/1564) | 90,9% (1422/1564) | −6,5 điểm % | Loại trừ giả thuyết "thiếu điểm do xa/che" cho phần tụt của v2 |

*Phân bố Class 5 theo từng sequence:* cả 5/5 sequence đều tụt mạnh trên v2 — `sequence_01`: `87,4% (132/151) → 39,1% (59/151)` (`−48,3 pp`), `sequence_02`: `88,9% (96/108) → 41,7% (45/108)` (`−47,2 pp`), `sequence_03`: `74,5% (70/94) → 36,2% (34/94)` (`−38,3 pp`), `sequence_04`: `80,8% (59/73) → 38,4% (28/73)` (`−42,5 pp`), `sequence_05`: `87,5% (84/96) → 67,7% (65/96)` (`−19,8 pp`).

## 3. Phân tích theo thời gian và khoảng đứt dữ liệu (`ego = null`)

| Đoạn thời gian nổi bật | Vị trí so với khoảng đứt | Recall v1 (a/b) | Recall v2 (a/b) | FP (v1 / v2) | Tỉ lệ hộp nhãn `< 8 điểm` (`0 điểm`) | Nhận định hướng nguyên nhân |
| --- | --- | --- | --- | --- | --- | --- |
| **`sequence_03` · `f = 22–30`** | **Ngay sau gap `f = 21`** (9 frame liên tiếp; tại `f = 21`: v1 `96,2% (51/53)`, v2 `90,6% (48/53)`, `0 FP`; đến `f = 31` hồi về `100,0% (11/11)`) | **7,6% (9/118)** | **7,6% (9/118)** | **130/139** · **126/135** | 75,4% (`89/118`) · `0 điểm`: 66,1% (`78/118`) | **Nhiều track lỗi đồng loạt ngay sau gap**: vừa tụt Recall xuống 7,6% vừa bùng nổ `130/137 (94,9%)` FP của cả `seq03` ở v1 (và `126/144 = 87,5%` ở v2). Nghi ngờ rất cao **lỗi quy trình/đồng bộ frame sau khoảng đứt (`PRC`)** |
| **`sequence_03` · `f = 43–50`** | Xa gap | 36,4% (56/154) | 36,4% (56/154) | 0/56 · 3/59 | 66,9% (`103/154`) · `0 điểm`: 66,9% (`103/154`) | Cả v1 & v2 miss giống hệt nhau, hầu như không có FP, 2/3 hộp nhãn có `0 điểm` LiDAR → hướng `SNS` (mất điểm/che khuất) hoặc `LBL` (nhãn thừa không có điểm) |
| **`sequence_04` · `f = 10–15`** | 3–8 frame sau gap `f = 7` | 51,7% (75/145) | 51,7% (75/145) | 0/75 · 0/75 | 46,2% (`67/145`) · `0 điểm`: 44,1% (`64/145`) | Cả v1 & v2 giống hệt nhau, `0 FP`, gần một nửa hộp nhãn không có điểm LiDAR → hướng `SNS`/`LBL` |
| **`sequence_04` · `f = 16–24`** | Giữa sequence | 60,2% (237/394) | 57,4% (226/394) | 8/245 · 8/234 | 41,9% (`165/394`) · `0 điểm`: 39,3% (`155/394`) | Chủ yếu miss chung cả 2 bản do `0 điểm` (`155` hộp); v2 chỉ miss thêm 11 hộp |
| **`sequence_05` · `f = 42–47`** | 6–11 frame sau gap `f = 36` | 58,2% (110/189) | 58,2% (110/189) | 0/110 · 0/110 | 42,3% (`80/189`) · `0 điểm`: 40,2% (`76/189`) | Cả v1 & v2 giống hệt nhau, `0 FP`, 40,2% hộp `0 điểm` → hướng `SNS`/`LBL` |
| **`sequence_01` · `f = 40–59`** | Không có gap (`gaps = []`) | 77,9% (546/701) | 74,0% (519/701) | 0/546 · 4/523 | 17,5% (`123/701`) · `0 điểm`: 11,7% (`82/701`) | Cuối `seq01` tập trung cụm hộp `< 8 điểm` kèm phần tụt thêm của v2 (`−27 TP`) |

**Phân tích theo 3 phần thời gian của từng sequence (`0–19` / `20–39` / `40–59`):**
- `sequence_01`: Đầu `91,8% → 87,2%` (`458/499 → 435/499`), Giữa `92,4% → 85,7%` (`427/462 → 396/462`), Cuối `77,9% → 74,0%` (`546/701 → 519/701`).
- `sequence_02`: Ổn định theo thời gian trên cả 3 đoạn (`90,8% → 84,9%`, `92,6% → 88,2%`, `91,5% → 87,0%`); các khoảng đứt `f = 28, 49, 52` không gây sụt recall đột ngột.
- `sequence_03`: Đầu `93,5% → 88,0%` (`458/490 → 431/490`), Giữa sụp xuống `59,3% → 54,4%` (`181/305 → 166/305`) do đoạn `f = 22–30` ngay sau gap `f = 21`, Cuối `63,9% → 63,3%` (`230/360 → 228/360`) do đoạn `f = 43–50`.
- `sequence_04`: Đầu `74,1% → 70,1%` (`401/541 → 379/541`), Giữa `74,7% → 72,3%` (`426/570 → 412/570`), Cuối cao `91,0% → 90,0%` (`283/311 → 280/311`).
- `sequence_05`: Đầu `90,0% → 88,2%` (`605/672 → 593/672`), Giữa `92,4% → 90,1%` (`475/514 → 463/514`), Cuối tụt `66,0% → 65,7%` (`206/312 → 205/312`) do đoạn `f = 42–47`.

**Lưu ý về IDSW quanh khoảng đứt:** Trong tổng `49` (v1) và `94` (v2) lần IDSW, chỉ có `7/49 (14,3%)` ở v1 và `10/94 (10,6%)` ở v2 rơi vào trong `±2 frame` quanh các khoảng đứt `ego = null`. Phần lớn IDSW tăng thêm ở v2 (`+42` trong tổng `+45`) xảy ra **ngoài khoảng đứt dữ liệu**, cho thấy vấn đề giữ ID của tracker v2 không chỉ do khoảng đứt gây ra.

---

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

1. **Class 5 là lát suy giảm lớn nhất và làm đảo ngược hoàn toàn kết luận "tại nhãn dữ liệu" của đội mô hình:** Recall rơi từ **84,5% (`441/522`)** xuống **44,3% (`231/522`)** (**−40,2 điểm %**, mất `210/245 = 85,7%` toàn bộ TP bị mất trên cả 5 sequence), và xảy ra đồng đều trên cả 5/5 sequence.
2. **Suy giảm của v2 tập trung vào cự ly gần–trung bình (`10–40 m`) và hộp đủ điểm LiDAR (`≥ 8 điểm`), KHÔNG phải ở vùng xa/thưa điểm:**
   - Dải `10–20 m` giảm `−8,4` điểm % (`89,2% → 80,8%`), `20–30 m` giảm `−5,7` điểm %, `30–40 m` giảm `−4,3` điểm %, trong khi `≥ 40 m` gần như không đổi (`−0,3` điểm %).
   - Hộp đủ điểm (`≥ 8 điểm`) mất `243/245 (99,2%)` tổng TP bị mất (`94,6% → 90,5%`, cao nhất ở lát `20–49 điểm`: `−6,2` điểm %).
   - Cắt chéo cho thấy nguyên nhân trực tiếp: **Class 5 ở cự ly `10–30 m`** tụt hơn **71 điểm %** (`91,5% → 18,6%` ở `10–20 m`; `90,7% → 19,6%` ở `20–30 m`), còn **Class 1–4 khi đủ điểm** gần như không đổi (`94,6% → 94,0%`, `−0,6` điểm %). Vì v1 và v2 dùng chung một tệp nhãn `labels.csv`, sự sụt giảm có hệ thống này chỉ ra mạnh mẽ lỗi ở mô hình v2 (`MDL`) thay vì do nhãn.

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

1. **Hộp nhãn có `< 8 điểm` LiDAR (đặc biệt `0 điểm`):** Recall cực thấp và gần như bằng nhau ở cả hai bản — `< 8 điểm`: v1 **8,2% (`73/888`)**, v2 **8,0% (`71/888`)**; riêng `0 điểm`: v1 **7,1% (`46/649`)**, v2 **6,9% (`45/649`)**. Nhóm này chiếm tới `815/1133 (71,9%)` tổng số miss của v1 và `817/1378 (59,3%)` tổng số miss của v2; khi tách bỏ nhóm `< 8 điểm`, Recall của v1 đạt `94,6% (5610/5928)` trên toàn bộ 5 sequence.
2. **Đoạn `f = 22–30` ngay sau khoảng đứt `f = 21` ở `sequence_03`:** Cả v1 lẫn v2 đều sụp về **7,6% (`9/118`)** đồng thời sinh `130` (v1) và `126` (v2) hộp FP trong cùng 9 frame đó, trước khi hồi ngay về `100% (11/11)` tại `f = 31` — dấu hiệu điển hình của lỗi quy trình/đồng bộ dữ liệu (`PRC`), không phải lỗi riêng của v2.
3. **Các cụm khung hình có tỉ lệ hộp `0 điểm` cao (cả v1 & v2 cùng thấp, `0` hoặc rất ít FP):** `sequence_03` (`f = 43–50`: `36,4% = 56/154`, 66,9% hộp `0 điểm`), `sequence_04` (`f = 10–15`: `51,7% = 75/145`, 44,1% hộp `0 điểm`), `sequence_05` (`f = 42–47`: `58,2% = 110/189`, 40,2% hộp `0 điểm`), và dải xa `≥ 50 m` (`74,5%` vs `74,4%`, `1085/1456` vs `1083/1456`). Các đoạn này cần kiểm tra trong T4 để tách giữa thiếu điểm cảm biến/che khuất (`SNS`) và nhãn thừa không có điểm (`LBL`).
