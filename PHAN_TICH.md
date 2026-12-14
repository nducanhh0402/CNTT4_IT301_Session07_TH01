# Phân tích và thiết kế: quầy thuốc Long Châu

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không | Danh sách `<stt>. <mã> \| <tên> \| <số hộp> hộp` và `Đang lưu <size>/<capacity> ô, đã chép <copies> lần` | Chỉ in `size` thuốc đang có, bỏ qua các ô trống |
| 2 | Mã thuốc (`LC` + 3 số), tên thuốc, số hộp (`int > 0`) | `Đã thêm mới <mã>: còn <n> hộp.` hoặc `Đã cộng thêm <mã>: còn <n> hộp.` | Sai mã/số hộp/tên trống (khi mã mới): in `Lỗi: <thông báo>`, quầy giữ nguyên |
| 3 | Mã thuốc (chuỗi) | `Vị trí <i>: <tên>, còn <n> hộp (so sánh <k> mã).` | Không thấy in `Không có thuốc này (so sánh <k> mã).` |
| 4 | Mã thuốc, số hộp bán (`int > 0`) | `Đã bán <mã>: còn <n> hộp.` | Sai số hộp, không có mã, bán quá số lượng: in `Lỗi: <thông báo>`, quầy giữ nguyên |
| 5 | Không | `Đã đóng quầy. Chúc sức khỏe!` rồi thoát | Nhập ngoài `1`–`5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `shelf = make_shelf()` gồm 3 thuốc mẫu.
2. Lặp: in menu và đọc lựa chọn `1`–`5`.
3. Gọi chức năng tương ứng: xem quầy (`1`), nhập thuốc (`2`), tra cứu theo mã (`3`), bán thuốc (`4`), hoặc chào và thoát (`5`).
4. Với mọi thao tác nhập liệu sai, bắt `ValueError` và in `Lỗi: ...` rồi quay lại menu mà không dừng chương trình.

## 3. Mảng động khi thêm 1 đến 9 thuốc

| Lần thêm | size | capacity | copies |
|---|---|---|---|
| 1 | 1 | 1 | 0 |
| 2 | 2 | 2 | 1 |
| 3 | 3 | 4 | 3 |
| 4 | 4 | 4 | 3 |
| 5 | 5 | 8 | 7 |
| 6 | 6 | 8 | 7 |
| 7 | 7 | 8 | 7 |
| 8 | 8 | 8 | 7 |
| 9 | 9 | 16 | 15 |

Tổng số lần chép khi thêm n thuốc: nhỏ hơn `n` (cộng thêm `n` lần ghi thì tổng chi phí nhỏ hơn `2n`), nên chia trung bình mỗi lần thêm vào cuối vẫn tốn `O(1)` và chạy nhanh.

## 4. Tìm theo mã và Big-O

Khi tìm với `n` thuốc: ở đầu so sánh `1` lần, ở cuối so sánh `n` lần, không có cũng so sánh `n` lần.

| Thao tác | Big-O | Lý do |
|---|---|---|
| `append` (không đổi vùng) | `O(1)` | Ghi thẳng vào ô `_data[_size]` |
| `append` (khi đổi vùng) | `O(n)` | Tạo vùng mới gấp đôi và chép toàn bộ `n` phần tử sang (trung bình `O(1)`) |
| `find` | `O(n)` | Duyệt tuần tự tối đa `n` phần tử để so sánh mã |
| `items` | `O(n)` | Sao chép `n` phần tử thật sang list kết quả |
