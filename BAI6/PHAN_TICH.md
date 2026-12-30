# Phân tích và thiết kế: tra bưu gửi VNPost

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem bưu gửi trong kho | Chọn `1` (`str`) | Mỗi dòng `<vị trí>. <số hiệu>`, bắt đầu từ 0 | Kho rỗng: không in dòng nào |
| 2. Nhận bưu gửi | Chọn `2`, nhập số hiệu (`str`, không phân biệt hoa thường) | `Đã nhận <số hiệu> ở vị trí <i>` | Sai định dạng: `Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN`<br>Đã có: `Lỗi: Số hiệu đã có: <số hiệu>`<br>Hai đầu (nhỏ nhất/lớn nhất): chèn ở vị trí `0` hoặc `len(codes)` |
| 3. Phát xong bưu gửi | Chọn `3`, nhập số hiệu (`str`) | `Đã phát <số hiệu>` | Sai định dạng: `Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN`<br>Không có (kể cả khi `bisect_left` trả về `0` hoặc `len(codes)`): `Lỗi: Không có số hiệu: <số hiệu>` |
| 4. Kiểm tra hàng loạt | Chọn `4`, chuỗi nhiều số hiệu cách nhau bởi khoảng trắng hoặc `,` (`str`) | `Có <k>/<n> số hiệu trong kho` và nếu thiếu: `Không có: <các số hiệu>` | Chuỗi rỗng: `Lỗi: Chưa nhập số hiệu nào`<br>Có ít nhất 1 số hiệu sai: `Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN` |
| 5. Đo so sánh list và set | Chọn `5` (`str`) | Bảng `n \| list nhị phân (ms) \| set (ms) \| list (KB) \| set (KB)` cho `n = 100000, 200000, 400000` | Không có |
| 6. Thoát | Chọn `6` (`str`) | `Kho còn <k> bưu gửi. Tạm biệt!` | Lựa chọn ngoài `1-6`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình

1. Khởi tạo `tracker = Tracker(make_codes())` với `codes` xếp tăng dần và `code_set` là `set(codes)`.
2. Lặp vô hạn:
   - In menu chính (`show_menu()`).
   - Đọc lựa chọn `choice`.
   - Rẽ nhánh theo `choice` (`1`..`6`); nếu khác `1`..`6` in thông báo không hợp lệ.
   - Các thao tác `2`, `3`, `4` bọc trong `try ... except ValueError` để in `Lỗi: <thông báo>` mà không dừng chương trình.
   - Chọn `6` thì in số bưu gửi còn lại và thoát vòng lặp.

## 3. has_list và deliver: giải thuật, chạy tay

### Giải thuật `has_list(code)`
1. Gọi `i = bisect_left(self.codes, code)` để tìm vị trí chèn `code` trong `self.codes`.
2. Kiểm tra `i < len(self.codes) and self.codes[i] == code`; trả về `True` nếu đúng, `False` nếu sai.

### Giải thuật `deliver(text)`
1. Chuẩn hóa và kiểm tra định dạng bằng `code = check_code(text)`.
2. Tìm `i = bisect_left(self.codes, code)`.
3. Nếu `i >= len(self.codes)` hoặc `self.codes[i] != code`, ném `ValueError(f"Không có số hiệu: {code}")`.
4. Xóa phần tử tại `i` khỏi list (`self.codes.pop(i)`) và xóa `code` khỏi set (`self.code_set.remove(code)`).
5. Trả về `code`.

### Chạy tay trên dữ liệu mẫu (`len(codes) = 8`, từ `EE100200301VN` đến `EE100200520VN`)
- **Trường hợp có (`EE100200388VN`)**:
  - `has_list("EE100200388VN")`: `bisect_left` trả `i = 3`. `3 < 8` và `codes[3] == "EE100200388VN"` -> `True`.
  - `deliver("EE100200388VN")`: `i = 3`, khớp -> `pop(3)` và `remove("EE100200388VN")`, trả `"EE100200388VN"`.
- **Trường hợp lớn hơn mọi số hiệu (`EE999999999VN`)**:
  - `has_list("EE999999999VN")`: `bisect_left` trả `i = 8` (`== len(codes)`). Điều kiện `i < len(codes)` sai -> `False` (không lỗi chỉ số).
  - `deliver("EE999999999VN")`: `i = 8 >= 8` -> ném `ValueError("Không có số hiệu: EE999999999VN")`, cả `codes` và `code_set` giữ nguyên.

## 4. Số đo và Big-O

Phiên bản Python, máy đo: Python 3.14.5 (64-bit, Windows).

| n | list nhị phân (ms) | set (ms) | list (KB) | set (KB) |
|---|---|---|---|---|
| 100000 | 16.9 | 5.6 | 781 | 4096 |
| 200000 | 20.3 | 6.3 | 1563 | 8192 |
| 400000 | 21.8 | 6.7 | 3125 | 16384 |

Độ phức tạp Big-O:
- **Tra cứu**: `list` xếp sẵn dùng tìm kiếm nhị phân là $O(\log n)$; `set` là $O(1)$ trung bình.
- **Nhận (`add`)**: `list` tốn $O(\log n)$ tìm vị trí + $O(n)$ dịch phần tử khi `insert`; `set` là $O(1)$ trung bình.
- **Phát xong (`deliver`)**: `list` tốn $O(\log n)$ tìm vị trí + $O(n)$ dịch phần tử khi `pop`; `set` là $O(1)$ trung bình.

## 5. Chọn list hay set

- **Khi nào nên chọn list xếp sẵn dù chậm hơn set**:
  - Cần in danh sách theo thứ tự tăng dần mà không phải sắp xếp lại mỗi lần.
  - Cần tìm kiếm theo khoảng hoặc tìm số hiệu kế tiếp/liền trước (`bisect_left`).
  - Hệ thống bị giới hạn bộ nhớ RAM (list tốn ~3.1 MB cho 400.000 phần tử, nhỏ hơn ~5 lần so với set ~16.4 MB).
- **Đề xuất cho bưu cục**:
  - Bưu cục cần quét nhận hàng, phát hàng và kiểm tra hàng loạt nhanh theo thời gian thực với bộ nhớ dư dả trên máy trạm: nên ưu tiên **`set`** vì tra cứu, thêm, xóa đều $O(1)$ (nhanh hơn ~3 lần ở 400.000 phần tử). Nếu cần in báo cáo cuối ca theo thứ tự, có thể gọi `sorted(code_set)` một lần khi xuất báo cáo.
