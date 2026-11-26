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
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603237/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603237/frames_B.txt --config d14_2A202603237/best_config.json --gt d14_2A202603237/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
