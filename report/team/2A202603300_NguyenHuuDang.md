# Báo cáo cá nhân · Day 28

- MSSV: `2A202603300`
- Họ và tên: Nguyễn Hữu Đăng
- Mã nhóm và vai trò: `K5-L2B-DTH` · P3 + P5 (Trưởng sửa nhãn kiêm Điều phối)

## Việc đã thực hiện

- **T1 (0–10′):** Chốt mã nhóm `K5-L2B-DTH`, điền phân công nhóm 4 người vào `TEAM.md`, chạy `python check_setup.py` (`Sẵn sàng.`), `python -m pytest -q tests` (`6 passed, 3 skipped`), và `python -m evalkit --sample K5-L2B-DTH` tạo `ket-qua/sample40.json` (40 episode trên tổng 1009).
- **T4 (45–90′):** Hoàn thành phân loại nguyên nhân gốc cho 10/10 episode được giao (episode 21–30: `MDL: 5`, `LBL: 3`, `PRC: 1`, `SNS: 1`; 10/10 `evidence` đều có số liệu đo), xuất `triage.json` gửi Trưởng phân loại (`hungnv0903`) để hợp nhất 40/40; phản biện chéo ≥ 5 episode với `hungvu208`.
- **T5 (90–110′):** Kiểm tra các ca `LBL` theo điểm LiDAR trên BEV, xuất `ket-qua/fixes.csv` (`3` thao tác `delete_label`, ≤ 30 thao tác), commit và push tag `fixes-d28`.
- **T6 (110–135′):** Kiểm tra danh sách tệp nộp theo `SUBMISSION.md`, push tag `nop-d28` và nhánh nộp.

## Kiểm chứng và điều đã học

- **Kiểm chứng:** Kiểm tra cấu trúc `ket-qua/fixes.csv` (3 dòng thao tác `delete_label`, đúng 7 cột `op,seq,track,a1,a2,a3,a4`, 0 dòng lỗi) trước khi push tag `fixes-d28`; kiểm tra `triage.json` phần #21–#30 đủ `10/10` bằng chứng có số liệu đo.
- **Điều đã học:** Sửa nhãn phải bám sát điểm LiDAR thực tế (chỉ xóa/sửa khi có bằng chứng rõ ràng như hộp nhãn `0` điểm), không sửa để khớp dự đoán của mô hình `v2`.
