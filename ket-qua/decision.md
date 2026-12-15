# Quyết định — Nhóm DTH (`K5-L2B-DTH`)

Release = đủ tốt để dùng tiếp; Hold = chưa đủ bằng chứng, nêu phép đo cần làm; Rework = lỗi đã xác nhận, nêu phần phải làm lại và ai làm.

| Đối tượng (bản mô hình / sequence) | Quyết định | Lý do (kèm số liệu) | Điều kiện / việc cần làm |
| --- | --- | --- | --- |
| **Mô hình v2 (detector + tracker)** | **Rework** | Recall gộp giảm `83,4% (5683/6816) → 79,8% (5438/6816)` (`−3,6` điểm %); Recall có trọng số (`w=2` cho Class 4–5) giảm `83,5% (7231/8658) → 78,1% (6762/8658)` (`−5,4` điểm %). Class 5 sụp `84,5% (441/522) → 44,3% (231/522)` (mất `210/245 = 85,7%` TP), hộp `≥ 8 điểm` mất `243/245 (99,2%)` TP, IDSW tăng `49 → 94` (`+91,8%`). | Đội mô hình sửa detector Class 5 và bộ liên kết track của v2; chỉ xem xét Release khi Recall Class 5 `≥ 84,5%` và IDSW `≤ 49` trên cùng giao thức BEV IoU `≥ 0,3`. |
| **Pipeline dữ liệu `sequence_03` (`f=22–30`)** | **Rework** | Ngay sau khoảng đứt `ego = null` ở `f=21`, cả v1 và v2 cùng sụp về `7,6% (9/118)` và sinh `130` (v1) / `126` (v2) FP trong 9 frame `f=22–30`, trước khi hồi về `100% (11/11)` tại `f=31`. | Đội dữ liệu/quy trình kiểm tra lại đồng bộ frame và ego-pose sau gap `f=21` trước khi đưa `sequence_03` vào tập đánh giá chuẩn. |
| **Bộ nhãn `sequence_01`, `sequence_02`, `sequence_04`, `sequence_05`** | **Hold** | Nhóm `< 8 điểm` (`888` hộp) có recall chỉ `8,2% (73/888)` (v1) và `8,0% (71/888)` (v2), trong đó có cả nhãn ảo `0 điểm` đơn lẻ (`04-miss-L1347-28`, `1/20` ở `f=28`) và nhãn nhảy góc `174,6°` (`04-miss-L1210-13`), lẫn đoạn mất điểm cảm biến hàng loạt (`04-miss-L1240-21`). | Chờ nhóm hoàn tất T5 (`ket-qua/fixes.csv`, ≤ 30 thao tác có bằng chứng LiDAR) và đối chiếu tỷ lệ khôi phục nhãn từ coach; tách riêng lát `< 8 điểm` khi báo cáo chất lượng mô hình. |
