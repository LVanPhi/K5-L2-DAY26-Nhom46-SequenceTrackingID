# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 | 4 (Nguyễn Trọng Bình) → 3 (Lê Đức Tường) | 11 | Car `(15.8, 6.1)` mép trái ảnh | Thiếu khối xe đỗ bên trái (bị cắt mép ảnh nhưng vẫn thấy trong camera, chỉ người 4 gán tại frame gối 11) | Đã bổ sung vào `nop_bai/p1/3.json` (giữ nguyên `goc/3.json`) |
| Phase 1 | 5 (Nguyễn Hoàng Diệu) → 1 (Nguyễn Minh Hiếu) | 0–3 | Xe buýt giữa đường | Thống nhất bỏ gán xe buýt theo quyết định #1 trong `QUYET_DINH.md` | Đã xóa đồng bộ trên cả 5 khúc |
| Phase 2 | 3 (Lê Đức Tường) → 4 & 5 (Bình, Diệu) | 11–24 | `Car` (`gid=3`, `gid=15`) & `Pedestrian` (`gid=14`) | Tránh tách `gid` mới khi vật bị `Van` (`gid=16`) che khuất tạm thời rồi hiện lại | Đã nối giữ nguyên `gid=3`, `gid=14`, `gid=15` xuyên suốt 25 frame |
