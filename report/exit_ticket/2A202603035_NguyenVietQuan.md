# Exit ticket — Nguyễn Việt Quân, nhóm G03T026


1. Một phép đo phân biệt lỗi do nhãn với lỗi do mô hình khi cả hai cùng cho ra một episode miss, và vì sao:

Đếm số điểm LiDAR trong hộp nhãn rồi so với v1 cùng frame. Nếu hộp có nhiều điểm (khoảng 20 điểm trở lên) và v1 bắt được còn v2 thì không, lỗi nằm ở mô hình. Nếu hộp có 0 điểm, không có v1 hay v2 nào bắt được, và hộp đứng yên qua nhiều frame thì nghi nhãn thừa hoặc nhãn sai. Lý do: trên toàn bộ dữ liệu, ở 30–45 m cả hai bản chỉ mất vật khi dưới 10 điểm (khoảng 20% khớp), còn từ 20–29 điểm thì v1 khớp 92% (287/313) và v2 83% (260/313). Nên có đủ điểm mà v2 vẫn sót thì không thể đổ cho cảm biến, và v1 đúng cùng chỗ cho thấy nhãn ổn.

2. Vì sao dùng episode thay cho từng frame lỗi làm đơn vị phân tích? Ví dụ trong dữ liệu của nhóm mà đếm theo frame cho kết luận khác với đếm theo episode:

Một sự cố thật chỉ là một việc, nhưng kéo dài nhiều frame sẽ bị đếm nhiều lần nếu đếm theo frame. Ví dụ: có một episode lỗi kích thước kéo dài 18 frame, nên đếm theo frame nó nặng gấp 18 lần một lần đổi ID chỉ 1 frame, trong khi cả hai đều là một nguyên nhân gốc cần gán một lần. Ngoài ra v2 có 1009 episode so với 806 của v1 (tăng 25%), nhưng đếm theo hộp nhãn thì v2 chỉ mất 245 hộp trên 6816 (83,4% xuống 79,8%), nên hai cách nhìn cho độ lớn khác nhau. Episode cũng cho phép gán một mã nguyên nhân cho một sự cố, không phải cho từng frame.

3. Một kết luận của nhóm mà bạn chưa chắc chắn, và phép đo nào sẽ làm nó chắc chắn hơn:

Kết luận "v2 giảm recall chủ yếu do người đi bộ (class 5) là lỗi mô hình" (class 5 giảm từ 84,5% xuống 44,3%, chiếm khoảng 86% mức giảm). Em chưa chắc vì chưa rõ v2 kém ở người đi bộ do mô hình hay do dữ liệu huấn luyện ít, hay do ngưỡng score riêng cho class 5. Phép đo để chắc hơn: so recall class 5 theo khoảng cách và số điểm giữa v1 và v2, và xem phân bố score của các hộp class 5 mà v2 bỏ sót.
