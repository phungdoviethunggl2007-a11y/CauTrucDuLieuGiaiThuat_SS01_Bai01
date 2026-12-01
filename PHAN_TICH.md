# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

Biến i chạy các giá trị: 0, 1, 2.
Đơn ở vị trí 3, có mã DH1004, không bao giờ được xét.

## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|------|---|---------|--------------|
|  1   | 0 |    1    |    DH0901    | 
|  2   | 1 |    1    |    DH0902    |
|  3   | 1 |    1    |    DH0902    |

Vì sao vòng lặp không dừng:
Từ lượt thứ 2 trở đi, giá trị của i không thay đổi vì gặp đơn đã hủy và lệnh continue bỏ qua lệnh tăng i. Vòng lặp không bao giờ dừng.
## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
Dòng lệnh bor qua i là continue.
Không sử dụng continue, đặt lệnh i += 1 ở cuối  để biến i tăng sau mỗi lượt.

## 4. Đơn đã hủy có được cộng vào checked không
Vẫn được cộng vào biến checked
## 5. Tra mã DH0902 phải trả về gì
Tra mã DH0902 phải trả về (None, 3).
## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
Trường hợp tốt nhất: 1 đơn được xét, độ phức tạp O(1).
Trường hợp xấu nhất: n đơn được xét, độ phức tạp O(n).
Trường hợp xấu nhất xảy ra khi mã cần tìm ở cuối danh sách hoặc không tìm thấy mã.
## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
Mã có trong danh sách: find_order(orders, "DH002") → (1, 2).
Mã không có trong danh sách: find_order(orders, "DH999") → (None, 2).
Danh sách rỗng: find_order([], "DH001") → (None, 0).