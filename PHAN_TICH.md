# Phân tích và thiết kế: nút "Nghe lại bài cách đây k lượt"

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `kth_from_end_v1(head, k)` | `head`: `Node \| None`; `k`: `int` | `str`: `value` của node thứ `k` tính từ cuối | Bẫy 1 (`k > n`): `None`. Bẫy 2 (`k <= 0`): `None`. Bẫy 3 (`head is None` hoặc 1 node với `k=2`): `None`; 1 node với `k=1`: bài đó. Bẫy 4: không đổi danh sách. Bẫy 5 (`k == n`): `head.value` |
| `kth_from_end_v2(head, k)` | `head`: `Node \| None`; `k`: `int` | `str`: `value` giống hệt `kth_from_end_v1` | Giống hoàn toàn `kth_from_end_v1` trên cả 5 bẫy |
| `replay_message(head, k)` | `head`: `Node \| None`; `k`: `int` | `"Bài cách đây <k> lượt nghe: <tên_bài>"` | Bẫy 3 (`head is None`, kể cả `k <= 0`): `"Nhật ký nghe đang trống."`. Bẫy 2 (`k <= 0`): `"Số lượt phải từ 1 trở lên."`. Bẫy 1 (`k > n`): `"Không có bài cách đây <k> lượt nghe."` |

## 2. Giải pháp 1

Ý tưởng: Duyệt danh sách hai lượt. Lượt thứ nhất đi từ `head` đến `None` để đếm tổng số lượt nghe `length`. Nếu `k <= length`, lượt thứ hai đi từ `head` thêm đúng `length - k` bước để dừng lại tại node thứ `k` tính từ cuối.

Hình minh họa trên ví dụ ở mục 1 (`n = 5`, `k = 2`):

```text
Lượt 1 (đếm length = 5):
ZM001 -> ZM002 -> ZM003 -> ZM002 -> ZM004 -> None

Lượt 2 (đi length - k = 5 - 2 = 3 bước từ head):
head (bước 0) -> ZM002 (1) -> ZM003 (2) -> [ZM002] (3: dừng, trả về "ZM002 - Mưa đêm")
```

Mã giả:

```text
HÀM kth_from_end_v1(head, k):
    NẾU k <= 0 HOẶC head LÀ None: TRẢ VỀ None
    length ← 0, current ← head
    TRONG KHI current KHÔNG PHẢI None:
        length ← length + 1
        current ← current.next
    NẾU k > length: TRẢ VỀ None
    current ← head
    LẶP length - k LẦN:
        current ← current.next
    TRẢ VỀ current.value
```

## 3. Giải pháp 2

Ý tưởng: Dùng kỹ thuật **hai con trỏ (`fast` và `slow`)** cách nhau đúng `k` bước. Cho `fast` đi trước `k` bước (nếu chạm `None` giữa chừng thì `k > length`, trả `None`); sau đó cho cả `fast` và `slow` cùng tiến mỗi lần 1 bước cho tới khi `fast` chạm `None`, lúc này `slow` nằm đúng ở node thứ `k` tính từ cuối chỉ trong **một lượt duyệt**.

Hình minh họa trên ví dụ ở mục 1 (`n = 5`, `k = 2`):

```text
Sau khi fast đi trước k = 2 bước:
slow                               fast
ZM001  ->  ZM002  ->  ZM003  ->  ZM002  ->  ZM004  ->  None

Cùng tiến cho đến khi fast == None:
                                 slow                  fast
ZM001  ->  ZM002  ->  ZM003  ->  ZM002  ->  ZM004  ->  None
                                 └── trả về "ZM002 - Mưa đêm"
```

Mã giả:

```text
HÀM kth_from_end_v2(head, k):
    NẾU k <= 0 HOẶC head LÀ None: TRẢ VỀ None
    fast ← head, slow ← head
    LẶP k LẦN:
        NẾU fast LÀ None: TRẢ VỀ None
        fast ← fast.next
    TRONG KHI fast KHÔNG PHẢI None:
        fast ← fast.next
        slow ← slow.next
    TRẢ VỀ slow.value
```

## 4. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Thời gian (Big-O) | `O(n)` | `O(n)` |
| Bộ nhớ dùng thêm (Big-O) | `O(1)` | `O(1)` |
| Số lượt duyệt qua nhật ký | 2 lượt (`n` bước đếm + `n - k` bước đi lại) | **1 lượt** (tổng cộng `n` bước con trỏ `fast` và `n - k` bước `slow`, không đi lại đầu danh sách) |
| Dễ đọc, dễ bảo trì | Rất dễ hiểu, trực giác tự nhiên | Gọn gàng, chỉ cần chú ý điều kiện dừng `fast is None` |
| Phù hợp với bối cảnh | Phù hợp nhưng phải duyệt lại từ đầu | Phù hợp nhất cho nhật ký dài hàng nghìn lượt chỉ cho đi một chiều từ `head` |

Giải pháp được chọn cho `replay_message` và lý do: Chọn **Giải pháp 2 (`kth_from_end_v2`)** vì cùng đạt độ phức tạp `O(n)` thời gian và `O(1)` bộ nhớ phụ nhưng chỉ cần **duyệt nhật ký đúng một lượt**, tránh phải đi lại từ `head` lần thứ hai khi nhật ký dài hàng nghìn lượt.

## 5. Chạy tay

Ký hiệu các node trong nhật ký mục 1: `N1(ZM001)`, `N2(ZM002)`, `N3(ZM003)`, `N4(ZM002)`, `N5(ZM004)`.

### Giải pháp 1, k = 2

| Bước | Giá trị các biến |
|---|---|
| Khởi tạo lượt 1 | `length = 0`, `current = N1` |
| Đếm hết danh sách (5 lần lặp) | `length = 5`, `current = None` |
| Khởi tạo lượt 2 (`5 - 2 = 3` bước) | `current = N1` |
| Bước 1..3 | `N1` → `N2` → `N3` → `N4` (`ZM002 - Mưa đêm`) |
| Kết thúc | Trả về `"ZM002 - Mưa đêm"` |

### Giải pháp 1, k = 6

| Bước | Giá trị các biến |
|---|---|
| Khởi tạo lượt 1 | `length = 0`, `current = N1` |
| Đếm hết danh sách | `length = 5`, `current = None` |
| Kiểm tra `k > length` (`6 > 5`) | Đúng → trả về `None` |

### Giải pháp 2, k = 2

| Bước | Giá trị các biến |
|---|---|
| Khởi tạo | `fast = N1`, `slow = N1` |
| Cho `fast` đi trước 2 bước | Bước 1: `fast = N2`; Bước 2: `fast = N3`, `slow = N1` |
| Cùng tiến vòng 1 (`fast != None`) | `fast = N4`, `slow = N2` |
| Cùng tiến vòng 2 (`fast != None`) | `fast = N5`, `slow = N3` |
| Cùng tiến vòng 3 (`fast != None`) | `fast = None`, `slow = N4` |
| Dừng (`fast == None`) | Trả về `N4.value` = `"ZM002 - Mưa đêm"` |

### Giải pháp 2, k = 6

| Bước | Giá trị các biến |
|---|---|
| Khởi tạo | `fast = N1`, `slow = N1` |
| `fast` đi bước 1..5 | `N1` → `N2` → `N3` → `N4` → `N5` → `None` |
| `fast` đi bước 6 | `fast` đang là `None` → trả về `None` |
