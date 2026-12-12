# Báo cáo cá nhân — Nguyễn Minh Hiếu - 2A202603089

## 1. Thông tin thành viên

- Họ tên: Nguyễn Minh Hiếu
- MSSV: 2A202603089
- Email: hieunguyenminh0412@gmail.com
- STT trong nhóm (khớp `1.json`): 1
- Khúc phụ trách (frame): 0–3
- Vai trò trong nhóm: Giữ guideline (`QUYET_DINH.md`)

## 2. Phần việc phụ trách

- Gán cuboid 3D (Phase 1) và nối Track + cấp `gid` khởi đầu (Phase 2) cho khúc frame `0–3` (gối frame `3` với STT 2).
- Giữ guideline: ghi nhận các ca khó, câu hỏi và quy ước đã chốt của nhóm vào `QUYET_DINH.md`.
- Kiểm chéo khúc của STT 2 (frame `3–7`) và phối hợp xử lý bất đồng.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 & 12, chủ trì chốt 3 quy ước quan trọng (không gán xe buýt không thuộc 5 lớp guideline, giữ khối xe đỗ bị cắt mép trái với `truncated = có`, và giữ nguyên `gid` qua đoạn bị che khuất) rồi cập nhật đầy đủ vào `QUYET_DINH.md`.
- **Phase 1 (cuboid):** Hoàn thành 53 khối cuboid trong khúc đông vật nhất (`frame 0–3`, gồm 4 xe `Car`, 1 `Van`, 1 `Cyclist` và nhóm người đi bộ hai bên vỉa hè), lưu bản gốc tại `nop_bai/p1/goc/1.json`.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `3–7` của STT 2, rà soát độ khít 3 hình chiếu và thống nhất bỏ gán xe buýt giữa đường ở toàn bộ khúc.
- **Phase 2 (tracking & `gid`):** Nối 15 Track + 1 shape 1-frame tại `nop_bai/p2/1.json`, cấp chuỗi `gid` khởi đầu (`1–16`) làm chuẩn cho các thành viên phía sau nối tiếp qua frame gối `3`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Ghi nhận khác: `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Tự đánh giá: Hoàn thành đúng tiến độ cả 2 phase, không phát sinh lỗi tại frame gối `3`.
- Bài học rút ra: Khúc đầu có mật độ người đi bộ đi sát nhau cao nên cần soi kỹ cả 3 hình chiếu (Top/Side/Front) và đối chiếu ảnh camera để tách đúng từng `Pedestrian` và cấp `gid` sạch ngay từ đầu.
