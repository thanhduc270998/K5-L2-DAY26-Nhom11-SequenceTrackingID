# Báo cáo cá nhân — Phạm Đức Việt - 2A202603265

## 1. Thông tin thành viên

- Họ tên: Phạm Đức Việt
- MSSV: 2A202603265
- Email: 26ai.vietpd@vinuni.edu.vn
- STT trong nhóm (khớp `5.json`): 5
- Khúc phụ trách (frame): 12–17
- Vai trò trong nhóm: Kiểm hướng và kích thước

## 2. Phần việc phụ trách

- Phụ trách vai trò **Kiểm hướng và kích thước**: rà soát các cảnh báo `kích thước lệch quá 15%` và `hướng lệch quá 15 độ` trong `khac_biet_p1.csv` và `khac_biet_p2.csv` trên cả 5 frame gối (`3, 6, 9, 12, 17`), đề xuất bộ kích thước chuẩn hóa cố định cho từng Track toàn chuỗi.
- Trực tiếp gán cuboid 3D (Phase 1) và thực hiện gộp Track + cấp `gid` (Phase 2) cho khúc **frame 12–17** (gối frame `12` với STT 4 và frame `17` với STT 6).
- Thực hiện kiểm chéo theo vòng tròn (`5 → 6`) cho khúc **frame 17–24** của Trần Gia Huy (STT 6).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 và frame 12 (frame mở đầu khúc `12–17`), đối chiếu góc `yaw` của xe `Van` ngược chiều, `Cyclist` làn trái và chiều cao/độ cao đáy chạm mặt đường khi cao độ `z` của mặt đường bắt đầu dốc lên từ sau frame 12.
- **Phase 1 (cuboid):** Vẽ cuboid chế độ `Shape` cho khúc `12–17`, lưu bản gốc `nop_bai/p1/goc/5.json` (60 khối) và bản hoàn chỉnh sau kiểm chéo `nop_bai/p1/5.json` (70 khối).
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `17–24` của STT 6, đối chiếu kích thước `Truck` và nhóm 5 `Pedestrian` tại frame gối `17` để hai bên thống nhất thông số dưới ngưỡng 15%. Đồng thời tiếp nhận góp ý `4 → 5` từ STT 4 để kéo dài khối `Truck` lên `8,40 m` tại hai đầu gối `12` & `17` và bổ sung cặp `Pedestrian` phía xa vỉa hè phải từ frame `13–17` đồng bộ với STT 6.
- **Phase 2 (tracking & `gid`):** Trong khúc `12–17`, xử lý chuẩn hai đối tượng chỉ còn xuất hiện đúng 1 frame tại đầu gối `12` là `Car` đỗ thứ nhất (`gid = 1`) và người đi bộ áo trắng gần (`gid = 8`) bằng cách giữ `CUBOID SHAPE` điền đúng `gid` (cả hai rời khung hình từ frame `13`); gộp Track cho các vật đa frame còn lại (đặt `Outside` cho `Cyclist` `gid = 5` ở frame `14` và người áo trắng `gid = 13` ở frame `16`); **cấp mới `gid = 18` và `gid = 19`** tại frame `13` vào `SO_ID.csv`. Đặc biệt, phối hợp với STT 6 xử lý xe Mercedes SLK đỗ thứ 3 (`gid = 17`) bị xe `Van` che khuất hoàn toàn từ frame `16`: bật cờ **`Occluded` (`Q`)** cho `gid = 17` qua frame `16–17`, chuẩn hóa kích thước Track `gid = 17` từ `3,15 m` (`p2/goc/5.json`) lên `3,80 m` (`p2/5.json`) và neo mặt đuôi `Truck` (`gid = 3`) để kéo đều chiều dài `8,30 m` trên suốt các frame giữa `13–16`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
- Bản sau sửa: `nop_bai/p1/5.json`, `nop_bai/p2/5.json`
- Ghi nhận khác: `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Phát huy hiệu quả vai trò kiểm soát hướng và kích thước cho cả nhóm, giúp loại bỏ toàn bộ 40 dòng lệch kích thước + 9 dòng lệch hướng ở Phase 1 và 7 dòng lệch kích thước Track ở Phase 2.
- Bài học rút ra: Với phương tiện lớn di chuyển ra xa như xe buýt `Truck` (`gid = 3`), khi kéo dài cuboid cho đủ kích thước thật, bắt buộc phải **neo cố định mặt đuôi nơi có cụm điểm LiDAR thực tế** rồi mới mở rộng về phía trước; nếu tăng chiều dài đối xứng quanh tâm cũ thì mặt đuôi khối sẽ bị lùi ra sau đám điểm thật.
