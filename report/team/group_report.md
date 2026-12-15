# Báo cáo gửi đội mô hình — Nhóm G03T026

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Recall gộp của v2 thấp hơn v1 3,59 điểm (83,38% → 79,78%) và recall có trọng số thấp hơn 7,40 điểm (83,57% → 76,18%), dồn vào class 5 (210/245 hộp chỉ v1 khớp), cùng IDSW tăng 49 → 94. Quyết định: REWORK mô hình v2, RELEASE có điều kiện bộ nhãn sau 7 thao tác sửa, HOLD các đoạn dữ liệu cảm biến và đoạn quy trình (PRC). *(Nguồn: decision.md, slices.md)*

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83,38% (5683 / 6816 hộp nhãn), v2 = 79,78% (5438 / 6816 hộp nhãn). Chênh lệch = −3,59 điểm phần trăm.
Số tái lập khớp số công bố (83,4% → 79,8%; precision 96,8% → 95,9%; IDSW 49 → 94; Frag 207 → 225). Thẻ báo cáo ghi precision giảm 1,0 điểm: số chưa làm tròn 96,83% − 95,86% = 0,97 điểm; 0,9 chỉ là hiệu của hai số đã làm tròn.

So cùng hộp nhãn giữa hai bản (labels.csv dùng chung): cả hai khớp 5438, chỉ v1 khớp 245, chỉ v2 khớp 0, không bản nào khớp 1133. Toàn bộ mức giảm đến từ 245 hộp v1 khớp mà v2 không khớp: (0 − 245) / 6816 = −3,59 điểm.

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | 30 | 40 |
| LBL | 3 | 40 |
| SNS | 6 | 40 |
| PRC | 1 | 40 |

Mẫu 40 episode (trên tổng 1009) ưu tiên loại id/cls/yaw/size, nên tỉ lệ nguyên nhân trong mẫu không đại diện cho toàn bộ episode. Cách quy phần chênh lệch cho từng nguyên nhân và giả định: trong mẫu, 13 episode `id` gán MDL vì v2 hoán đổi ID giữa hai vật gần nhau khi v1 giữ được; 6/6 episode `size` ở class 3 có chiều dài v2 chỉ bằng 0,61–0,64 lần nhãn; class 5 chiếm 210/245 hộp chỉ v1 khớp (nguồn: decision.md, slices.md).

**Giả định và giới hạn.** Mẫu 40 episode không đại diện theo tỷ lệ cho 1009 episode, vì công cụ ưu tiên một số loại lỗi. Nhóm `id/cls/yaw/size` chiếm 24/40 (60%) mẫu nhưng chỉ 191/1009 (19%) toàn bộ. Có 637/1009 episode (63%) là `miss/fp` ngắn dưới 3 frame và không có episode nào trong mẫu. Vì vậy mẫu dùng để hiểu cơ chế lỗi, không dùng để suy ra tỷ lệ nguyên nhân. Các tỷ lệ ở trên được tính trên toàn bộ dữ liệu. Nhóm giả định nhãn đủ tốt để so v1 với v2 trên cùng hộp, dù nhãn cũng có lỗi. Một số mã còn tạm vì chưa đối chiếu ảnh camera.

## Căn cứ sửa nhãn

Đã sửa 7 lỗi có bằng chứng LiDAR (`fixes.csv`, tag `fixes-d28`): 3 yaw lật 180° một frame, 1 kích thước, 1 nhãn trùng, 2 nhãn thừa có tia đi xuyên hộp (phía trước 0–4 điểm, phía sau 9–23 điểm). Bỏ class 5, v2 chỉ giảm 0,56 điểm (5242/6294 → 5207/6294), nên nhãn không giải thích được mức giảm. *(Nguồn: decision.md, slices.md, fixes.csv)*

### Đã xét, không sửa

- 1 track thiếu hộp 5 frame giữa track (dự đoán có trên 1100 điểm): công cụ không có thao tác thêm hộp; bổ sung bằng công cụ gán nhãn.
- 1 track chiều dài nhãn 10,86 → 8,29 → 6,22 m: điểm chỉ chứng minh xe dài ≥ 8,0 m, chưa đủ để sửa.
- 7 track class 1 kích thước cố định, 0 điểm trong hộp, có dải 29–248 điểm sát phía trước (bị che): chưa phân biệt được với nhãn thừa; cần xem ảnh camera các frame này (có vật đúng vị trí thì giữ, không có thì xóa).

Cả 9 trường hợp để HOLD vì chưa đủ bằng chứng LiDAR để sửa. *(Nguồn: decision.md)*

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | v2 mất khả năng phát hiện class 5 (hộp nhiều điểm, ở gần) | Class 5: 84,5% (441/522) → 44,3% (231/522); 210/245 hộp chỉ v1 khớp; ≥ 50 điểm: 96,0% → 27,2% (n=151) | Sửa phát hiện class 5; nghiệm thu recall class 5 ≥ 441/522 | RẤT CAO, chặn phát hành (đề xuất, chờ Khánh xác nhận) |
| 2 | v2 hoán đổi ID giữa hai vật gần nhau | IDSW 49 → 94; 13 episode `id` gán MDL trong mẫu 40 | Sửa ghép track; nghiệm thu IDSW ≤ 49 | TRUNG BÌNH–CAO (đề xuất, chờ Khánh xác nhận) |
| 3 | v2 hồi quy kích thước class 3 | 6/6 episode `size`: chiều dài v2 = 0,61–0,64 lần nhãn; v1 lệch nhãn dưới 0,25 m | Sửa hồi quy kích thước; nghiệm thu chiều dài class 3 trung vị ≥ 0,95 lần nhãn | CAO, chặn phát hành (đề xuất, chờ Khánh xác nhận) |

**Phát hiện 1 — recall class 5 (ưu tiên RẤT CAO, chặn phát hành).** Recall class 5 giảm từ 441/522 = 84,5% xuống 231/522 = 44,3%. Class này mất 210 trong tổng 245 lần khớp bị giảm (86%), dù chỉ chiếm 522/6816 hộp nhãn (7,7%). Ở khoảng cách dưới 30 m và có từ 20 điểm LiDAR, v1 khớp 198/208 hộp còn v2 chỉ 53/208, nên thiếu điểm không giải thích được phần lớn mức giảm này.

**Phát hiện 2 — lỗi ghép track và IDSW (ưu tiên TRUNG BÌNH–CAO).** IDSW tăng từ 49 lên 94 (gấp 1,9 lần), trong đó class 1 tăng từ 39 lên 66. Ở v2, 51/94 lần đổi ID xảy ra giữa hai frame liền nhau (v1: 27/49), phù hợp với lỗi ghép track. 43 lần còn lại xảy ra sau khi track bị mất khớp, nên một phần có thể là hệ quả của bỏ sót. Vật vẫn được phát hiện, nhưng đổi ID làm sai lịch sử chuyển động và dự đoán quỹ đạo. Một số lần đổi ID có thể do ID nhãn sai, cần tách riêng.

**Phát hiện 3 — chiều dài class 3 (ưu tiên CAO, chặn phát hành).** v2 dự đoán chiều dài xe lớn chỉ bằng khoảng 62% nhãn (trung vị 0,619; v1 là 0,998), tức ngắn hơn khoảng 4,4 m. Lỗi có ở 125/125 hộp đã khớp, trên 30 track và cả 5 sequence, trong khi chiều rộng vẫn đúng. Recall không thấy lỗi này vì cả hai bản đều khớp 125/155 hộp ở IoU 0,3. Ở IoU 0,7, v1 khớp 124 hộp còn v2 khớp 0. Hộp ngắn hơn thật có thể làm xe thu đánh giá sai khoảng trống quanh xe lớn.

*Mức ưu tiên trên là đề xuất của Loan, chưa được Khánh xác nhận chính thức.*

## Recall có trọng số theo class

Trọng số theo class 1–5 = (1, 1, 1, 2, 3), dùng cùng một bộ cho v1 và v2. 

Lý do chọn trọng số: class 5 (người đi bộ) có trọng số 3 vì không có lớp vỏ bảo vệ, nên bỏ sót có thể gây hậu quả nặng nhất. Class 4 (xe hai bánh) có trọng số 2 vì người đi xe cũng dễ bị thương nhưng di chuyển theo làn dễ đoán hơn. Class 1–3 là ô tô và xe lớn, có trọng số 1. Với cùng bộ trọng số, recall giảm từ 7672/9180 = 83,57% (v1) xuống 6993/9180 = 76,18% (v2), tức giảm 7,40 điểm. Recall thường chỉ giảm 3,59 điểm (83,38% xuống 79,78%), nên che bớt mức suy giảm ở nhóm dễ bị thương. Trọng số là lựa chọn của nhóm, nhưng kết luận không phụ thuộc vào nó: với (1,1,1,2,2), recall vẫn giảm 5,4 điểm. *(Nguồn: decision.md; trọng số do nhóm chọn)*

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | 7672 | 9180 | 83,57% |
| v2 | 6993 | 9180 | 76,18% |

So với recall thường (−3,59 điểm): recall có trọng số giảm 7,40 điểm (83,57% → 76,18%). IDSW báo riêng: v1 49, v2 94 (tăng 45).

## Quyết định: REWORK mô hình v2; RELEASE có điều kiện bộ nhãn; HOLD dữ liệu cảm biến và đoạn quy trình PRC — điều kiện: nghiệm thu lại theo `ket-qua/decision.md`

Chi tiết trong `ket-qua/decision.md`.
