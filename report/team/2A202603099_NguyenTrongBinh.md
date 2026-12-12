# Báo cáo cá nhân — Nguyễn Trọng Bình - 2A202603099

## 1. Thông tin thành viên

- Họ tên: Nguyễn Trọng Bình
- MSSV: 2A202603099
- Email: trongbinhdev@gmail.com
- STT trong nhóm (khớp `4.json`): 4
- Khúc phụ trách (frame): 11–16
- Vai trò trong nhóm: QC (`KIEM_CHEO.md`)

## 2. Phần việc phụ trách

- Điều phối kiểm chéo vòng tròn Phase 1 và Phase 2, tổng hợp lỗi và trạng thái sửa vào `KIEM_CHEO.md`.
- Gán cuboid 3D (Phase 1) và nối Track + gán `gid` (Phase 2) cho khúc frame `11–16` (gối frame `11` với STT 3 và frame `16` với STT 5).
- Kiểm chéo khúc của STT 5 (frame `16–24`).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 & 12, đặc biệt rà soát các vật nằm sát mép ảnh ở frame 12 (`Car` đỗ bên trái và `Cyclist` tiến gần xe ghi hình).
- **Phase 1 (cuboid):** Hoàn thành 44 khối cuboid cho khúc `11–16` (đoạn có nhiều hiện tượng che khuất khi `Van` ngược chiều đi ngang hàng xe đỗ), lưu bản gốc `nop_bai/p1/goc/4.json`.
- **Kiểm chéo & sửa lỗi:** Phát hiện thiếu 1 khối `Car` mép trái tại frame gối `11` trong khúc của STT 3, ghi nhận đầy đủ các đợt kiểm chéo Phase 1 & Phase 2 vào `KIEM_CHEO.md` và xác nhận tất cả đã được xử lý triệt để.
- **Phase 2 (tracking & `gid`):** Nối 10 Track + 1 shape 1-frame tại `nop_bai/p2/4.json`, đảm bảo chuyển giao đúng `gid` qua frame gối `11` và `16` (0 lỗi trong `khac_biet_p2.csv`).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Tự đánh giá: Thực hiện chặt chẽ quy trình QC, giúp giảm số bất đồng từ 1 về 0 ở Phase 1 và duy trì 0 lỗi ở Phase 2.
- Bài học rút ra: Các frame chuyển tiếp nơi xe ngược chiều che khuất xe đỗ là điểm dễ gây sai lệch nhất giữa hai thành viên kề nhau, cần đối chiếu kỹ cả ảnh camera lẫn tọa độ point cloud.
