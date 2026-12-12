# Báo cáo cá nhân — Lê Đức Tường - 2A202603066

## 1. Thông tin thành viên

- Họ tên: Lê Đức Tường
- MSSV: 2A202603066
- Email: tuongit05@gmail.com
- STT trong nhóm (khớp `3.json`): 3
- Khúc phụ trách (frame): 7–11
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv`)

## 2. Phần việc phụ trách

- Quản lý và đối chiếu `SO_ID.csv` để đảm bảo `gid` nhất quán, liên tục và không trùng lặp xuyên suốt 25 frame.
- Gán cuboid 3D (Phase 1) và nối Track + gán `gid` (Phase 2) cho khúc frame `7–11` (gối frame `7` với STT 2 và frame `11` với STT 4).
- Kiểm chéo khúc của STT 4 (frame `11–16`).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 & 12, góp ý thống nhất kích thước tham khảo cho `Van` ngược chiều và `Cyclist`.
- **Phase 1 (cuboid):** Hoàn thành 55 khối cuboid bản gốc (`nop_bai/p1/goc/3.json`) cho khúc `7–11`; sau kiểm chéo với STT 4 đã bổ sung 1 khối `Car` mép trái tại frame 11 vào `nop_bai/p1/3.json` (tổng 56 khối) để khớp hoàn toàn tại frame gối.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `11–16` của STT 4, đồng thời rà soát giữ nguyên `gid=3`, `gid=14`, `gid=15` qua đoạn bị che khuất tạm thời.
- **Phase 2 (tracking & `gid`):** Nối 13 Track tại `nop_bai/p2/3.json`, hoàn thiện và kiểm khớp 100% 17 dòng trong `SO_ID.csv` (`gid = 1..17`) với `nop_bai/p2/nhom.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Tự đánh giá: Hoàn thành đầy đủ phần gán nhãn và quản lý sổ `SO_ID.csv` chính xác, không phát sinh lỗi `thiếu gid` hay `khác gid` khi ghép Phase 2.
- Bài học rút ra: Ghi mô tả rõ ràng (vị trí trái/phải, hướng di chuyển) cho từng `gid` trong `SO_ID.csv` giúp người phụ trách khúc sau dễ nhận lại đúng ID của vật khi vật hiện lại sau khi bị che khuất.
