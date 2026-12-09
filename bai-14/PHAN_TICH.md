# Phân tích và thiết kế: chế độ "Phát ngược"

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về | Danh sách gốc sau khi gọi | Trong các bẫy |
|---|---|---|---|---|
| `reversed_copy(playlist)` | `playlist: Playlist` (danh sách liên kết đơn có `head`, `tail`, `size`) | Một `Playlist` mới có thứ tự ngược lại (`head`, `tail`, `size` đúng) | Giữ nguyên danh sách gốc (đúng các node cũ, đúng thứ tự cũ); không dùng chung node | Bản xem trước không dính vào gốc khi thêm bài vào từng bên; danh sách rỗng -> trả `Playlist` rỗng; 1 bài -> trả `Playlist` mới 1 bài |
| `reverse_in_place(playlist)` | `playlist: Playlist` | Không trả về gì (`None`) | Đảo thứ tự trực tiếp trên các node cũ, cập nhật `head`, `tail` (`tail.next = None`) | Không tạo node mới; cập nhật đúng `tail` mới để `add_last` sau đó nối tiếp đúng; rỗng/1 bài không lỗi; lưu `next_node` trước khi đổi `next` để không mất phần sau; đảo 2 lần trả về thứ tự ban đầu |

## 2. Giải pháp 1

**Ý tưởng:**
Duyệt qua danh sách liên kết đơn từ `head` đến cuối để lấy thứ tự các node, sau đó duyệt ngược và gọi `add_last(node.value)` trên một `Playlist` mới hoàn toàn. Mỗi phần tử được tạo `Node` mới riêng biệt nên bản xem trước độc lập hoàn toàn với danh sách gốc.

**Hình minh họa:**

```text
Gốc:     [ZM001] -> [ZM002] -> [ZM003] -> [ZM004] -> None
Bản đảo: [ZM004] -> [ZM003] -> [ZM002] -> [ZM001] -> None   (tạo node mới riêng)
```

**Mã giả:**

```text
ham reversed_copy(playlist):
    moi <- Playlist()
    neu playlist.head is None:
        tra ve moi
    cac_node <- lay_danh_sach_node(playlist)
    voi i tu len(cac_node) - 1 giam ve 0:
        moi.add_last(cac_node[i].value)
    tra ve moi
```

## 3. Giải pháp 2

**Ý tưởng:**
Duyệt qua danh sách hiện tại bằng con trỏ `cur` kết hợp `prev` và biến tạm giữ node kế tiếp (`next_node`). Ở mỗi bước, giữ `next_node`, trỏ `cur.next = prev` để đảo chiều liên kết ngay trên node cũ, rồi dời `prev` và `cur` tới trước, cuối cùng gán `head = prev` và `tail = old_head` (`tail.next = None`).

**Hình minh họa:**

```text
Trước: [ZM001] -> [ZM002] -> [ZM003] -> [ZM004] -> None   (head=ZM001, tail=ZM004)
Sau:   [ZM004] -> [ZM003] -> [ZM002] -> [ZM001] -> None   (head=ZM004, tail=ZM001)
```

**Mã giả:**

```text
ham reverse_in_place(playlist):
    neu playlist.head is None hoac playlist.head.next is None:
        tra ve None
    old_head <- playlist.head
    prev <- None
    cur <- playlist.head
    while cur is not None:
        next_node <- cur.next
        cur.next <- prev
        prev <- cur
        cur <- next_node
    playlist.head <- prev
    playlist.tail <- old_head
    playlist.tail.next <- None
```

## 4. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Thời gian (Big-O) | `O(n)` | `O(n)` |
| Bộ nhớ dùng thêm (Big-O) | `O(n)` | `O(1)` |
| Giữ nguyên danh sách gốc? | Có (không đổi danh sách gốc, không dùng chung node) | Không (đảo trực tiếp trên danh sách hiện có) |
| Dễ đọc, dễ bảo trì | Rõ ràng, dễ tách biệt bản xem trước và danh sách gốc | Dễ theo dõi khi giữ `next_node` trước khi đổi chiều `next` |
| Phù hợp với bối cảnh | Phù hợp cho nút Xem trước | Phù hợp cho nút Áp dụng trên điện thoại với tối đa 10.000 bài |

**Giải pháp cho nút "Xem trước" và lý do:**
Chọn Giải pháp 1 (`reversed_copy`) vì người nghe cần xem thử danh sách đảo ngược mà danh sách gốc vẫn giữ nguyên, không dùng chung node để thao tác thêm bài trên một bên không làm ảnh hưởng bên kia.

**Giải pháp cho nút "Áp dụng" và lý do:**
Chọn Giải pháp 2 (`reverse_in_place`) vì cần đổi hẳn thứ tự danh sách hiện tại ngay trên điện thoại với bộ nhớ dùng thêm `O(1)` và thời gian `O(n)`, không tạo thêm node mới khi danh sách có tới 10.000 bài.

**Với 10.000 bài, số node tạo thêm của từng giải pháp:**
Giải pháp 1 tạo thêm khoảng 10.000 node mới; Giải pháp 2 tạo thêm 0 node mới.

## 5. Chạy tay: đảo tại chỗ ZM001 -> ZM002 -> ZM003

Trạng thái ban đầu: `head = ZM001`, `tail = ZM003`, `old_head = ZM001`.

| Sau vòng lặp | Các biến con trỏ | Các liên kết lúc này |
|---|---|---|
| Trước vòng lặp | `prev = None`, `cur = ZM001` | `ZM001 -> ZM002 -> ZM003 -> None` |
| 1 | `prev = ZM001`, `cur = ZM002` (`next_node = ZM002`) | `ZM001 -> None` ; `ZM002 -> ZM003 -> None` |
| 2 | `prev = ZM002`, `cur = ZM003` (`next_node = ZM003`) | `ZM002 -> ZM001 -> None` ; `ZM003 -> None` |
| 3 | `prev = ZM003`, `cur = None` (`next_node = None`) | `ZM003 -> ZM002 -> ZM001 -> None` (sau đó gán `head = prev` (`ZM003`), `tail = old_head` (`ZM001`), `tail.next = None`) |
