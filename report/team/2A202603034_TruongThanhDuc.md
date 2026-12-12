# Báo cáo cá nhân — Trương Thành Đức - 2A202603034

## 1. Thông tin thành viên

- Họ tên: Trương Thành Đức
- MSSV: 2A202603034
- Email: 26ai.ductt2@vinuni.edu.vn
- STT trong nhóm (khớp `1.json`): 1
- Khúc phụ trách (frame): 0–3
- Vai trò trong nhóm: Trưởng nhóm

## 2. Phần việc phụ trách

- Khởi tạo và quản lý repository nhóm `K5-L2-DAY26-Nhom11-SequenceTrackingID`, thiết lập phân công trong `TEAM.md` và bộ sổ gốc (`QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`).
- Trực tiếp gán cuboid 3D (Phase 1) và gộp Track + khởi tạo cấp `gid` đầu chuỗi (Phase 2) cho khúc **frame 0–3**.
- Chạy công cụ `tools/ghep.py` và `tools/kiem_tra.py` ở cả hai phase để xuất báo cáo bất đồng (`khac_biet_p1.csv`, `khac_biet_p2.csv`), điều phối xử lý lỗi tại các frame gối và nộp mốc `Phase 1`.
- Thực hiện kiểm chéo theo vòng tròn (`1 → 2`) cho khúc **frame 3–6** của Trần Trọng Hoàng Vũ (STT 2).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 và frame 12 trên CVAT 2.81.0, cùng nhóm đối chiếu số lượng vật trong phạm vi 40 m (≥ 10 điểm LiDAR), chốt không gán xe đạp dựng không người bên vỉa hè phải và thống nhất hướng mũi xe đỗ dọc lề trái.
- **Phase 1 (cuboid):** Vẽ cuboid chế độ `Shape` cho 16 đối tượng xuất hiện trong khúc `0–3` (gồm `Truck` xe buýt trắng, xe ngược chiều làn trái, `Cyclist`, 2 `Car` đỗ lề trái và 11 `Pedestrian` trên hai vỉa hè), lưu bản gốc tại `nop_bai/p1/goc/1.json` (72 khối) và bản sau hiệu chỉnh tại `nop_bai/p1/1.json` (64 khối).
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `3–6` của STT 2 (phát hiện xe buýt trắng gán nhầm `Car` và thiếu `Pedestrian` vỉa hè trái tại frame gối `3`). Đồng thời tiếp nhận góp ý kiểm chéo `6 → 1` từ STT 6 để xóa 4 khối `Pedestrian` vẽ trùng đè tại vỉa hè trái `(20.8–21.6, 8.6)`, bỏ 4 khối `Car` thứ 3 bị che ở đầu chuỗi để đồng bộ với STT 2 tại frame gối `3` (tổng giảm từ 72 về 64 khối, tức đúng 16 vật/frame) và căn kích thước khớp frame gối `3`, đưa `khac_biet_p1.csv` về `0` lỗi.
- **Phase 2 (tracking & `gid`):** Dùng công cụ Merge (`M`) gộp toàn bộ 16 đối tượng trong khúc `0–3` thành 16 `CUBOID TRACK`, khởi tạo cấp **`gid` từ `1` đến `16`** cập nhật vào `SO_ID.csv` cho các khúc sau kế thừa; đồng bộ nhãn `Van` cho `gid = 4` và chuẩn hóa chiều dài Track `Cyclist` (`gid = 5`, từ `1,45 m` ở `p2/goc/1.json` lên `2,05 m` ở `p2/1.json`) để ghép `nop_bai/p2/nhom.json` đạt `0` bất đồng.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Bản ghép toàn nhóm: `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`
- Ghi nhận khác: `TEAM.md`, `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Hoàn thành tốt vai trò trưởng nhóm trong việc giữ tiến độ mốc commit `Phase 1` và điều phối ghép nối 6 khúc thành chuỗi 25 frame đồng nhất không còn lỗi ở cả hai phase.
- Bài học rút ra: Khi vẽ trong point cloud dày đối tượng ở đầu chuỗi (16 vật/frame), cần bật bảng **Objects** kiểm tra số lượng khối trên từng frame để tránh thao tác nhân đôi khối chồng khít lên nhau, đồng thời chốt kích thước chuẩn của `Cyclist` và `Van` ngay từ đầu giúp giảm thời gian sửa ở frame gối.
