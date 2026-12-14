# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem danh sách | Danh sách đơn (list) | Mã đơn, trạng thái, số tiền và tổng số đơn | Chưa có đơn nào. |
| Nhận đơn | Mã đơn (str), số tiền (str) | Đã nhận đơn thành công. | Lỗi: Mã đơn phải có dạng PC và 4 chữ số; Lỗi: Số tiền phải là số nguyên dương |
| Hủy đơn | Mã đơn (str) | Đã hủy n đơn | Lỗi: Không có đơn mã đang chờ |
| Bỏ đơn hủy | Danh sách đơn | Đã bỏ k đơn hủy, còn n đơn | Nếu không có đơn hủy thì số đơn bỏ là 0 |
| Gộp đơn trùng | Danh sách đơn | Đã gộp k đơn trùng, còn n đơn | Nếu không có đơn trùng thì số đơn gộp là 0 |
| Đảo danh sách | Danh sách đơn | Đã đảo thứ tự danh sách | Danh sách rỗng hoặc có một đơn vẫn xử lý bình thường |
| Thoát | Lựa chọn (str) | Đã chốt danh sách đơn. Tạm biệt! | Lựa chọn không hợp lệ nếu nhập sai |

## 2. Luồng chương trình
- Tạo danh sách đơn mẫu
- In menu để người dùng chọn chức năng
- Nếu chọn xem đơn thì in danh sách hiện tại
- Nếu nhận đơn hoặc hủy đơn thì nhập thông tin và kiểm tra dữ liệu
- Nếu chọn dọn danh sách thì mở menu phụ để bỏ đơn hủy, gộp đơn trùng hoặc đảo danh sách
- Chọn 5 để thoát
- Nếu nhập sai thì báo lỗi và cho chọn lại

## 3. Chạy tay compact

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| 0 | 0 | PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006 | 0 |
| 1 | 1 | PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006 | 0 |
| 2 | 1 | PC1001, PC1003, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006 | 1 |
| 3 | 2 | PC1001, PC1003, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006 | 2 |
| 4 | 3 | PC1001, PC1003, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006 | 2 |
| 5 | 3 | PC1001, PC1003, PC1003, PC1005, PC1004, PC1005, PC1005, PC1005, PC1006 | 3 |
| 6 | 4 | PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1005, PC1005, PC1006 | 4 |
| 7 | 5 | PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1005, PC1005, PC1006 | 5 |
| 8 | 6 | PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1005, PC1006 | 6 |
| Kết thúc | 7 | PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002, PC1004 | 8 |


## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| remove trong vòng lặp | Mỗi lần xóa có thể phải dịch các phần tử phía sau. Nếu xóa nhiều lần thì số lần dịch tăng lên rất nhiều. | O(n²) |
| Dồn tại chỗ | Duyệt danh sách một lượt, chỉ gán lại những phần tử cần giữ. | O(n) |

