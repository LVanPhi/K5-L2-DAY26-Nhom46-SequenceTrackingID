# Báo cáo cá nhân — Nguyễn Hoàng Diệu - 2A202603174

## 1. Thông tin thành viên

- Họ tên: Nguyễn Hoàng Diệu
- MSSV: 2A202603174
- Email: nghoangdieu1301@gmail.com
- STT trong nhóm (khớp `5.json`): 5
- Khúc phụ trách (frame): 16–24
- Vai trò trong nhóm: Kiểm hướng/kích thước & Viết báo cáo (`group_report.md`)

## 2. Phần việc phụ trách

- Rà soát lệch hướng (> 15°) và lệch kích thước (> 15%) ở các frame gối (`3`, `7`, `11`, `16`) trong `khac_biet_p1.csv` / `khac_biet_p2.csv`; tổng hợp báo cáo nhóm `report/team/group_report.md`.
- Gán cuboid 3D (Phase 1) và nối Track + gán `gid` (Phase 2) cho khúc frame `16–24` (gối frame `16` với STT 4).
- Kiểm chéo khúc của STT 1 (frame `0–3`).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 & 12, đối chiếu kích thước và hướng mũi của các xe đỗ dọc vỉa hè trái (đặc biệt hướng ngược chiều của xe đen SLK so với xe hatchback đỗ phía sau).
- **Phase 1 (cuboid):** Hoàn thành 45 khối cuboid cho khúc `16–24` (gồm 2 xe đỗ bên trái, `Van` đến frame 20 và 3 người đi bộ ngược chiều trên vỉa hè phải), lưu bản gốc `nop_bai/p1/goc/5.json`.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `0–3` của STT 1, xác nhận 0 lỗi lệch kích thước (> 15%) và 0 lỗi lệch hướng (> 15°) trên toàn bộ 4 frame gối (`3`, `7`, `11`, `16`).
- **Phase 2 (tracking & `gid`):** Nối 7 Track tại `nop_bai/p2/5.json`, giữ đúng `gid=3` và `gid=15` khi hai xe đỗ xuất hiện lại sau khi bị `Van` che khuất, đồng thời tổng hợp hoàn chỉnh `report/team/group_report.md`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
- Bản sau sửa: `nop_bai/p1/5.json`, `nop_bai/p2/5.json`
- Ghi nhận khác: `report/team/group_report.md`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Tự đánh giá: Hoàn thành đầy đủ phần gán nhãn khúc cuối, kiểm soát tốt kích thước/hướng và hoàn thiện báo cáo nhóm rõ ràng, đủ số liệu.
- Bài học rút ra: Giữ kích thước khối ổn định theo từng Track và kiểm tra bằng chế độ **Color by → Instance** là cách nhanh nhất để phát hiện sớm lỗi vỡ Track hoặc tráo ID.
