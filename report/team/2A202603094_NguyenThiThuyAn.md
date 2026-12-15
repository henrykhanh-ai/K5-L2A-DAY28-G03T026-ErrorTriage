# Báo cáo cá nhân · Day 28

- MSSV: 2A202603094
- Họ và tên: Nguyễn Thị Thúy An
- Mã nhóm và vai trò: G03T026 · P3 Trưởng sửa nhãn kiêm Điều phối

## Việc đã thực hiện

- **T4 · Phân loại episode #21–30** (gộp vào `ket-qua/triage.json`): gán 10/10, bằng chứng có số 10/10. Kết quả MDL 7 · SNS 2 · PRC 1 · LBL 0. Ba episode cùng loại `miss` ra ba mã khác nhau (MDL, SNS, PRC) theo số đo, không gán theo loại lỗi. Loan phản biện #21–25, đồng ý 5/5 sau khi bổ sung bằng chứng.
- **T4 · Phản biện #11–15 của Quân**: đồng ý 5/5. Phát hiện #14/#15 là nhãn trùng (hai track nhãn chồng nhau, tâm cách 0,04–0,18 m, IoU 0,88–0,96, số điểm gần như bằng nhau) nên chuyển từ lỗi đổi ID sang LBL.
- **T5 · Sửa nhãn** (`ket-qua/fixes.csv`, tag `fixes-d28`): gom ứng viên từ cả nhóm, xét 17 track ứng viên, đưa vào 7/30 thao tác (3 xóa nhãn thừa hoặc trùng, 3 sửa hướng lật 180°, 1 đặt kích thước). 7/7 thao tác qua bộ kiểm của `error_triage.html`. Các ca chưa đủ bằng chứng hoặc công cụ không hỗ trợ (thêm hộp) được ghi vào mục "đã xét, không sửa" của báo cáo nhóm.
- **Điều phối**: giữ mốc phút 85/90/100/108/110, kiểm tên tệp nộp, nhắc quy tắc chỉ gửi dữ liệu qua kênh nội bộ và không ghi mã episode lên Sheet.

## Kiểm chứng và điều đã học

**Kết quả đã kiểm:** episode #25, một xe bị v2 bỏ sót chập chờn ở 3 frame dù hộp nhãn vẫn có 48–57 điểm ở ~47 m, và v1 cũng sót đúng 3 frame đó. Giả thuyết cạnh tranh là MDL và SNS.

**Cách kiểm:** so với mọi xe con khác trong cả 5 sequence có cùng điều kiện (cách 44–50 m, 40–60 điểm). v2 vẫn bắt được 91/98 (92,9%), v1 92/98 (93,9%). Nhóm đối chứng cùng tầm nhưng chỉ có 1–10 điểm thì chỉ bắt được 18/38 (47,4%). Vậy lượng điểm như #25 là đủ để mô hình nhận ra, nên loại SNS và chốt MDL với mức tin cậy trung bình.

**Điều đã học:**
- Một con số trong một episode không đủ để chọn mã. Cần một nhóm so sánh (cùng tầm, cùng số điểm) hoặc so với v1 để biết lỗi là của v2, của mô hình nói chung hay của dữ liệu.
- "0 điểm trong hộp" có ba nghĩa khác nhau, cần ba phép đo khác nhau: cả cung góc mất điểm (cảm biến), tia bị vật chắn phía trước (bị che), hoặc tia đi xuyên qua chỗ hộp (nhãn thừa).
- Tôi cũng đã hai lần phải đính chính số liệu của chính mình (độ dài khoảng đứt dữ liệu, dải số miss theo frame) vì lúc đầu chỉ đo vài frame mẫu. Từ đó tôi luôn đo đủ mọi frame trước khi ghi vào bằng chứng.
