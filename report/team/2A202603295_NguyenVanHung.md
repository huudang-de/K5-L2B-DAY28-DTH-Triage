# Báo cáo cá nhân · Day 28

- MSSV: `2A202603295`
- Họ và tên: Nguyễn Văn Hùng
- Mã nhóm và vai trò: `K5-L2B-DTH` · P2 (Trưởng phân loại)

## Việc đã thực hiện

- **T1 (0–10′):** Kiểm tra phân công trong `TEAM.md` (mã nhóm `K5-L2B-DTH`), cài đặt `student_pack/`, kiểm tra `python check_setup.py` (`Sẵn sàng.`) và chạy `pytest` trên `tests/` (`9 passed`).
- **T4 (45–90′):** Dẫn chặng T4; xuất `ket-qua/sample40.json` (40 episode mẫu trên tổng 1009 episode: `cls 1, fp 2, id 17, miss 14, size 3, yaw 3`); trực tiếp phân loại 10 episode (#11–#20 gồm `MDL: 4, LBL: 4, SNS: 1, PRC: 1`) trên `error_triage.html`; thực hiện phản biện chéo ≥ 5 episode của thành viên khác (đối chiếu số đo thực tế, cảnh báo các ca `0` điểm và các ca trùng đợt sụt sau khoảng đứt dữ liệu); thu và hợp nhất đủ 40/40 episode vào `ket-qua/triage.json` (`MDL: 19, LBL: 10, SNS: 8, PRC: 3`).
- **T5–T7 (90–180′):** Bàn giao danh sách các ca `LBL` cho P3 xử lý trong `ket-qua/fixes.csv` và gửi bảng đếm tổng hợp nguyên nhân gốc cho P4 điền `report/team/group_report.md`; hoàn thành exit ticket cuối buổi.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm & cách kiểm:** Kiểm tra chéo tệp `ket-qua/triage.json` sau hợp nhất bằng script Python đối chiếu với `ket-qua/sample40.json` và giao diện `error_triage.html`: xác nhận khớp đúng thứ tự 40/40 episode, 40/40 `evidence` đều chứa số liệu đo thực tế (khoảng cách, số điểm LiDAR, IoU, tốc độ, trạng thái `near_gap`), đồng thời chạy `python -m evalkit --sample K5-L2B-DTH` đối chiếu khớp hoàn toàn mẫu trên trình duyệt. Trong phần #11–#20, tỷ lệ nguyên nhân phân bố gồm 40% `MDL` (4/10), 40% `LBL` (4/10), 10% `SNS` (1/10) và 10% `PRC` (1/10); trên toàn mẫu 40 episode, lỗi mô hình (`MDL`: 19/40 = 47,5%) chiếm tỷ trọng lớn nhất nhưng lỗi nhãn (`LBL`: 10/40 = 25,0%) và cảm biến/quy trình (`SNS + PRC`: 11/40 = 27,5%) cũng đóng góp hơn một nửa số ca mẫu.
- **Điều đã học:** Không thể gán nguyên nhân gốc đồng loạt theo loại lỗi (ví dụ trong 9 episode `id` của phần #11–#20 có đủ cả 4 nguyên nhân `MDL`, `LBL`, `SNS`, `PRC`). Việc kết hợp quan sát BEV qua nhiều frame liền kề với số đo tổng hợp (sự sụt giảm điểm LiDAR đột ngột, nhảy góc/kích thước nhãn, hoặc các đợt lỗi đồng loạt quanh khoảng đứt/mất điểm cảm biến) giúp tách rạch ròi lỗi thật của mô hình khỏi lỗi nhãn và cảm biến, tránh sửa nhãn cảm tính làm sai lệch dữ liệu đánh giá.
