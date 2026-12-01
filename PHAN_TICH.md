# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không cần nhập thêm | In danh sách đơn kèm số thứ tự và dòng Tổng: <số đơn> đơn, thu hộ <tổng tiền> | Danh sách rỗng in Danh sách đơn đang trống. |
| 2 | code, name, district, cod_text (kiểu str) | Đã thêm đơn <MÃ>. Hiện có <n> đơn. | Lỗi: Mã đơn không được để trống, Lỗi: Mã đơn <MÃ> đã tồn tại, Lỗi: Người nhận không được để trống, Lỗi: Quận không được để trống, Lỗi: Tiền thu hộ phải là số nguyên không âm |
| 3 | code (kiểu str) | Tìm thấy: <đơn> (đã so sánh <k> mã). | Mã không có in Không tìm thấy đơn <MÃ> (đã so sánh <n> mã). |
| 4 | district (kiểu str) | Quận <tên> có <k> đơn. | Nhập tên quận trống in Lỗi: Quận không được để trống |
| Menu | choice (kiểu str) | Chạy chức năng từ 1 đến 4; chọn 5 in Đã lưu ca làm việc. Tạm biệt! rồi dừng | Nhập sai (chữ, số thập phân, ngoài khoảng 1-5 hoặc bấm Enter trống) in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và hỏi lại |

## 2. Luồng chương trình

1. Gọi hàm make_orders() để tạo danh sách orders ban đầu.
2. Chạy vòng lặp vô hạn while True:
   - In menu gồm 5 lựa chọn ra màn hình.
   - Đọc lựa chọn choice người dùng nhập vào từ bàn phím.
   - Nếu choice là 1: gọi show_orders(orders) để duyệt và in từng đơn cùng tổng tiền.
   - Nếu choice là 2: gọi add_menu(orders) nhập 4 thông tin đơn hàng, đưa vào add_order kiểm tra. Nếu đúng thì thêm cuối danh sách, nếu dính ValueError thì bắt lỗi và in Lỗi: kèm nội dung lỗi.
   - Nếu choice là 3: gọi find_menu(orders) nhập mã cần tìm, gọi find_order chạy từ đầu list tới khi gặp thì dừng và in số lần so sánh.
   - Nếu choice là 4: gọi district_menu(orders) nhập tên quận, nếu rỗng thì báo lỗi, ngược lại đếm số đơn của quận đó và in ra.
   - Nếu choice là 5: in câu tạm biệt và dùng break thoát vòng lặp.
   - Các trường hợp còn lại: báo lựa chọn không hợp lệ và lặp lại từ đầu.

## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu | 1 | 1 |
| Mã ở cuối | 5 | n |
| Mã không có | 5 | n |

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem danh sách và tổng tiền | O(n) | Duyệt qua toàn bộ n đơn để in và cộng dồn tiền thu hộ |
| 2. Thêm đơn mới | O(1) | Chỉ dùng lệnh append để chèn đơn mới vào cuối danh sách |
| 3. Tra cứu đơn theo mã | O(n) | Tìm tuần tự từ đầu tới cuối danh sách, tệ nhất phải so sánh hết n mã |
| 4. Đếm đơn theo quận | O(n) | Duyệt hết n đơn trong danh sách để kiểm tra tên quận của từng đơn |