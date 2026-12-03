
# Phân tích lỗi: bảng giá cước theo km

## 1. last() với bảng 4 mức

Bảng giá có 4 mức nên size() = 4.

Trong code hiện tại, last() gọi get(self.size()), tức là get(4).

Chỉ số hợp lệ là từ 0 đến 3 nên chỉ số 4 không hợp lệ.

Cách sửa: sử dụng get(self.size() - 1), tức get(3).

Kết quả trả về là 8000.

## 2. Điều kiện trong _check; vì sao lỗi là list index out of range

Code hiện tại sử dụng điều kiện:

    if i < 0 or i > self.size():

Điều kiện này cho phép chỉ số bằng size() đi qua vì sử dụng toán tử > thay vì >=.

| Chỉ số | Đặc tả | _check của mã hiện tại |
|---|---|---|
| -1 | Không hợp lệ | Bị từ chối |
| 3 | Hợp lệ | Được cho qua |
| 4 | Không hợp lệ | Được cho qua sai |

Với bảng 4 mức, get(4) vượt khỏi phạm vi danh sách. Vì _check không chặn chỉ số này nên Python phát sinh lỗi list index out of range thay vì thông báo lỗi theo đặc tả.

Cách sửa:

    if i < 0 or i >= self.size():

## 3. _data và size() sau set(1, 11000)

Ban đầu:

    _data = [12000, 10000, 9000, 8000]
    size() = 4

Sau khi gọi set(1, 11000) trong code hiện tại:

    _data = [12000, 11000, 10000, 9000, 8000]
    size() = 5

Nguyên nhân là do sử dụng insert(1, 11000), thao tác này chèn thêm phần tử mới thay vì thay thế phần tử cũ.

Có 3 tham chiếu của các phần tử phía sau phải dịch sang phải.

Độ phức tạp thời gian là O(n).

Cách sửa là sử dụng:

    self._data[i] = value

Phép gán này thay thế giá trị tại vị trí i, không làm thay đổi số lượng phần tử.

## 4. Big-O sau khi sửa

| Thao tác | Big-O |
|---|---|
| get | O(1) |
| set | O(1) |
| size | O(1) |
| last | O(1) |

Giải thích:
- get: Truy cập phần tử theo chỉ số.
- set: Gán giá trị trực tiếp tại vị trí.
- size: Lấy độ dài danh sách.
- last: Tính chỉ số cuối rồi gọi get.

## 5. Vì sao không đọc thẳng _data

Không nên sử dụng table._data[-1] từ bên ngoài lớp vì _data là thuộc tính nội bộ.

Việc truy cập trực tiếp khiến các thành phần bên ngoài phụ thuộc vào cách triển khai của lớp. Nếu thay đổi cấu trúc dữ liệu, các thành phần đó có thể bị lỗi.

Ngoài ra, ADT đã cung cấp phương thức last() để lấy giá mức cuối.

Vì vậy, các màn hình khác nên sử dụng table.last() thay vì truy cập trực tiếp _data.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| FareTable([15000]), gọi last() | 15000, size = 1 | Đúng |
| FareTable([12000, 10000, 9000, 8000]), gọi get(4) | IndexError: Chỉ số ngoài phạm vi bảng giá | Đúng |
| FareTable([12000, 10000, 9000, 8000]), gọi get(-1) | IndexError: Chỉ số ngoài phạm vi bảng giá | Đúng |
| FareTable([12000, 10000, 9000, 8000]), gọi set(3, 7500) | [12000, 10000, 9000, 7500], size = 4 | Đúng |
