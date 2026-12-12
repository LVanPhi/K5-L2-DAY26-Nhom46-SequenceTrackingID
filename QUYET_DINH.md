# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 0–24, xe buýt trắng/đỏ chạy giữa đường | Xe buýt cỡ lớn không có lớp `Bus` trong 5 lớp của guideline (`Car`/`Van`/`Truck`/`Pedestrian`/`Cyclist`), nên gán `Truck` hay bỏ qua? | Không gán nhãn xe buýt này xuyên suốt 25 frame vì không thuộc định nghĩa 5 lớp trong `GUIDELINE.md` (`Van` chỉ gồm minibus cỡ nhỏ, `Truck` chỉ gồm xe tải/đầu kéo). | 2 (Lê Vân Phi) |
| 2 | Frame 11–12, `Car` (`gid=1`) sát mép trái ảnh | Xe đỗ bên trái bị cắt quá nửa ở mép ảnh nhưng vẫn thấy rõ thân xe và còn ≥ 10 điểm LiDAR, có tiếp tục gán không? | Vẫn gán khối theo kích thước thật đã ước lượng từ frame 0–4 và đặt `truncated = có`. | 1 (Nguyễn Minh Hiếu) |
| 3 | Frame 11–20, `Car` (`gid=3`, `gid=15`) và `Pedestrian` (`gid=14`) | Vật bị xe `Van` (`gid=16`) hoặc người đi bên cạnh che khuất tạm thời vài frame rồi hiện lại, cấp `gid` mới hay giữ nguyên? | Giữ nguyên một Track và một `gid` duy nhất xuyên suốt 25 frame đúng theo `GUIDELINE.md` mục 4. | 1 (Nguyễn Minh Hiếu) |
