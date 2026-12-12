# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: Nhom46 (K5 · L2)
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Cả 5 thành viên tiến hành hiệu chỉnh độc lập trên frame `0` và frame `12`, sau đó so sánh số lượng vật, tên lớp, kích thước, cao độ đáy và hướng mũi khối. Nhóm phát hiện 3 điểm bất đồng chính (xử lý chiếc xe buýt cỡ lớn ở giữa đường, quy ước gán xe đỗ bị cắt mép ảnh trái ở frame 11–12, và cách giữ nguyên `gid` khi vật bị xe ngược chiều che khuất tạm thời) và đã thống nhất ghi đầy đủ vào `QUYET_DINH.md` trước khi chốt ghép Phase 1 và Phase 2.

## 3. Số liệu bất đồng trước và sau xử lý

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 1 | 0 | Thiếu khối xe bị cắt mép ảnh tại frame gối (`chỉ người 4 gán` tại frame 11) |
| Phase 2 (`khac_biet_p2.csv`) | 0 | 0 | Đã xử lý nối `gid` qua đoạn che khuất (`gid=3`, `gid=14`, `gid=15`) trước khi ghép cuối |

## 4. Ba ca khó nhất

1. **Frame 0–24 — Xe buýt trắng/đỏ chạy giữa đường:** Trong 5 lớp của `GUIDELINE.md` (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`) không có lớp `Bus` riêng (`Van` chỉ gồm minibus cỡ nhỏ, `Truck` chỉ gồm xe tải/đầu kéo). Ban đầu có hai ý kiến là gán `Truck` theo kích thước xe lớn hoặc không gán; sau khi rà lại định nghĩa guideline, cả nhóm chốt **không gán** xe buýt này xuyên suốt 25 frame và ghi nhận vào `QUYET_DINH.md`.
2. **Frame 11–12 — `Car` (`gid=1`) đỗ sát mép trái ảnh:** Xe bị cắt phần lớn ở mép ảnh trái nhưng vẫn nhìn thấy thân xe trên camera và còn ≥ 10 điểm LiDAR. Tại lần ghép Phase 1 đầu tiên, chỉ người 4 gán ở frame gối 11; nhóm thống nhất giữ khối theo kích thước thật đã ước lượng từ các frame đầu, đặt `truncated = có` và bổ sung đồng bộ vào `nop_bai/p1/3.json`.
3. **Frame 11–20 — `Car` (`gid=3`, `gid=15`) và `Pedestrian` (`gid=14`) bị che khuất tạm thời:** Khi `Van` (`gid=16`) chạy ngược chiều đi ngang qua, hai xe đỗ bên trái và một người đi bộ ở nhóm 3 người bên phải bị che khuất vài frame rồi xuất hiện lại. Nhóm đối chiếu vị trí cố định và quỹ đạo chuyển động để giữ nguyên một Track và một `gid` duy nhất, không tách ID mới.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp:
- [2A202603089_NguyenMinhHieu.md](2A202603089_NguyenMinhHieu.md)
- [2A202603185_LeVanPhi.md](2A202603185_LeVanPhi.md)
- [2A202603066_LeDucTuong.md](2A202603066_LeDucTuong.md)
- [2A202603099_NguyenTrongBinh.md](2A202603099_NguyenTrongBinh.md)
- [2A202603174_NguyenHoangDieu.md](2A202603174_NguyenHoangDieu.md)

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- Bổ sung quy định rõ ràng trong `GUIDELINE.md` cho trường hợp **xe buýt cỡ lớn (Bus)** (thuộc `Truck` hay bỏ qua) để tránh mỗi nhóm hiểu khác nhau.
- Bổ sung ngưỡng tối thiểu phần thân xe còn thấy ở mép ảnh khi `truncated = có` nhằm giảm bất đồng `chỉ người k gán` tại các frame gối nhau.
- Khi bắt đầu Phase 2, nên chốt trước danh sách `gid` của tất cả các vật cố định (xe đỗ dọc đường) trong `SO_ID.csv` ngay từ phút đầu để tránh tách ID khi bị xe ngược chiều che khuất.
