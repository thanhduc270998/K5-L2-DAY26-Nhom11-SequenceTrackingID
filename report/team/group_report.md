# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: `Nhom11`
- Lớp / Level: `L2`
- Repo nhóm: `K5-L2-DAY26-Nhom11-SequenceTrackingID`
- Số thành viên: 6
- Thành viên, MSSV, khúc frame và vai trò chi tiết: xem [TEAM.md](../../TEAM.md)

| STT | Họ tên | MSSV | Khúc frame | Vai trò chính |
| --: | ------ | ---- | ---------- | ------------- |
| 1 | Trương Thành Đức | 2A202603034 | 0–3 | Trưởng nhóm |
| 2 | Trần Trọng Hoàng Vũ | 2A202603261 | 3–6 | Giữ guideline (`QUYET_DINH.md`) |
| 3 | Nguyễn Phương Nga | 2A202603335 | 6–9 | Giữ sổ ID (`SO_ID.csv`) |
| 4 | Nguyễn Thái Đức | 2A202603293 | 9–12 | QC (`KIEM_CHEO.md`) |
| 5 | Phạm Đức Việt | 2A202603265 | 12–17 | Kiểm hướng và kích thước |
| 6 | Trần Gia Huy | 2A202603049 | 17–24 | Viết báo cáo (`group_report.md`) |

## 2. Quy trình phối hợp và hiệu chỉnh

Trước khi tách ra làm độc lập, cả 6 thành viên cùng mở `cvat/d26_nhom_backup.zip` trên CVAT 2.81.0 và thực hiện bước hiệu chỉnh đồng thuận trên **frame 0** và **frame 12**:

- **Điểm bất đồng ban đầu khi so sánh 6 bản nháp hiệu chỉnh:**
  1. Chênh lệch số lượng vật đủ điều kiện gán (nhìn thấy trong ảnh camera `rgb.jpg`, khoảng cách ≤ 40 m, ≥ 10 điểm LiDAR), đặc biệt ở các xe đạp dựng không người bên vỉa hè phải, xe VW xanh lam nằm sát ngưỡng `~40 m` ở frame 0 và người đi bộ bị cắt một phần ở mép phải ảnh tại frame 12.
  2. Khác biệt phân lớp trên 2 phương tiện lớn: xe buýt trắng giữa đường (bộ nhãn không có lớp `Bus`, một số thành viên ban đầu chọn `Car`, số khác chọn `Truck`) và xe thùng kín VW màu xanh lam chạy ngược chiều làn trái (phân vân giữa `Car` và `Van`).
  3. Chênh lệch chiều dài cuboid khi LiDAR chỉ quét thấy một mặt của vật (xe buýt trắng chỉ dày điểm ở phần đuôi nên dễ bị vẽ ngắn còn `~4,5 m`) và hướng mũi `yaw` của 3 ô tô đỗ dọc lề trái cũng như nhóm 3 người đi bộ ngược chiều trên vỉa hè phải (`yaw ≈ ±178°` thay vì `0°`).
- **Quy ước nhóm đã chốt trong [QUYET_DINH.md](../../QUYET_DINH.md) (13 quyết định):**
  - Chốt danh sách vật chuẩn tại frame 0 (`17` vật ở bước hiệu chỉnh, sau kiểm chéo khúc đầu thống nhất `16` vật tại frame `0` do xe `Car` đỗ thứ 3 `gid = 17` bị che khuất và chỉ bắt đầu theo dõi ổn định từ frame `8` đến `24`) và frame 12 (`13` vật); không gán xe đạp dựng không người; xếp xe buýt trắng vào lớp **`Truck`** (`~8,30 × 2,66 × 2,73 m`, neo mặt đuôi theo đám điểm LiDAR) và xe VW xanh lam ngược chiều vào lớp **`Van`** (`~4,62 × 2,09 × 2,06 m`).
  - Chia chuỗi 25 frame (`0–24`) thành 6 khúc gối nhau 1 frame (`0–3`, `3–6`, `6–9`, `9–12`, `12–17`, `17–24`); kiểm chéo theo vòng tròn `1 → 2 → 3 → 4 → 5 → 6 → 1` ghi nhận vào [KIEM_CHEO.md](../../KIEM_CHEO.md).
  - Ở Phase 2, cấp `gid` số nguyên dương liên tiếp **`1..20`** theo thứ tự khúc vào [SO_ID.csv](../../SO_ID.csv); giữ `CUBOID SHAPE` điền `gid` cho các vật chỉ xuất hiện đúng 1 frame tại đầu gối khúc sau (`gid 11` ở frame 6 của STT 3; `gid 1`, `gid 8` ở frame 12 của STT 5); dùng cờ **`Occluded` (`Q`)** cho các frame vật bị cây hoặc xe khác che khuất hoàn toàn và **`Outside` (`O`)** tại frame đầu tiên vật rời hẳn khung hình camera.

## 3. Số liệu bất đồng trước và sau xử lý

Số dòng bất đồng trong `khac_biet_p1.csv` và `khac_biet_p2.csv` khi chạy `tools/ghep.py` trên bộ tệp gốc trước kiểm chéo (`goc/`) so với bộ tệp sau khi cả nhóm rà soát và đồng bộ:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 68 | 0 | `kích thước lệch quá 15%` (40/68 dòng), tiếp theo là `chỉ người k gán` (16 dòng), `hướng lệch quá 15 độ` (9 dòng) và `khác lớp` (3 dòng) |
| Phase 2 (`khac_biet_p2.csv`) | 7 | 0 | `kích thước lệch quá 15%` tại frame gối (7/7 dòng do mỗi người cố định kích thước Track theo khúc riêng trước khi chuẩn hóa toàn chuỗi; 0 lỗi sai/thiếu `gid`) |

- Kết quả bản ghép cuối:
  - `nop_bai/p1/nhom.json`: **309 cuboid** (`Shape`) khớp qua cả 5 frame gối (`3, 6, 9, 12, 17`) với `0` dòng lỗi trong `khac_biet_p1.csv`.
  - `nop_bai/p2/nhom.json`: **20 Track** (`gid` từ `1` đến `20`, `0` khối rời) xuyên suốt 25 frame với `0` dòng lỗi trong `khac_biet_p2.csv`.

## 4. Ba ca khó nhất

1. **Xe mui trần Mercedes SLK màu đen đỗ thứ 3 sát lề trái bị xe Van che khuất hoàn toàn rồi hiện lại (`gid = 17`, lớp `Car`, frame `8–24`, tọa độ `~(31.8, 6.3) → (30.9, 7.1)`):**
   - *Các ý kiến khác nhau:* Khi xe `Van` xanh lam (`gid = 4`) chạy ngược chiều đi ngang qua từ frame `14` đến `21`, chiếc Mercedes SLK đỗ phía sau bị che khuất một phần ở frame `14–15` (khiến khối dễ bị co ngắn còn `2,50 m`) rồi bị che khuất hoàn toàn `0` điểm LiDAR suốt 6 frame `16–21` (vắt ngang qua đúng frame gối `17` giữa STT 5 và STT 6), trước khi lộ rõ trở lại ở frame `22–24`. Ban đầu dễ phát sinh phương án ngắt Track tại frame `16` và cấp một `gid` mới ở frame `22`.
   - *Cách nhóm chốt và lý do:* Đối chiếu ảnh camera `rgb.jpg` (biển số và dáng xe mui trần đen đỗ cố định trước xe hatchback thứ 4 `gid = 20`) cùng tọa độ thế giới không đổi `x ≈ 31 m`, nhóm chốt giữ **1 Track duy nhất (`gid = 17`)** từ frame `8` đến `24` với kích thước cố định `3,80 × 1,86 × 1,38 m`, đặt thuộc tính `occlusion = 1, 2` ở frame `14–15` và bật cờ **`Occluded` (`Q`)** trên các frame nội suy `16–21` (gồm cả frame gối `17`) đúng theo mục 4 `GUIDELINE.md`.

2. **Xe buýt trắng chạy cùng chiều ở làn giữa đường chỉ có điểm LiDAR mặt đuôi (`gid = 3`, lớp `Truck`, frame `0–24`, tọa độ `~(27.0, 0.3) → (48.2, -0.35)`):**
   - *Các ý kiến khác nhau:* Bộ 5 lớp của bài không có `Bus` nên ở bản gốc Phase 1 có thành viên gán `Car` (gây lỗi `khác lớp: Truck / Car` tại frame gối `3` và `6`); ngoài ra do tia LiDAR đặt phía sau chỉ quét dày phần đuôi xe, ở các frame `13–16` khối từng bị co ngắn chiều dài xuống `4,57 m` khiến tâm khối bị tụt lùi so với chuyển động thực.
   - *Cách nhóm chốt và lý do:* Thống nhất xếp lớp **`Truck`**, không co khối theo đám điểm đuôi mà neo mặt sau của cuboid bám sát cụm điểm đuôi xe và mở rộng thân xe về phía trước theo hướng di chuyển với kích thước cố định `8,30 × 2,66 × 2,73 m` xuyên suốt cả 25 frame, giúp quỹ đạo tâm xe tiến đều `~0,8–1,0 m/frame` và không đổi kích thước giữa chừng.

3. **Đồng bộ phân lớp xe VW xanh lam ngược chiều (`gid = 4`, lớp `Van`, frame `0–22`) và nối Track người đi bộ bị thân cây che khuất tại đúng frame gối (`gid = 15` ở frame `6`, `gid = 13` ở frame `4` & `7–9`):**
   - *Các ý kiến khác nhau:* Xe VW T4 màu xanh lam ở frame `0` nằm sát ranh giới `~40 m` (`x ≈ 40.9 m`) và ở các khúc đầu Phase 1 còn để nhãn `Car` trong khi từ frame `12–22` gán `Van` (nếu giữ nguyên sang Phase 2 sẽ gây lỗi `một gid có nhiều lớp`). Đồng thời, người đi bộ ở giữa nhóm 3 người ngược chiều trên vỉa hè phải (`gid = 15`) đi khuất đúng sau thân cây tại **frame gối `6`** giữa STT 2 và STT 3 (và người áo trắng `gid = 13` bị cột/cây che ở frame `4` và `7–9`), nếu bỏ trống frame `6` thì Track sẽ bị tự động chèn cờ `Outside` ở frame `6` rồi mở lại ở frame `7`.
   - *Cách nhóm chốt và lý do:* Khi dựng Track ở Phase 2 (giữ nguyên `nop_bai/p1/` đã khóa sau mốc commit `Phase 1`), cả nhóm thống nhất đổi toàn bộ Track `gid = 4` (`0–22`) về đúng lớp **`Van`** kích thước `4,62 × 2,09 × 2,06 m` (bật `Outside` tại frame `23` khi xe rời mép trái ảnh), đồng thời nội suy nối liền Track `gid = 15` qua frame gối `6` và `gid = 13` qua frame `4, 7–9` kèm bật cờ **`Occluded` (`Q`)** tại các frame bị thân cây che hoàn toàn.

## 5. Tổng hợp đóng góp

- **Trương Thành Đức (STT 1 · frame 0–3 · Trưởng nhóm):** Dựng repo nhóm, điều phối chia khúc và ghép tệp bằng `tools/ghep.py`, nộp mốc Phase 1; gán cuboid & Track khúc `0–3`, khởi tạo cấp `gid 1..16` tại frame 0 và kiểm chéo khúc `3–6` của STT 2.
- **Trần Trọng Hoàng Vũ (STT 2 · frame 3–6 · Giữ guideline):** Tổng hợp và duy trì 13 quy ước trong `QUYET_DINH.md` cho cả hai phase; gán cuboid & Track khúc `3–6` (kế thừa `gid 1..16`, xử lý `Occluded` tại frame 4 và 6) và kiểm chéo khúc `6–9` của STT 3.
- **Nguyễn Phương Nga (STT 3 · frame 6–9 · Giữ sổ ID):** Quản lý và đối soát toàn bộ 20 dòng định danh trong `SO_ID.csv`; gán cuboid & Track khúc `6–9` (kế thừa `15 gid`, xử lý khối 1-frame `gid 11` tại frame 6, cấp mới `gid 17` ở frame 8) và kiểm chéo khúc `9–12` của STT 4.
- **Nguyễn Thái Đức (STT 4 · frame 9–12 · QC):** Tổng hợp biên bản kiểm chéo vòng tròn cả hai phase trong `KIEM_CHEO.md`; gán cuboid & Track khúc `9–12` (nối liền `14 gid`, chỉnh chuẩn hướng `yaw` ở các frame giữa khúc) và kiểm chéo khúc `12–17` của STT 5.
- **Phạm Đức Việt (STT 5 · frame 12–17 · Kiểm hướng và kích thước):** Rà soát độ lệch kích thước/hướng tại cả 5 frame gối và chuẩn hóa kích thước cố định cho 20 Track ở Phase 2; gán cuboid & Track khúc `12–17` (xử lý hai khối 1-frame `gid 1`, `gid 8` ở frame 12, cấp mới `gid 18, 19` ở frame 13, giữ `Occluded` cho `gid 17` từ frame 16–17) và kiểm chéo khúc `17–24` của STT 6.
- **Trần Gia Huy (STT 6 · frame 17–24 · Viết báo cáo):** Biên soạn báo cáo tổng hợp `report/team/group_report.md` và khởi tạo biên bản hiệu chỉnh; gán cuboid & Track khúc `17–24` (nối `gid 17` hiện lại sau `Occluded` ở frame 22–24, cấp mới `gid 20` ở frame 18, đặt `Outside` cho các vật rời vùng) và kiểm chéo khúc `0–3` của STT 1.

Chi tiết phần việc và bài học của từng cá nhân được trình bày tại [TEAM.md](../../TEAM.md) và 6 tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

1. **Bổ sung bảng ánh xạ rõ cho các phương tiện giao thông đô thị lân cận 5 lớp chuẩn:** Ghi rõ ngay trong `GUIDELINE.md` quy tắc xếp xe buýt đô thị (`Bus`) vào lớp `Truck` và phân biệt ranh giới giữa MPV 7 chỗ (`Car`) với minibus/xe thùng kín như VW Transporter (`Van`), kèm kích thước chuẩn tham chiếu để tránh lệch lớp giữa các khúc.
2. **Quy định khóa kích thước chuẩn (`dx, dy, dz`) cho từng vật ngay từ bảng sổ chung trước khi vẽ các frame giữa khúc:** Ở Phase 1, nếu chỉ so khớp tại frame gối (`3, 6, 9, 12, 17`), thành viên vẫn dễ để kích thước hoặc góc `yaw` dao động ở các frame nằm giữa khúc. Việc chốt trước kích thước chuẩn của các xe cứng (`Car`, `Van`, `Truck`, `Cyclist`) trong sổ chung sẽ giảm mạnh lỗi `kích thước lệch quá 15%` ngay từ lần ghép đầu.
3. **Hướng dẫn minh họa tình huống vật bị che khuất đúng tại frame gối nhau:** Khi một vật bị cây hoặc xe lớn che khuất `0` điểm LiDAR ngay tại frame gối (như `gid 15` ở frame 6 và `gid 17` ở frame 17), cả hai thành viên kề nhau cần thống nhất giữ khối nội suy bật `Occluded` (`Q`) tại frame gối đó để công cụ ghép nối liền một Track duy nhất mà không báo lệch `chỉ người k gán`.
