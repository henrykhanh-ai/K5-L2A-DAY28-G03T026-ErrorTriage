# Exit ticket — Nguyễn Duy Khánh, nhóm G03T026

1. Một phép đo phân biệt lỗi do nhãn với lỗi do mô hình khi cả hai cùng cho ra một episode miss, và vì sao:

   Đếm điểm LiDAR trong hộp nhãn, rồi xem v1 có khớp chính hộp đó không. Nếu hộp có nhiều điểm và v1 khớp mà v2 không khớp, thì vật có thật và nhãn đủ tốt để một mô hình bắt được, nên lỗi thuộc mô hình (MDL). Ví dụ class 5 ở hộp từ 50 điểm trở lên: v1 khớp 96,0%, v2 chỉ 27,2% (n=151). Nếu hộp có 0 điểm, cả hai bản cùng bỏ sót (recall 7,1% và 6,9% trên 649 hộp) và cần đo tiếp hình quạt hướng tới hộp. Phía trước trống mà phía sau có điểm nghĩa là tia đi xuyên chỗ hộp, không có vật, nên lỗi thuộc nhãn (LBL). Ở 2 nhãn thừa nhóm đã xóa, phía trước có 0–4 điểm, phía sau có 9–23 điểm. Phía trước có dải điểm dày (29–248 điểm) thì vật bị che (SNS), chưa phải lỗi nhãn.

2. Vì sao dùng episode thay cho từng frame lỗi làm đơn vị phân tích? Ví dụ trong dữ liệu của nhóm mà đếm theo frame cho kết luận khác với đếm theo episode:

   Một nguyên nhân thường kéo dài nhiều frame liên tiếp trên cùng một track. Đếm theo frame thì một lỗi dài bị tính nhiều lần, còn đếm theo episode thì mỗi lỗi tính một lần. Trong gói của nhóm có 1009 episode, tương ứng 2033 frame lỗi. Theo episode, lỗi đổi ID (124) nhiều gấp 3,4 lần lỗi kích thước (36). Theo frame, kích thước (149) lại nhiều hơn đổi ID (143), vì mỗi episode kích thước dài trung bình 4,1 frame, còn đổi ID chỉ khoảng 1,2. Tương tự, miss/fp ngắn dưới 3 frame chiếm 63% số episode (637/1009) nhưng chỉ 37% số frame (759/2033).

3. Một kết luận của nhóm mà bạn chưa chắc chắn, và phép đo nào sẽ làm nó chắc chắn hơn:

   Nhóm giữ 7 track class 1 có kích thước cố định, 0 điểm trong hộp, và kết luận là xe bị che (SNS), vì phía trước hộp có dải 29–248 điểm. Trong khi đó, 2 track cùng mẫu đã bị xóa như nhãn thừa. LiDAR chỉ cho biết có vật chắn tia, không cho biết sau vật chắn có xe hay không. Phép đo làm kết luận chắc hơn: xem ảnh camera ở đúng các frame đó, chiếu hộp nhãn lên ảnh và kiểm có xe ở vị trí hộp không. Thêm nữa, kiểm xem track có tiếp tục ở frame sau khi vật chắn đi qua không: xe thật sẽ có điểm trở lại, nhãn thừa thì không.
