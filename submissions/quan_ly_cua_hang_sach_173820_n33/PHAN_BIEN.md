# PHIẾU TRẢ LỜI 10 CÂU HỎI ĐÁNH GIÁ CUỐI KỲ – PINKBOOK MANAGER

> **Mục đích:** Tài liệu này là phần trả lời 10 câu hỏi trong đề “Đánh giá cuối kỳ đồ án – Kiểm định toàn bộ quy trình SDLC và kết quả Project”. Đây không phải tài liệu đánh giá chéo nhóm khác. Nội dung được viết theo hồ sơ hiện có trong repository; các điểm chưa có minh chứng trực tiếp được nêu rõ, không tự nhận là đã hoàn thành.

## Thông tin bài làm

- **Mã lớp:** 173820
- **Nhóm:** 33
- **Tên project:** PinkBook Manager – Hệ thống quản lý cửa hàng sách
- **Case study:** CS-11 – `quan_ly_cua_hang_sach`
- **Thành viên:** xem bảng họ tên/MSSV trong PDF nộp riêng trên MS Teams; repository công khai chỉ sử dụng mã ẩn danh.
- **Link Pull Request:** https://github.com/fossbk-spec/ktpmud-project/pull/99
- **Commit hash dùng để chấm:** điền SHA của commit cuối cùng sau khi chốt PR và trước khi xuất PDF nộp Teams.

---

## Câu 1. Tái dựng toàn bộ quy trình SDLC của project (10 điểm)

Nhóm thực hiện dự án theo các giai đoạn chính của SDLC, từ xác định vấn đề đến triển khai và đánh giá:

| Giai đoạn | Đầu vào và hoạt động | Đầu ra | Trách nhiệm chính |
|---|---|---|---|
| 1. Khởi tạo và xác định vấn đề | Xem xét khó khăn khi quản lý sách, tồn kho, nhập hàng, bán hàng, khách hàng và nhân viên bằng sổ sách/bảng tính rời rạc | Mục tiêu, phạm vi MVP và nhóm người dùng | Cả nhóm; tv1 tập trung phân tích nghiệp vụ |
| 2. Khảo sát và thu thập yêu cầu | Tìm hiểu nhu cầu người dùng, tổng hợp nghiệp vụ cửa hàng và khảo sát phản hồi | Danh sách yêu cầu chức năng/phi chức năng, nhóm người dùng | tv1 phụ trách chính; tv2 phối hợp |
| 3. Phân tích và đặc tả | Phân rã yêu cầu thành chức năng, user story và tiêu chí chấp nhận | SRS, backlog, RTM | Cả nhóm |
| 4. Thiết kế | Xác định kiến trúc frontend/backend, mô hình dữ liệu, API và các quyết định kỹ thuật | Architecture, ADR, ERD, Data Dictionary, OpenAPI | tv2 tập trung backend/DB/API; tv1 tập trung luồng nghiệp vụ/UI |
| 5. Lập trình | Xây dựng giao diện React/Vite, backend Node.js/Express, kết nối PGlite/PostgreSQL và các nghiệp vụ | Mã nguồn ứng dụng | tv1 tập trung frontend; tv2 tập trung backend |
| 6. Kiểm thử và sửa lỗi | Kiểm thử luồng đăng nhập, nhân viên, khách hàng, sách, nhập kho, bán hàng, tồn kho, điểm và các nghiệp vụ liên quan | Runtime test, test cases, test results và các bản sửa lỗi | tv2 phụ trách chính kiểm thử/backend; cả nhóm phối hợp |
| 7. Triển khai và bàn giao | Cấu hình môi trường, build frontend, chạy backend và triển khai bản demo | Hướng dẫn chạy, bản demo, README | Cả nhóm |
| 8. Đánh giá và cải tiến | Tổng hợp khảo sát, nhận diện hạn chế và lập backlog cải tiến | Báo cáo khảo sát, backlog sau đánh giá, kế hoạch phát triển | Cả nhóm; tv1 tổng hợp tài liệu và tv2 kiểm tra kỹ thuật |

**Quyết định kỹ thuật quan trọng:** sử dụng React/Vite cho frontend, Node.js/Express cho backend, hỗ trợ PGlite khi chạy local và PostgreSQL khi có `DATABASE_URL`; sử dụng cookie phiên HttpOnly và kiểm tra quyền tại backend.

**Minh chứng:**
- [Project Charter](report/PROJECT_CHARTER.md)
- [Backlog và tiêu chí chấp nhận](report/BACKLOG.md)
- [SRS](report/SRS.md), [RTM](report/RTM.md)
- [Architecture/ADR](report/ADR.md)
- [ERD](report/ERD.md), [OpenAPI](report/OPENAPI.yaml)
- [Test Cases](report/TEST_CASES.md), [Test Results](report/TEST_RESULTS.md)
- [Lịch sử commit và PR](https://github.com/fossbk-spec/ktpmud-project/pull/99)

**Giới hạn minh chứng:** hồ sơ hiện mô tả các giai đoạn và artifact; timeline chi tiết theo ngày, người phê duyệt từng thay đổi và liên kết Issue/Milestone theo từng giai đoạn cần được bổ sung nếu nhóm có dữ liệu gốc.

## Câu 2. Truy vết từ vấn đề đến sản phẩm (8 điểm)

### Yêu cầu 1: Quản lý nhập kho và tồn kho

- **Vấn đề người dùng:** cửa hàng cần biết số lượng sách đang có và cập nhật tồn khi nhập hàng; quản lý thủ công dễ gây lệch số liệu.
- **Yêu cầu/User Story:** PB-05 – quản lý vị trí và số lượng tồn; PB-06 – ghi nhận nhập hàng.
- **Acceptance criteria:** phiếu nhập hợp lệ làm tăng tồn đúng số lượng; tồn kho theo sách/vị trí; số lượng không âm.
- **Thiết kế:** sản phẩm và vị trí được lưu riêng; bảng STOCK lưu số lượng theo cặp sản phẩm–vị trí; MOVEMENTS ghi nhận biến động kho; phiếu nhập được biểu diễn trong VOUCHERS.
- **Mã nguồn/API/database:** các nghiệp vụ được mô tả trong SRS, ERD và API; mã triển khai nằm trong thư mục `src/server/`.
- **Kiểm thử:** TC-08 kiểm tra nhập kho; TC-09 kiểm tra bán vượt tồn; TC-16 liên quan sao lưu/khôi phục.
- **Kết quả:** báo cáo runtime test lịch sử ghi nhận luồng nhập hàng và đối chiếu tồn. Cần chạy lại trên commit dùng để chấm và lưu log để khẳng định kết quả của phiên bản cuối.

### Yêu cầu 2: Bán hàng tại quầy và cập nhật tồn kho

- **Vấn đề người dùng:** nhân viên cần tạo hóa đơn nhanh và tồn kho phải giảm đúng theo số lượng bán.
- **Yêu cầu/User Story:** PB-07 – tạo hóa đơn bán tại quầy.
- **Acceptance criteria:** không bán vượt tồn; giao dịch thành công trừ tồn; nếu phát sinh lỗi thì không ghi nhận giao dịch dở dang.
- **Thiết kế:** đơn hàng được lưu trong ORDERS; biến động tồn được ghi trong MOVEMENTS; yêu cầu gửi lặp cần được kiểm soát để tránh tạo giao dịch trùng.
- **Mã nguồn/API/database:** endpoint và hợp đồng API được mô tả trong [OPENAPI.yaml](report/OPENAPI.yaml); cấu trúc dữ liệu trong [ERD.md](report/ERD.md); mã nguồn backend trong `src/server/`.
- **Kiểm thử:** TC-09 kiểm tra bán vượt tồn; TC-10 kiểm tra bán hàng; TC-11 kiểm tra hủy hóa đơn; TC-13 kiểm tra điểm thành viên.
- **Kết quả:** TEST_RESULTS ghi nhận CI lịch sử có kiểm tra POS, tồn kho, đổi điểm, hủy hóa đơn và idempotency. Các ca này phải được chạy lại trên commit cuối trước khi kết luận phiên bản nộp đạt.

**Minh chứng chung:** [RTM](report/RTM.md), [Backlog](report/BACKLOG.md), [Test Cases](report/TEST_CASES.md), [Test Results](report/TEST_RESULTS.md), [ERD](report/ERD.md), [OpenAPI](report/OPENAPI.yaml).

## Câu 3. Quản lý thay đổi và quyết định kỹ thuật (6 điểm)

### Thay đổi 1: Hỗ trợ cả PGlite và PostgreSQL

- **Nguyên nhân:** cần có môi trường local thuận tiện để phát triển/kiểm thử, đồng thời có khả năng sử dụng PostgreSQL khi triển khai.
- **Quyết định:** ứng dụng sử dụng PGlite khi không có `DATABASE_URL`; khi có cấu hình kết nối thì sử dụng PostgreSQL.
- **Tác động:** giảm rào cản khởi chạy local; đổi lại phải chú ý tương thích SQL, transaction và hành vi giữa hai môi trường.
- **Kiểm soát:** quyết định được ghi nhận trong ADR-003; cần đối chiếu thêm các commit triển khai adapter DB khi bảo vệ.

### Thay đổi 2: Tổ chức xác thực bằng cookie phiên và phân quyền backend

- **Nguyên nhân:** chỉ ẩn/hiện nút ở giao diện không đủ để bảo vệ thao tác quản trị; cần kiểm soát quyền ở phía máy chủ.
- **Quyết định:** sử dụng cookie phiên HttpOnly, lưu digest phiên trong bảng SESSIONS và kiểm tra quyền tại backend.
- **Tác động:** tăng khả năng kiểm soát truy cập; phát sinh yêu cầu cấu hình HTTPS/Secure cookie và kiểm thử các trường hợp hết hạn/đăng xuất/vượt quyền.
- **Kiểm soát:** được ghi nhận trong ADR-005 và ADR-006; cần bổ sung liên kết commit cụ thể vào hồ sơ khi chốt.

**Minh chứng:** [ADR](report/ADR.md), [SRS](report/SRS.md), [RTM](report/RTM.md), [Test Cases](report/TEST_CASES.md).

**Giới hạn:** tài liệu hiện có nêu quyết định và lý do nhưng chưa kèm đầy đủ biên bản phê duyệt, Issue và bản tài liệu trước/sau cho từng thay đổi. Nhóm không khẳng định có quy trình change request chính thức nếu không có hồ sơ tương ứng.

## Câu 4. Chất lượng triển khai và khả năng tái lập (6 điểm)

Dự án sử dụng Node.js, React/Vite, Express và cơ sở dữ liệu PGlite mặc định; có thể chuyển sang PostgreSQL bằng `DATABASE_URL`.

Các lệnh kiểm tra và chạy được hướng dẫn trong README của thư mục ứng dụng. Quy trình kiểm tra dự kiến:

```bash
npm ci
npm test
npm run dev
```

Trong đó `npm test` chạy Node.js Test Runner và build frontend theo script của dự án. Cần thực hiện lệnh trong đúng thư mục chứa `package.json` của ứng dụng.

Ba kịch bản chính có thể dùng để tái hiện khi demo:

1. **Quản lý sách và nhập kho:** đăng nhập tài khoản có quyền, tra cứu/tạo sách, ghi nhận nhập kho và kiểm tra số lượng tồn.
2. **Bán hàng tại quầy:** chọn sách, tạo hóa đơn, xác nhận thanh toán và kiểm tra tồn kho sau bán.
3. **Quản lý khách hàng/thành viên:** tạo hoặc tra cứu khách hàng, thực hiện giao dịch gắn với khách thành viên và kiểm tra điểm theo nghiệp vụ.

**Lỗi và giới hạn còn tồn tại:** một số test âm về phân quyền, bán vượt tồn, hủy hóa đơn và khôi phục dữ liệu vẫn được đánh dấu cần chạy/xác minh trong TEST_CASES. Kết quả CI được ghi trong TEST_RESULTS là kết quả lịch sử trên commit khác, không thay thế kết quả chạy trên commit dùng để chấm.

**Minh chứng:** [README](README.md), [TEST_CASES](report/TEST_CASES.md), [TEST_RESULTS](report/TEST_RESULTS.md), [RTM](report/RTM.md), [CI/PR](https://github.com/fossbk-spec/ktpmud-project/pull/99).

## Câu 5. Đánh giá kết quả project (10 điểm)

Nhóm phân biệt ba nhóm chỉ số:

| Nhóm chỉ số | Chỉ số/tiêu chí | Phương pháp đo | Kết quả hiện có | Nhận xét |
|---|---|---|---|---|
| Chức năng | Các luồng quản lý sách, nhập kho, bán hàng, khách hàng, nhân viên và thống kê | Đối chiếu SRS/RTM, test case và demo | Có các chức năng và ca kiểm thử tương ứng trong hồ sơ | Cần chạy lại toàn bộ ca trên commit cuối để xác nhận mức hoàn thành |
| Chất lượng kỹ thuật | Runtime test và production build | Node.js Test Runner và Vite build | CI lịch sử ghi nhận 2 runtime tests passed và build thành công trên commit cũ | Không đại diện cho commit hiện tại |
| Tác động người dùng | Điểm đánh giá giao diện, tốc độ, mức dễ sử dụng và đánh giá chung | Khảo sát 13 phản hồi theo thang 1–5 | Dễ sử dụng: 4,23/5; tốc độ: 3,62/5; đánh giá chung: 4,31/5; giao diện/bố cục: 4,31/5 | Phản hồi tích cực ở mức mô tả; tốc độ là khía cạnh cần ưu tiên cải thiện |

Nhóm chưa có benchmark tải/hiệu năng được chuẩn hóa về cấu hình máy, dữ liệu đầu vào, số lần chạy và phân vị thời gian phản hồi. Vì vậy không đưa ra kết luận định lượng về khả năng chịu tải hoặc thời gian đáp ứng khi có nhiều người dùng đồng thời.

**Minh chứng:** [Kết quả khảo sát](report/KET_QUA_KHAO_SAT.md), [Test Results](report/TEST_RESULTS.md), [RTM](report/RTM.md), [Backlog](report/BACKLOG.md).

## Câu 6. Khảo sát và phản hồi người dùng (10 điểm)

Nhóm tổng hợp 13 phản hồi khảo sát. Các câu hỏi đánh giá sử dụng thang Likert 1–5. Kết quả định lượng được tổng hợp như sau:

| Nội dung | Điểm trung bình |
|---|---:|
| Mức độ dễ sử dụng | 4,23/5 |
| Tốc độ | 3,62/5 |
| Đánh giá chung | 4,31/5 |
| Giao diện/bố cục | 4,31/5 |

Kết quả cho thấy người tham gia nhìn chung đánh giá tích cực về giao diện và mức độ dễ sử dụng. Điểm tốc độ thấp hơn các tiêu chí còn lại nên cần được xem xét trong kế hoạch cải tiến.

**Giới hạn phương pháp:** cỡ mẫu 13 là nhỏ; không thể đại diện cho toàn bộ người dùng cửa hàng sách. Khi trình bày kết quả, nhóm chỉ mô tả ý kiến của những người đã tham gia khảo sát, không suy rộng thành kết luận cho toàn thị trường.

### Các cải tiến ưu tiên

1. **P1 – Cải thiện tốc độ thao tác và phản hồi giao diện:** rà soát các màn hình có nhiều dữ liệu, giảm thao tác dư thừa và đo lại thời gian phản hồi bằng kịch bản cố định.
2. **P1 – Tăng độ tin cậy của nghiệp vụ kho và bán hàng:** bổ sung kiểm thử âm cho bán vượt tồn, gửi lặp, hủy hóa đơn và đối chiếu biến động kho.
3. **P1 – Hoàn thiện hướng dẫn và thông báo thao tác:** bổ sung trạng thái đang xử lý, thông báo lỗi dễ hiểu và hướng dẫn sử dụng cho nhân viên mới.

**Bảo vệ dữ liệu:** repository công khai chỉ lưu kết quả tổng hợp; không công khai danh tính, email, số điện thoại hoặc thông tin nhận diện người trả lời. Nhóm cần đính kèm phiếu khảo sát và dữ liệu đã ẩn danh theo đúng yêu cầu hồ sơ.

**Minh chứng:** [KET_QUA_KHAO_SAT.md](report/KET_QUA_KHAO_SAT.md), [Backlog](report/BACKLOG.md), [README](README.md).

## Câu 7. Thiết kế cơ sở dữ liệu và ERD (10 điểm)

Cơ sở dữ liệu của PinkBook Manager gồm các nhóm thực thể chính:

- **USERS và SESSIONS:** quản lý tài khoản, vai trò và phiên đăng nhập.
- **CATEGORIES và PRODUCTS:** quản lý thể loại và đầu sách.
- **LOCATIONS và STOCK:** quản lý vị trí lưu trữ và số lượng tồn theo từng sách/vị trí.
- **SUPPLIERS và VOUCHERS:** quản lý nhà cung cấp và chứng từ nhập/xuất/điều chỉnh theo loại nghiệp vụ.
- **ORDERS và MOVEMENTS:** quản lý đơn hàng và lịch sử biến động kho.
- **Các bảng nghiệp vụ khác:** CARTS, BOMS, CUSTOMER_POINTS, WORK_SHIFTS, AUDIT.

### Khóa và quan hệ quan trọng

- USERS có khóa chính `id`; SESSIONS tham chiếu `user_id`.
- PRODUCTS có khóa chính `id`, mã SKU duy nhất và tham chiếu CATEGORIES qua `category_id`.
- STOCK sử dụng khóa ghép `product_id, location_id`, tham chiếu PRODUCTS và LOCATIONS. Mỗi cặp sách–vị trí có một số lượng tồn.
- MOVEMENTS tham chiếu sản phẩm, vị trí và chứng từ liên quan để ghi nhận biến động.

### Quan hệ được chọn: PRODUCTS – LOCATIONS – STOCK

Một sản phẩm có thể được lưu tại nhiều vị trí; một vị trí có thể chứa nhiều sản phẩm. Đây là quan hệ nhiều–nhiều được triển khai qua bảng STOCK. Khóa ghép `product_id, location_id` tránh tạo nhiều dòng tồn cho cùng một sách tại cùng một vị trí. Việc lưu tồn theo vị trí cũng hỗ trợ nghiệp vụ chuyển sách giữa các kệ/khu vực.

Lịch sử biến động được ghi riêng trong MOVEMENTS thay vì chỉ ghi đè số lượng hiện tại, giúp truy vết nguyên nhân thay đổi tồn.

Một số cấu trúc linh hoạt như `lines`, `history`, `specs` được lưu JSONB. Cách này linh hoạt khi cấu trúc dòng giao dịch thay đổi, nhưng yêu cầu backend kiểm tra dữ liệu và không cung cấp đầy đủ ràng buộc quan hệ như khi tách mọi thuộc tính thành bảng riêng.

**Minh chứng:** [ERD](report/ERD.md), [Data Dictionary](report/DATA_DICTIONARY.md), schema trong `src/server/schema.sql`, mã truy cập dữ liệu trong `src/server/`.

**Giới hạn:** cần đối chiếu trực tiếp ERD với schema/migration cuối cùng và bổ sung phiên bản sơ đồ nếu schema có thay đổi sau khi tạo ERD.

## Câu 8. Toàn vẹn, hiệu năng và bảo mật dữ liệu (7 điểm)

### Luồng ghi dữ liệu quan trọng: bán hàng tại quầy

Luồng bán hàng cần kiểm tra dữ liệu đầu vào, xác thực phiên và quyền người dùng, xác nhận số lượng tồn, ghi nhận đơn hàng và cập nhật biến động kho. Các bước thay đổi liên quan cần được thực hiện nhất quán để tránh trường hợp đơn đã tạo nhưng tồn kho chưa cập nhật hoặc ngược lại.

### Các biện pháp thiết kế

- **Validation:** kiểm tra dữ liệu đầu vào ở backend; không chỉ dựa vào kiểm tra trên giao diện.
- **Transaction/toàn vẹn:** các thao tác cập nhật nhiều dữ liệu liên quan cần được thực hiện trong transaction phù hợp; kiểm tra tồn để không cho phép số lượng âm.
- **Index và truy vấn:** khóa chính, khóa duy nhất và khóa ngoại hỗ trợ tra cứu/đảm bảo tính nhất quán; cần xem schema/index thực tế trước khi kết luận về hiệu năng.
- **Phân quyền:** backend kiểm tra vai trò và quyền thao tác; ẩn nút giao diện không được xem là biện pháp bảo mật độc lập.
- **Phiên đăng nhập:** dùng cookie HttpOnly, SameSite và cấu hình Secure phù hợp khi chạy HTTPS; dữ liệu phiên được quản lý ở bảng SESSIONS.
- **Backup/restore:** backlog có yêu cầu sao lưu/khôi phục; cần kiểm thử khôi phục thực tế và lưu log trước khi khẳng định quy trình đã được xác minh.
- **Gửi lặp/đồng thời:** cần kiểm soát request trùng cho thao tác tạo giao dịch; kiểm thử idempotency và tình huống hai nhân viên cùng bán một mặt hàng cần được ghi nhận.

### Rủi ro và giới hạn

Chưa có benchmark tải, query plan hoặc phép đo đồng thời đủ chuẩn hóa trong hồ sơ để kết luận hệ thống đáp ứng một ngưỡng hiệu năng cụ thể. Các ca kiểm thử bán vượt tồn, quyền truy cập trái phép và backup/restore vẫn cần lưu bằng chứng trên commit cuối.

**Minh chứng:** [ADR](report/ADR.md), [SRS](report/SRS.md), [ERD](report/ERD.md), [Test Cases](report/TEST_CASES.md), [Backlog](report/BACKLOG.md), schema và mã nguồn trong `src/server/`.

## Câu 9. Thiết kế API (8 điểm)

API của PinkBook Manager được xây dựng theo mô hình REST, sử dụng HTTP và JSON. Các thao tác thay đổi dữ liệu yêu cầu header ứng dụng theo hợp đồng API; phiên đăng nhập được truyền bằng cookie session.

### Endpoint 1: Đăng nhập

- **URI:** `POST /api/login`
- **Mục đích:** xác thực người dùng bằng số điện thoại và mật khẩu.
- **Request:** JSON gồm `phone` và `password`.
- **Response:** trả kết quả đăng nhập và cookie session HttpOnly khi thành công.
- **Mã trạng thái:** 200 khi thành công; 401 khi thông tin xác thực không hợp lệ; 403 khi tài khoản không được phép; 429 khi bị giới hạn tần suất theo đặc tả.
- **Bảo mật:** không trả mật khẩu; phiên được quản lý phía máy chủ.

### Endpoint 2: Đăng xuất

- **URI:** `POST /api/logout`
- **Mục đích:** kết thúc phiên hiện tại.
- **Request:** cookie session và header ứng dụng theo hợp đồng.
- **Response:** thông báo kết quả hủy phiên.
- **Mã trạng thái:** 200 khi xử lý thành công; lỗi xác thực/quyền theo tình trạng phiên.

### Endpoint 3: Kiểm tra trạng thái API

- **URI:** `GET /api/health`
- **Mục đích:** kiểm tra dịch vụ API có phản hồi.
- **Request:** không yêu cầu payload nghiệp vụ.
- **Response:** JSON thể hiện trạng thái hoạt động.
- **Mã trạng thái:** 200 khi API phản hồi bình thường.

Ngoài ra, OpenAPI mô tả endpoint đăng ký tài khoản nhân viên `POST /api/register` với các trường tên, số điện thoại và mật khẩu; tài khoản mới ở trạng thái chờ quản lý duyệt.

### Validation và quyền truy cập

Các endpoint ghi dữ liệu phải kiểm tra payload và header theo hợp đồng. Endpoint nghiệp vụ cần xác thực phiên và kiểm tra quyền tương ứng tại backend. Với endpoint tạo giao dịch, cần có cơ chế chống gửi lặp phù hợp để tránh phát sinh bản ghi trùng.

**Minh chứng:** [OPENAPI.yaml](report/OPENAPI.yaml), [API_DIAGRAM.md](report/API_DIAGRAM.md), route/controller trong `src/server/`, kiểm thử trong `src/tests/runtime.test.js`.

**Giới hạn:** ba endpoint nêu trên minh họa các nhóm chức năng hệ thống và xác thực; khi bảo vệ cần mở OpenAPI và mã route thực tế để đối chiếu chính xác response schema, mã lỗi và middleware của từng endpoint. Không khẳng định pagination/versioning nếu endpoint tương ứng chưa triển khai.

## Câu 10. Phản biện tổng thể và kế hoạch sau Tuần 15 (10 điểm)

### 1. Tự đánh giá mức độ hoàn thành

PinkBook Manager đã xây dựng được nền tảng ứng dụng web quản lý cửa hàng sách với các phân hệ chính: sách, kho/nhập hàng, bán hàng, khách hàng/thành viên, nhân viên, ca làm/chấm công và thống kê. Dự án có frontend, backend, cơ sở dữ liệu, tài liệu yêu cầu, mô hình dữ liệu, đặc tả API và bộ kiểm thử.

Nhóm đánh giá sản phẩm đáp ứng được mục tiêu xây dựng MVP phục vụ trình diễn các nghiệp vụ chính; chưa đủ căn cứ để xem là hệ thống thương mại đã được kiểm định toàn diện hoặc sẵn sàng mở rộng tải lớn.

### 2. Ba điểm mạnh

1. Phạm vi nghiệp vụ tương đối đầy đủ đối với hoạt động cửa hàng sách, bao gồm cả kho, bán hàng và nhân sự.
2. Có kiến trúc frontend/backend tách biệt, hỗ trợ PGlite local và PostgreSQL khi triển khai.
3. Có tài liệu SRS, RTM, ADR, ERD, OpenAPI và test cases để hỗ trợ bảo trì, truy vết và kiểm định.

### 3. Ba hạn chế/rủi ro

1. Một số ca kiểm thử âm và kết quả kiểm thử trên commit cuối chưa được lưu đầy đủ; CI lịch sử không thay thế kiểm thử phiên bản bàn giao.
2. Chưa có benchmark hiệu năng và kiểm thử tải/đồng thời được chuẩn hóa; khả năng mở rộng chưa được chứng minh bằng số liệu.
3. Một số cấu trúc JSONB linh hoạt làm giảm mức ràng buộc quan hệ ở tầng database; cần validation backend và kiểm thử dữ liệu chặt chẽ.

### 4. Nợ kỹ thuật

- Hoàn thiện test tự động cho phân quyền, bán vượt tồn, hủy hóa đơn, đổi điểm và khôi phục dữ liệu.
- Đối chiếu OpenAPI với route/controller thực tế để tránh tài liệu lệch hợp đồng.
- Bổ sung benchmark truy vấn và thao tác nghiệp vụ.
- Hoàn thiện quy trình backup/restore và kiểm tra phục hồi định kỳ.
- Tăng khả năng quan sát lỗi và ghi log phục vụ vận hành.

### 5. Mức độ sẵn sàng triển khai

Sản phẩm có thể dùng cho mục đích demo và đánh giá học phần theo môi trường đã cấu hình. Trước khi triển khai vận hành thực tế cần hoàn thiện kiểm thử bảo mật, phân quyền, backup/restore, giám sát, hiệu năng và quy trình xử lý sự cố. Nhóm không khẳng định hệ thống đã đạt chuẩn production nếu chưa có các bằng chứng này.

### 6. Roadmap ưu tiên sau Tuần 15

| Ưu tiên | Công việc | Kết quả mong đợi |
|---|---|---|
| P0 | Chạy lại toàn bộ test trên commit bàn giao, bổ sung test âm | Có log kiểm thử gắn commit |
| P0 | Kiểm tra phân quyền, transaction, bán vượt tồn và gửi lặp | Giảm rủi ro sai lệch dữ liệu |
| P1 | Kiểm thử backup/restore và lập hướng dẫn khôi phục | Có thể tái lập quy trình phục hồi |
| P1 | Đối chiếu ERD, schema, OpenAPI và route | Tài liệu đồng nhất với mã nguồn |
| P1 | Đo hiệu năng bằng bộ dữ liệu/kịch bản cố định | Có số liệu để xác định điểm nghẽn |
| P2 | Cải thiện giao diện và thao tác theo phản hồi khảo sát | Tăng trải nghiệm sử dụng |
| P2 | Nghiên cứu mở rộng nhiều chi nhánh, máy quét mã vạch và tích hợp thanh toán | Định hướng phát triển dài hạn |

### 7. Đóng góp và bài học cá nhân

- **173820_n33_tv1:** phụ trách chính phân tích nghiệp vụ, khảo sát, thiết kế sản phẩm và giao diện frontend; tham gia hoàn thiện slide và báo cáo. Bài học: yêu cầu cần được truy vết đến tiêu chí chấp nhận và kiểm thử cụ thể; giao diện tốt cần đi cùng dữ liệu và luồng nghiệp vụ ổn định.
- **173820_n33_tv2:** phụ trách chính backend/API và kiểm thử; tham gia tích hợp và hoàn thiện tài liệu. Bài học: cần kiểm thử cả luồng thành công lẫn trường hợp lỗi, đặc biệt với phân quyền, giao dịch và cập nhật tồn kho.

Các nhiệm vụ tích hợp, rà soát và bàn giao do cả nhóm phối hợp. Vai trò trên phản ánh phân công chính, không phải tỷ lệ phần trăm đóng góp.

**Minh chứng:** [PHAN_CONG.md](PHAN_CONG.md), [Backlog](report/BACKLOG.md), [ADR](report/ADR.md), [CROSS_REVIEW.md](CROSS_REVIEW.md), [Test Cases](report/TEST_CASES.md), [Test Results](report/TEST_RESULTS.md), [PR](https://github.com/fossbk-spec/ktpmud-project/pull/99).

---

## Ghi chú trước khi nộp PDF

1. Điền họ tên/MSSV ở trang đầu của PDF nộp riêng trên MS Teams; không đưa các thông tin này vào repository công khai.
2. Cập nhật commit hash đúng với commit cuối của PR #99 sau khi đã chốt mọi chỉnh sửa.
3. Bổ sung link video demo và slide bảo vệ nếu nhóm lưu ở Drive.
4. Chạy lại `npm ci`, `npm test` trên commit dùng để chấm và cập nhật TEST_RESULTS bằng log thực tế.
5. Kiểm tra mọi link minh chứng trong tài liệu đều mở được.
