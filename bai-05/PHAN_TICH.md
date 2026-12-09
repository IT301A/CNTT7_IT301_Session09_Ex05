# Phân tích lỗi: chồng phiếu xuất kho cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần push; head sau lần pop đầu

Sau ba lần `push("PX01")`, `push("PX02")`, `push("PX03")`, chuỗi nút có dạng:

```text
head
 |
 v
[PX03] -> [PX02] -> [PX01] -> None
```

PX03 nằm trên cùng vì được đưa vào sau cùng.

Sau lần `pop()` đầu tiên của mã hiện tại:

- Chương trình đọc `self.head.value` và nhận được PX03.
- Nhưng không cập nhật `self.head`.
- Vì vậy `head` vẫn trỏ tới nút PX03.
- Lần `pop()` tiếp theo vẫn trả về PX03.

Nguyên nhân là phương thức `pop()` chỉ đọc giá trị mà không loại bỏ nút đầu tiên khỏi chuỗi.

## 2. Sửa pop; thứ tự các dòng

Phương thức `pop()` đúng:

```python
def pop(self):
    if self.head is None:
        raise IndexError("ngăn xếp rỗng")
    value = self.head.value
    self.head = self.head.next
    self._size -= 1
    return value
```

Thứ tự thực hiện:

1. Kiểm tra chồng có rỗng không.
2. Lưu giá trị của nút đầu vào biến `value`.
3. Chuyển `head` sang nút tiếp theo.
4. Giảm `_size` đi 1.
5. Trả về giá trị vừa lấy.

Phải đọc giá trị trước khi chuyển `head`, vì nếu chuyển trước thì không còn tham chiếu trực tiếp tới nút cần lấy để đọc giá trị.

## 3. Nút PX03 cũ sau khi sửa

Sau khi thực hiện `pop()`:

- `head` chuyển từ nút PX03 sang nút PX02.
- Nút PX03 không còn được chuỗi liên kết tham chiếu tới.
- Nếu không còn tham chiếu nào khác tới nút PX03, Python sẽ tự động thu hồi bộ nhớ của nút đó bằng cơ chế garbage collection.

Chuỗi nút sau khi pop:

```text
head
 |
 v
[PX02] -> [PX01] -> None
```

## 4. peek trả None

`peek()` trả về `None` khi chồng rỗng là sai đặc tả vì `None` có thể bị hiểu nhầm là một giá trị hợp lệ.

Ví dụ: màn hình quầy gọi `peek()` để hiển thị mã phiếu trên cùng. Nếu chồng rỗng mà nhận `None`, màn hình có thể hiển thị mã phiếu là `None` thay vì thông báo không còn phiếu.

Cách sửa:

```python
def peek(self):
    if self.head is None:
        raise IndexError("ngăn xếp rỗng")
    return self.head.value
```

Khi chồng rỗng, chương trình báo `IndexError("ngăn xếp rỗng")`.

## 5. Big-O; vì sao cần _size

| Phương thức | Độ phức tạp | Giải thích |
|---|---|---|
| `push()` | O(1) | Thêm nút vào đầu chuỗi |
| `pop()` | O(1) | Lấy nút đầu và chuyển head |
| `peek()` | O(1) | Đọc giá trị tại head |
| `size()` | O(1) | Trả về biến `_size` |

Cần sử dụng `_size` để lưu số lượng nút hiện tại, giúp lấy số phiếu còn lại trong O(1).

Nếu không có `_size`, mỗi lần gọi `size()` phải duyệt toàn bộ chuỗi nút để đếm, mất O(n).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chồng có 1 phiếu PX01, gọi `pop()` | Trả về PX01, chồng rỗng, size = 0 | Đạt |
| Chồng rỗng, gọi `pop()` | Báo `IndexError("ngăn xếp rỗng")` | Đạt |
| Push PX01, pop hết, sau đó push PX02 | Trả về PX02, size = 1, peek = PX02 | Đạt |
| Push PX01, PX02, gọi `peek()` hai lần | Cả hai lần đều trả PX02, size vẫn = 2 | Đạt |

**Kết luận:**

Lỗi xảy ra do phương thức `pop()` không cập nhật `head` và `_size`, khiến phiếu trên cùng không bao giờ bị loại bỏ. Ngoài ra, `peek()` chưa xử lý đúng trường hợp chồng rỗng. Sau khi sửa hai phương thức, `SlipStack` hoạt động đúng theo nguyên tắc LIFO (vào sau, ra trước), quản lý chính xác số lượng phiếu và đáp ứng đầy đủ đặc tả.