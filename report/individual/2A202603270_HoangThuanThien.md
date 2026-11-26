# Báo cáo Day 14 — Hoàng Thuận Thiên — 2A202603270

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `2A202603270`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng từ mức gốc `0.1` lên khoảng `0.3`–`0.4`).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Ở tập A, cấu hình gốc tạo ra nhiều box thừa hơn box sót (`26` box cần xóa so với `9` box cần thêm và `1` box cần sửa, tổng chi phí `17.3`). Riêng frame `s04f57` có `10` box thừa (`0` box sót) và nhiều box có `score` thấp (`7` box dưới `0.3`, `11` box dưới `0.4`), còn `s01f24` cũng có `6` box dưới `0.4`. Tăng `score_thr` lên khoảng `0.3`–`0.4` dự kiến sẽ lọc bớt các box nhiễu điểm thấp để giảm công xóa (`0.3` điểm/box), đồng thời tránh đặt quá cao (ví dụ `0.5`) để không làm sót thêm vật thể thật (bị phạt nặng `1.0` điểm/box).

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 26 | 9 | 1 | 17.3 |
| `best_config.json` | 20 | 9 | 1 | 15.5 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.2`, `min_points: 0 -> 5`.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  - `s01f24: cấu hình chọn {'score_thr': '0.2', 'min_points': '5'} → 6.9 (tốt nhất có thể 6.7)`
  - `s04f57: cấu hình chọn {'score_thr': '0.2', 'min_points': '5'} → 1.5 (tốt nhất có thể 1.5)`
  - `s05f12: cấu hình chọn {'score_thr': '0.2', 'min_points': '5'} → 7.1 (tốt nhất có thể 7.1)`
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Rất ổn định — trên cả 3 lượt leave-one-out đều chọn đúng một cấu hình `{'score_thr': '0.2', 'min_points': '5'}` và chi phí đạt sát hoặc bằng mức tối ưu (`oracle`) của từng frame (`6.9` vs `6.7`, `1.5` vs `1.5`, `7.1` vs `7.1`). Tôi chọn cấu hình này vì giảm được `6` box thừa (`26 -> 20`) mà không làm tăng số box bị sót (`9`).

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603270/compare/s04f57.jpg)

- `scripts/pp_compare.py` báo giảm **10%** công sửa trên tập A (`17.3 -> 15.5`; trong đó `s04f57` giảm từ `3.0` xuống `1.5`, `s01f24` từ `7.2` xuống `6.9`, `s05f12` giữ nguyên `7.1`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 **đúng một phần**: tăng `score_thr` đúng là giúp giảm công sửa nhờ lọc các box thừa điểm thấp (đặc biệt ở `s04f57`), nhưng mức `0.3`–`0.4` mình dự đoán lại hơi cao. Khi tăng `score_thr` lên `0.3` (`min_points=5`), số box xóa giảm xuống `17` nhưng số box sót tăng lên `10` (chi phí `15.6`), còn ở `0.4` số box sót tăng lên `13` (chi phí `17.1`). Mức tối ưu thực tế là tăng nhẹ `score_thr` lên `0.2` kết hợp `min_points=5` (xóa giảm từ `26` xuống `20`, thêm giữ nguyên `9`, sửa giữ nguyên `1`).

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603270/frames_B.txt --config d14_2A202603270/best_config.json --gt d14_2A202603270/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 235 | 9 | 7 | 83.0 |

- Loại box tốn công sửa nhất ở tập B: Tính theo tổng chi phí, **xóa box thừa** chiếm tỷ trọng lớn nhất (`235 × 0.3 = 70.5 / 83.0` điểm chi phí, nhiều frame như `s02f55` phải xóa tới `41` box, `s05f48` xóa `29` box) do model sinh nhiều dự đoán nhiễu ở hàng cây/vật cản và `Cyclist` giả khi `score_thr = 0.2`. Tính trên từng thao tác, việc **thêm mới** (`9` box bị sót, chủ yếu là xe/người ở xa hoặc bị che khuất) và **sửa lớp/kích thước** (`7` box, bao gồm chỉnh kích thước và đổi nhãn xe lớn sang `Truck`/`Bus`) mất nhiều thời gian căn chỉnh 3 mặt cắt nhất.

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật):
  1. **Chỉ tune trên 3 frame tập A là quá ít:** Cấu hình `score_thr = 0.2, min_points = 5` tối ưu trên 3 frame tập A (`s01f24`, `s04f57`, `s05f12`), nhưng khi áp dụng sang 12 frame tập B (gồm cả `sequence_02` và `sequence_03` chưa từng xuất hiện ở tập A) vẫn còn tới `235` box thừa trên `378` box dự đoán (`GT = 152`).
  2. **Khác biệt miền dữ liệu KITTI vs VF:** Trọng số PointPillars huấn luyện trên KITTI (LiDAR 64 tia, chỉ nhìn phía trước, chỉ có 3 lớp `Car`/`Cyclist`/`Pedestrian`), không học trực tiếp `Truck`/`Bus` và dễ nhận nhầm bụi cây/cột thành `Car`/`Cyclist`, nên vẫn cần người kiểm tra và sửa tay toàn bộ.
  3. **Công thức chi phí chỉ mang tính xấp xỉ:** Hệ số `0.3·xóa + 1.0·thêm + 0.5·sửa` chưa phản ánh hoàn toàn thời gian thao tác thực tế trên CVAT (khi số lượng box cần xóa quá lớn — `235` box — tổng thời gian rà soát và xóa từng box trên 3D viewer vẫn rất đáng kể).
