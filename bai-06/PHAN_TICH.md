# Phân tích và thiết kế: sổ quỹ Circle K

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem sổ quỹ (2 cách xem)** | - `choice` (`str`): `"1"` (toàn bộ) hoặc `"2"` (`k` gần nhất)<br>- Nếu chọn `"2"`: `k_text` (`str` chuyển sang `int > 0`) | - Cách 1: Mỗi dòng `<mã> \| <loại> \| <tiền> \| số dư <tiền>` (hoặc `Sổ quỹ chưa có giao dịch nào.` nếu sổ rỗng)<br>- Cách 2: `k` dòng gần nhất theo thứ tự mới nhất trước: `<mã> \| <loại> \| <tiền>` | - **Bẫy 2** (`k <= 0`, `k` là số thực `1.5`, chữ `abc`, rỗng): `Lỗi: Số giao dịch phải là số nguyên dương.`<br>- **Bẫy 3** (sổ dài 40.000 dòng): duyệt 1 lượt `O(n)`, hoàn tất < 1 giây.<br>- **Bẫy 5** (menu phụ khác `1`/`2`): `Lựa chọn không hợp lệ.` |
| **2. Ghi giao dịch** | - `kind_text` (`str`): `"THU"` hoặc `"CHI"` (không phân biệt hoa/thường, bỏ khoảng trắng đầu/cuối)<br>- `amount_text` (`str` chuyển sang `int > 0`): số tiền (đồng) | - Sinh mã `GDxxx` tiếp theo, thêm vào cuối sổ và in:<br>`Đã ghi <mã>. Số dư: <tiền>.` | - **Bẫy 1** (chi vượt số dư hiện tại): sổ giữ nguyên, in `Lỗi: Không đủ tiền trong quỹ: số dư <tiền>` (chi đúng bằng số dư hợp lệ, số dư về `0đ`).<br>- **Bẫy 2** (loại khác `THU`/`CHI`): `Lỗi: Loại giao dịch phải là THU hoặc CHI`<br>- **Bẫy 2** (số tiền `<= 0`, số thực `1.5`, chữ, `bool`): `Lỗi: Số tiền phải là số nguyên dương` |
| **3. Báo cáo (2 báo cáo)** | - `choice` (`str`): `"1"` (tổng thu/chi/số dư) hoặc `"2"` (top 3 khoản chi) | - Báo cáo 1: `Tổng thu: <tiền> \| Tổng chi: <tiền> \| Số dư: <tiền>`<br>- Báo cáo 2: tối đa 3 dòng `1. <mã> \| CHI \| <tiền>` (lớn trước, giữ nguyên sổ gốc) | - **Bẫy 4** (các khoản chi bằng nhau): giữ đúng thứ tự xuất hiện trong sổ nhờ thuật toán sắp xếp ổn định (Timsort).<br>- **Bẫy 4** (chưa có khoản chi nào): in `Chưa có khoản chi nào.`<br>- **Bẫy 5** (menu phụ khác `1`/`2`): `Lựa chọn không hợp lệ.` |
| **4. Đo hiệu năng** | Không cần nhập thêm (dùng `SIZES = (20000, 40000, 80000)` trên `make_big_book(n)`) | Bảng gồm 3 cột `n \| tính số dư (ms) \| getsizeof list sổ (byte)` cho `n = 20000, 40000, 80000` (kèm hệ số tăng thời gian) | Không phát sinh lỗi nhập liệu; thời gian chạy nhanh trên `O(n)`. |
| **5. Thoát** | `choice = "5"` tại menu chính | `Chốt ca với số dư <tiền>. Tạm biệt!` và kết thúc vòng lặp chương trình | Không có |
| **Menu chính, menu phụ** | - Menu chính: `choice` (`str` từ `"1"` đến `"5"`)<br>- Menu phụ: `choice` (`str` `"1"` hoặc `"2"`) | Điều hướng tới đúng chức năng tương ứng | - **Bẫy 5** (menu chính khác `1..5`): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`<br>- **Bẫy 5** (menu phụ khác `1`/`2`): `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

1. Khởi tạo sổ quỹ `book = make_book()` với 6 giao dịch mẫu (`GD001`–`GD006`) và quỹ đầu ca `OPENING = 2.000.000đ`.
2. Lặp vô hạn (`while True`):
   - In menu chính (các mục `1`–`5`) và đọc lựa chọn `choice = input("Chọn chức năng (1-5): ").strip()`.
   - Nếu `choice == "1"` -> gọi `view_menu(book)`:
     - In menu phụ (`1` Toàn bộ kèm số dư, `2` `k` giao dịch gần nhất).
     - Nếu `1`: gọi `running_balances(book)` (1 lượt duyệt `O(n)`) và in từng giao dịch kèm số dư.
     - Nếu `2`: kiểm tra `k` là số nguyên dương; nếu sai báo lỗi, nếu đúng in `reversed(book[-k:])`.
     - Khác: in `Lựa chọn không hợp lệ.`
   - Nếu `choice == "2"` -> gọi `add_menu(book)`:
     - Nhập `kind_text`, `amount_text`; gọi `add_tx(book, kind_text, amount_text)`.
     - Nếu hợp lệ: thêm giao dịch mới với mã `next_code(book)` và in `Đã ghi <mã>. Số dư: <tiền>.`
     - Nếu phát sinh `ValueError`: bắt ngoại lệ, không làm thay đổi `book`, in `Lỗi: <thông báo>`.
   - Nếu `choice == "3"` -> gọi `report_menu(book)`:
     - In menu phụ (`1` Tổng thu/chi/số dư, `2` Top 3 khoản chi).
     - Nếu `1`: gọi `totals(book)` và in kết quả.
     - Nếu `2`: gọi `top_expenses(book, 3)`; nếu rỗng in `Chưa có khoản chi nào.`, ngược lại in theo thứ tự `1.`, `2.`, `3.`.
     - Khác: in `Lựa chọn không hợp lệ.`
   - Nếu `choice == "4"` -> gọi `benchmark_menu()`:
     - Gọi `benchmark((20000, 40000, 80000))` dùng `timeit` và `sys.getsizeof`, in bảng kết quả.
   - Nếu `choice == "5"`:
     - Tính `balance(book)`, in `Chốt ca với số dư <tiền>. Tạm biệt!` và thoát vòng lặp (`break`).
   - Lựa chọn khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và quay lại đầu vòng lặp.

## 3. Hai cách tính số dư từng dòng

| Cách | Số phép cộng với n giao dịch | Big-O | Ước tính với 40.000 |
|---|---|---|---|
| **Cộng lại từ đầu cho mỗi dòng** | `1 + 2 + ... + n = n(n + 1) / 2` | `O(n²)` | `40.000 × 40.001 / 2 = 800.020.000` (~800 triệu) phép cộng/trừ. Với tốc độ vòng lặp thuần Python (~10⁷ phép/giây), mất khoảng **50–100 giây**, gây đứng màn hình. |
| **Một lượt duyệt** | `n` | `O(n)` | Chỉ cần đúng **40.000** phép cộng/trừ (cập nhật biến `current_balance` rồi `append` vào kết quả). Chạy thực tế chỉ mất khoảng **2–5 ms** (< 1 giây). |

## 4. Số đo trên máy của bạn

Phiên bản Python, máy đo: `Python 3.14.6 | Windows 11 (AMD64)`

| n | Tính số dư (ms) | getsizeof list sổ (byte) |
|---|---|---|
| 20.000 | 0.69 | 173016 |
| 40.000 | 1.77 (x2.6) | 351064 (x2.03) |
| 80.000 | 3.22 (x1.8) | 711960 (x2.03) |

**Nhận xét:**
- **Hệ số tăng khi `n` gấp đôi:**
  - Thời gian thực thi hàm `balance(book)` tăng xấp xỉ **2 lần** khi `n` tăng gấp đôi (từ `0.69 ms` lên `1.77 ms` ~ `x2.6`, và từ `1.77 ms` lên `3.22 ms` ~ `x1.8`, dao động nhỏ do cache CPU/hệ điều hành ở mức mili-giây), khẳng định độ phức tạp thời gian tuyến tính `O(n)`.
  - Dung lượng `sys.getsizeof(book)` cũng tăng xấp xỉ **2 lần** (`351.064 / 173.016 ≈ 2.03` và `711.960 / 351.064 ≈ 2.03`), vì mảng con trỏ bên trong `list` cấp phát theo số lượng phần tử `n` (8 byte mỗi con trỏ trên kiến trúc 64-bit cộng thêm một ít dung lượng dự phòng của `list`).
- **`sys.getsizeof(book)` có tính các list con không?**
  - **Không.** `sys.getsizeof(book)` chỉ đo kích thước nông (shallow size) của **chính đối tượng `list` ngoài cùng** (gồm phần header của `PyListObject` và mảng các con trỏ tham chiếu tới `n` phần tử), **không** cộng dồn kích thước của các list con `[mã, loại, số tiền]` bên trong hay các chuỗi (`"GD001"`, `"THU"`) và số nguyên (`int`) mà các list con đó trỏ tới.
