# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

Mã cũ dùng range(len(prices)) và điều kiện >=.

| k | Cặp | Kết quả |
|---|---|---|
| 0 | 75, 99 | Sai |
| 1 | 99, 99 | Đúng, count tăng 1 |
| 2 | 99, 129 | Sai |
| 3 | 129, 149 | Sai |
| 4 | 149, prices[5] | IndexError |

Lỗi tại k = 4 vì không có phần tử thứ 6. Hàm chưa trả về kết quả.

## 2. Lỗi với giá bằng nhau

Nếu chỉ sửa phạm vi thành range(len(prices) - 1), list trên có 1 cặp lệch và nhận Gần xếp xong: Insertion sort. Điều kiện >= tính cả giá bằng nhau. Phải dùng >.

## 3. Lỗi với list một phần tử

Với [120], bad = 0 và len(prices) - 1 = 0. Nhánh xếp ngược đứng trước nên trả Xếp ngược: đảo list. Đưa điều kiện bad == 0 lên trước, không cần xử lý riêng.

## 4. Danh sách lỗi

Có 3 lỗi gốc:

| Lỗi | Dòng gây lỗi | Dữ liệu nhỏ nhất |
|---|---|---|
| Duyệt quá giới hạn | range(len(prices)) | [1] (IndexError) |
| Tính cả giá bằng nhau | >= | [1, 1] (đếm sai sau khi sửa vòng lặp) |
| Sai thứ tự nhánh | bad == n - 1 trước bad == 0 | [1] (sau khi sửa vòng lặp) |

## 5. List xếp ngược

Với n >= 2 và các giá giảm nghiêm ngặt, có n - 1 cặp kề lệch. Đảo list đưa về tăng dần trong O(n). Bubble sort với n = 1.000 có 1000 * 999 / 2 = 499.500 phép so sánh ở trường hợp xấu nhất. Nếu có giá bằng nhau thì không nhất thiết mọi cặp đều lệch.

## 6. Chi phí đo trước

Hàm đếm thực hiện max(0, n - 1) phép so sánh giá, thời gian O(n), bộ nhớ phụ O(1). Insertion sort trên list đã xếp cần n - 1 phép so sánh giá (n >= 1); trên list gần xếp, số phép so sánh phụ thuộc số nghịch thế. Đo trước có thêm chi phí nhưng giúp bỏ qua list đã xếp và chọn cách xử lý khác. Không thể khẳng định luôn nhanh hơn chỉ dựa vào số cặp kề lệch.

## 7. Một cặp lệch nhưng vẫn tốn nhiều

Ví dụ [2, 3, 4, 5, 6, 1] có đúng 1 cặp kề lệch (6, 1). Insertion sort chuẩn so sánh giá 1 + 1 + 1 + 1 + 5 = 9 lần với n = 6 (không tính kiểm tra chỉ số). Phần tử cuối phải dịch qua 5 phần tử. Với dạng này chi phí là 2n - 3, vẫn tuyến tính; số cặp kề lệch không bằng số nghịch thế.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi (số lệch / gợi ý) | Kết quả thực tế |
|---|---|---|
| [] | 0 / Đã xếp: không cần xếp | 0 / Đã xếp: không cần xếp |
| [120] | 0 / Đã xếp: không cần xếp | 0 / Đã xếp: không cần xếp |
| [20, 20] | 0 / Đã xếp: không cần xếp | 0 / Đã xếp: không cần xếp |
| [20, 10] | 1 / Xếp ngược: đảo list | 1 / Xếp ngược: đảo list |
| [75, 99, 99, 129, 149] | 0 / Đã xếp: không cần xếp | 0 / Đã xếp: không cần xếp |
| [259, 99, 389, 149, 459, 129] | 3 / Xáo trộn: sorted() | 3 / Xáo trộn: sorted() |

Đã chạy python chon_cach_xep.py: đủ 6 dòng đúng yêu cầu. Chạy pytest -q: 5 passed.
