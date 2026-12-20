# PHẢN BIỆN / ĐÁNH GIÁ CHÉO – NHÓM 33 ĐÁNH GIÁ NHÓM 26

**Nhóm đánh giá:** Nhóm 33  
**Nhóm được đánh giá:** Nhóm 26  
**Phạm vi:** Trải nghiệm các luồng giao diện và thao tác người dùng trên sản phẩm được bàn giao. Đây là ghi nhận từ trải nghiệm, không thay thế kiểm thử bảo mật hoặc kiểm thử tải chuyên sâu.

## 1. Nhận xét chung

Nhóm ghi nhận sản phẩm có các thành phần giao diện và chức năng để người dùng thao tác, bao gồm điều hướng giữa các trang, quản lý mục yêu thích, tùy chọn giao diện, gửi dữ liệu và hiển thị vị trí. Qua trải nghiệm, nhóm nhận thấy một số trạng thái và thao tác chưa được duy trì hoặc kiểm soát ổn định, có thể ảnh hưởng đến tính liên tục và độ tin cậy khi sử dụng.

## 2. Các vấn đề ghi nhận

### 2.1. Điều hướng khi tải lại hoặc quay lại trang trước
- **Hiện tượng:** Khi nhấn F5 hoặc sử dụng nút Back của trình duyệt, hệ thống có trường hợp đưa người dùng về Trang chủ thay vì giữ trang đang xem hoặc quay lại trang trước.
- **Ảnh hưởng:** Người dùng mất ngữ cảnh đang thao tác và phải tìm lại nội dung.
- **Đề xuất:** Đồng bộ trạng thái điều hướng với URL/router; xử lý đúng lịch sử trình duyệt và kiểm tra khả năng tải trực tiếp từng đường dẫn.

### 2.2. Danh sách yêu thích không được lưu sau khi tải lại
- **Hiện tượng:** Nội dung đã thêm vào mục yêu thích không được duy trì sau khi tải lại trang hoặc mở lại phiên sử dụng.
- **Ảnh hưởng:** Người dùng phải đánh dấu lại, làm giảm giá trị chức năng lưu nội dung quan tâm.
- **Đề xuất:** Lưu danh sách yêu thích theo tài khoản ở cơ sở dữ liệu hoặc cơ chế lưu trữ phù hợp; đồng bộ trạng thái khi đăng nhập trên thiết bị khác.

### 2.3. Chế độ tối không được ghi nhớ
- **Hiện tượng:** Người dùng chuyển sang chế độ tối nhưng sau khi tải lại trang, giao diện có thể trở về chế độ mặc định.
- **Ảnh hưởng:** Tùy chọn cá nhân không được duy trì.
- **Đề xuất:** Lưu lựa chọn giao diện theo tài khoản hoặc local storage; đọc lại tùy chọn khi khởi tạo ứng dụng.

### 2.4. Gửi biểu mẫu nhiều lần có thể tạo dữ liệu trùng
- **Hiện tượng:** Nhấn nút gửi liên tiếp hoặc gửi lại khi hệ thống chưa phản hồi có thể tạo nhiều bản ghi cho cùng một thao tác.
- **Ảnh hưởng:** Dữ liệu trùng, phát sinh thao tác xử lý thủ công và có thể làm sai lệch thống kê.
- **Đề xuất:** Khóa nút gửi trong thời gian xử lý; hiển thị trạng thái đang gửi; kiểm tra trùng ở backend; dùng mã yêu cầu/idempotency key cho thao tác tạo dữ liệu.

### 2.5. Tọa độ vị trí mặc định chưa phản ánh chính xác vị trí người dùng
- **Hiện tượng:** Vị trí hiển thị có trường hợp sử dụng tọa độ có sẵn/đại diện thay vì vị trí thực tế của người dùng.
- **Ảnh hưởng:** Người xem có thể hiểu nhầm vị trí đại diện là vị trí chính xác.
- **Đề xuất:** Chỉ lấy vị trí thiết bị sau khi người dùng cấp quyền định vị; cho phép tự chọn/chỉnh ghim trên bản đồ; ghi rõ khi vị trí là ước lượng hoặc mặc định.

## 3. Thứ tự ưu tiên đề xuất

| Mức ưu tiên | Vấn đề | Lý do |
|---|---|---|
| Cao | Gửi biểu mẫu nhiều lần tạo dữ liệu trùng | Ảnh hưởng trực tiếp đến tính đúng đắn dữ liệu. |
| Cao | Tọa độ vị trí mặc định thiếu chính xác | Có thể khiến người dùng dựa vào thông tin vị trí sai. |
| Trung bình | Điều hướng F5/Back không giữ đúng ngữ cảnh | Làm gián đoạn thao tác. |
| Trung bình | Mục yêu thích không được lưu | Không duy trì được dữ liệu/tùy chọn cá nhân. |
| Trung bình | Chế độ tối không được ghi nhớ | Ảnh hưởng trải nghiệm sử dụng lâu dài. |

## 4. Kết luận

Các vấn đề nhóm ghi nhận chủ yếu liên quan đến duy trì trạng thái giao diện, điều hướng, chống gửi trùng và độ chính xác của thông tin vị trí. Nhóm đề xuất ưu tiên xử lý các vấn đề ảnh hưởng đến dữ liệu và thông tin vị trí trước, sau đó hoàn thiện khả năng lưu trạng thái và điều hướng. Đây là nhận xét nhằm hỗ trợ cải thiện sản phẩm, không phải kết luận rằng lỗi xảy ra trong mọi lần sử dụng.

**Nhóm đánh giá: Nhóm 33.**
