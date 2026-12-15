# Exit ticket — Nguyễn Thị Thúy An, nhóm G03T026

1. Một phép đo phân biệt lỗi do nhãn với lỗi do mô hình khi cả hai cùng cho ra một episode miss, và vì sao:

Đếm số điểm LiDAR trong hộp nhãn, rồi so với tỉ lệ mô hình bắt được các vật cùng điều kiện (cùng tầm xa, cùng số điểm). Nếu hộp có 0 điểm, kiểm thêm phía sau hộp theo hướng nhìn có điểm hay không.

- Ví dụ #25: hộp có 48–57 điểm ở ~47 m, trong khi xe con cùng tầm, cùng số điểm được v2 bắt 91/98 (92,9%). Dữ liệu đủ mà mô hình vẫn sót, nên là lỗi mô hình.
- Với L1215 và L1223: 0 điểm trong hộp nhưng phía sau hộp vẫn có điểm. Tia đi xuyên qua chỗ đó mà không chạm vật, nên không có xe, là nhãn thừa.

Vì sao: LiDAR độc lập với cả người gán nhãn lẫn mô hình, nên dùng nó làm trọng tài được.

2. Vì sao dùng episode thay cho từng frame lỗi làm đơn vị phân tích? Ví dụ trong dữ liệu của nhóm mà đếm theo frame cho kết luận khác với đếm theo episode:

Một nguyên nhân thường kéo dài nhiều frame liên tiếp trên cùng một track. Đếm theo frame sẽ đếm một nguyên nhân thành nhiều lần, làm phình những lỗi kéo dài.

Ví dụ: vùng cảm biến mất điểm ở seq 04 (f10–24, cung 5°–115°) chiếm 237/1378 frame-lỗi miss của v2 (17,2%), nhưng chỉ 99/724 episode miss (13,7%). Đếm theo frame sẽ thổi phồng phần SNS thêm 3,5 điểm. Ngược lại, #25 bỏ sót chập chờn ở frame 32, 34, 37 là 3 frame-lỗi nhưng chỉ 1 episode, tức một nguyên nhân duy nhất.

3. Một kết luận của nhóm mà bạn chưa chắc chắn, và phép đo nào sẽ làm nó chắc chắn hơn:

Nhóm quyết định không xóa 7 track nghi nhãn thừa (kích thước tuyệt đối không đổi, đứng yên, 0 điểm suốt 5 frame), vì có dải 29–248 điểm phía trước hộp, nghĩa là có thể xe bị che.

Tôi chưa chắc, vì trong 780 track nhãn, chỉ 9 track xe con có kiểu đều tăm tắp như vậy, và 2 track cùng kiểu đã được chứng minh là nhãn thừa.

Phép đo làm chắc hơn: vì các hộp đứng yên còn xe thu di chuyển, hướng nhìn tới hộp thay đổi qua từng frame. Tìm frame có góc nhìn không bị vật chắn, hoặc frame ngay trước và sau track. Nếu ở đó tia đi xuyên qua chỗ hộp mà không có điểm, thì là nhãn thừa. Đối chiếu ảnh camera cùng thời điểm sẽ chốt được hẳn.
