# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

Chạy tay mã cũ trên list đầu tiên. Điều kiện cũ là phần tử trước lớn hơn hoặc bằng phần tử sau.

| k | Cặp được so | Kết quả |
|---|---|---|
| 0 | 75 và 99 | Sai, count bằng 0 |
| 1 | 99 và 99 | Đúng, count bằng 1 |
| 2 | 99 và 129 | Sai, count bằng 1 |
| 3 | 129 và 149 | Sai, count bằng 1 |
| 4 | 149 và phần tử chỉ số 5 | Lỗi chỉ số vì list không có phần tử chỉ số 5 |

Lỗi xảy ra tại k bằng 4 nên chương trình cũ chưa in được dòng nào. Sau khi chỉ sửa phạm vi vòng lặp, count vẫn là 1 do điều kiện lớn hơn hoặc bằng tính nhầm cặp 99 và 99. Vì 1 nhỏ hơn hoặc bằng 2, gợi ý sai là Gần xếp xong: Insertion sort. Dòng điều kiện so sánh bằng lớn hơn hoặc bằng gây lỗi này. Điều kiện đúng phải là lớn hơn.

## 2. Lỗi với giá bằng nhau

Hai giá bằng nhau đã đúng thứ tự. Với list 75 99 99 129 149, kết quả đúng là 0 cặp lệch và Đã xếp: không cần xếp. Dùng dấu lớn hơn để không tính cặp bằng nhau.

## 3. Lỗi với list một phần tử

Với list 120, sau khi sửa phạm vi vòng lặp, bad bằng 0 và độ dài trừ 1 cũng bằng 0. Nếu thử nhánh bad bằng độ dài trừ 1 trước, hàm trả Xếp ngược: đảo list. Hãy xét bad bằng 0 trước nhánh xếp ngược. Cách này cũng xử lý list rỗng và không cần nhánh riêng cho list một phần tử.

## 4. Danh sách lỗi và dữ liệu làm lộ

Có ba lỗi độc lập trong mã cũ.

| Lỗi | Dữ liệu nhỏ nhất làm lộ | Cách sửa |
|---|---|---|
| Vòng lặp đọc quá phần tử cuối | 120 | Duyệt đến len(prices) trừ 1 |
| Đếm cặp bằng nhau là lệch | 1 1 | Dùng so sánh lớn hơn |
| Nhánh xếp ngược được xét trước nhánh đã xếp | 120 | Xét bad bằng 0 trước |

## 5. List xếp ngược

List giảm dần có n trừ 1 cặp kề nhau lệch. Bubble sort tiêu chuẩn với n bằng 1000 cần n nhân n trừ 1 chia 2, tức 499500 phép so sánh. Đảo list chỉ cần khoảng n chia 2 lần đổi chỗ nên phù hợp hơn.

## 6. Chi phí đo trước

count_out_of_order so sánh n trừ 1 cặp, tức tuyến tính theo n. Insertion sort trên list đã xếp cần n trừ 1 phép so sánh, nên tổng số phép so sánh khi đo trước rồi xếp là khoảng 2 nhân n trừ 2. Phần đo trước cũng tuyến tính và có thể đáng giá nếu nhờ đó tránh thuật toán đắt hơn.

## 7. Một cặp lệch mà vẫn tốn nhiều

Dùng list 2 3 4 5 6 1. Chỉ cặp 6 và 1 lệch. Insertion sort cần 1 phép so sánh cho mỗi phần tử 3, 4, 5, 6 rồi 5 phép so sánh để chèn số 1 vào đầu. Tổng cộng 9 phép so sánh khi n bằng 6. Tổng quát dạng 2 3 đến n 1 cần 2n trừ 3 phép so sánh.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Rỗng | 0, Đã xếp: không cần xếp | 0, Đã xếp: không cần xếp |
| 120 | 0, Đã xếp: không cần xếp | 0, Đã xếp: không cần xếp |
| 5 5 | 0, Đã xếp: không cần xếp | 0, Đã xếp: không cần xếp |
| 20 10 | 1, Xếp ngược: đảo list | 1, Xếp ngược: đảo list |
| 75 99 99 129 149 | 0, Đã xếp: không cần xếp | 0, Đã xếp: không cần xếp |
| 259 99 389 149 459 129 | 3, Xáo trộn: sorted() | 3, Xáo trộn: sorted() |
