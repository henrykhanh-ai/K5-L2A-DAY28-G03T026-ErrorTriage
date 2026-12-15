# Tái lập số liệu — Nhóm G03T026

Lệnh đã chạy (dán nguyên văn):

```
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
python tools/repro_report.py --pack <gói> --out ket-qua/metrics_repro.md
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,38% | 83,38% | 0,00 điểm % | 5683/6816 | khớp trong sai số làm tròn |
| Recall | v2 | 79,78% | 79,78% | 0,00 điểm % | 5438/6816 | khớp trong sai số làm tròn |
| Precision | v1 | 96,83% | 96,83% | 0,00 điểm % | 5683/5869 | khớp trong sai số làm tròn |
| Precision | v2 | 95,86% | 95,86% | 0,00 điểm % | 5438/5673 | khớp trong sai số làm tròn |
| IDSW | v1 | 49 | 49 | 0 | số đếm: đổi pred ID giữa hai lần khớp liên tiếp của cùng track nhãn | khớp |
| IDSW | v2 | 94 | 94 | 0 | số đếm: đổi pred ID giữa hai lần khớp liên tiếp của cùng track nhãn | khớp |
| Frag | v1 | 207 | 207 | 0 | số đếm: Σ (số đoạn khớp liên tiếp − 1) trên mỗi track nhãn | khớp |
| Frag | v2 | 225 | 225 | 0 | số đếm: Σ (số đoạn khớp liên tiếp − 1) trên mỗi track nhãn | khớp |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán. IDSW và Frag là số đếm sự kiện.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% (1431/1662) | 98,7% (1431/1450) | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% (987/1079) | 100,0% (987/987) | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% (869/1155) | 86,4% (869/1006) | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% (1110/1422) | 98,7% (1110/1125) | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% (1286/1498) | 98,8% (1286/1301) | 9 | 41 |
| **Gộp** | 6816 | 5869 | 5683 | 83,4% (5683/6816) | 96,8% (5683/5869) | 49 | 207 |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% (1350/1662) | 98,0% (1350/1378) | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% (931/1079) | 98,9% (931/941) | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% (825/1155) | 85,1% (825/969) | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% (1071/1422) | 97,5% (1071/1099) | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% (1261/1498) | 98,1% (1261/1286) | 16 | 43 |
| **Gộp** | 6816 | 5673 | 5438 | 79,8% (5438/6816) | 95,9% (5438/5673) | 94 | 225 |

## Độ nhạy (mỗi dòng đổi đúng một yếu tố so với mốc)

| Cấu hình | Recall v1 | Recall v2 | v2 − v1 (điểm %) | Precision v1 / v2 | IDSW v1 / v2 | Frag v1 / v2 |
| --- | --- | --- | --- | --- | --- | --- |
| chỉ đổi: IoU 0,2 | 83,6% (5695/6816) | 80,0% (5450/6816) | -3,59 | 97,0% / 96,1% | 50 / 95 | 207 / 225 |
| mốc: IoU 0,3, đếm IDSW mọi lần đổi | 83,4% (5683/6816) | 79,8% (5438/6816) | -3,59 | 96,8% / 95,9% | 49 / 94 | 207 / 225 |
| chỉ đổi: IoU 0,4 | 83,1% (5664/6816) | 79,5% (5422/6816) | -3,55 | 96,5% / 95,6% | 49 / 94 | 214 / 229 |
| chỉ đổi: IoU 0,5 | 82,1% (5598/6816) | 78,6% (5359/6816) | -3,51 | 95,4% / 94,5% | 48 / 92 | 221 / 233 |
| chỉ đổi: consecutive_idsw bật | 83,4% (5683/6816) | 79,8% (5438/6816) | -3,59 | 96,8% / 95,9% | 27 / 51 | 207 / 225 |

Đọc bảng: nếu dấu của v2 − v1 giữ nguyên ở mọi ngưỡng, kết luận “v2 giảm recall” không phụ thuộc ngưỡng IoU.

## Ghi chú làm tròn

- Recall: thẻ báo cáo ghi giảm 3,6 điểm, trong khi hiệu từ hai số công bố đã làm tròn = -3,6 điểm %; hiệu tính bằng số đo chưa làm tròn (5438/6816 − 5683/6816) = -3,59 điểm % (làm tròn 1 chữ số: -3,6). Nếu thẻ báo cáo ghi một hiệu khác hai giá trị này, đó là do làm tròn từng số trước khi trừ hoặc do cách tính khác.
- Precision: thẻ báo cáo ghi giảm 1,0 điểm, trong khi hiệu từ hai số công bố đã làm tròn = -1,0 điểm %; hiệu tính bằng số đo chưa làm tròn (5438/5673 − 5683/5869) = -0,97 điểm % (làm tròn 1 chữ số: -1,0). Nếu thẻ báo cáo ghi một hiệu khác hai giá trị này, đó là do làm tròn từng số trước khi trừ hoặc do cách tính khác.

## Giao thức đã kiểm

- Ngưỡng IoU: BEV IoU ≥ 0,3 (mặc định evalkit, giống giao thức công bố).
- Cách khớp: tham lam theo IoU, cặp IoU cao nhất nhận trước, mỗi frame riêng.
- Có xét class không: không (class-agnostic).
- Cách gộp sequence: cộng tử số và mẫu số của 5 sequence rồi mới chia.
- Nếu có số không khớp công bố: xem bảng độ nhạy, mỗi dòng chỉ đổi một yếu tố (`--iou`, `--consecutive-idsw`).

