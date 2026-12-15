# Cắt lát — Nhóm G03T026

Mỗi ô recall ghi tỉ lệ và tử số/mẫu số. Mẫu số dưới 30 ghi “ít mẫu”. Cùng một tập hộp nhãn cho v1 và v2; một hộp vào tử số khi `lab_match >= 0`.

Tổng: 6816 hộp nhãn. Recall v1 83,4% (5683/6816), v2 79,8% (5438/6816).

## Khoảng cách

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | v2 − v1 (điểm %) |
| --- | --- | --- | --- | --- |
| Khoảng cách 0–10 m | khoảng cách BEV từ tâm hộp nhãn tới xe thu, √(x²+y²) | 92,3% (492/533) | 91,2% (486/533) | -1,1 |
| Khoảng cách 10–20 m | khoảng cách BEV từ tâm hộp nhãn tới xe thu, √(x²+y²) | 89,2% (1044/1171) | 80,8% (946/1171) | -8,4 |
| Khoảng cách 20–30 m | khoảng cách BEV từ tâm hộp nhãn tới xe thu, √(x²+y²) | 84,8% (1077/1270) | 79,1% (1004/1270) | -5,7 |
| Khoảng cách 30–50 m | khoảng cách BEV từ tâm hộp nhãn tới xe thu, √(x²+y²) | 83,2% (1985/2386) | 80,4% (1919/2386) | -2,8 |
| Khoảng cách >50 m | khoảng cách BEV từ tâm hộp nhãn tới xe thu, √(x²+y²) | 74,5% (1085/1456) | 74,4% (1083/1456) | -0,1 |
| **Kiểm tổng** | các dải không chồng nhau | 5683/6816 | 5438/6816 | — |

## Class

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | v2 − v1 (điểm %) |
| --- | --- | --- | --- | --- |
| Class 1 | cls = 1 của hộp nhãn | 82,8% (3808/4597) | 82,4% (3787/4597) | -0,5 |
| Class 2 | cls = 2 của hộp nhãn | 91,0% (202/222) | 91,0% (202/222) | 0,0 |
| Class 3 | cls = 3 của hộp nhãn | 80,6% (125/155) | 80,6% (125/155) | 0,0 |
| Class 4 | cls = 4 của hộp nhãn | 83,9% (1107/1320) | 82,8% (1093/1320) | -1,1 |
| Class 5 | cls = 5 của hộp nhãn | 84,5% (441/522) | 44,3% (231/522) | -40,2 |
| **Kiểm tổng** | các dải không chồng nhau | 5683/6816 | 5438/6816 | — |

## Điểm LiDAR trong hộp nhãn

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | v2 − v1 (điểm %) |
| --- | --- | --- | --- | --- |
| 0 điểm LiDAR | n_points của src=label | 7,1% (46/649) | 6,9% (45/649) | -0,2 |
| 1–7 điểm LiDAR | n_points của src=label | 11,3% (27/239) | 10,9% (26/239) | -0,4 |
| 8–19 điểm LiDAR | n_points của src=label | 93,8% (1010/1077) | 91,5% (985/1077) | -2,3 |
| 20–49 điểm LiDAR | n_points của src=label | 91,5% (1353/1479) | 85,3% (1262/1479) | -6,2 |
| ≥50 điểm LiDAR | n_points của src=label | 96,3% (3247/3372) | 92,5% (3120/3372) | -3,8 |
| Hộp thiếu support | không có dòng src=label trong support.csv (thiếu support) | — (0/0) | — (0/0) | — |
| < 8 điểm LiDAR (gộp 0 và 1–7) | 0 ≤ n_points ≤ 7, không gồm hộp thiếu support | 8,2% (73/888) | 8,0% (71/888) | -0,2 |
| **Kiểm tổng** | các dải không chồng nhau | 5683/6816 | 5438/6816 | — |

## Vị trí trong sequence

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | v2 − v1 (điểm %) |
| --- | --- | --- | --- | --- |
| Đầu sequence | frame thuộc 1/3 đầu của sequence | 88,0% (2427/2758) | 83,8% (2310/2758) | -4,2 |
| Giữa sequence | frame thuộc 1/3 giữa của sequence | 83,2% (1808/2174) | 79,2% (1722/2174) | -4,0 |
| Cuối sequence | frame thuộc 1/3 cuối của sequence | 76,9% (1448/1884) | 74,6% (1406/1884) | -2,2 |
| **Kiểm tổng** | các dải không chồng nhau | 5683/6816 | 5438/6816 | — |

## Gần khoảng đứt dữ liệu

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | v2 − v1 (điểm %) |
| --- | --- | --- | --- | --- |
| Gần khoảng đứt | frame g−1 hoặc g quanh mỗi khoảng đứt trước frame g | 93,2% (544/584) | 88,2% (515/584) | -5,0 |
| Xa khoảng đứt | các frame còn lại | 82,5% (5139/6232) | 79,0% (4923/6232) | -3,5 |
| **Kiểm tổng** | các dải không chồng nhau | 5683/6816 | 5438/6816 | — |

## Theo sequence

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | v2 − v1 (điểm %) |
| --- | --- | --- | --- | --- |
| sequence_01 | toàn bộ hộp nhãn của sequence | 86,1% (1431/1662) | 81,2% (1350/1662) | -4,9 |
| sequence_02 | toàn bộ hộp nhãn của sequence | 91,5% (987/1079) | 86,3% (931/1079) | -5,2 |
| sequence_03 | toàn bộ hộp nhãn của sequence | 75,2% (869/1155) | 71,4% (825/1155) | -3,8 |
| sequence_04 | toàn bộ hộp nhãn của sequence | 78,1% (1110/1422) | 75,3% (1071/1422) | -2,7 |
| sequence_05 | toàn bộ hộp nhãn của sequence | 85,8% (1286/1498) | 84,2% (1261/1498) | -1,7 |
| **Kiểm tổng** | các dải không chồng nhau | 5683/6816 | 5438/6816 | — |

## Lát chéo class × khoảng cách

Mỗi ô: recall v1 → recall v2 (mẫu số). Dùng để tránh quy cho một yếu tố khi yếu tố khác đi kèm (ví dụ class nhỏ thường ở xa và ít điểm).

| Class | 0-10 | 10-20 | 20-30 | 30-50 | >50 |
| --- | --- | --- | --- | --- | --- |
| 1 | 92,8% → 92,0% (n=460) | 88,3% → 87,2% (n=758) | 82,7% → 82,5% (n=844) | 81,3% → 80,9% (n=1490) | 76,7% → 76,7% (n=1045) |
| 2 | 100,0% → 100,0% (n=6) · ít mẫu | 100,0% → 100,0% (n=38) | 97,2% → 97,2% (n=36) | 87,8% → 87,8% (n=82) | 85,0% → 85,0% (n=60) |
| 3 | 77,8% → 77,8% (n=9) · ít mẫu | 100,0% → 100,0% (n=14) · ít mẫu | 82,1% → 82,1% (n=28) · ít mẫu | 80,8% → 80,8% (n=52) | 75,0% → 75,0% (n=52) |
| 4 | 88,6% → 84,1% (n=44) | 88,5% → 86,8% (n=243) | 87,9% → 87,2% (n=265) | 86,0% → 85,3% (n=544) | 67,9% → 67,0% (n=224) |
| 5 | 92,9% → 92,9% (n=14) · ít mẫu | 91,5% → 18,6% (n=118) | 90,7% → 19,6% (n=97) | 87,6% → 62,4% (n=218) | 54,7% → 54,7% (n=75) |

## Lát chéo class × số điểm

Mỗi ô: recall v1 → recall v2 (mẫu số). Dùng để tránh quy cho một yếu tố khi yếu tố khác đi kèm (ví dụ class nhỏ thường ở xa và ít điểm).

| Class | 0 | 1-7 | 8-19 | 20-49 | >=50 | thiếu support |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 7,5% → 7,5% (n=492) | 11,0% → 11,0% (n=145) | 94,0% → 93,7% (n=583) | 91,2% → 90,9% (n=901) | 96,3% → 95,7% (n=2476) | — |
| 2 | 10,0% → 10,0% (n=10) · ít mẫu | — | 100,0% → 100,0% (n=2) · ít mẫu | 85,7% → 85,7% (n=14) · ít mẫu | 95,4% → 95,4% (n=196) | — |
| 3 | 0,0% → 0,0% (n=20) · ít mẫu | — | — | 85,7% → 85,7% (n=7) · ít mẫu | 93,0% → 93,0% (n=128) | — |
| 4 | 5,3% → 5,3% (n=95) | 9,7% → 9,7% (n=62) | 93,7% → 92,6% (n=349) | 91,1% → 90,3% (n=393) | 97,6% → 96,0% (n=421) | — |
| 5 | 9,4% → 6,2% (n=32) | 15,6% → 12,5% (n=32) | 93,0% → 79,7% (n=143) | 94,5% → 42,7% (n=164) | 96,0% → 27,2% (n=151) | — |

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

Ba lát có v2 − v1 âm nhất (mẫu số ≥ 30):

- Class 5: 84,5% (441/522) → 44,3% (231/522), -40,2 điểm %
- Khoảng cách 10–20 m: 89,2% (1044/1171) → 80,8% (946/1171), -8,4 điểm %
- 20–49 điểm LiDAR: 91,5% (1353/1479) → 85,3% (1262/1479), -6,2 điểm %

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

Lát có recall cả v1 và v2 thấp hơn recall v1 chung (83,4%) quá 10 điểm, mẫu số ≥ 30:

- 0 điểm LiDAR: v1 7,1% (46/649), v2 6,9% (45/649)
- 1–7 điểm LiDAR: v1 11,3% (27/239), v2 10,9% (26/239)
- < 8 điểm LiDAR (gộp 0 và 1–7): v1 8,2% (73/888), v2 8,0% (71/888)

Các dòng trên là số đo. Nhóm tự viết nhận định và kiểm bằng lát chéo trước khi kết luận nguyên nhân.

## Nhận xét của nhóm (T3)

Số hộp trong ô chéo tính lại từ tỉ lệ và n của bảng chéo; tổng các ô khớp với bảng một chiều.

**1. Mức giảm recall dồn gần hết vào class 5.** Class 5 giảm từ 84,5% (441/522) xuống 44,3% (231/522), mất 210 hộp. Đó là 210/245 = 85,7% số hộp "chỉ v1 khớp"; class 1 mất 21 hộp, class 4 mất 14 hộp, class 2 và 3 không đổi. Bỏ class 5 ra, recall v1 → v2 chỉ còn 83,29% (5242/6294) → 82,73% (5207/6294), giảm 0,56 điểm thay vì 3,59.

**2. Lát chéo làm thay đổi kết luận về khoảng cách và số điểm.** Nhìn bảng một chiều, dải 10–20 m (−8,4 điểm) và 20–49 điểm LiDAR (−6,2 điểm) trông như hai yếu tố riêng. Lát chéo cho thấy cả hai chủ yếu là class 5: ở 10–20 m class 5 mất 86/98 hộp, bỏ class 5 thì dải này chỉ giảm 1,1 điểm (936/1053 → 924/1053); ở 20–49 điểm class 5 mất 85/91 hộp, bỏ class 5 thì chỉ giảm 0,5 điểm (1198/1315 → 1192/1315). Vậy khoảng cách và số điểm không phải nguyên nhân độc lập của mức giảm.

**3. Class 5 hỏng ở chỗ dữ liệu tốt, không phải chỗ dữ liệu thưa.** Trong class 5, v2 mất 104 hộp ở dải ≥ 50 điểm (96,0% → 27,2%, n=151) và 85 hộp ở 20–49 điểm (94,5% → 42,7%, n=164), nhưng gần như không đổi ở < 8 điểm. Theo khoảng cách, class 5 sụt mạnh ở 10–20 m (91,5% → 18,6%, n=118) và 20–30 m (90,7% → 19,6%, n=97), giảm vừa ở 30–50 m (87,6% → 62,4%, n=218), và không đổi ở 0–10 m (ít mẫu) và > 50 m (54,7%, n=75). Hộp nhiều điểm, ở gần, mà v1 vẫn khớp trên cùng bộ nhãn: số liệu này không ủng hộ giả thuyết thiếu điểm (SNS) hay nhãn sai (LBL) cho mức giảm, và gợi ý giả thuyết thay đổi ở mô hình (MDL) với class 5. Đây là giả thuyết ở mức lát; T4 cần kiểm trên từng episode class 5 trong mẫu.

**4. Recall thấp ở cả hai bản nằm ở hộp ít điểm, không phải ở chênh lệch v1 → v2.** Hộp < 8 điểm có recall 8,2% (73/888) ở v1 và 8,0% (71/888) ở v2; riêng 649 hộp có 0 điểm LiDAR. Vì không có hộp nào chỉ v2 khớp, mọi hộp v1 bỏ sót cũng bị v2 bỏ sót: 815/1133 = 71,9% số hộp "không bản nào khớp" là hộp < 8 điểm. Đây là vấn đề chung của cả hai bản (cảm biến thưa hoặc nhãn đặt ở chỗ không có điểm), cần xem ở T4/T5, nhưng không giải thích được mức giảm 3,59 điểm.

**5. Các lát khác.** Mức giảm có mặt ở cả 5 sequence (−1,7 đến −5,2 điểm), phù hợp với một thay đổi chung của mô hình hơn là lỗi của riêng một sequence. Cuối sequence có recall thấp ở cả hai bản (76,9% và 74,6%) nhưng mức giảm nhỏ nhất (−2,2 điểm); chưa tách ảnh hưởng của khoảng cách nên chưa kết luận.

## Phân tích theo thời gian và khoảng đứt dữ liệu

Lệnh: `python tools/time_report.py --pack student_pack` (bảng đầy đủ theo frame giữ nội bộ).
Gần khoảng đứt = frame g−1 và g quanh mỗi khoảng đứt trước frame g. Tỉ lệ là tỉ lệ **miss của v2** (hộp nhãn không khớp).

| Sequence | Miss v2 gần khoảng đứt (a/b) | Miss v2 phần còn lại (a/b) | Nhận xét |
| --- | --- | --- | --- |
| sequence_01 | không có khoảng đứt (đối chứng) | 18,8% (312/1662) | Mức nền khi không có khoảng đứt |
| sequence_02 | 15,2% (10/66) | 13,6% (138/1013) | Gần đứt cao hơn 1,6 điểm; 66 hộp, chênh lệch quá nhỏ để kết luận |
| sequence_03 | 10,1% (14/138) | 31,1% (316/1017) | Gần đứt thấp hơn 21,0 điểm; phần còn lại có miss cao nhất 5 sequence |
| sequence_04 | 17,5% (18/103) | 25,2% (333/1319) | Gần đứt thấp hơn 7,7 điểm |
| sequence_05 | 9,7% (27/277) | 17,2% (210/1221) | Gần đứt thấp hơn 7,5 điểm |
| Gộp 4 sequence có khoảng đứt | 11,8% (69/584) | 21,8% (997/4570) | Gần đứt thấp hơn 10,0 điểm |

Kiểm tổng: 312 + 69 + 997 = 1378 hộp miss v2 = 6816 − 5438; 1662 + 584 + 4570 = 6816 hộp nhãn.

Kiểm giả thuyết lệch frame: so tỉ lệ khớp của nhãn frame f với dự đoán frame f−1, f, f+1 (đã bù chuyển động bằng ego, bỏ cặp vắt qua khoảng đứt), theo khối ≤ 6 frame, cả v1 và v2. Kết quả: **không khối nào** khớp tốt hơn ở độ lệch ≠ 0.

Nhận xét: Ở 3 trên 4 sequence có khoảng đứt, miss v2 gần khoảng đứt thấp hơn phần còn lại; gộp lại thấp hơn 10,0 điểm (11,8% so với 21,8%). Sequence 02 là ngoại lệ duy nhất, chỉ cao hơn 1,6 điểm trên 66 hộp. Cùng với việc không thấy lệch frame, số liệu **không ủng hộ** giả thuyết khoảng đứt hay lệch thời gian (PRC) là nguyên nhân chính của mức giảm recall. Mức giảm v1 → v2 gần khoảng đứt là −5,0 điểm (29/584 hộp) so với −3,5 điểm ở phần còn lại (216/6232), chênh 1,5 điểm trên 29 hộp, quá nhỏ để đổi kết luận. Giới hạn: đây là tỉ lệ miss của riêng v2, chưa tách phần v1 cũng miss; nội dung cảnh quanh khoảng đứt có thể khác phần còn lại (số vật thể, khoảng cách), nên chưa loại hẳn PRC cho từng episode riêng lẻ.

## Độ nhạy theo định nghĩa khoảng đứt và theo vị trí frame (phần của Quân)

Hai cách định nghĩa "gần khoảng đứt" cho cùng kết luận. Cách hẹp (bảng "Gần khoảng đứt dữ liệu" ở trên): frame g−1 và g. Cách của cờ `near_gap` trong evalkit (dùng trong bằng chứng episode ở T4): frame g−2 đến g+1, g là frame có `ego.T` = null, bỏ frame 0.

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | v2 − v1 (điểm %) |
| --- | --- | --- | --- | --- |
| Gần khoảng đứt (cửa sổ evalkit) | frame g−2 đến g+1 | 89,9% (968/1077) | 85,7% (923/1077) | −4,2 |
| Xa khoảng đứt (cửa sổ evalkit) | các frame còn lại | 82,2% (4715/5739) | 78,7% (4515/5739) | −3,5 |
| Frame 0–14 | vị trí frame trong sequence | 88,7% (1837/2070) | 84,5% (1750/2070) | −4,2 |
| Frame 15–29 | vị trí frame trong sequence | 82,1% (1742/2121) | 77,4% (1641/2121) | −4,8 |
| Frame 30–44 | vị trí frame trong sequence | 82,7% (1038/1255) | 80,6% (1011/1255) | −2,2 |
| Frame 45–59 | vị trí frame trong sequence | 77,8% (1066/1370) | 75,6% (1036/1370) | −2,2 |
| **Kiểm tổng** | mỗi nhóm lát không chồng nhau | 5683/6816 | 5438/6816 | — |

Theo sequence, cửa sổ evalkit (v1 → v2):

| Sequence | Gần khoảng đứt | Xa khoảng đứt |
| --- | --- | --- |
| sequence_01 | không có khoảng đứt | 86,1% (1431/1662) → 81,2% (1350/1662) |
| sequence_02 | 91,9% (114/124) → 88,7% (110/124) | 91,4% (873/955) → 86,0% (821/955) |
| sequence_03 | 82,9% (218/263) → 76,0% (200/263) | 73,0% (651/892) → 70,1% (625/892) |
| sequence_04 | 89,9% (161/179) → 82,7% (148/179) | 76,3% (949/1243) → 74,3% (923/1243) |
| sequence_05 | 93,0% (475/511) → 91,0% (465/511) | 82,2% (811/987) → 80,6% (796/987) |

Theo khoảng cách frame tới khoảng đứt gần nhất (v1 → v2, không gồm sequence_01): |f−g| = 0: 92,6% (263/284) → 89,1% (253/284); = 1: 87,0% (494/568) → 83,3% (473/568); = 2: 87,7% (370/422) → 83,9% (354/422); = 3: 84,7% (321/379) → 81,0% (307/379); ≥ 4: 80,1% (2804/3501) → 77,1% (2701/3501).

Nhận xét: Với cả hai định nghĩa, recall gần khoảng đứt cao hơn xa khoảng đứt ở cả hai bản (cửa sổ evalkit: 89,9% so với 82,2% ở v1; 85,7% so với 78,7% ở v2), và mức giảm v2 − v1 chênh không nhiều (−4,2 so với −3,5 điểm). Sequence_01 không có khoảng đứt mà v2 vẫn giảm 4,9 điểm. Kết luận "khoảng đứt không giải thích được mức giảm" không phụ thuộc cách chọn cửa sổ. Recall giảm dần theo vị trí frame ở cả hai bản (frame 0–14: 88,7% → frame 45–59: 77,8% ở v1); mức giảm v2 − v1 lớn hơn ở nửa đầu (−4,2 và −4,8) so với nửa sau (−2,2), nhưng chưa tách ảnh hưởng của class và khoảng cách nên chưa kết luận về nguyên nhân.

## So từng hộp nhãn giữa v1 và v2

| Cả hai khớp | Chỉ v1 | Chỉ v2 | Không bản nào | Tổng |
| --- | --- | --- | --- | --- |
| 5438 | 245 | 0 | 1133 | 6816 |

Recall v2 − v1 = (chỉ v2 − chỉ v1) / tổng = (0 − 245) / 6816 = −3,59 điểm %, khớp với metrics_repro.md.
Bảng bốn ô chỉ mô tả chênh lệch; nó không tự chứng minh nguyên nhân.

Nhận xét: Toàn bộ mức giảm recall đến từ 245 hộp (3,6% số hộp nhãn) mà v1 khớp còn v2 không; v2 không khớp thêm hộp nào v1 bỏ sót. 1133 hộp (16,6%) không bản nào khớp: phần này hạ recall của cả hai bản như nhau, không góp vào chênh lệch v1 → v2. Vì v1 và v2 chấm trên cùng một bộ nhãn, nếu nhãn sai là nguyên nhân thì cần giải thích vì sao lỗi nhãn chỉ làm v2 mất 245 hộp này mà v1 vẫn khớp. Theo mục 1, 210/245 hộp này là class 5. Phép đo tiếp theo ở T4: các episode class 5 trong mẫu 40.


