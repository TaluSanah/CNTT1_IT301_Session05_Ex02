# Phân tích lỗi: nhật ký chuyến đi và mô phỏng mảng động

## 1. Các lần mở rộng khi mô phỏng 10 lần append

| Lần append thứ | size trước khi ghi | capacity cũ → mới | Số tham chiếu phải chép |
|---|---|---|---|
| 2 | 1 | 1 → 2 | 1 |
| 3 | 2 | 2 → 4 | 2 |
| 5 | 4 | 4 → 8 | 4 |
| 9 | 8 | 8 → 16 | 8 |

Dòng đếm sai trong mã ban đầu là copies += 1. Mỗi lần mở rộng phải cộng số tham chiếu đang có, tức copies += size. Sau 10 lần append, capacity là 16 và tổng số tham chiếu đã chép là 1 + 2 + 4 + 8 = 15.

## 2. Tổng số tham chiếu đã chép với n = 2^k; O(1) khấu hao

Với n = 2^k, các lần mở rộng chép 1 + 2 + 4 + ... + 2^(k-1) = 2^k - 1 = n - 1 tham chiếu. Tổng chi phí chép cho n lần append là O(n), nên chi phí khấu hao mỗi append là O(1). Một lần append riêng lẻ khi phải mở rộng vẫn có thể tốn O(n).

## 3. Chi phí của log = log + [event]

Khi log hiện có i phần tử, phép nối tạo list mới và chép i tham chiếu cũ cùng 1 tham chiếu event, tổng cộng i + 1 tham chiếu. Với n sự kiện, tổng là 1 + 2 + ... + n = n(n + 1)/2. Với 100.000 sự kiện là 5.000.050.000 tham chiếu, xấp xỉ 5 tỷ; thời gian tổng là O(n²).

## 4. Thời gian đo được

Đo phiên bản ban đầu dùng phép nối log = log + [event], tạo sẵn dữ liệu đầu vào trước khi bấm giờ:

| Số sự kiện | Thời gian (giây) |
|---|---|
| 5.000 | 0,018527 |
| 10.000 | 0,075407 |
| 20.000 | 0,357986 |

Khi số sự kiện tăng gấp đôi, thời gian tăng khoảng 4 lần hoặc hơn, phù hợp với độ phức tạp O(n²). Kết quả thực tế có thể dao động theo máy và tải hệ thống.

Phiên bản Python và máy đo: Python 3.14.6 trên Windows 11; thời gian đo bằng time.perf_counter().

## 5. sys.getsizeof đo phần nào

sys.getsizeof(log) đo kích thước nông của đối tượng list, gồm cấu trúc list và vùng lưu các tham chiếu. Nó không tính kích thước các đối tượng mà list tham chiếu đến, chẳng hạn chuỗi bản ghi. Vì vậy cần cộng sys.getsizeof cho từng bản ghi để tính kích thước nông của list cùng các bản ghi.

## 6. Bộ dữ liệu thử

| Hàm | Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|---|
| simulate_append | n = 0 | (1, 0) | Đạt |
| simulate_append | n = 10 | (16, 15) | Đạt |
| simulate_append | n = 1000 | (1024, 1023) | Đạt |
| build_log | ["GB0", "GB1"] | List mới có đúng thứ tự ["GB0", "GB1"] | Đạt |
| log_bytes | [] | sys.getsizeof([]) | Đạt |
| log_bytes | ["GB2001 " + "x" * 1000] | sys.getsizeof(list) + sys.getsizeof(bản ghi) | Đạt |
