# Phân tích và Thiết kế: VnExpress Back Forward CLI

## 1. Input / Output của từng chức năng & các trường hợp bẫy

### Chức năng 1: Xem bài đang đọc
- **Input:** Chọn `1` từ menu chính.
- **Output (thường):** `Đang đọc: <mã bài>` (mặc định ban đầu là `A100`).

### Chức năng 2: Mở bài (`visit`)
- **Input:** Chọn `2`, nhập chuỗi mã bài (ví dụ `a201`, `A202`).
- **Output (thường):** Chuẩn hóa mã (bỏ khoảng trắng, viết hoa), đẩy `current` vào `back`, cập nhật `current = code`, xóa sạch `forward`. In `Đang đọc: <mã bài>`.
- **Bẫy 1 (Mở bài mới sau khi quay lại):** `forward` bị xóa sạch (`forward.clear()`), không thể tiến tới các bài cũ trước đó nữa.
- **Bẫy 2 (Đủ 5 bài trong `back`):** Khi `back` đã có 5 phần tử, `append` bài mới sẽ tự động đẩy bài cũ nhất ở đầu `deque` ra ngoài, luôn giữ 5 bài gần nhất.
- **Bẫy 5 (Nhập sai):**
  - Mã sai định dạng (không phải `A` + 3 chữ số): In `Lỗi: Mã bài phải có dạng A và 3 chữ số`.
  - Mở lại đúng bài đang đọc: In `Lỗi: Bạn đang đọc bài <mã>`.

### Chức năng 3: Quay lại (`go_back`)
- **Input:** Chọn `3`.
- **Output (thường):** Đẩy `current` vào `forward`, lấy phần tử cuối của `back` làm `current`. In `Đang đọc: <mã bài>`.
- **Bẫy 3 (Thứ tự):** Lấy bài gần nhất vừa đọc trước (tức phần tử cuối của `back`).
- **Bẫy 5 (Không có bài để quay lại):** Khi `back` rỗng, in `Lỗi: Không có bài để quay lại`.

### Chức năng 4: Tiến tới (`go_forward`)
- **Input:** Chọn `4`.
- **Output (thường):** Đẩy `current` vào `back`, lấy phần tử cuối của `forward` làm `current`. In `Đang đọc: <mã bài>`.
- **Bẫy 3 (Thứ tự):** Lấy bài vừa rời đi bằng Quay lại trước (tức phần tử trên đỉnh ngăn xếp `forward`).
- **Bẫy 5 (Không có bài để tiến tới):** Khi `forward` rỗng, in `Lỗi: Không có bài để tiến tới`.

### Chức năng 5: Xem lịch sử (`history`)
- **Input:** Chọn `5`, sau đó chọn `1` (Quay lại) hoặc `2` (Tiến tới).
- **Output (thường):** In danh sách mã bài theo thứ tự bài sẽ tới trước đứng trước, cách nhau bởi `, `. Nếu rỗng in `(trống)`.
- **Bẫy 4 (Xem không làm đổi dữ liệu):** Chỉ duyệt/đảo ngược bản sao để hiển thị, không làm thay đổi `back` và `forward`.
- **Bẫy 5 (Menu phụ sai):** Nhập khác `1`, `2` in `Lựa chọn không hợp lệ.`.

### Chức năng 6 & Menu chính sai
- **Chọn `6`:** In `Cảm ơn bạn đã đọc VnExpress!` và thoát vòng lặp.
- **Chọn khác `1-6`:** In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.`.

---

## 2. Luồng chương trình (Mã giả)

```text
Khởi tạo reader = Reader() (current = "A100", back = deque(maxlen=5), forward = [])
Lặp vô hạn:
    In menu chính (1-6)
    choice = đọc lựa chọn
    Nếu choice == "1": In "Đang đọc: " + reader.current
    Ngược lại nếu choice == "2":
        Nhập mã bài
        Thử visit(reader, text) -> In "Đang đọc: " + code
        Nếu ValueError -> In "Lỗi: " + thông báo
    Ngược lại nếu choice == "3":
        Thử go_back(reader) -> In "Đang đọc: " + code
        Nếu ValueError -> In "Lỗi: " + thông báo
    Ngược lại nếu choice == "4":
        Thử go_forward(reader) -> In "Đang đọc: " + code
        Nếu ValueError -> In "Lỗi: " + thông báo
    Ngược lại nếu choice == "5":
        In menu phụ (1. Danh sách quay lại, 2. Danh sách tiến tới)
        sub = đọc lựa chọn
        Nếu sub == "1" hoặc "2": In danh sách hoặc "(trống)"
        Ngược lại: In "Lựa chọn không hợp lệ."
    Ngược lại nếu choice == "6":
        In "Cảm ơn bạn đã đọc VnExpress!" và thoát
    Ngược lại:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6."
```

---

## 3. Trạng thái `current`, `back`, `forward` qua màn hình mẫu

| Thao tác | `current` | `back` (cũ -> mới) | `forward` (đáy -> đỉnh) | Kết quả |
| :--- | :--- | :--- | :--- | :--- |
| Khởi tạo | `A100` | `[]` | `[]` | Bắt đầu ở trang chủ |
| Chọn `3` (Quay lại) | `A100` | `[]` | `[]` | `Lỗi: Không có bài để quay lại` |
| Chọn `2`, nhập `a201` | `A201` | `["A100"]` | `[]` | `Đang đọc: A201` |
| Chọn `2`, nhập `A202` | `A202` | `["A100", "A201"]` | `[]` | `Đang đọc: A202` |
| Chọn `2`, nhập `A202` | `A202` | `["A100", "A201"]` | `[]` | `Lỗi: Bạn đang đọc bài A202` |

---

## 4. Phân tích cấu trúc dữ liệu & Độ phức tạp (Big-O)

- **Vì sao xóa phần tử đầu `list` (`pop(0)`) mỗi lần đầy là chậm và dễ sai?**
  - `list` trong Python lưu trữ liên tiếp trong bộ nhớ. Khi gọi `pop(0)`, toàn bộ các phần tử còn lại phải dịch chuyển sang trái 1 vị trí, tốn thời gian $O(n)$ (với $n$ là kích thước danh sách).
  - Nếu tự quản lý bằng `list` và kiểm tra điều kiện xóa thủ công, dễ xảy ra lỗi lệch chỉ số hoặc xóa nhầm phần tử mới nhất khi thứ tự thêm/lấy không đồng nhất.
- **`deque(maxlen=5)` làm gì khi `append` lúc đã đủ?**
  - Khi `deque` đã đạt `maxlen=5`, thao tác `append(x)` ở cuối sẽ tự động đẩy phần tử cũ nhất ở đầu (`popleft()`) ra ngoài và thêm `x` vào cuối trong thời gian $O(1)$, không cần kiểm tra độ dài thủ công.
- **Độ phức tạp Big-O các thao tác:**
  - `visit`: $O(1)$ (hoặc $O(k)$ với $k$ là độ dài `forward` khi `clear()`, tối đa bằng số lần quay lại $\le 5$, nên thực tế là $O(1)$).
  - `go_back`: $O(1)$ (`deque.pop()` và `list.append()`).
  - `go_forward`: $O(1)$ (`list.pop()` và `deque.append()`).
  - `history`: $O(m)$ với $m$ là số phần tử hiện có trong `back` (tối đa 5) hoặc `forward`.
