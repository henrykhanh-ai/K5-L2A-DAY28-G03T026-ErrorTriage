# Báo cáo gửi đội mô hình — Nhóm G03T026

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

…

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83,38% (5683 / 6816 hộp nhãn), v2 = 79,78% (5438 / 6816 hộp nhãn). Chênh lệch = −3,59 điểm phần trăm.
Số tái lập khớp số công bố (83,4% → 79,8%; precision 96,8% → 95,9%; IDSW 49 → 94; Frag 207 → 225). Thẻ báo cáo ghi precision giảm 1,0 điểm: số chưa làm tròn 96,83% − 95,86% = 0,97 điểm; 0,9 chỉ là hiệu của hai số đã làm tròn.

So cùng hộp nhãn giữa hai bản (labels.csv dùng chung): cả hai khớp 5438, chỉ v1 khớp 245, chỉ v2 khớp 0, không bản nào khớp 1133. Toàn bộ mức giảm đến từ 245 hộp v1 khớp mà v2 không khớp: (0 − 245) / 6816 = −3,59 điểm.

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | … | 40 |
| LBL | … | 40 |
| SNS | … | 40 |
| PRC | … | 40 |

Mẫu 40 episode (trên tổng 1009) ưu tiên loại id/cls/yaw/size, nên tỉ lệ nguyên nhân trong mẫu không đại diện cho toàn bộ episode. Cách quy phần chênh lệch cho từng nguyên nhân và giả định: …

## Căn cứ sửa nhãn

…

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | … | … | … | … |
| 2 | … | … | … | … |
| 3 | … | … | … | … |

## Recall có trọng số theo class

Trọng số và lý do: …

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | … | … | … |
| v2 | … | … | … |

So với recall thường (−3,59 điểm): … IDSW báo riêng: v1 49, v2 94 (tăng 45).

## Quyết định: … — điều kiện: …

Chi tiết trong `ket-qua/decision.md`.
