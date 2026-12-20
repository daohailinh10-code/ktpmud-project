# DÀN Ý SLIDE BẢO VỆ – PINKBOOK MANAGER

**Đề tài:** Xây dựng hệ thống quản lý cửa hàng bán sách  
**Lớp:** 173820 · **Nhóm:** 33  
**Thành viên:** 173820_n33_tv1, 173820_n33_tv2

Dàn ý rút gọn theo báo cáo và bộ slide hiện có. Khi trình bày, ưu tiên demo sản phẩm và minh chứng; không tách toàn bộ sơ đồ Use Case/DFD thành nhiều slide riêng nếu thời lượng ngắn.

## Slide 1 – Trang bìa
- PinkBook Manager – Hệ thống quản lý cửa hàng bán sách.
- Học phần Kỹ thuật phần mềm ứng dụng; lớp 173820; Nhóm 33.
- GVHD: TS. Hoàng Quang Huy.
- Thành viên thực hiện.

## Slide 2 – Bối cảnh và vấn đề
- Quản lý sách, nhập hàng, bán hàng, khách hàng và nhân viên bằng giấy tờ/bảng tính rời rạc.
- Khó tra cứu, kiểm soát tồn kho và tổng hợp doanh thu.
- Nhu cầu tập trung dữ liệu và chuẩn hóa quy trình.

## Slide 3 – Mục tiêu và phạm vi MVP
- Quản lý sách, thể loại, giá và vị trí lưu trữ.
- Nhập hàng, bán hàng, hóa đơn và tồn kho.
- Khách hàng/thành viên và điểm tích lũy.
- Nhân viên, phân quyền, ca làm và chấm công.
- Thống kê hoạt động cửa hàng.
- Ngoài MVP/chưa nghiệm thu: đa chi nhánh, thiết bị ngoại vi chuyên dụng, thanh toán trực tuyến.

## Slide 4 – Khảo sát và yêu cầu hệ thống
- Tác nhân: chủ cửa hàng/quản lý, nhân viên; khách hàng là đối tượng hồ sơ/thành viên.
- Nhóm yêu cầu chức năng theo các phân hệ.
- Yêu cầu phi chức năng: bảo mật, toàn vẹn dữ liệu, khả năng sử dụng, hiệu năng, bảo trì.
- Minh họa Use Case tổng quát.

## Slide 5 – Thiết kế và kiến trúc
- Người dùng → React/Vite → REST API Node.js/Express → lớp nghiệp vụ → PGlite/PostgreSQL.
- Phân quyền và xác thực được kiểm tra ở backend.
- Dùng một sơ đồ C4 phù hợp để minh họa kiến trúc.

## Slide 6 – Cơ sở dữ liệu và API
- Trình bày ERD tổng quan.
- Nhóm dữ liệu: users/sessions, products/categories, stock/locations, orders, vouchers/movements, work_shifts, customer_points.
- API tiêu biểu: đăng nhập, lấy trạng thái, nhập kho, bán hàng, quản lý khách hàng, phân ca/chấm công.

## Slide 7 – Chức năng chính và giao diện
- Quản lý sách và vị trí kệ.
- Nhập hàng và quản lý tồn kho.
- Bán hàng, hóa đơn, khách hàng/thành viên.
- Nhân viên, phân quyền, ca làm/chấm công và thống kê.
- Dùng ảnh chụp thật từ phiên bản demo.

## Slide 8 – Demo luồng nghiệp vụ
- Đăng nhập theo vai trò.
- Tìm/chọn sách và tạo giao dịch bán.
- Kiểm tra hóa đơn, tồn kho và thông tin khách hàng/điểm.
- Nếu demo nhập hàng: lập phiếu, xác nhận và kiểm tra số lượng tồn.
- Không trình bày chức năng chưa kiểm chứng như đã hoàn thiện.

## Slide 9 – Kiểm thử và trạng thái chất lượng
- Kiểm thử runtime bằng Node.js Test Runner và build frontend.
- Nêu các luồng hiện có trong runtime.test.js.
- Phân biệt CI lịch sử với kết quả chạy trên commit nộp cuối.
- Báo cáo hiện ghi nhận lần kiểm thử gần nhất còn lỗi đối chiếu điểm tích lũy; chỉ cập nhật PASS sau khi chạy lại và lưu log.

## Slide 10 – Kết quả khảo sát người dùng
**13 phản hồi; thang đánh giá 1–5.**
- Dễ sử dụng chức năng: mức 3 có 1 người (7,7%); mức 4 có 8 người (61,5%); mức 5 có 4 người (30,8%); trung bình 4,23/5.
- Tốc độ: mức 1→5 lần lượt 1, 1, 3, 5, 3 phản hồi; trung bình 3,62/5.
- Đánh giá tổng quát: mức 2 có 1 người (7,7%); mức 4 có 6 người (46,2%); mức 5 có 6 người (46,2%); trung bình 4,31/5.
- Giao diện: mức 4 có 9 người (69,2%); mức 5 có 4 người (30,8%); trung bình 4,31/5.
- Tốc độ là tiêu chí có điểm trung bình thấp nhất; mẫu nhỏ nên chỉ mang tính tham khảo.

## Slide 11 – Phản hồi, hạn chế và hướng cải tiến
- Điểm tốt: các nghiệp vụ quản lý sách, nhập/bán hàng, thành viên, chấm công và kệ sách.
- Hạn chế: nhập liệu thủ công nhiều bước; chưa tích hợp máy quét mã vạch/máy in hóa đơn; tra cứu vị trí sách cần hoàn thiện.
- Hướng cải tiến: tối ưu tốc độ; hoàn thiện tìm kiếm kệ; bổ sung thiết bị ngoại vi; tăng kiểm thử; hoàn thiện sao lưu/khôi phục.

## Slide 12 – Kết luận và tài liệu tham khảo
- Tổng kết mức độ hoàn thành MVP.
- Nêu giới hạn kiểm thử và phạm vi chưa triển khai.
- Website, mã nguồn, video demo, hướng dẫn sử dụng và biểu mẫu khảo sát.
- Cảm ơn và trả lời câu hỏi.

## Nguyên tắc thống nhất số liệu
Sử dụng cùng một bộ số liệu tại Slide 10, `slides/NOI_DUNG_THUYET_TRINH.md` và `report/KET_QUA_KHAO_SAT.md`. Biểu đồ báo cáo dùng thang 1–5; không dùng đoạn mô tả cũ ghi 6, 7, 8 điểm.
