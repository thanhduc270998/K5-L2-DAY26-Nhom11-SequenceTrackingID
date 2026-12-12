# Báo cáo cá nhân — Nguyễn Phương Nga - 2A202603335

## 1. Thông tin thành viên

- Họ tên: Nguyễn Phương Nga
- MSSV: 2A202603335
- Email: 26ai.nganp@vinuni.edu.vn
- STT trong nhóm (khớp `3.json`): 3
- Khúc phụ trách (frame): 6–9
- Vai trò trong nhóm: Giữ sổ ID

## 2. Phần việc phụ trách

- Quản lý, cập nhật và đối soát sổ định danh đối tượng `SO_ID.csv` cho toàn chuỗi 25 frame, bảo đảm các thành viên từ STT 1 đến STT 6 cấp `gid` liên tiếp không trùng, không bỏ quãng và khớp đúng tên lớp.
- Trực tiếp gán cuboid 3D (Phase 1) và thực hiện nối Track + cấp `gid` (Phase 2) cho khúc **frame 6–9** (gối frame `6` với STT 2 và frame `9` với STT 4).
- Thực hiện kiểm chéo theo vòng tròn (`3 → 4`) cho khúc **frame 9–12** của Nguyễn Thái Đức (STT 4).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia gán độc lập hai frame hiệu chỉnh, đối chiếu ranh giới cắt mép ảnh phải (`truncated = có`) của nhóm người đi bộ trên vỉa hè phải và quy tắc gán xe ô tô đỗ dọc lề trái.
- **Phase 1 (cuboid):** Vẽ cuboid chế độ `Shape` cho toàn bộ vật trong khúc `6–9`, nộp bản gốc `nop_bai/p1/goc/3.json` (62 khối) và bản hoàn chỉnh sau kiểm chéo `nop_bai/p1/3.json` (53 khối).
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `9–12` của STT 4, phát hiện bản gốc của STT 4 thiếu chiếc `Car` đỗ thứ 3 bên lề trái `(31.8, 6.2)` ở frame `9–12` và lệch hướng `yaw` của nhóm người đi bộ ngược chiều tại frame gối `9`. Ở khúc của mình, tiếp nhận góp ý `2 → 3` từ STT 2 để lọc bỏ 9 khối `Pedestrian` đã bước ra ngoài mép phải ảnh camera sau các frame `6, 7` và căn lại kích thước/hướng tại frame gối `6` & `9`.
- **Phase 2 (tracking & `gid`):** Điều phối luồng cấp số vào `SO_ID.csv` (tổng cộng **20 `gid`** từ `1` đến `20`). Trong khúc `6–9`, kế thừa `15 gid` từ frame gối `6` và **cấp mới `gid = 17`** (tổng `15` `CUBOID TRACK` và `1` `CUBOID SHAPE`): giữ nguyên `CUBOID SHAPE` điền `gid = 11` cho người đi bộ chỉ còn xuất hiện đúng 1 frame tại frame `6` (rời ảnh ở frame `7`), gộp 14 `CUBOID TRACK` kế thừa (bật `Outside` cho `gid = 10` ở frame `8`, bật `Occluded` cho `gid = 15` ở frame `6` và `gid = 13` ở các frame `7–9`), đồng thời tạo Track mới `gid = 17` cho xe mui trần Mercedes SLK đen đỗ lề trái bắt đầu lộ diện rõ ở frame `8`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `SO_ID.csv`, `QUYET_DINH.md`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Đảm nhiệm tốt vai trò giữ sổ `SO_ID.csv`, giúp cả 6 thành viên khớp `100%` mã `gid` ngay từ bản gốc Phase 2 mà không xảy ra bất kỳ lỗi tráo ID hay trùng `gid` nào qua 5 điểm nối.
- Bài học rút ra: Với đối tượng vừa rời khỏi vùng gán ngay sau frame gối đầu khúc (như `gid = 11` chỉ còn ở frame `6` trong khúc `6–9`), CVAT không cho phép Merge 1 khối thành Track nên việc giữ `CUBOID SHAPE` và điền đúng `gid` trong `DETAILS` là thao tác then chốt để script ghép nối liền mạch với Track của khúc trước.
