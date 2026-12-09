# Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Menu chính | | Hiển thị menu và chuyển sang chức năng tương ứng | Bẫy 4 khi menu sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và hỏi lại |
| 1 | Tiền gửi kiểu chuỗi ký tự chuyển thành số nguyên qua hàm parse_money, lãi suất phần trăm một năm kiểu chuỗi ký tự chuyển thành số nguyên điểm cơ bản qua hàm parse_rate | Đã lưu: gửi tiền, lãi lãi suất phần trăm một năm. | Bẫy 4 khi nhập sai: Lỗi: thông báo lỗi từ parse_money hoặc parse_rate và quay lại menu |
| 2 | int từ 1-600 | Sau n tháng: tiền | Khi chưa nhập chức năng 1: Chưa nhập tiền gửi và lãi suất chức năng 1. Bẫy 4 khi số tháng sai: Lỗi: Số tháng phải là số nguyên từ 1 đến 600 |
| 3 | Số tiền mục tiêu kiểu chuỗi ký tự chuyển thành số nguyên hợp lệ qua hàm parse_money | Cần k tháng để đạt tiền. | Khi chưa nhập chức năng 1: Chưa nhập tiền gửi và lãi suất chức năng 1. Bẫy 3 khi mục tiêu nhỏ hơn hoặc bằng tiền gửi: Cần 0 tháng để đạt tiền. Bẫy 1 khi lãi một tháng bằng 0: Lỗi: Số dư không tăng, không bao giờ đạt mục tiêu. Bẫy 2 khi vượt quá 600 tháng: Lỗi: Cần hơn 600 tháng để đạt mục tiêu. Bẫy 4 khi mục tiêu sai: Lỗi: thông báo lỗi từ parse_money |
| 4 | Số năm kiểu chuỗi ký tự chuyển thành số nguyên trong khoảng từ 1 đến 50 | In từng dòng theo từng năm: Năm i: tiền với i từ 1 đến số năm nhập vào | Khi chưa nhập chức năng 1: Chưa nhập tiền gửi và lãi suất chức năng 1. Bẫy 4 khi số năm sai: Lỗi: Số năm phải là số nguyên từ 1 đến 50 |
| 5 | Không nhập thêm | Cảm ơn quý khách. Hẹn gặp lại! và kết thúc chương trình |  |

## 2. Luồng chương trình

 Khởi tạo: Gán trạng thái ban đầu cho tiền gửi principal bằng None và lãi suất rate_bp bằng None do chưa có dữ liệu khách hàng.
 Vòng lặp chính while True:
    In tiêu đề và 5 lựa chọn của menu chính.
    Đọc chuỗi lựa chọn từ người dùng.
    Kiểm tra lựa chọn: Nếu không phải số nguyên từ 1 đến 5, in thông báo lỗi Bẫy 4 và quay lại đầu vòng lặp.
    Điều hướng chức năng:
      Chọn 1: Yêu cầu nhập tiền gửi và lãi suất, gọi hàm parse_money và hàm parse_rate để kiểm tra và chuyển đổi. Nếu sai in Lỗi kèm thông báo; nếu hợp lệ cập nhật principal, rate_bps và in xác nhận đã lưu.
      Chọn 2, 3, hoặc 4: Kiểm tra xem principal hoặc rate_bps còn là None hay không. Nếu chưa nhập, in thông báo yêu cầu nhập chức năng 1 và quay lại menu. Nếu đã có dữ liệu:
        Với chọn 2: Đọc số tháng n, kiểm tra số nguyên từ 1 đến 600. Nếu hợp lệ gọi hàm balance_after và in kết quả; nếu sai in thông báo lỗi.
        Với chọn 3: Đọc số tiền mục tiêu, kiểm tra qua hàm parse_money. Gọi hàm months_to_reach trong khối bắt ngoại lệ để xử lý các bẫy lãi bằng 0 hoặc vượt quá 600 tháng; nếu thành công in số tháng đạt mục tiêu, nếu lỗi in thông báo lỗi.
        Với chọn 4: Đọc số năm years, kiểm tra số nguyên từ 1 đến 50. Nếu hợp lệ gọi hàm yearly_table để lấy danh sách số dư từng năm và duyệt in từng dòng theo từng năm; nếu sai in thông báo lỗi.
      Chọn 5: In Cảm ơn quý khách. Hẹn gặp lại! và thoát vòng lặp bằng lệnh break.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| balance_after | Khi months nhỏ hơn hoặc bằng 0 thì trả về principal. | Tính số dư tháng kế tiếp bằng principal cộng phần lãi một tháng lấy nguyên của tích principal nhân rate_bp chia 120000, sau đó gọi đệ quy cho số dư mới với months giảm đi 1. | Tham số months là số nguyên giảm đúng 1 đơn vị sau mỗi lần gọi nên chắc chắn tiến về 0 và dừng, kể cả khi lãi suất bằng 0 phần trăm. |
| months_to_reach | Một là nếu principal lớn hơn hoặc bằng target thì trả về months, bao gồm cả trường hợp bằng 0 khi mục tiêu không lớn hơn tiền gửi. Hai là nếu months lớn hơn hoặc bằng 600 thì ném lỗi vượt quá 600 tháng. Ba là nếu lãi một tháng nhỏ hơn hoặc bằng 0 thì ném lỗi số dư không tăng. | Gọi đệ quy months_to_reach với số dư mới bằng principal cộng lãi một tháng, giữ nguyên rate_bp và target, đồng thời tăng months lên 1 đơn vị. | Nhờ kiểm tra lãi một tháng nhỏ hơn hoặc bằng 0 ngay tại mỗi bước, hàm chặn đứng trường hợp lãi bằng 0 để tránh lặp vô hạn. Nếu lãi dương, biến months tăng 1 sau mỗi bước và bị chặn trên tại mốc 600 hoặc chạm mục tiêu sớm hơn nên chắc chắn dừng. |
| yearly_table | Khi years nhỏ hơn hoặc bằng 0 thì trả về danh sách rỗng. | Gọi đệ quy lấy bảng các năm trước với years giảm 1. Lấy số dư đầu năm hiện tại từ phần tử cuối bảng trước hoặc từ principal nếu bảng rỗng, tính số dư cuối năm bằng hàm balance_after với 12 tháng rồi nối vào danh sách kết quả. | Tham số years giảm đúng 1 đơn vị sau mỗi lần gọi nên chắc chắn về 0 sau đúng số năm nhập vào. Mỗi bước gọi hàm balance_after với đúng 12 tháng cũng chắc chắn dừng sau 12 bước, kể cả khi lãi suất bằng 0 phần trăm. |

## 4. Độ sâu đệ quy và giới hạn 600 tháng

 Số tầng gọi tối đa của months_to_reach: Hàm cần tối đa 601 tầng gọi, tính từ lần gọi ban đầu với months bằng 0 đến lần gọi thứ 601 khi months đạt 600 sẽ chạm trường hợp cơ sở dừng và ném ngoại lệ thông báo vượt quá 600 tháng.
 Vì sao giới hạn 600 tháng giúp tránh RecursionError:
   Trình thông dịch Python mặc định đặt giới hạn độ sâu ngăn xếp lời gọi Call Stack ở mức 1.000 tầng.
   Khi người dùng đặt mục tiêu quá lớn so với lãi suất thấp, ví dụ gửi 1.000.000đ với lãi 0,1 phần trăm một năm để đạt 1 tỷ đồng sẽ cần hàng chục nghìn tháng, nếu không giới hạn số tháng tối đa thì chuỗi lời gọi đệ quy sẽ vượt ngưỡng 1.000 tầng và làm chương trình sập với lỗi hệ thống RecursionError.
   Việc chốt ngưỡng chặn ở 600 tháng tương đương 50 năm giữ độ sâu ngăn xếp tối đa ở mức 601 tầng, nằm an toàn dưới ngưỡng 1.000 tầng của Python và giúp chương trình chủ động trả về thông báo nghiệp vụ rõ ràng thay vì bị ngắt đột ngột.