# Báo cáo cá nhân · Day 28

- MSSV: 2A202603055
- Họ và tên: Nguyễn Duy Khánh
- Mã nhóm và vai trò: G03T026 · P1 · Trưởng đánh giá, chủ repo

## Việc đã thực hiện

- **T0–T1 · Repo và mẫu.** Tạo repo nhóm, mời ba thành viên quyền Write; chạy `check_setup.py` (kết quả “Sẵn sàng.”) và tạo mẫu 40 episode bằng `evalkit --sample G03T026` (40 trên tổng 1009, `ket-qua/sample40.json`).
- **T2 · Tái lập số liệu** (`ket-qua/metrics_repro.md`). Recall v1 83,38% (5683/6816) → v2 79,78% (5438/6816); precision 96,83% (5683/5869) → 95,86% (5438/5673); IDSW 49 → 94; Frag 207 → 225.
- **T3 · Cắt lát** (`ket-qua/slices.md`). Lát theo khoảng cách, class, số điểm LiDAR, vị trí, khoảng đứt, sequence và hai bảng chéo; so từng hộp nhãn giữa hai bản (cả hai khớp 5438, chỉ v1 245, chỉ v2 0, không bản nào 1133). Ghép phần độ nhạy theo định nghĩa khoảng đứt và vị trí frame của Quân sau khi kiểm lại số.
- **T4 · Phân loại #1–10** (`ket-qua/triage.json`): 9 MDL, 1 SNS. Mỗi mục ghi số điểm LiDAR, khoảng cách, kết quả v1 và v2 trên cùng hộp nhãn và lý do loại các mã còn lại. Phản biện #31–35 của Loan qua ba bản, nghiệm thu #31–40.
- **T5 · Hỗ trợ sửa nhãn.** Đo điểm LiDAR cho các ứng viên An đưa ra; kiểm 7 thao tác của `ket-qua/fixes.csv` trên gói dữ liệu (0 lỗi) và gắn tag `fixes-d28`.
- **T6 · Quyết định.** Đề xuất trọng số (1,1,1,2,3): recall có trọng số 83,57% (7672/9180) → 76,18% (6993/9180), −7,40 điểm. Chốt bảng `ket-qua/decision.md` cùng nhóm; kiểm hồ sơ cuối và gắn tag `nop-d28`.

## Kiểm chứng và điều đã học

**Kết quả đã kiểm.** Bảng một chiều cho thấy dải 10–20 m giảm 8,4 điểm (1044/1171 → 946/1171) và dải 20–49 điểm LiDAR giảm 6,2 điểm (1353/1479 → 1262/1479), trông như hai yếu tố riêng. Tôi kiểm bằng bảng chéo class × khoảng cách và class × số điểm. Class 5 mất 86 hộp ở 10–20 m, 69 ở 20–30 m, 55 ở 30–50 m; tổng 210, khớp mức giảm 441/522 → 231/522 của bảng class và bằng 210/245 hộp chỉ v1 khớp. Bỏ class 5 ra, dải 10–20 m chỉ còn giảm 1,1 điểm (936/1053 → 924/1053), dải 20–49 điểm chỉ còn giảm 0,5 điểm (1198/1315 → 1192/1315), và recall gộp chỉ giảm 0,56 điểm (5242/6294 → 5207/6294).

**Điều đã học.**
1. Một lát giảm mạnh chưa phải là nguyên nhân. Phải kiểm bằng lát chéo trước khi kết luận, vì class nhỏ thường đi kèm khoảng cách và số điểm.
2. So cùng hộp nhãn giữa hai bản trả lời câu “có phải do nhãn không” rõ hơn mọi lập luận: hai bản dùng chung một bộ nhãn mà chỉ v2 mất 245 hộp, v2 không khớp thêm hộp nào, nên nhãn không giải thích được mức giảm.
3. Phản biện chéo bắt được lỗi của chính tôi. Ở #7, tôi ghi “v1 giữ một ID” khi chỉ xem một frame. Quân đối chiếu nhiều frame và thấy cả v1 lẫn v2 đều đổi ID ở frame 51, sau 13 frame nhãn có 0 điểm. Đo thêm cho thấy cả cung 180–300° mất điểm (817–866 điểm ở frame 34–37, còn 5 ở frame 38–50). Tôi đổi #7 từ MDL sang SNS, và từ đó kiểm ±6 frame quanh mỗi lần đổi ID trước khi gán MDL.

