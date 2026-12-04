# Phân tích và thiết kế: mã vận đơn J&T

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Kiểm tra mã | Mã vận đơn (str) | Mã hợp lệ | Sai dạng mã hoặc sai chữ số kiểm tra |
| Tính chữ số kiểm tra | 9 chữ số (str) | Mã vận đơn đầy đủ | Cần đúng 9 chữ số |
| Nhận đơn | Mã và tên người nhận (str) | Thông báo nhận đơn và số lượng đơn | Mã sai, mã trùng hoặc tên trống |
| Kiểm tra lô mã | Chuỗi các mã (str) | Số mã hợp lệ và danh sách mã sai | Mã sai dạng hoặc sai chữ số kiểm tra |
| Xem đơn | Không cần nhập | Danh sách đơn đã nhận | Không có |
| Thoát | Lựa chọn 5 | Thông báo tạm biệt | Không có |

## 2. Luồng chương trình

- Khởi tạo danh sách đơn có sẵn
- Hiển thị menu và nhập lựa chọn
- Thực hiện chức năng tương ứng từ 1 đến 5
- Nếu dữ liệu sai thì thông báo lỗi
- Quay lại menu sau khi thực hiện xong
- Nếu chọn 5 thì kết thúc chương trình

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| clean | Chuỗi rỗng, trả về "" | Xử lý ký tự đầu rồi gọi clean(text[1:]) | Chuỗi giảm 1 ký tự mỗi lần |
| luhn_sum | Chuỗi rỗng, trả về 0 | Tính giá trị chữ số cuối rồi gọi lại với digits[:-1] | Số chữ số giảm dần |
| invalid_codes | Danh sách rỗng, trả về [] | Kiểm tra mã đầu rồi gọi invalid_codes(codes[1:]) | Danh sách giảm 1 phần tử mỗi lần |

Chạy tay luhn_sum("8402193752", False):

| Tầng | Chữ số | Gấp đôi? | Giá trị cộng |
|---|---|---|---|
| 1 | 2 | Không | 2 |
| 2 | 5 | Có | 1 |
| 3 | 7 | Không | 7 |
| 4 | 3 | Có | 6 |
| 5 | 9 | Không | 9 |
| 6 | 1 | Có | 2 |
| 7 | 2 | Không | 2 |
| 8 | 0 | Có | 0 |
| 9 | 4 | Không | 4 |
| 10 | 8 | Có | 7 |

Tổng = 2 + 1 + 7 + 6 + 9 + 2 + 2 + 0 + 4 + 7 = 40
Vì 40 chia hết cho 10 nên mã vận đơn hợp lệ

## 4. Chi phí chép chuỗi khi cắt text[1:]

Mỗi lần gọi đệ quy, text[1:] tạo ra một chuỗi mới
Với chuỗi có n ký tự, tổng số ký tự được chép là:
(n - 1) + (n - 2) + ... + 1 = n(n - 1)/2.
Do đó, độ phức tạp thời gian của clean là O(n²). Nếu dùng chỉ số thay cho cắt chuỗi thì có thể giảm chi phí sao chép chuỗi