# Báo cáo cá nhân · Day 28

- MSSV: `2A202603314`
- Họ và tên: Bạch Đăng Ngọc Tuấn
- Mã nhóm và vai trò: `K5-L2B-DTH` · P4 (Trưởng báo cáo)

## Việc đã thực hiện

- **T4 (45–90′):** Sinh mẫu 40 episode cố định cho mã nhóm `K5-L2B-DTH` (`ket-qua/sample40.json`), phân loại nguyên nhân gốc kèm bằng chứng có số cho 10 episode được giao (episode 31–40: `4 MDL`, `2 LBL`, `4 SNS`), hợp nhất vào `ket-qua/triage.json` (`40/40` episode: `19 MDL`, `10 LBL`, `8 SNS`, `3 PRC`).
- **T6 (110–135′):** Dẫn chặng T6, tổng hợp số liệu T2–T5 và tính Recall có trọng số theo class vào `report/team/group_report.md`, hoàn thiện quyết định `ket-qua/decision.md` và bộ slide trình bày `ket-qua/present.pdf` (5 slide).

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** Chạy `python -m evalkit --sample K5-L2B-DTH` khớp 40 episode (tổng 1009 episode), đồng thời đối chiếu `evalkit --episodes` giữa bản v1 và v2 cho 10 episode 31–40. Ở `01-miss-L1103-0` (`cls=5`), hộp nhãn có `43–88` điểm LiDAR ở cự ly `14,5–29,4 m` (f=0–4): bản v1 bắt được `f=0–5`, nhưng v2 bỏ sót dù dữ liệu và nhãn không đổi. Khi tính Recall có trọng số theo class với bộ trọng số thống nhất cùng P1 (`cls 4–5: w=2`, `cls 1–3: w=1`), mức suy giảm v1 → v2 tăng từ `−3,6` điểm % (`83,4% → 79,8%`) lên `−5,4` điểm % (`83,5% [7231/8658] → 78,1% [6762/8658]`).
- **Điều đã học:** Không thể đánh giá mô hình chỉ bằng Recall gộp (vì Class 1 chiếm `4597/6816 = 67,4%` mẫu số đã che lấp cú sụp `−40,2` điểm % ở Class 5), và cần tách rõ hộp `0 điểm` do lỗi nhãn ảo (`04-miss-L1347-28`, nhãn 0 điểm duy nhất ở `12,1–27,6 m`) khỏi đoạn mất điểm cảm biến hàng loạt (`04-miss-L1240-21` với `1761 → 0 → 44` điểm).
