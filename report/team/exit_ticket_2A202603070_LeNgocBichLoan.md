# Exit ticket — Lê Ngọc Bích Loan, nhóm G03T026

1. Một phép đo phân biệt lỗi do nhãn với lỗi do mô hình khi cả hai cùng cho ra một episode miss, và vì sao:

Tôi đo số điểm LiDAR trong hộp nhãn ở từng frame của episode. Số điểm này không phụ thuộc vào dự đoán của mô hình nên là căn cứ độc lập để kiểm tra nhãn.
- Hộp có nhiều điểm và ôm đúng cụm điểm: có vật thật, nên nghiêng về lỗi mô hình. Ví dụ #31 có trung vị 72 điểm nhưng v2 khớp 0/8 frame, trong khi v1 khớp 5/8 trên cùng các hộp.
- Hộp không có điểm, hoặc cụm điểm nằm lệch ra ngoài hộp: nghi lỗi nhãn.
Giới hạn: 0 điểm chưa đủ để kết luận lỗi nhãn, vì vật có thể bị che. Khi đó cần xem thêm điểm phía trước hộp và ảnh camera.

2. Vì sao dùng episode thay cho từng frame lỗi làm đơn vị phân tích? Ví dụ trong dữ liệu của nhóm mà đếm theo frame cho kết luận khác với đếm theo episode:

Các frame lỗi liền nhau trên cùng một track thường có chung nguyên nhân. Đếm từng frame sẽ tính một nguyên nhân nhiều lần, làm lỗi kéo dài trông phổ biến hơn thực tế.
Ví dụ trên toàn bộ dữ liệu v2: đếm theo episode, lỗi id nhiều gấp 3,4 lần lỗi size (124 so với 36). Đếm theo frame, hai loại gần bằng nhau và size còn nhỉnh hơn (143 so với 149), vì mỗi episode size kéo dài trung bình 4,1 frame, còn id chỉ 1,2 frame.
Nếu chỉ đếm frame, tôi sẽ kết luận hai lỗi phổ biến như nhau. Số frame vẫn có ích để biết lỗi kéo dài bao lâu.

3. Một kết luận của nhóm mà bạn chưa chắc chắn, và phép đo nào sẽ làm nó chắc chắn hơn:

Tôi chưa chắc về #35, hiện gán SNS (mã tạm). Hộp nhãn xe có 0 điểm ở cả 5 frame, v1 và v2 đều khớp 0/5. Có 28–94 điểm trong 5 m ngay trước hộp và không có điểm nào phía sau, phù hợp với xe bị che. Tuy nhiên không có điểm nào xác nhận có xe thật, nên vẫn có thể là nhãn thừa (LBL).
Phép đo cần làm: xem ảnh camera f7–f11, ưu tiên f8–f9. Có xe đúng vị trí nhưng bị che thì giữ SNS; không có xe hoặc xe ở vị trí khác thì chuyển LBL.
