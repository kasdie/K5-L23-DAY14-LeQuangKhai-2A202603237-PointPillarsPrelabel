# Báo cáo Day 14 — Lê Quang Khải — 2A202603237

- Mã học viên dùng với `--student`: `2A202603237`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Dự đoán do AI hỗ trợ soạn trước khi chạy sweep, dựa trên `pred_A.json` và ảnh BEV có đối chiếu ảnh camera.

- Dự đoán tăng `score_thr` từ `0.1` lên `0.3` sẽ giảm công sửa nhiều nhất. Giữ `min_points=0` trong dự đoán này.
- Trên BEV `s03f41`, nhiều hộp nằm dọc dải cây hai bên đường. Ảnh `cam05`, `cam06` và `cam08` cho thấy một số vị trí trong dải đó là cây hoặc bụi. `s02f15` cũng có hộp chiếu vào khu vực hàng rào và xe hai bánh dựng trên vỉa hè. Việc tăng ngưỡng lên `0.3` sẽ lọc 16/98 hộp dự đoán. Toàn bộ hộp hiện có ít nhất 5 điểm LiDAR nên `min_points=5` dự kiến ít tác động.
- Chọn thử `0.3` vì `0.4` sẽ lọc 41/98 hộp và có thể làm mất thêm vật thật. Một hộp bỏ sót tốn 1 điểm thêm lại, còn mỗi hộp thừa tốn 0.3 điểm xóa. Cần nhãn tham chiếu tập A để kiểm chứng dự đoán.

## 2. Tập A: sửa tay và tune

AI hỗ trợ rà ảnh camera, đối chiếu cụm điểm LiDAR và lưu chỉnh sửa trong CVAT. Bản xuất `ref_A.json` có 47 cuboid trên 3 frame. Lượt rà đã bỏ 52 hộp, chỉnh hướng một ô tô ở `s01f55` và thêm một Cyclist bị che một phần ở `s02f15`, dựa trên `cam01`, `cam03` và cụm điểm LiDAR. Một số vật xa hoặc bị che vẫn khó xác định.

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 52 | 1 | 0 | 16.6 |
| `best_config.json` | 5 | 14 | 0 | 15.5 |

- Tăng `score_thr` từ `0.1` lên `0.5`, giữ `min_points=0`. Hai giá trị `min_points=0` và `5` hòa điểm ở ngưỡng `0.5`.
- Leave-one-out cho `s01f55` chọn `(0.5, 0)` và đạt 7.3, mức thấp nhất trong lưới là 3.3. Với `s02f15`, cấu hình `(0.5, 0)` đạt 5.9 so với mức thấp nhất 4.3. Với `s03f41`, cấu hình `(0.1, 0)` đạt 9.0 so với mức thấp nhất 2.3.
- Cấu hình thiếu ổn định trên từng frame. Vẫn dùng `(0.5, 0)` cho tập B vì nó có tổng chi phí thấp nhất trên ba frame A. Số hộp sót tăng nên cần rà lại ảnh và LiDAR khi sửa B.

## 3. Trước/sau (bước 8)

![So sánh cấu hình gốc và cấu hình đã tune trên s03f41](../../d14_2A202603237/compare/s03f41.jpg)

- `scripts/pp_compare.py` báo giảm khoảng 7% chi phí sửa trên A, từ 16.6 xuống 15.5. Chi phí ở `s03f41` giảm từ 9.0 xuống 2.3, còn `s01f55` tăng từ 3.3 lên 7.3 và `s02f15` tăng từ 4.3 lên 5.9.
- Dự đoán đúng về hướng tăng ngưỡng và sai về giá trị `0.3`. Tại `0.3`, chi phí tăng lên 18.3. Tại `0.5`, số hộp cần xóa giảm từ 52 xuống 5 và số hộp cần thêm tăng từ 1 lên 14. Tổng chi phí giảm 1.1 điểm. Số hộp tính là cần sửa theo công thức bằng 0 ở cả hai cấu hình. Phép đo yaw so sánh phương trục dài nên không đếm thao tác đảo đầu xe 180° trong lượt rà A.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603237/frames_B.txt --config d14_2A202603237/best_config.json --gt d14_2A202603237/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 54 | 22 | 2 | 39.2 |

- 38 trong số 54 hộp cần xóa mang nhãn Car. Cyclist là lớp thiếu nhiều nhất, với 12 trong số 22 hộp cần thêm. Hai hộp ghép được nhưng cần sửa là Car cần đổi thành Truck.
- `ref_B.json` có 150 cuboid trên đủ 12 frame, gồm 123 Car, 17 Cyclist, 7 Pedestrian, 2 Truck và 1 Bus. AI hỗ trợ rà ảnh camera theo từng hộp dự đoán, lấy thêm ứng viên từ lượt suy luận ngưỡng gốc và dựng hộp mới từ ảnh camera cùng các cụm điểm LiDAR. Các chỉnh sửa đã được lưu và xuất từ CVAT. Số thao tác trong bảng do script tính bằng ghép BEV IoU, nên có thể khác số thao tác gán nhãn.

## 5. Giới hạn

- Chỉ tune trên ba frame. Kết quả leave-one-out cho thấy một frame có thể ảnh hưởng mạnh đến cấu hình được chọn.
- Mô hình KITTI chỉ học Car, Cyclist và Pedestrian. Truck và Bus được suy ra từ luật kích thước nên cần đối chiếu riêng trên VF.
- Chi phí xóa, thêm và sửa là điểm có trọng số theo công thức của lab. Báo cáo không đo thời gian sửa trong CVAT.
- Bản nhãn do AI rà soát. Các trường hợp che khuất, rất ít điểm hoặc lớp khó phân biệt còn có sai số. Ví dụ, phương tiện nhỏ phía sau hàng rào ở `s04f56` được gán Cyclist dựa trên ảnh cam06 và cụm điểm LiDAR, nhưng hàng rào che một phần phương tiện. Một xe lớn nhìn qua cam05 ở `s01f20` chưa đủ căn cứ xác nhận tâm hộp nằm trong 50 m.
