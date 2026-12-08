# Phân tích lỗi: mã giới thiệu bạn bè

## 1. Chạy tay `valid_chars("@B")` và `valid_chars("A@")`

Mã hiện tại dùng `or`, trong khi yêu cầu là **mọi ký tự** đều phải hợp lệ, nên phải dùng `and`.

| Lời gọi | Chuỗi | Giá trị trả về |
|---|---|---|---|
| 1 | `"@B"` | `True` |
| 2 | `"B"` | `True` |
| 3 | `"A@"` | `True` |

Hàm hiện tại dùng phép **hoặc** nên chỉ cần ký tự đầu hợp lệ là dừng; nếu ký tự
đầu sai thì vẫn có thể được chấp nhận nhờ một ký tự phía sau hoặc trường hợp
cơ sở. Ví dụ `"@B"` trả về `True`.

Phần ghép cần sửa đúng thành:
```python
return code[0] in LETTERS + DIGITS and valid_chars(code[1:])
```

## 2. Cơ sở của `valid_chars`

Cơ sở `code == ""` trả về `True` là đúng. Khi đã kiểm tra hết ký tự mà không
gặp ký tự sai, chuỗi rỗng có nghĩa là không còn ký tự nào vi phạm.

Nếu cơ sở trả về `False`, mọi chuỗi hợp lệ không rỗng cuối cùng cũng gọi đến
chuỗi rỗng; kết quả `False` sẽ truyền ngược lên qua phép `and`. Khi đó mọi mã
đều bị xem là không hợp lệ.

## 3. Chạy tay `count_digit_chars("MOMO100")`

Mã cũ chỉ kiểm tra `"123456789"`, bỏ sót chữ số `0`.

| Chuỗi ở lời gọi | Ký tự đầu | Kết quả |
|---|---|---|
| `"MOMO100"` | `M` | Gọi `count_digit_chars("OMO100")` |
| `"OMO100"` | `O` | Gọi `count_digit_chars("MO100")` |
| `"MO100"` | `M` | Gọi `count_digit_chars("O100")` |
| `"O100"` | `O` | Gọi `count_digit_chars("100")` |
| `"100"` | `1` | `1 + count_digit_chars("00")` |
| `"00"` | `0` | Mã cũ không tính, gọi `count_digit_chars("0")` |
| `"0"` | `0` | Mã cũ không tính, gọi `count_digit_chars("")` |
| `""` | — | `0` |

Do đó kết quả cũ là `1`, chỉ đếm chữ số `1`. Sửa bằng cách kiểm tra
`code[0] in DIGITS`, trong đó `DIGITS` chứa cả `0`. Kết quả đúng là `3`.

## 4. Điều kiện độ dài; độ dài biên

Trong `is_valid_code` viết `len(code) > 6`, nên loại nhầm mã có đúng 6 ký tự. Điều kiện đúng phải là `6 <= len(code) <= 10`.

Các độ dài biên cần thử:
- 5 ký tự: không hợp lệ.
- 6 ký tự: có thể hợp lệ nếu thỏa các quy định còn lại.
- 10 ký tự: có thể hợp lệ nếu thỏa các quy định còn lại.
- 11 ký tự: không hợp lệ.

## 5. `is_valid_code("")` và thứ tự điều kiện

Trong mã code cũ, `len(code) > 6` là `False` với chuỗi rỗng. Python đánh giá
`and` từ trái sang phải và dừng ngay khi gặp `False`, nên không đánh giá
`code[0]`; vì vậy không phát sinh `IndexError`.

Nếu đặt `code[0] in LETTERS` trước điều kiện độ dài, chuỗi rỗng sẽ bị truy cập
ở chỉ số `0` và gây `IndexError`. Bản sửa đặt điều kiện độ dài trước để loại
chuỗi rỗng an toàn.

## 6. Bảng thử

Bảng “mã hiện tại” là kết quả từ Legacy Code ban đầu.

| Mã | Mã hiện tại | Mong đợi | Quy định liên quan |
|---|---|---|---|
| `MOMO2024` | Hợp lệ | Hợp lệ | Đúng độ dài, bắt đầu bằng chữ hoa, có 4 chữ số |
| `MOMO@24` | Hợp lệ | Không hợp lệ | Chứa ký tự `@` |
| `MOMO10` | Không hợp lệ | Hợp lệ | Đúng 6 ký tự, có 2 chữ số |
| `AB1234` | Không hợp lệ | Hợp lệ | Đúng 6 ký tự, có 4 chữ số |
| `MOMO100` | Không hợp lệ | Hợp lệ | Chữ số `0` phải được đếm; có 3 chữ số |
| `1MOMO23` | Không hợp lệ | Không hợp lệ | Ký tự đầu là chữ số |
| `MOMOVN` | Không hợp lệ | Không hợp lệ | Không có ít nhất 2 chữ số |
| `""` | Không hợp lệ | Không hợp lệ | Không đạt độ dài tối thiểu |
| `ABCDE` (5 ký tự) | Không hợp lệ | Không hợp lệ | Ngắn hơn 6 ký tự |
| `AB1234` (6 ký tự) | Không hợp lệ | Hợp lệ | Đúng độ dài tối thiểu và các quy định khác |
| `ABCDEFGH12` (10 ký tự) | Hợp lệ | Hợp lệ | Đúng độ dài tối đa, có 2 chữ số |
| `ABCDEFGHI12` (11 ký tự) | Không hợp lệ | Không hợp lệ | Dài hơn 10 ký tự |