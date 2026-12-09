# Phân tích lỗi: đếm và tìm bài hát trong danh sách phát

## 1. Chạy tay count() trên danh sách bốn bài

| Vòng lặp | current trước vòng | total sau vòng | current sau vòng |
|---|---|---|---|
| 1 | ZM001 | 1 | ZM002 |
| 2 | ZM002 | 2 | ZM003 |
| 3 | ZM003 | 3 | ZM004 |

Vòng lặp dừng khi `current` đang ở node cuối `ZM004` (vì `ZM004.next` là `None`). Node `ZM004` **chưa được đếm**, nên kết quả ra `3` thay vì `4`.

## 2. Điều kiện đúng của vòng while trong count

Đổi thành `while current is not None:` để node cuối cùng vẫn được vào vòng lặp và đếm đủ.

## 3. Vì sao empty.count() báo AttributeError? Sau khi sửa còn lỗi không?

- Danh sách rỗng có `self.head` bằng `None` nên `current` là `None`. Điều kiện `current.next is not None` truy cập `.next` trên `None`, gây lỗi `AttributeError: 'NoneType' object has no attribute 'next'`.
- Sau khi sửa thành `while current is not None:`, điều kiện sai ngay khi `current` là `None`, vòng lặp không chạy và trả về `0`, không còn lỗi.

## 4. Trong find, biến nào bị dời đi? Sau find("ZM003"), head trỏ tới node nào?

- Biến bị dời là chính thuộc tính `self.head` (`self.head = self.head.next`).
- Sau `find("ZM003")`, `self.head` đang trỏ tới node **`ZM003`**.

## 5. Các node ZM001, ZM002 còn trong bộ nhớ không? Còn đi tới được không?

- Từ `playlist` **không còn cách nào đi tới** `ZM001` và `ZM002` nữa vì `head` là lối vào duy nhất của danh sách liên kết đơn và đã bị dời qua `ZM003`.
- Do không còn biến nào tham chiếu tới chúng, Python (garbage collector) sẽ tự giải phóng hai node đó khỏi bộ nhớ.

## 6. Vì sao find("ZM999") trả về 2? Khi không tìm thấy phải trả về gì?

- Do lần `find("ZM003")` trước đã đẩy `self.head` tới `ZM003`, danh sách lúc sau chỉ còn 2 node (`ZM003`, `ZM004`). Vòng lặp đi qua 2 node đó làm `position` tăng lên `2`, thoát vòng lặp rồi chạy `return position` nên trả về `2`.
- Khi không tìm thấy, `find` phải trả về **`None`**.

## 7. Vòng lặp của find viết lại với biến current

```python
position = 0
current = self.head
while current is not None:
    if current.value == code:
        return position
    current = current.next
    position += 1
return None
```

## 8. Big-O thời gian của count và find, kèm lý do

- `count`: **O(n)** — luôn phải duyệt từ `head` qua toàn bộ `n` node để đếm.
- `find`: **O(n)** — trường hợp xấu nhất (bài nằm cuối hoặc không tồn tại) phải duyệt cả `n` node.
