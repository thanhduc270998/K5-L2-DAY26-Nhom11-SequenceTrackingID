# Báo cáo cá nhân — Nguyễn Thái Đức - 2A202603293

## 1. Thông tin thành viên

- Họ tên: Nguyễn Thái Đức
- MSSV: 2A202603293
- Email: 26ai.ducnt7@vinuni.edu.vn
- STT trong nhóm (khớp `4.json`): 4
- Khúc phụ trách (frame): 9–12
- Vai trò trong nhóm: QC

## 2. Phần việc phụ trách

- Phụ trách vai trò **QC (Quality Control)**: theo dõi, tổng hợp và kiểm chứng trạng thái khắc phục của toàn bộ biên bản kiểm chéo vòng tròn (`1 → 2 → 3 → 4 → 5 → 6 → 1`) trong `KIEM_CHEO.md` cho cả Phase 1 và Phase 2.
- Trực tiếp gán cuboid 3D (Phase 1) và thực hiện gộp Track + gán `gid` (Phase 2) cho khúc **frame 9–12** (gối frame `9` với STT 3 và frame `12` với STT 5).
- Thực hiện kiểm chéo theo vòng tròn (`4 → 5`) cho khúc **frame 12–17** của Phạm Đức Việt (STT 5).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Trực tiếp gán thử frame 0 và đặc biệt là **frame 12** (nằm đúng đầu gối cuối khúc `9–12` của mình), đối chiếu chi tiết 13 vật chuẩn tại frame 12 cùng cả nhóm để chốt lớp `Van` cho xe VW ngược chiều và cách đặt `truncated = có` cho người đi bộ sát mép phải ảnh.
- **Phase 1 (cuboid):** Vẽ cuboid chế độ `Shape` cho toàn bộ vật trong khúc `9–12`, lưu bản gốc `nop_bai/p1/goc/4.json` (50 khối) và bản hoàn thiện sau kiểm chéo `nop_bai/p1/4.json` (54 khối).
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `12–17` của STT 5, phát hiện khối `Truck` (xe buýt trắng) ở bản gốc của STT 5 bị co ngắn còn `~4,57 m` và thiếu cặp `Pedestrian` ở xa vỉa hè phải tại frame gối `17` so với STT 6. Ở khúc của mình, tiếp nhận góp ý `3 → 4` từ STT 3 để bổ sung 4 khối `Car` đỗ thứ 3 bên lề trái `(31.7, 6.2)`, đổi nhãn xe VW ở frame `12` sang `Van`, xóa 1 khối `Pedestrian` đã rời ảnh ở frame `12` và căn chuẩn hướng/kích thước tại hai đầu gối `9` & `12`. Tổng hợp đủ 18 mục kiểm chéo vào `KIEM_CHEO.md`.
- **Phase 2 (tracking & `gid`):** Gộp toàn bộ `14 gid` kế thừa từ frame gối `9` (`1..9, 13..17`) thành 14 `CUBOID TRACK` liên tục trong khúc `9–12`; đặt `Outside` (`O`) tại frame `12` cho `gid = 9` (người áo khoác tối rời mép phải ảnh sau frame `11`) và bật `Occluded` (`Q`) tại frame `9` cho `gid = 13` (bị thân cây che khuất hoàn toàn); đồng bộ nhãn `Van` cho `gid = 4` trên toàn khúc `9–12`, sửa dứt điểm lỗi lật góc `yaw` `180°` ở hai frame giữa `10–11` trên các vật ngược chiều (`gid 14..17`) và điều chỉnh chiều dài Track `Car` `gid = 1` từ `4,35 m` (`p2/goc/4.json`) về chuẩn `3,67 m` (`p2/4.json`) khớp với STT 3 và STT 5.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `KIEM_CHEO.md`, `QUYET_DINH.md`, `SO_ID.csv`

## 5. Tự đánh giá và bài học rút ra

- Hoàn thành trọn vẹn trách nhiệm QC, đảm bảo mọi dòng bất đồng ở cả Phase 1 (68 dòng) và Phase 2 (7 dòng) đều được truy vết nguyên nhân, phân công chủ khúc sửa dứt điểm về `0` dòng trước khi chốt bản ghép nhóm.
- Bài học rút ra: Không chỉ kiểm tra ở hai frame gối đầu và cuối khúc (`9` và `12`), người làm QC cần tua liên tục qua các frame nằm giữa khúc (`10, 11`) ở chế độ 3 hình chiếu để phát hiện sớm hiện tượng mũi hướng `yaw` bị đảo ngược `180°` khiến Track bị xoay vòng khi nội suy.
