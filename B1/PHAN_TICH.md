# Phân tích và thiết kế: tra cứu kho trang sức PNJ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả hợp lệ | Xử lý / thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem kho | Chọn `1` (`str`) | In `<i>. <mã> \| <tên>` từ `0` | Kho rỗng không in dòng nào (Bẫy 3) |
| 2. Tra mã | Mã (`str`) | `Tìm thấy <mã> \| <tên> ở vị trí <i> (<k> lần xét)` hoặc `Không có <mã> (<k> lần xét)` | Bẫy 1: mã đầu/cuối (`PNJ1003`, `PNJ1030`) vẫn tìm thấy sau 3 lần xét. Bẫy 2: mã giữa/nhỏ hơn/lớn hơn đều báo không có. Bẫy 3: kho rỗng trả không có (0 lần xét). Bẫy 5: 20.000 lần tra / 9.000 mã <= 14 lần xét, dưới 2s. Mã sai: `Lỗi: Mã sản phẩm phải có dạng PNJ và 4 chữ số` |
| 3. Thêm sản phẩm | Mã (`str`), tên (`str`) | `Đã thêm <mã> ở vị trí <i>` | Bẫy 3, 4: kho rỗng chèn vào `0`; mã nhỏ nhất vào `0`, lớn nhất vào cuối, giữ đúng thứ tự. Mã sai: `Lỗi: Mã sản phẩm phải có dạng PNJ và 4 chữ số`; trùng mã: `Lỗi: Mã sản phẩm đã có: <mã>`; tên rỗng hoặc > 30 ký tự: `Lỗi: Tên sản phẩm phải có từ 1 đến 30 ký tự` (không đổi kho) |
| 4. Thoát / Menu | Chọn `1`-`4` (`str`) | Chọn `4`: `Kho có <n> sản phẩm. Tạm biệt!` rồi thoát | Chọn ngoài `1`-`4`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. Khởi tạo `items = make_stock()`, vào vòng lặp `while True`, in menu và đọc `choice`.
2. Chọn `1`: duyệt `items` in `<vị trí>. <mã> | <tên>`.
3. Chọn `2`: đọc mã, chuẩn hóa qua `check_code`, gọi `find_item(items, code)` rồi in kết quả tìm thấy hoặc không có kèm số lần xét.
4. Chọn `3`: đọc mã và tên, gọi `add_item(items, code, name)` để kiểm tra hợp lệ, tìm vị trí chèn bằng `insert_position` và chèn vào `items`.
5. Chọn `4`: in số sản phẩm hiện có và `break`. Nhập sai lựa chọn thì báo lỗi nhập menu; mọi `ValueError` ở mục 2, 3 đều được bắt và in `Lỗi: <thông báo>` để không dừng chương trình.

## 3. Tìm kiếm nhị phân: giải thuật, lưu đồ, chạy tay

### Giải thuật từng bước (`find_item`)
- **B1:** Chuẩn hóa `target = code.strip().upper()`, đặt `lo = 0`, `hi = len(items) - 1`, `steps = 0`.
- **B2:** Nếu `lo > hi` thì sang **B5**.
- **B3:** Tính `mid = (lo + hi) // 2`, tăng `steps += 1`, lấy `mid_code = items[mid][0]`.
- **B4:**
  - Nếu `mid_code == target`: trả về `(mid, steps)`.
  - Nếu `mid_code < target`: gán `lo = mid + 1`, quay lại **B2**.
  - Ngược lại (`mid_code > target`): gán `hi = mid - 1`, quay lại **B2**.
- **B5:** Trả về `(None, steps)`.

### Lưu đồ
```text
[Bắt đầu: lo=0, hi=n-1, steps=0]
               |
               v
       / lo <= hi ? \ --(Sai)--> [Trả (None, steps)] -> (Kết thúc)
               |
             (Đúng)
               v
   [mid = (lo+hi)//2, steps += 1]
               |
               v
   / items[mid][0] == target ? \ --(Đúng)--> [Trả (mid, steps)] -> (Kết thúc)
               |
             (Sai)
               v
   / items[mid][0] < target ? \
      |                    |
    (Đúng)               (Sai)
      v                    v
 [lo = mid + 1]       [hi = mid - 1]
      \                    /
       +-------> quay lại lo <= hi
```

### Chạy tay trên 7 mã mẫu
Danh sách: `0:PNJ1003, 1:PNJ1008, 2:PNJ1012, 3:PNJ1017, 4:PNJ1021, 5:PNJ1026, 6:PNJ1030`.

**Tra `PNJ1003`:**

| Lần | `lo` | `hi` | `mid` | `items[mid][0]` | So sánh & cập nhật |
|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | `PNJ1017` | `PNJ1017 > PNJ1003` -> `hi = 2` |
| 2 | 0 | 2 | 1 | `PNJ1008` | `PNJ1008 > PNJ1003` -> `hi = 0` |
| 3 | 0 | 0 | 0 | `PNJ1003` | Bằng -> trả `(0, 3)` |

**Tra `PNJ1030`:**

| Lần | `lo` | `hi` | `mid` | `items[mid][0]` | So sánh & cập nhật |
|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | `PNJ1017` | `PNJ1017 < PNJ1030` -> `lo = 4` |
| 2 | 4 | 6 | 5 | `PNJ1026` | `PNJ1026 < PNJ1030` -> `lo = 6` |
| 3 | 6 | 6 | 6 | `PNJ1030` | Bằng -> trả `(6, 3)` |

**Tra `PNJ1020`:**

| Lần | `lo` | `hi` | `mid` | `items[mid][0]` | So sánh & cập nhật |
|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | `PNJ1017` | `PNJ1017 < PNJ1020` -> `lo = 4` |
| 2 | 4 | 6 | 5 | `PNJ1026` | `PNJ1026 > PNJ1020` -> `hi = 4` |
| 3 | 4 | 4 | 4 | `PNJ1021` | `PNJ1021 > PNJ1020` -> `hi = 3` |

Sau lần 3 có `lo = 4 > hi = 3`, thoát vòng lặp và trả `(None, 3)`.

## 4. Vì sao `lo <= hi`; vì sao vòng lặp dừng

- **Phải dùng `lo <= hi`:** Vì ta tìm trên đoạn đóng `[lo, hi]`, khi `lo == hi` thì vẫn còn đúng 1 phần tử `items[lo]` chưa kiểm tra. Nếu viết `while lo < hi` khi tra mã đầu `PNJ1003`: lần 1 `(0, 6) -> hi = 2`, lần 2 `(0, 2) -> hi = 0`; đến đây `lo = 0, hi = 0`, điều kiện `0 < 0` sai nên vòng lặp thoát luôn mà chưa xét `items[0]` và báo sai là không có (mã cuối `PNJ1030` cũng bị lỗi tương tự khi về `lo = 6, hi = 6`).
- **Vòng lặp luôn dừng:** Ở mỗi bước chưa tìm thấy, ta cập nhật `lo = mid + 1` hoặc `hi = mid - 1` (bỏ hẳn `mid` khỏi đoạn tìm). Vì `lo <= mid <= hi`, số phần tử trong đoạn `[lo, hi]` luôn giảm chặt sau mỗi vòng, nên cuối cùng chắc chắn tìm thấy hoặc `lo > hi` rồi dừng. Trường hợp kho rỗng có `lo = 0, hi = -1`, dừng ngay với 0 lần xét.

## 5. Số lần xét nhiều nhất và Big-O

- **Số lần xét nhiều nhất với `n` mã:** `floor(log2(n)) + 1` (khi `n = 0` là `0` lần).
  - Với `n = 7`: tối đa `floor(log2(7)) + 1 = 3` lần.
  - Với `n = 9.000`: tối đa `floor(log2(9000)) + 1 = 14` lần (do `2^13 = 8192 <= 9000 < 16384 = 2^14`).
- **Big-O:**
  - **Tra cứu (`find_item`):** thời gian `O(log n)` vì mỗi bước bỏ ít nhất một nửa đoạn tìm; bộ nhớ phụ `O(1)`.
  - **Thêm sản phẩm (`add_item`):** bước tìm vị trí chèn (`insert_position`) tốn `O(log n)`, nhưng bước `items.insert(pos, ...)` trên `list` tốn `O(n)` trong trường hợp xấu nhất (phải dịch các phần tử phía sau sang phải). Vậy tổng độ phức tạp thời gian của thêm sản phẩm là `O(n)`, bộ nhớ phụ `O(1)`.
