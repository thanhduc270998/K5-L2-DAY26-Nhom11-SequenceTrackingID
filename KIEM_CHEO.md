# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 | 6 → 1 | 0–3 | Pedestrian `(20.8–21.6, 8.6)` (vỉa hè trái) | Bị **trùng lặp 2 khối chồng khít** y hệt nhau lên cùng 1 người trên cả 4 frame `0, 1, 2, 3` (làm tổng thành 18 khối/frame thay vì 17). Cần xóa bớt 1 khối trùng ở mỗi frame. | Chưa sửa |
| Phase 1 | 6 → 1 | 0–3 | Xe VW xanh đậm `(40.9→38.2, 3.2→3.4)` (làn trái ngược chiều) | Gán nhầm lớp **`Car`** (kích thước `4,04 × 1,81 × 2,01 m`); theo Guideline & `QUYET_DINH.md` cần đổi sang **`Van`** để khớp với các khúc sau. | Chưa sửa |
| Phase 1 | 6 → 1 | 0–3 | Cyclist `(29.6→26.5, 4.1→4.2)` (làn trái) | Chiều dài khối quá ngắn (**`1,15 m`** so với chuẩn `~1,8–2,3 m` ôm cả người và xe đạp), gây lệch kích thước > 15% tại frame gối `3` với STT 2. | Chưa sửa |
| Phase 1 | 6 → 1 | 0–3 | Car thứ 3 đỗ lề trái `(31.7, 6.1)` | Bản đầu vẽ quá thấp (`1,20 m`) và trượt ngang ở frame 3; bản mới (`bb190b7`) đã **xóa mất hẳn** chiếc xe này dù thấy rõ trong ảnh camera và có ≥ 21 điểm LiDAR. Cần bổ sung lại đúng kích thước (~`3,7 × 1,7 × 1,5–1,65 m`) và đồng bộ với STT 2. | Chưa sửa |
| Phase 1 | 6 → 1 | 0–3 | 2 Pedestrian vỉa hè trái `(20.8–21.6, 8.1–8.6)` & 3 Pedestrian xa vỉa hè phải `(35.0–36.1, -3.8..-5.4)` + nhóm Pedestrian phải frame 3 | Kích thước khối hơi nhỏ/thấp (`dx ≈ 0,41–0,49 m`, `dz ≈ 1,48–1,62 m`), gây **10 dòng lệch kích thước > 15%** với STT 2 tại frame gối `3`. Cần thống nhất kích thước với STT 2. | Chưa sửa |
| Phase 1 | 6 → 1 | 0–3 | Truck — xe buýt trắng `(27.0→29.1, 0.3→0.4)` | Dài `8,40 × 2,67 × 2,73 m`: đã khớp lớp `Truck` và chiều dài (`8,0–8,4 m`) với STT 2, STT 5 và STT 6 sau khi thống nhất. | Đã sửa |
| Phase 1 | 6 → 1 | 0–3 | Các vật bị che khuất một phần (`Car` thứ 3 bên trái, `Van` xanh, 2 `Pedestrian` bên trái) | Toàn bộ 72 khối đang để mặc định `occlusion = 0`; cần rà và đặt `occlusion = 1` hoặc `2` cho các khối bị cây/xe che một phần. | Chưa sửa |


