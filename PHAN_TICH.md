# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem bưu cục | Chọn 1 (chuỗi) | In tên và số bưu phẩm của mỗi bưu cục. | Bưu cục rỗng có số lượng 0. |
| Nhận bưu phẩm | Số bưu cục, mã, giờ (chuỗi) | Thêm vào cuối và in mã cùng tên bưu cục. | Kiểm tra bưu cục trước, rồi mã sai hoặc trùng, giờ sai dạng và giờ sớm hơn hàng cuối. |
| Xem bảng kê | Chọn 3 (chuỗi) | In bưu phẩm theo giờ và tổng số phép so sánh. | Cùng giờ lấy bưu cục đứng trước. Không có hàng thì tổng là 0. |
| Xem theo khung giờ | Giờ bắt đầu và kết thúc (chuỗi) | In các bưu phẩm trong khoảng, kể cả hai đầu. | Báo giờ sai hoặc khoảng ngược. Nếu kết quả rỗng thì báo không có bưu phẩm. |
| Thoát | Chọn 5 (chuỗi) | In Tạm biệt! | Chọn sai thì báo cần nhập từ 1 đến 5. |

## 2. Luồng chương trình

Tạo danh sách bưu cục mẫu rồi hiện menu. Chọn xem, nhận hàng, trộn bảng kê, lọc theo giờ hoặc thoát. Nếu nhập sai thì in lỗi và quay lại menu.

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

Bắt đầu với bảng kê rỗng và tổng so sánh bằng 0. Với từng bưu cục, dùng hai chỉ số để trộn bảng kê hiện tại với danh sách bưu cục, rồi cộng số lần so giờ. Khi một bên hết, nối phần còn lại vào kết quả mới.

```mermaid
flowchart TD
    A[Tạo bảng kê rỗng và tổng bằng 0] --> B{Còn bưu cục?}
    B -- Có --> C[Trộn bảng kê với bưu cục tiếp theo]
    C --> D[Cập nhật bảng kê và cộng số lần so]
    D --> B
    B -- Không --> E[Trả bảng kê và tổng]
```

Viết tắt mã VP bằng bốn số cuối.

- Cầu Giấy -> 1001, 1004, 1007. Tổng 0 lần so.
- Hà Đông -> 1001, 1002, 1004, 1005, 1007. Tổng 4 lần so.
- Long Biên -> 1003, 1001, 1002, 1004, 1006, 1005, 1007, 1008. Thêm 7 lần so, tổng 11.

## 4. Quy định cùng giờ

Khi giờ bằng nhau, dấu <= làm hàm lấy phần tử bên trái trước. Bảng kê bên trái chứa những bưu cục đã trộn trước đó, nên VP1001 của Cầu Giấy đứng trước VP1002 của Hà Đông.

## 5. Chi phí khi có k bưu cục

Lần trộn thứ i tạo bảng kê có i × m phần tử. Tổng số phần tử được chép vào các bảng kê là m × k(k + 1)/2, cỡ O(k^2 × m). Có thể trộn từng cặp bưu cục liền nhau theo tầng để giảm còn O(k × m × log k) với k từ 2 trở lên.
