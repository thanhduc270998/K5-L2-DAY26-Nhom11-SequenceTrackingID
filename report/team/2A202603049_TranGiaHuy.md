# Báo cáo cá nhân — Trần Gia Huy - 2A202603049

## 1. Thông tin thành viên

- Họ tên: Trần Gia Huy
- MSSV: 2A202603049
- Email: 26ai.huytg2@vinuni.edu.vn
- STT trong nhóm (khớp `6.json`): 6
- Khúc phụ trách (frame): 17–24
- Vai trò trong nhóm: Viết báo cáo

## 2. Phần việc phụ trách

- Tham gia hiệu chỉnh chung trên frame `0` và frame `12`, tổng hợp các quy ước đã thống nhất của nhóm vào `QUYET_DINH.md`.
- Thực hiện gán cuboid 3D (Phase 1) và nối Track + gán `gid` (Phase 2) cho khúc **frame `17–24`** (gồm frame gối `17` với STT 5), xuất đúng bản gốc trong `goc/` và bản sau chỉnh sửa.
- Thực hiện kiểm chéo vòng tròn cho khúc của **STT 1 — Trương Thành Đức (frame `0–3`)**, ghi nhận lỗi cụ thể vào `KIEM_CHEO.md`, đồng thời phối hợp xử lý bất đồng tại frame gối `17` với **STT 5 — Phạm Đức Việt**.
- Đảm nhiệm vai trò **Viết báo cáo**: tổng hợp báo cáo nhóm `report/team/group_report.md` và hoàn thiện báo cáo cá nhân.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập đủ **17 vật ở frame `0`** (`11 Pedestrian`, `3 Car`, `1 Van`, `1 Truck`, `1 Cyclist`) và **13 vật ở frame `12`** (`7 Pedestrian`, `3 Car`, `1 Van`, `1 Truck`, `1 Cyclist`). Đối chiếu với các thành viên trên ảnh camera và point cloud, ghi nhận 9 mục quyết định chuẩn hóa vào `QUYET_DINH.md` (xếp xe buýt vào `Truck`, xe VW xanh đậm vào `Van`, chuẩn hóa hướng mũi ô tô đỗ/người đi bộ/người đi xe đạp, loại trừ xe đạp dựng không người).
- **Phase 1 (cuboid):** Gán hoàn chỉnh **73 khối `Shape`** trên 8 frame `17–24` (`46 Pedestrian`, `13 Car`, `8 Truck`, `6 Van`), căn đủ 3 hình chiếu Top/Side/Front, kiểm tra đáy chạm mặt đường và khoảng cách ≤ 40 m, bổ sung đầy đủ thuộc tính `occlusion`, `truncated` (ví dụ xe `Van` xanh cắt mép trái ở frame 19–22) và `uncertain`, để trống `gid`. Xuất bản gốc `nop_bai/p1/goc/6.json` và giữ nguyên không chỉnh sửa sau kiểm chéo.
- **Kiểm chéo & sửa lỗi:**
  - Kiểm chéo `nop_bai/p1/1.json` (STT 1, frame `0–3`), phát hiện và ghi nhận 7 vấn đề cụ thể trong `KIEM_CHEO.md` (trùng lặp 2 khối `Pedestrian` tại `(20.8–21.6, 8.6)`, gán nhầm `Car` cho xe `Van` xanh, thiếu chiếc `Car` thứ 3 đỗ bên trái, `Cyclist` ngắn `1,15 m`, lệch kích thước `Pedestrian` tại frame gối `3`, và thuộc tính `occlusion`).
  - Tại frame gối `17` với STT 5, chủ động sửa trên `nop_bai/p1/6.json` (giữ nguyên `goc/6.json`): nâng chiều dài `Truck` từ `6,0 m` lên `8,0 m` (neo cố định mặt đuôi ôm sát đám điểm đuôi xe buýt) và đồng bộ kích thước 7 chuỗi `Pedestrian` trên toàn khúc `17–24` theo chuẩn nhóm, phối hợp STT 5 chỉnh hướng 2 người đi bộ xa `(49.3, -5.6)` và `(49.5, -6.4)` → đưa bất đồng cặp `5-6` từ `8` dòng xuống **`0` dòng** (cả nhóm từ `68` dòng xuống **`0` dòng**, ghép hoàn chỉnh `309` khối vào `nop_bai/p1/nhom.json`).
- **Phase 2 (tracking & `gid`):**
  - Nạp bản ghép `nhom_p1.zip` tạo task `P2`, gộp toàn bộ các khối `Shape` trong khúc `17–24` thành **`12` Track (`0` Shape rời)** hoàn chỉnh bằng công cụ `M` (Merge) và đặt đúng trạng thái **`Outside (O)`** khi vật rời vùng gán (`gid=2, 6, 7` tại frame `20`; `gid=4` tại frame `23`).
  - Tiếp nhận khớp **100%** **`11` `gid`** có mặt ở frame gối `17` từ STT 5 (`gid = 2, 3, 4, 6, 7, 14, 15, 16, 17, 18, 19`) và cấp mới liên tiếp **`gid = 20`** (`Car`, frame `18–24`).
  - Kiểm tra bằng chế độ **Color by → Instance**, xác nhận mỗi vật giữ đúng 1 màu xuyên suốt khúc `17–24`, xuất bản gốc `nop_bai/p2/goc/6.json` và `nop_bai/p2/6.json` (commit `39b0546`). Khi ghép `--track` thành `nop_bai/p2/nhom.json` (`20` Track thống nhất `gid 1..20`), cặp nối **`5-6` đạt `0` lỗi** (`0` thiếu `gid`, `0` khác `gid`, `0` tráo ID).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/6.json`, `nop_bai/p2/goc/6.json`
- Bản sau sửa: `nop_bai/p1/6.json`, `nop_bai/p2/6.json`
- Ghi nhận khác: `QUYET_DINH.md` (9 mục chốt hiệu chỉnh), `KIEM_CHEO.md` (7 mục kiểm chéo `6 → 1`), `SO_ID.csv`, `report/team/group_report.md`
- Các commit cá nhân tiêu biểu: Phase 1 (`2817a76`, `444a306`, `0cc17e0`, `bb45ffa`, `a4892c1`, `9732d18`), Phase 2 (`39b0546`), báo cáo cá nhân (`89ba7d3`)

## 5. Tự đánh giá và bài học rút ra

- **Ưu điểm:** Khúc `17–24` đạt độ khít tốt, đầy đủ thuộc tính `occlusion / truncated / uncertain`; phát hiện sớm lỗi trùng lặp khối và lệch lớp/hướng khi kiểm chéo; phối hợp chặt với STT 5 để đạt **`0` lỗi tại frame nối `17` ở cả Phase 1 lẫn Phase 2** (`12` Track, `gid` khớp `100%`).
- **Hạn chế ban đầu đã khắc phục:** Ở lượt gán đầu tiên trong Phase 1 đã dùng công cụ `Track` và vô tình để bật `Outside` ở frame 23 nhưng hiện lại ở frame 24 cho xe `Van`; nhờ rà soát lại `annotations.json` trước khi nộp đã kịp sửa sạch lỗi khối ma và chuyển toàn bộ sang thuần `Shape`, chỉ giữ đúng khúc `17–24`.
- **Bài học rút ra:** Cần chốt sớm kích thước tham chiếu cho các vật bị che một phần (đặc biệt xe buýt `Truck` dài `~8 m` và cỡ hộp `Pedestrian`) ngay tại bước hiệu chỉnh frame `0` và `12` để tránh phải chỉnh sửa nhiều vòng tại các frame gối; ở Phase 2 việc phân biệt rõ `Outside (O)` với `Occluded (Q)` và chuyển giao `gid` theo thứ tự khúc giúp ghép chuỗi 25 frame không bị vỡ hay tráo ID; luôn giữ sạch repo (không giải nén backup CVAT trực tiếp trong thư mục Git, dùng email `noreply`).


