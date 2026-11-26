# Báo cáo Day 13 — Luong Hoang Bao Tran, 2A202603077

> **Cách dùng mẫu này:** đổi tên file thành `<MSSV>_<HoTen>.md` (họ tên không dấu, viết liền), ví dụ `2A202600123_NguyenVanAn.md`. Đổi tên, đừng chép thành file thứ hai.
>
> Xoá mọi dấu TODO và dòng gợi ý (dòng bắt đầu bằng `>`). Mỗi con số lấy từ **bảng A** hoặc **phiếu tự kiểm** trong `submission/`, kèm đơn vị (m, °). Ảnh để trong `report/individual/images/` (nộp LMS trong file zip, không commit); trong báo cáo chỉ ghi **tên file ảnh**. Báo cáo này nằm trên repo public: không chép biển số, chữ trên biển hiệu hay biển chỉ đường, tên đường, địa danh; nhắc tới bạn khác thì ghi MSSV, không ghi họ tên. Cả báo cáo ~2 trang.

## 1. Kết luận trước
Mã số: `2A202603077`; task: `D13-2A202603077`. Mười frame: `s01f24`, `s01f59`, `s02f38`, `s02f54`, `s03f25`, `s03f50`, `s04f14`, `s04f29`, `s05f15`, `s05f38`. Tài khoản CVAT: `cvatlocaloflilianna`. Trình duyệt: Chrome. Phiên bản CVAT: 2.74.1. Hệ điều hành và MSSV bạn ngồi cạnh: Không thực hiện.

Tôi đã gán **65 cuboid**. Frame ít nhất là `s03f25` với 2 cuboid; lý do cần ghi theo quan sát thực tế của tôi: theo quan sát trên camera, chỉ có 2 chiếc oto ở cam03, đối chiếu với point cloud cũng chỉ nhìn rõ 2 vật thể đó. Phiếu `selfcheck` đang cờ **17/65 cuboid**; đây là cảnh báo để xem lại, không tự động kết luận là sai. Phần tôi tin nhất và phần còn yếu nhất (hướng, đáy, kích thước, class hoặc vật xa): phần tin nhất: class và vật xa, phần yếu nhất: đáy (hay bị tình trạng đáy thấp/cao hơn mặt đường dưới 1m).

Trong CVAT, tôi đổi góc nhìn bằng cách xoay và dời khung 3D, đồng thời nhìn từ trên xuống để kiểm tra vị trí. Tôi vẽ cuboid bằng **Shape**, đặt hộp bằng nháy đúp rồi chỉnh trên các khung **Top/Side/Front**. Tôi bật **Cuboid orientation** để kiểm tra hướng và đối chiếu cuboid trên ảnh camera từ kết quả `preview`.

## 2. Đọc frame (Bước 2)
Hai frame đọc kỹ. Ảnh: `s01f24`, `s01f59` (ảnh nhìn từ trên xuống, có đánh dấu phía trước, +x, +y).

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| `s01f24` | cạnh trên của ảnh nhìn từ trên xuống, x chỉ về cạnh trái, y chỉ về cạnh phải  | mặt đường phẳng, thấp hơn lidar tầm 2,35m đến 3,6m | 30 | bus | car | hai chiếc xe phía sau bus |
| `s01f59` | cạnh trên của ảnh nhìn từ trên xuống, x chỉ về cạnh trái, y chỉ về cạnh phải  | mặt đường phẳng, thấp hơn lidar tầm 2,35m đến 3,6m | 40 | car | car | cụm phía trước vật xa nhất nhìn được |

Ba điều chỉ camera cho biết là: (1) màu sắc của vật thể, (2) texture và đặc điểm bề mặt, (3) các chi tiết hình ảnh như biển báo, đèn tín hiệu hoặc đặc điểm nhận dạng trực quan. Ba điều chỉ LiDAR cho biết là: (1) khoảng cách không gian chính xác đến vật thể, (2) kích thước 3D của vật thể theo mét, (3) độ cao và vị trí hình học của vật thể so với mặt đường.

Tám frame lướt còn lại: `s02f38`, `s02f54`, `s03f25`, `s03f50`, `s04f14`, `s04f29`, `s05f15`, `s05f38`.

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| s02f38 | cạnh trên |  |
| s02f54 | cạnh trên |  |
| s03f25 | cạnh trên |  |
| s03f50 | cạnh trên |  |
| s04f14 | cạnh trên |  |
| s04f29 | cạnh trên |  |
| s05f15 | cạnh trên |  |
| s05f38 | cạnh trên |  |

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh: `t2-a-car`, `t2-b-bus-truck`, `t2-c-ped-cyclist`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) xe con gần | TODO(học viên) | | | | | |
| (b) xe buýt hoặc xe tải | TODO(học viên) | | | | | |
| (c) người đi bộ hoặc xe hai bánh | TODO(học viên) | | | | | |

TODO(học viên): vòng hiệu chuẩn: cuboid của bạn lệch so với các bạn ở điểm nào, cả lớp chốt cách hiểu guideline nào? Và các vật bạn **bỏ qua vì không đủ cơ sở** (frame, vị trí, mô tả, loại nghi vấn như UNCERTAIN_CLASS / LOW_VISIBILITY), hoặc ghi "không có".

## 4. Bốn hiện tượng chất lượng (Bước 4)

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | s05f38 | Có thể do vật thể gần che khuất một phần vật thể phía sau; đây chỉ là giả thuyết. | bị che 1 nửa thân dưới xe, suy ra được 1 chiều dài của xe | Bật `occluded`; cuboid bao cả phần bị che nhưng chỉ suy luận trong phạm vi có cơ sở. |
| 2. Thưa ở xa | s03f25 | Mật độ điểm giảm theo khoảng cách và vật thể ở xa nhận ít phản hồi LiDAR hơn. | vật thể ở xa là 1 chiếc bus, nhưng chỉ có point cloud ở phần mặt đuôi xe quay về lidar, nếu xoay ngang đề nhìn mặt ngang của xe => hầu như ko ước lượng được chiều dài | Chỉ gán nếu còn thấy khoảng 15–20% thể tích; nếu không đủ cơ sở thì bỏ qua và ghi `LOW_VISIBILITY`. |
| 3. Phản xạ thấp / ít điểm bất thường | s03f50 | Có thể liên quan đến vật liệu, góc chiếu hoặc bề mặt phản xạ; không khẳng định nguyên nhân. | vùng ít điểm: mặt top và side của chiếc bus | Ghi nguyên nhân là giả thuyết, không biến vùng điểm bất thường thành một vật thể nếu chưa đủ bằng chứng. |
| 4. Điểm lạ | Không có frame | Có thể là nhiễu, phản xạ hoặc điểm không thuộc vật thể; nguyên nhân chỉ là giả thuyết. | Không có  | Không gán nhãn điểm lạ thành vật thể. |

## 5. Số từ cuboid của tôi (Bước 5)
Lấy từ `submission/D13-<MÃ SỐ>-bangA.csv`; số điểm lấy từ cột `points_in` của `-tukiem.csv`. Mặt đường khoảng −1,7 m: z đáy lệch hơn 0,3 m là lơ lửng hoặc chìm.

| Cuboid (frame, idx, class) | z | h | z đáy = z − h/2 | dist_m | r = √(x²+y²+z²) | yaw_deg | Nhận xét (lơ lửng / chìm / chạm đường) |
|---|---|---|---|---|---|---|---|
| `s01f59`, idx 2, Car | -0.850 | 1.318 | -1.509 | 2.87 | 3.00 | 270.9 | chạm đường, cần xác nhận bằng ảnh |
| `s05f15`, idx 11, Truck | -0.387 | 3.278 | -2.026 | 53.53 | 53.53 | 88.1 | đáy thấp hơn mức tham chiếu khoảng -1.7 m; cần xem lại |
| `s04f29`, idx 6, Car | -0.501 | 1.202 | -1.102 | 17.10 | 17.12 | 271.8 | self-check cảnh báo đáy cao; cần xem lại |
| TODO(học viên) | | | | | | | |

 (a) Cuboid gần nhất là `s01f59`, idx 2, Car: `dist_m = 2.87 m`, `r ≈ 3.00 m`. Cuboid xa nhất là `s05f15`, idx 11, Truck: `dist_m = 53.53 m`, `r ≈ 53.55 m`. (b) Tôi chọn Cyclist ở `s01f24`, idx 4, có kích thước `length × width × height = 2.216 × 1.148 × 1.764 m`. So với bảng 4.3 của Cyclist (`1.6–1.9 × 0.50–0.70 × 1.6–1.9 m`), chiều dài và chiều rộng lớn hơn khoảng tham chiếu, còn chiều cao nằm trong khoảng. Sai lệch có thể do cuboid bao cả người và xe đạp hoặc bao rộng phần điểm thưa. Tôi chọn Car ở `s01f24`, idx 1, có kích thước `4.250 × 1.651 × 1.433 m`. So với khoảng Sedan/hatchback (`3.8–5.0 × 1.70–1.90 × 1.40–1.60 m`), chiều dài và chiều cao phù hợp, còn chiều rộng nhỏ hơn khoảng tham chiếu một chút; nguyên nhân có thể là điểm biên của xe ít hoặc hộp được kéo hơi hẹp. (c) Xe cùng chiều là `s01f24`, idx 1, Car, có `yaw_deg = 268.1°`, gần 270°. Xe ngược chiều là `s01f24`, idx 2, Car, có `yaw_deg = 90.4°`, gần 90°. Như vậy hướng mũi tên yaw của hai xe phù hợp với quy ước: xe cùng chiều hướng gần 270°, còn xe ngược chiều hướng gần 90°.

Mật độ theo khoảng cách (4 cuboid ở các `dist_m` khác nhau):

| Cuboid (frame, idx, class) | dist_m | Số điểm (`points_in`) |
|---|---|---|
| `s01f24`, idx 1, Car | 6.44 | 2094 |
| `s01f24`, idx 7, Car | 18.74 | 412 |
| `s03f50`, idx 4, Car | 24.05 | 235 |
| `s05f15`, idx 2, Car | 42.50 | 82 |

Số điểm nhìn chung giảm khi khoảng cách tăng: từ 2094 điểm ở 6.44 m xuống 82 điểm ở 42.50 m, phù hợp với xu hướng thưa dần theo khoảng cách trong slide. Hai cuboid tôi đã sửa sau `preview` / `selfcheck` là `s01f59`, idx 7, Car và `s04f29`, idx 6, Car; nội dung chỉnh sửa: chỉnh đáy car cho khớp với mặt đường. Tôi giữ nguyên các cảnh báo về `height`, `width`, `length` vì độ lệch số không đáng kể.

Tôi bỏ qua phần đổi kiểm với bạn bên cạnh.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc
(a) Nhãn 3D dùng mét vì mô hình cần học vị trí và kích thước vật thể trong không gian thực, không phụ thuộc riêng vào độ phân giải hay góc nhìn của ảnh. Vật ở xa thường có ít điểm LiDAR hơn nên cần quy tắc riêng để tránh suy diễn quá mức từ dữ liệu thưa.

(b) Công cụ AI: Codex. Mục đích chính: hỗ trợ tổng hợp số liệu từ bảng A, phiếu tự kiểm và soạn báo cáo. Tôi dùng kết quả để điền các phần có thể kiểm chứng từ file, còn các nhận xét trực quan vẫn cần đối chiếu với ảnh CVAT.

(c) Điều còn chưa chắc: xe bus ở frame `s05f38` khi xem trên camera `cam03`.
