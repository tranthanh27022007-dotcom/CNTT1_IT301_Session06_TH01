# Phân tích và thiết kế quầy thuốc

## 1. Dữ liệu và cấu trúc

Mỗi thuốc được lưu dưới dạng `[mã thuốc, tên thuốc, số hộp]`. `DrugArray` quản lý một vùng `_data` có đúng `capacity` ô; chỉ `size` ô đầu là thuốc, các ô còn lại là `None`. Khi đầy, vùng nhớ mới có kích thước gấp đôi vùng cũ. `copies` đếm số phần tử được chép trong các lần đổi vùng, còn `checks` đếm số mã được so sánh trong các lần tìm.

## 2. Input/Output và các trường hợp biên

| Chức năng | Input | Output khi thành công | Trường hợp biên / lỗi |
|---|---|---|---|
| `DrugArray.append(item)` | Một phần tử thuốc | Không trả giá trị; thêm ở cuối, tăng `size` | Khi đầy, gấp đôi `capacity`, chép các phần tử đang có và cộng vào `copies`; không dùng `append`/`insert` trên `_data`. |
| `DrugArray.find(code)` | Mã thuốc | Chỉ số đầu tiên, hoặc `None` nếu không tìm thấy | Bỏ khoảng trắng hai đầu và không phân biệt hoa thường. Mỗi thuốc được so sánh tăng `checks` một lần. |
| `DrugArray.items()` | Không có | Danh sách thuốc theo thứ tự | Chỉ lấy `size` phần tử đầu, không trả về các ô trống. |
| `receive(shelf, code, name, qty_text)` | Mã, tên, số hộp dạng chữ | `("thêm", thuốc)` nếu mã mới; `("cộng", thuốc)` nếu mã đã có | Mã phải có dạng `LC` và 3 chữ số; số hộp phải là số nguyên dương. Nếu mã mới, tên không được để trống và được cắt khoảng trắng. Mã cũ thì bỏ qua tên, cộng số hộp. Lỗi lần lượt báo `Mã thuốc phải có dạng LC và 3 chữ số`, `Số hộp phải là số nguyên dương`, `Tên thuốc không được để trống`; quầy không bị đổi khi có lỗi. |
| `sell(shelf, code, qty_text)` | Mã, số hộp muốn bán | Thuốc sau khi trừ số hộp | Không có mã: `Không có thuốc <MÃ>`; số hộp không hợp lệ: `Số hộp phải là số nguyên dương`; bán vượt tồn: `Không đủ hàng: còn <n> hộp`. Thứ tự kiểm tra là tìm mã, kiểm tra số lượng, rồi kiểm tra tồn; lỗi không đổi số hộp. |
| Chọn menu | Một lựa chọn từ 1 đến 5 | Thực hiện chức năng tương ứng; 5 đóng quầy | Chuỗi không phải số hoặc số ngoài khoảng 1–5 in chính xác `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi tiếp tục vòng lặp. |

`receive` và `sell` chỉ xử lý nghiệp vụ, không gọi `input()` hoặc `print()`. Menu nhận dữ liệu, gọi nghiệp vụ, và in kết quả hoặc `Lỗi: <thông báo>`, nên lỗi dữ liệu không làm dừng chương trình.

### Luồng chương trình

1. Tạo quầy với ba thuốc mẫu; đặt `copies` và `checks` về 0.
2. Hiển thị menu và đọc lựa chọn. Lựa chọn sai được báo lỗi rồi quay lại bước 2.
3. Với lựa chọn 1, in lần lượt `items()` và thông tin `size/capacity/copies`.
4. Với lựa chọn 2, đọc mã, tên, số hộp; gọi `receive`, in thông báo thêm mới/cộng thêm hoặc lỗi.
5. Với lựa chọn 3, đặt lại `checks`, gọi `find`, in vị trí và số lần so sánh hoặc thông báo không có thuốc.
6. Với lựa chọn 4, đọc mã và số hộp; gọi `sell`, in tồn mới hoặc lỗi.
7. Với lựa chọn 5, in lời chào kết thúc và thoát vòng lặp.

## 3. Tăng trưởng mảng động

Bắt đầu với `size = 0`, `capacity = 1`, `copies = 0`.

| Số lần thêm | `size` | `capacity` | `copies` tích lũy |
|---:|---:|---:|---:|
| 1 | 1 | 1 | 0 |
| 2 | 2 | 2 | 1 |
| 3 | 3 | 4 | 3 |
| 4 | 4 | 4 | 3 |
| 5 | 5 | 8 | 7 |
| 6 | 6 | 8 | 7 |
| 7 | 7 | 8 | 7 |
| 8 | 8 | 8 | 7 |
| 9 | 9 | 16 | 15 |

Khi thêm `n` thuốc, số phần tử phải chép là tổng các capacity cũ tại những lần đầy: `1 + 2 + 4 + ... + 2^k`, với `2^k < n` và `2^(k+1) >= n` (nếu không phát sinh lần đổi vùng thì tổng bằng 0). Tổng cấp số nhân nhỏ hơn `2n`, nên tổng số lần chép là `O(n)` và xấp xỉ tuyến tính theo `n`. Phần lớn lần thêm chỉ ghi vào ô trống cuối, mất `O(1)`; vì những lần chép đắt tiền ngày càng thưa, chi phí trung bình mỗi lần thêm vẫn là `O(1)` (append khấu hao).

## 4. So sánh mã và độ phức tạp

Với `n` thuốc:

- Mã ở đầu: `find` so sánh 1 lần (`n > 0`).
- Mã ở cuối: so sánh `n` lần.
- Mã không có: so sánh `n` lần.
- `append`: `O(1)` khi còn ô trống; `O(n)` khi đầy vì phải chép `n` phần tử; trung bình khấu hao `O(1)`.
- `find`: tốt nhất `O(1)`, xấu nhất `O(n)`.
- `items`: `O(n)` thời gian và `O(n)` bộ nhớ cho danh sách kết quả (chứa tham chiếu tới các thuốc).
