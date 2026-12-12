# Báo cáo cá nhân — Trần Trọng Hoàng Vũ - 2A202603261

## 1. Thông tin thành viên

- Họ tên: Trần Trọng Hoàng Vũ
- MSSV: 2A202603261
- Email: 26ai.vutth@vinuni.edu.vn
- STT trong nhóm (khớp `2.json`): 2
- Khúc phụ trách (frame): 3–6
- Vai trò trong nhóm: Giữ guideline

## 2. Phần việc phụ trách

- Phụ trách duy trì sổ quyết định `QUYET_DINH.md`, ghi nhận các trường hợp biên chưa nêu chi tiết trong `GUIDELINE.md` và phổ biến quy ước đã chốt cho cả nhóm ở cả Phase 1 và Phase 2.
- Trực tiếp gán cuboid 3D (Phase 1) và gộp Track + nối `gid` (Phase 2) cho khúc **frame 3–6** (gối frame `3` với STT 1 và frame `6` với STT 3).
- Thực hiện kiểm chéo theo vòng tròn (`2 → 3`) cho khúc **frame 6–9** của Nguyễn Phương Nga (STT 3).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán thử frame 0 và 12, cùng nhóm thảo luận và chốt các quy ước nền tảng vào `QUYET_DINH.md` (xếp xe buýt trắng vào lớp `Truck`, xe VW ngược chiều vào lớp `Van`, quy tắc hướng mũi `yaw` theo chiều di chuyển của nhóm người đi bộ).
- **Phase 1 (cuboid):** Gán cuboid cho các đối tượng trong khúc `3–6`, lưu bản gốc `nop_bai/p1/goc/2.json` (55 khối trong khúc `3–6`, tổng 66 khối tính cả frame hiệu chỉnh `0`) và cập nhật bản sau kiểm chéo `nop_bai/p1/2.json` (61 khối trong khúc `3–6`, tổng 72 khối).
- **Kiểm chéo & sửa lỗi:** Rà soát khúc `6–9` của STT 3, phát hiện 9 khối `Pedestrian` ở vỉa hè phải vẫn được giữ sau khi người đã bước khuất mép phải ảnh camera và một số khối lệch hướng > 15° tại frame gối `6` và `9`. Ở khúc của mình, tiếp nhận kiểm chéo `1 → 2` để đổi xe buýt trắng từ `Car` sang `Truck` (`~8,28 m`) và bổ sung đủ 2 `Pedestrian` trên vỉa hè trái khớp với STT 1.
- **Phase 2 (tracking & `gid`):** Kế thừa chính xác toàn bộ **`16 gid` (`1..16`)** từ STT 1 qua frame gối `3`; đặt cờ **`Outside` (`O`)** tại frame `6` cho `gid = 12` khi người đi bộ sát tường phải bước ra khỏi ảnh sau frame `5`; bật cờ **`Occluded` (`Q`)** cho `gid = 13` ở frame `4` và cho `gid = 15` tại frame gối `6` khi người đi bộ khuất hẳn sau thân cây; chuẩn hóa kích thước Track `gid = 15` (`0,76 × 0,70 × 1,78 m`) khớp với STT 1 và STT 3, đồng thời bổ sung các quyết định số `10–13` vào `QUYET_DINH.md`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Hoàn thành đầy đủ nhiệm vụ giữ chuẩn guideline cho nhóm và xử lý chính xác các tình huống giao cắt tinh tế trong khúc `3–6` (một người rời ảnh tại frame 6 và hai trường hợp bị thân cây che khuất hoàn toàn).
- Bài học rút ra: Phân biệt thật rõ giữa thuộc tính `occlusion = 1/2` (vật vẫn còn ≥ 10 điểm LiDAR) với nút cờ **`Occluded` (`Q`)** trên Track (vật tạm thời bị che 0 điểm LiDAR ở frame giữa như `gid 15` tại frame 6), nhờ đó tránh được lỗi ngắt Track tại đúng frame gối nhau.
