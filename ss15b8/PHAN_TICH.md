# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

| k | Cặp | Kết quả so sánh |
|---|---|---|
| 0 | 75 và 129 | Không lệch |
| 1 | 129 và 99 | Lệch |
| 2 | 99 và 149 | Không lệch |
| 3 | 149 và 199 | Không lệch |

## 2. Lỗi với giá bằng nhau

Dùng lớn hơn để giá bằng nhau không bị tính là lệch.

## 3. Lỗi với list một phần tử

Duyệt đến phần tử liền kề cuối cùng nên list một phần tử bị lỗi chỉ số. Sửa phạm vi vòng lặp.

## 4. Danh sách lỗi và dữ liệu làm lộ

| Lỗi | Dòng | Dữ liệu làm lộ |
|---|---|---|
| So sánh lớn hơn hoặc bằng | 5 | 75 99 99 129 |
| Truy cập vượt phạm vi | 4 | 120 |

## 5. List xếp ngược

List giảm dần có một cặp lệch trên mỗi cặp kề nhau nên có thể đảo list.

## 6. Chi phí đo trước

Đếm cặp kề nhau tốn O n thời gian và O 1 bộ nhớ.

## 7. Một cặp lệch mà vẫn tốn nhiều

Đếm cặp kề nhau không cho biết mọi chi phí của thuật toán xếp. Insertion sort có thể tốn O n bình phương với dữ liệu lớn.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| 75 99 99 129 | 0 | 0 |
| 75 129 99 149 199 | 1 | 1 |
| 459 389 259 149 99 | 4 | 4 |
| 120 | 0 | 0 |
| Rỗng | 0 | 0 |
