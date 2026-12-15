# Báo cáo cá nhân · Day 28

- MSSV: 2A202603035
- Họ và tên: Nguyễn Việt Quân
- Mã nhóm và vai trò: G03T026 · P2 Trưởng phân loại

## Việc đã thực hiện

- **T1:** giải nén `student_pack/`, cài numpy, chạy `python check_setup.py` và nhận "Sẵn sàng.".
- **T3:** phân tích theo thời gian và khoảng đứt dữ liệu, gộp 5 sequence, v1 và v2. Kết quả ở `ket-qua/slices.md` (phần của Quân).
- **T4:** phân loại 10 episode của mình (#11–20) trong mẫu 40, mỗi episode có bằng chứng bằng số. Phản biện 5 episode của anh Khánh (#1–5), đồng ý cả 5. Ghép phần của bốn người thành `ket-qua/triage.json` đủ 40/40, 40/40 có số, đúng thứ tự `ket-qua/sample40.json`.
- Kiểm file của từng người: hash, đủ 10 mục, mã đúng mẫu, bằng chứng có số, số đo khớp `evalkit`. Phát hiện file đầu của anh Khánh dùng nhầm bộ demo (0/10 episode nằm trong mẫu), đã yêu cầu làm lại.

## Kiểm chứng và điều đã học

**Kết quả đã kiểm:** 3 episode lỗi kích thước trong phần của mình ban đầu gán LBL vì chiều dài nhãn lệch nhiều so với dự đoán. Tôi giải mã `bev_points.json`, lấy điểm LiDAR trong dải quanh hộp nhãn và đo độ trải dọc trục. Điểm trải khoảng 10–11 m, khớp chiều dài nhãn (10–12 m), còn dự đoán v2 chỉ 6–8 m. Chiều dài nhãn ổn định qua các frame và v1 không lỗi, nên nhãn đúng, v2 sai. Đổi cả ba sang MDL.

**Điều đã học:**
- Đừng tin trường tóm tắt như `lab_size_jump`. Phải đo trực tiếp bằng điểm LiDAR rồi mới gán mã.
- Một cặp lỗi ID thật ra là nhãn trùng lặp: hai track nhãn chồng nhau (tâm cách dưới 0,2 m, hai class khác nhau) nên ID nhảy, cả v1 và v2 đều lỗi, nên LBL chứ không phải MDL.
- Điểm thưa chưa chắc là SNS. Trên 5 sequence, ở 30–45 m cả hai bản chỉ mất vật khi dưới 10 điểm (khoảng 20% khớp), còn từ 20–29 điểm v1 khớp 92% và v2 83%, nên 20–22 điểm không phải lỗi cảm biến.
- Về tổng thể: v2 giảm recall chủ yếu ở class 5 (84,5% xuống 44,3%, chiếm khoảng 86% mức giảm), còn khoảng đứt dữ liệu không giải thích được phần giảm (gần khoảng đứt recall còn cao hơn xa khoảng đứt).
- Câu "v1 giữ ID" phải kiểm theo từng frame. So theo ID lỗi dễ nhầm, một episode đã bị ghi sai vì v1 cũng đổi ID ở cùng frame.
