Phân tích và thiết kế: giá cổ phiếu SSI

1. Input / Output
- Chức năng 1: Thêm giá phiên mới
Dữ liệu nhập (kiểu): Giá đóng cửa (int)
Kết quả in ra khi hợp lệ: Đã thêm phiên 11
Thông báo trong các bẫy: Lỗi: Giá phải là số nguyên từ 1.000 đến 10.000.000

- Chức năng 2: Xem k phiên gần nhất
Dữ liệu nhập (kiểu): Số phiên k (int)
Kết quả in ra khi hợp lệ: k giá gần nhất và trung bình làm tròn xuống
Thông báo trong các bẫy: Lỗi: Số phiên phải là số nguyên dương; k vượt số phiên thì lấy tất cả; rỗng thì không có giá

- Chức năng 3: Thời điểm mua bán tốt nhất
Dữ liệu nhập (kiểu): Danh sách giá (list)
Kết quả in ra khi hợp lệ: Mua phiên 4, bán phiên 10: lãi 8.100đ mỗi cổ phiếu
Thông báo trong các bẫy: Không có cách mua bán nào có lãi. Nếu cùng lãi, ưu tiên bán sớm rồi mua sớm

- Chức năng 4: Đo hiệu năng
Dữ liệu nhập (kiểu): Kích thước 50.000, 100.000, 200.000 (int)
Kết quả in ra khi hợp lệ: Thời gian, bộ nhớ và tỷ lệ tăng
Thông báo trong các bẫy: Dữ liệu 500.000 phiên phải xử lý trong 1 giây

- Chức năng 5: Thoát
Dữ liệu nhập (kiểu): Lựa chọn 5
Kết quả in ra khi hợp lệ: Lưu ý: số liệu chỉ để học, không phải khuyến nghị đầu tư. Tạm biệt!

- Menu sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5

2. Luồng chương trình
- Khởi tạo danh sách giá mẫu
- Hiển thị menu và nhập lựa chọn
- Kiểm tra dữ liệu nhập
- Thực hiện chức năng tương ứng
- In kết quả hoặc thông báo lỗi
- Lặp lại menu đến khi chọn 5

3. Thử mọi cặp và một lượt duyệt
- Cách: Thử mọi cặp
Số phép so sánh: n(n − 1)/2
Big-O: O(n^2)
Ước tính 500.000 phiên: Khoảng 3,47 giờ (giả sử 10 triệu cặp/giây)

- Cách: Một lượt
Số phép so sánh: Tối đa 2(n − 1)
Big-O: O(n)
Ước tính 500.000 phiên: 22,55 ms (theo số đo thực tế)
		
- Chạy tay trên 10 phiên mẫu:
Phiên: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
Giá: 97500, 98200, 96800, 95400, 99100, 101300, 100200, 102800, 101900, 103500
Phiên thấp nhất đến đây: 1, 1, 3, 4, 4, 4, 4, 4, 4, 4
Lãi tốt nhất: 0, 700, 700, 700, 3700, 5900, 5900, 7400, 7400, 8100

4. Số đo trên máy của bạn
- Phiên bản Python, máy đo: Python 3.13.14, Windows 11

- n : 50.000
best_trade (ms): 3,37
getsizeof (byte) : 444376

- n : 100.000
best_trade (ms): 4,55 (x1,4)
getsizeof (byte) : 800984 (x1,8)

- n : 200.000	
best_trade (ms): 9,02 (x2,0)
getsizeof (byte) : 1624056 (x2,0)
