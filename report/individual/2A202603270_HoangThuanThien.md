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
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603270/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603270/frames_B.txt --config d14_2A202603270/best_config.json --gt d14_2A202603270/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
