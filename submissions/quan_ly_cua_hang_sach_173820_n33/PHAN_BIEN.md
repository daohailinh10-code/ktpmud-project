# PHIẾU TRẢ LỜI 10 CÂU HỎI ĐÁNH GIÁ CUỐI KỲ – PINKBOOK MANAGER

> **Đề:** KTPMUD_Danh_Gia_Cuoi_Ky_Do_An_v2.0.0 – Kiểm định toàn bộ quy trình SDLC và kết quả Project.  
> **Nguyên tắc:** Câu trả lời bám theo mã nguồn và hồ sơ hiện có của nhóm. Kết quả chưa có log hoặc chưa được chạy trên commit bàn giao được ghi rõ là chưa xác minh; không dùng số liệu giả định thay cho bằng chứng.

## Thông tin bài làm

- **Mã lớp:** 173820
- **Nhóm:** 33
- **Tên project:** PinkBook Manager – Hệ thống quản lý cửa hàng sách
- **Case study:** CS-11 – `quan_ly_cua_hang_sach`
- **Thành viên:** ghi họ tên và MSSV trong PDF nộp riêng trên MS Teams. Repository công khai chỉ dùng mã thành viên ẩn danh.
- **Pull Request:** [PR #99 – Nhóm 33](https://github.com/fossbk-spec/ktpmud-project/pull/99)
- **Nhánh:** `submit/quan_ly_cua_hang_sach_173820_n33`
- **Commit hash dùng để chấm:** ghi SHA của commit cuối cùng sau khi chốt nội dung PR vào trang đầu PDF trên Teams. Không dùng SHA của một commit trước đó nếu đã có chỉnh sửa mới.

---

## Câu 1. Tái dựng toàn bộ quy trình SDLC của project (10 điểm)

Nhóm triển khai PinkBook Manager theo các giai đoạn từ xác định vấn đề, khảo sát, phân tích yêu cầu, thiết kế, lập trình, kiểm thử, triển khai đến đánh giá. Quy trình thực tế được tổng hợp dưới đây; đây là trình tự các giai đoạn và artifact đã hình thành, không phải timeline ngày tháng được suy đoán.

| Giai đoạn | Đầu vào / hoạt động thực tế | Đầu ra / artifact | Trách nhiệm chính |
|---|---|---|---|
| 1. Khởi tạo, xác định vấn đề | Xác định khó khăn khi cửa hàng quản lý sách, nhập hàng, tồn kho, bán hàng, khách hàng và nhân viên bằng cách rời rạc | Project Charter, phạm vi MVP, nhóm người dùng và mục tiêu | Cả nhóm; tv1 tập trung nghiệp vụ |
| 2. Khảo sát, thu thập yêu cầu | Tổng hợp nghiệp vụ cửa hàng; lấy phản hồi người dùng qua biểu mẫu và trao đổi/trải nghiệm sản phẩm | Kết quả khảo sát, danh sách yêu cầu chức năng và phi chức năng | tv1 phụ trách chính, tv2 phối hợp |
| 3. Phân tích, đặc tả | Chia yêu cầu thành nhóm chức năng, user story, ưu tiên và tiêu chí chấp nhận | SRS, Product Backlog, Acceptance Criteria, RTM | Cả nhóm |
| 4. Thiết kế hệ thống | Chọn kiến trúc frontend/backend, cơ sở dữ liệu, xác thực, phân quyền và hợp đồng API | C4, UML, ADR, ERD, Data Dictionary, OpenAPI | tv2 tập trung backend/DB/API; tv1 tập trung luồng nghiệp vụ/UI |
| 5. Lập trình, tích hợp | Xây dựng React/Vite frontend, Node.js/Express backend; tích hợp PGlite/PostgreSQL và các nghiệp vụ | Mã nguồn trong `src/frontend`, `src/server`; các bản cập nhật trên nhánh nhóm | tv1 chính frontend; tv2 chính backend; cả nhóm tích hợp |
| 6. Kiểm thử, sửa lỗi | Kiểm thử đăng nhập, duyệt nhân viên, phân ca/chấm công, khách hàng, sách, nhập kho, bán hàng, tồn kho và điểm | `tests/runtime.test.js`, Test Cases, Test Results, các commit sửa lỗi | tv2 phụ trách chính kiểm thử/backend; cả nhóm phối hợp |
| 7. Triển khai, bàn giao | Cấu hình môi trường, build frontend, khởi chạy backend và triển khai demo | Demo Render, README, hướng dẫn sử dụng, video demo | Cả nhóm |
| 8. Đánh giá, cải tiến | Tổng hợp phản hồi khảo sát, phân tích hạn chế, lập thứ tự ưu tiên cải tiến | Kết quả khảo sát, backlog cải tiến, báo cáo và hồ sơ SDLC | Cả nhóm; tv1 tổng hợp tài liệu, tv2 rà soát kỹ thuật |

### Các quyết định quan trọng trong vòng đời

- Dùng React và Vite cho giao diện; Node.js và Express cho backend để tách phần trình bày khỏi xử lý nghiệp vụ.
- Hỗ trợ PGlite cho môi trường local và PostgreSQL khi cấu hình `DATABASE_URL`, nhằm giảm công sức cài đặt database khi phát triển nhưng vẫn có đường triển khai PostgreSQL.
- Dùng cookie phiên HttpOnly và kiểm tra quyền ở backend thay vì chỉ ẩn/hiện nút ở frontend.
- Dùng bảng STOCK theo cặp sách–vị trí và MOVEMENTS để theo dõi tồn kho và lịch sử biến động.

### Minh chứng

- [Project Charter / phạm vi MVP](report/PROJECT_CHARTER.md)
- [Backlog và Acceptance Criteria](report/BACKLOG.md)
- [SRS](report/SRS.md) · [RTM](report/RTM.md)
- [C4](report/C4.md) · [UML](report/UML_DIAGRAMS.md) · [ADR](report/ADR.md)
- [ERD](report/ERD.md) · [OpenAPI](report/OPENAPI.yaml)
- [Test Cases](report/TEST_CASES.md) · [Test Results](report/TEST_RESULTS.md)
- [README và hướng dẫn chạy](README.md)
- [Lịch sử commit của nhánh](https://github.com/daohailinh10-code/ktpmud-project/commits/submit/quan_ly_cua_hang_sach_173820_n33) · [PR #99](https://github.com/fossbk-spec/ktpmud-project/pull/99)

**Giới hạn minh chứng:** Repository hiện có artifact theo từng giai đoạn và lịch sử commit/PR. Nhóm chưa lưu đầy đủ Issue/Milestone hoặc biên bản họp có ngày tháng cho từng giai đoạn; vì vậy không tự tạo mốc ngày hay người phê duyệt. Timeline chi tiết theo ngày cần đối chiếu lịch sử làm việc gốc của nhóm nếu giảng viên yêu cầu.

---

## Câu 2. Truy vết từ vấn đề đến sản phẩm (8 điểm)

Nhóm chọn hai yêu cầu cốt lõi là nhập kho và bán hàng tại quầy. Hai luồng này ảnh hưởng trực tiếp đến số lượng tồn và tính chính xác của giao dịch.

### Yêu cầu 1 – Ghi nhận nhập kho và cập nhật tồn (PB-05, PB-06)

1. **Vấn đề người dùng:** cửa hàng cần cập nhật số lượng sách khi nhận hàng; nếu ghi chép thủ công, số lượng trên sổ và số lượng thực tế có thể lệch nhau.
2. **User Story:** PB-05 – quản lý vị trí và số lượng tồn; PB-06 – ghi nhận nhập hàng.
3. **Acceptance Criteria:** sách và vị trí phải hợp lệ; số lượng nhập là số nguyên dương; sau khi nhập, tồn tại vị trí tương ứng tăng đúng số lượng; có bản ghi biến động để truy vết.
4. **Thiết kế:** PRODUCTS lưu thông tin sách; LOCATIONS lưu vị trí; STOCK lưu số lượng theo cặp `product_id, location_id`; MOVEMENTS ghi delta và balance; AUDIT lưu thao tác.
5. **Mã nguồn/API/database:** `POST /api/action/stock.receive`; xử lý trong `src/server/service.js`; cấu trúc dữ liệu tại `src/server/schema.sql`. Action yêu cầu quyền owner.
6. **Kiểm thử:** TC-08 kiểm tra nhập kho; TC-09 kiểm tra bán vượt tồn sau đó; runtime test có luồng nhập kho và kiểm tra dữ liệu tồn.
7. **Kết quả/demo:** nhóm có thể đăng nhập tài khoản có quyền, thực hiện nhập sách và kiểm tra số lượng tồn trên demo [PinkBook Manager](https://pinkbook-manager-y6s4.onrender.com/). Kết quả kiểm thử trên commit nộp cuối vẫn cần log riêng; không lấy CI lịch sử thay thế.

### Yêu cầu 2 – Bán hàng tại quầy và cập nhật tồn (PB-07)

1. **Vấn đề người dùng:** nhân viên cần lập hóa đơn nhanh; tồn kho phải giảm đúng theo số lượng bán và không được bán vượt số lượng khả dụng.
2. **User Story:** PB-07 – tạo hóa đơn bán tại quầy.
3. **Acceptance Criteria:** giỏ hàng phải có ít nhất một dòng; sách còn kinh doanh; số lượng hợp lệ; tồn khả dụng đủ; giao dịch thành công tạo đơn và giảm tồn; nếu có lỗi thì transaction không để lại dữ liệu dở dang.
4. **Thiết kế:** ORDERS lưu đơn hàng và các dòng hàng; STOCK lưu tồn hiện tại; MOVEMENTS lưu biến động; CUSTOMER_POINTS lưu điểm của khách thành viên.
5. **Mã nguồn/API/database:** `POST /api/action/pos.sale`; xử lý trong `src/server/service.js`; gọi qua route `src/server/app.js`; dữ liệu tại `orders`, `stock`, `movements`, `customer_points`.
6. **Kiểm thử:** TC-10 kiểm tra bán hàng; TC-09 kiểm tra bán vượt tồn; TC-11 kiểm tra hủy hóa đơn; TC-13 kiểm tra điểm thành viên. Trong đó các ca được đánh dấu “cần chạy lại/xác minh” phải có log mới trước khi kết luận đạt.
7. **Kết quả/demo:** có thể tái hiện bằng cách chọn sách, nhập số lượng, xác nhận bán và kiểm tra hóa đơn/tồn kho trên [demo](https://pinkbook-manager-y6s4.onrender.com/). Kết quả cụ thể của commit cuối phải lấy từ lần chạy test thực tế.

### Bảng truy vết rút gọn

| Vấn đề | Backlog / SRS | Acceptance Criteria | Thiết kế / dữ liệu | API / mã nguồn | Test |
|---|---|---|---|---|---|
| Lệch tồn khi nhận sách | PB-05, PB-06 / FR-06 | Nhập hợp lệ làm tăng tồn đúng số lượng | STOCK, MOVEMENTS, PRODUCTS, LOCATIONS | `stock.receive` – `service.js` | TC-08 |
| Bán vượt tồn / lệch tồn sau bán | PB-07 / FR-07 | Kiểm tra tồn trước khi ghi nhận bán; cập nhật đơn và tồn nhất quán | ORDERS, STOCK, MOVEMENTS, CUSTOMER_POINTS | `pos.sale` – `service.js` | TC-09, TC-10, TC-13 |

**Minh chứng:** [RTM](report/RTM.md), [Backlog](report/BACKLOG.md), [SRS](report/SRS.md), [ERD](report/ERD.md), [Test Cases](report/TEST_CASES.md), [API Examples](report/API_EXAMPLES.md), [mã nguồn service.js](src/server/service.js), [runtime test](src/tests/runtime.test.js), [video demo](https://drive.google.com/file/d/1UVahj_k3X556_hbujgJtjcTJxQke5k4p/view?usp=sharing).

**Khoảng trống:** RTM hiện liên kết được ID yêu cầu và test case nhưng chưa gắn từng hàng với SHA commit riêng. Nhóm cần bổ sung link commit cụ thể nếu muốn chứng minh lịch sử thay đổi đến từng yêu cầu.

---

## Câu 3. Quản lý thay đổi và quyết định kỹ thuật (6 điểm)

### Thay đổi 1 – Hỗ trợ PGlite và PostgreSQL thay vì phụ thuộc một môi trường database

- **Bối cảnh/nguyên nhân:** nhóm cần môi trường local dễ khởi chạy, đồng thời cần database PostgreSQL cho môi trường triển khai.
- **Quyết định:** adapter tại `src/server/db.js` dùng PGlite khi không có `DATABASE_URL`, hoặc kết nối PostgreSQL khi biến này được cấu hình.
- **Tác động phạm vi:** không thay đổi nghiệp vụ người dùng, nhưng mở rộng phạm vi hỗ trợ môi trường.
- **Tác động kiến trúc:** cần lớp adapter DB và phải chú ý khác biệt SQL/transaction giữa PGlite và PostgreSQL.
- **Tác động tiến độ/chất lượng:** giảm rào cản cài đặt local nhưng phát sinh công kiểm tra tương thích và cấu hình môi trường.
- **Kiểm soát:** quyết định được ghi trong ADR-003; cần đối chiếu commit adapter DB khi bảo vệ.

### Thay đổi 2 – Tăng cường xác thực phiên và phân quyền ở backend

- **Bối cảnh/nguyên nhân:** chỉ ẩn nút trên giao diện không ngăn người dùng gọi API trực tiếp; hệ thống có các vai trò owner, employee và customer với quyền khác nhau.
- **Quyết định:** dùng cookie phiên HttpOnly; lưu digest phiên trong SESSIONS; các action nghiệp vụ kiểm tra vai trò/quyền ở backend.
- **Tác động phạm vi:** bổ sung yêu cầu quản lý phiên, trạng thái active, duyệt/khóa nhân viên và kiểm tra quyền.
- **Tác động kiến trúc:** middleware xác thực, module security và service kiểm tra quyền trở thành phần bắt buộc của backend.
- **Tác động tiến độ/chất lượng:** tăng độ an toàn nhưng cần thêm test đăng nhập, đăng xuất, tài khoản chờ duyệt/khóa và gọi API vượt quyền.
- **Kiểm soát:** được ghi trong ADR-005 và ADR-006; có test liên quan trong TEST_CASES và runtime test.

### Nợ kỹ thuật và kiểm soát thay đổi

Các quyết định trên được ghi nhận trong ADR, nhưng repository chưa có đầy đủ biên bản phê duyệt hoặc Issue/change request riêng cho từng thay đổi. Nhóm không khẳng định đã áp dụng quy trình phê duyệt thay đổi chính thức nếu không có hồ sơ. Những phần cần tiếp tục kiểm soát gồm tương thích database, migration versioning, test phân quyền và đồng nhất tài liệu API.

**Minh chứng:** [ADR](report/ADR.md), [SRS](report/SRS.md), [RTM](report/RTM.md), [lịch sử commit](https://github.com/daohailinh10-code/ktpmud-project/commits/submit/quan_ly_cua_hang_sach_173820_n33), [source DB adapter](src/server/db.js), [security.js](src/server/security.js).

---

## Câu 4. Chất lượng triển khai và khả năng tái lập (6 điểm)

### 1. Môi trường và lệnh chạy

- Node.js: `>=22.12.0`.
- Frontend: React 19, Vite 8.
- Backend: Express 5.
- Database mặc định: PGlite; có thể dùng PostgreSQL qua `DATABASE_URL`.
- Hệ điều hành: README hướng dẫn chạy local; cần ghi hệ điều hành cụ thể của lần kiểm thử cuối vào TEST_RESULTS.

Từ thư mục gốc repository:

```bash
cd submissions/quan_ly_cua_hang_sach_173820_n33/src
npm ci
npm test
npm run dev
```

- `npm test` chạy `node --test tests/runtime.test.js` rồi build frontend.
- `npm run dev` khởi chạy môi trường phát triển theo script dự án.
- Frontend mặc định: `http://127.0.0.1:5173`.
- Backend mặc định: `http://127.0.0.1:3001`.

Không đưa file `.env`, mật khẩu, token hoặc dữ liệu khách hàng thật vào repository. Nếu dùng PostgreSQL, người chạy phải tự cấu hình biến môi trường theo `.env.example`.

### 2. Ba kịch bản demo có thể tái hiện

**Kịch bản A – Quản lý sách và nhập kho**
1. Đăng nhập tài khoản có quyền quản lý.
2. Mở phân hệ sách, tra cứu hoặc chọn sách có sẵn.
3. Thực hiện nhập kho với số lượng hợp lệ.
4. Kiểm tra số lượng tồn và lịch sử biến động nếu giao diện cung cấp.
5. Đối chiếu với TC-05 và TC-08.

**Kịch bản B – Bán hàng tại quầy**
1. Đăng nhập tài khoản được cấp quyền bán hàng.
2. Chọn sách và số lượng không vượt tồn.
3. Chọn khách lẻ hoặc khách thành viên nếu cần.
4. Xác nhận bán, xem hóa đơn.
5. Kiểm tra tồn sau bán và điểm thành viên nếu có.
6. Đối chiếu TC-09, TC-10 và TC-13.

**Kịch bản C – Khách hàng/thành viên và nhân viên**
1. Tạo hoặc tra cứu hồ sơ khách hàng.
2. Thực hiện giao dịch gắn với khách thành viên và kiểm tra điểm.
3. Ở luồng nhân viên, chủ cửa hàng duyệt tài khoản và phân ca; nhân viên đăng nhập, xem lịch và chấm công.
4. Đối chiếu TC-04, TC-12 và TC-14.

Demo trực tuyến: [PinkBook Manager](https://pinkbook-manager-y6s4.onrender.com/). Video: [Video demo](https://drive.google.com/file/d/1UVahj_k3X556_hbujgJtjcTJxQke5k4p/view?usp=sharing).

### 3. Bằng chứng kiểm thử và giới hạn

TEST_RESULTS ghi nhận một lần CI lịch sử trên repository mã nguồn `daohailinh10-code/tao-web-quan-li`, workflow #71, commit `64bb9935fe3e82a4fcb98805789474573b63f594`, Node.js 22.12.0, Ubuntu, 2 runtime tests passed và frontend build thành công. Đây là bằng chứng của commit lịch sử, **không phải** kết quả chạy trên commit cuối của nhánh nộp bài hiện tại.

Nhánh nộp có `src/tests/runtime.test.js`; test tích hợp nhiều request HTTP, bao gồm đăng nhập/duyệt nhân viên, phân ca/chấm công, khách hàng, sách, nhập kho, bán hàng và điểm. Tuy nhiên TEST_RESULTS chưa có log `npm test` gắn với SHA cuối của nhánh. Do đó nhóm chưa khẳng định toàn bộ test trên phiên bản nộp cuối đã PASS.

### 4. Lỗi và giới hạn còn lại

- Chưa có báo cáo coverage line/branch/function.
- Các ca phân quyền âm, bán vượt tồn, hủy hóa đơn, đổi điểm và backup/restore cần chạy độc lập và lưu log.
- Chưa có benchmark tải/đồng thời chuẩn hóa.
- Migration schema chưa được quản lý theo phiên bản.
- Backup module hiện có danh sách bảng chưa khớp hoàn toàn schema hiện tại; cần sửa trước khi xem backup/restore là đã được xác minh.

**Minh chứng:** [README](README.md), [package.json](src/package.json), [TEST_CASES](report/TEST_CASES.md), [TEST_RESULTS](report/TEST_RESULTS.md), [coverage & improvements](report/TEST_COVERAGE_AND_IMPROVEMENTS.md), [CI/PR](https://github.com/fossbk-spec/ktpmud-project/pull/99).

---

## Câu 5. Đánh giá kết quả project (10 điểm)

Nhóm đánh giá kết quả theo ba nhóm chỉ số: chức năng, chất lượng kỹ thuật và tác động đến người dùng. Do Project Charter chưa đặt ngưỡng số cụ thể cho latency, tải đồng thời hoặc coverage, nhóm không tự tạo mục tiêu định lượng sau khi đã có kết quả.

| Nhóm | Mục tiêu ban đầu | Chỉ số / cách đo | Kết quả hiện có | Kết luận |
|---|---|---|---|---|
| Chức năng | Hoàn thành các nghiệp vụ MVP: sách, nhập kho, bán hàng, khách hàng/thành viên, nhân viên/ca làm và thống kê | Đối chiếu SRS/RTM, test case và demo theo từng luồng | Có các phân hệ và test case tương ứng; runtime test có luồng đăng nhập, nhân viên, khách hàng, sách, nhập kho, bán hàng và điểm | MVP có thể trình diễn các nghiệp vụ chính; cần chạy lại test trên SHA cuối và hoàn tất các test âm |
| Chất lượng kỹ thuật – kiểm thử | Có test tự động và build frontend | Node.js Test Runner + Vite build | CI lịch sử #71 ghi nhận 2 runtime tests passed và build thành công trên commit cũ | Chứng minh được một phiên bản trước từng chạy; chưa xác nhận commit cuối |
| Chất lượng kỹ thuật – coverage | Theo dõi độ bao phủ kiểm thử | Line/branch/function coverage | Chưa đo; chưa có c8/nyc hoặc báo cáo coverage | Chưa đủ dữ liệu để kết luận mức bao phủ |
| Hiệu năng | Ứng dụng phản hồi đủ tốt cho quy mô demo/MVP | Benchmark latency, p50/p95, tải đồng thời | Chưa có benchmark chuẩn hóa | Không đưa ra kết luận định lượng về khả năng chịu tải |
| Người dùng – dễ sử dụng | Giao diện dễ hiểu, thao tác được nghiệp vụ | Khảo sát Likert 1–5, 13 phản hồi | 4,23/5 | Phản hồi trong mẫu khảo sát tương đối tích cực |
| Người dùng – tốc độ | Thao tác và tải trang đủ nhanh | Khảo sát Likert 1–5, 13 phản hồi | 3,62/5 | Là tiêu chí thấp nhất, cần ưu tiên đo và tối ưu |
| Người dùng – đánh giá chung/giao diện | Sản phẩm dễ nhìn và đáp ứng nhu cầu demo | Khảo sát Likert 1–5, 13 phản hồi | Đánh giá chung 4,31/5; giao diện 4,31/5 | Tích cực trong mẫu nhỏ, không đại diện toàn bộ người dùng |

### So sánh với mục tiêu

- Về chức năng, nhóm đã xây dựng được các phân hệ cốt lõi được xác định trong MVP; các luồng chính có thể trình diễn trên demo.
- Về kỹ thuật, có mã kiểm thử tích hợp và bằng chứng CI lịch sử; thiếu log trên commit cuối, coverage và benchmark nên chưa thể kết luận hệ thống đã được kiểm định toàn diện.
- Về tác động người dùng, 4 tiêu chí khảo sát đều có trung bình trên 3,6/5; tốc độ là vấn đề nổi bật nhất cần cải thiện.

**Minh chứng:** [Project Charter](report/PROJECT_CHARTER.md), [RTM](report/RTM.md), [Test Results](report/TEST_RESULTS.md), [Kết quả khảo sát](report/KET_QUA_KHAO_SAT.md), [README](README.md), [Coverage & Improvements](report/TEST_COVERAGE_AND_IMPROVEMENTS.md).

---

## Câu 6. Khảo sát và phản hồi người dùng (10 điểm)

### 1. Đối tượng, số lượng và phương pháp

- **Số phản hồi:** 13.
- **Công cụ:** biểu mẫu trực tuyến [Google Forms](https://forms.gle/KiB4yzAJjXHqcG2j8).
- **Dạng dữ liệu định lượng:** các biểu đồ đánh giá sử dụng thang 1–5.
- **Nội dung được đánh giá:** mức độ dễ sử dụng, tốc độ tải trang/xử lý thao tác, đánh giá tổng quát và giao diện/bố cục.
- **Cách tuyển chọn:** báo cáo hiện lưu số lượng phản hồi và biểu đồ tổng hợp, nhưng chưa mô tả đầy đủ tiêu chí chọn người tham gia, kênh mời và đặc điểm nhân khẩu học. Vì vậy nhóm không gọi đây là mẫu ngẫu nhiên hoặc mẫu đại diện.
- **Nhiệm vụ dùng thử:** hồ sơ hiện chưa lưu nhật ký xác nhận từng người đã thực hiện cùng một bộ nhiệm vụ trước khi trả lời. Nhóm dùng video/hướng dẫn và demo sản phẩm để minh họa các luồng nghiệp vụ; không khẳng định có usability test theo protocol chuẩn nếu không có phiếu ghi nhận tương ứng.
- **Bảo vệ dữ liệu:** chỉ công khai số liệu tổng hợp; không đưa tên, email, số điện thoại hoặc câu trả lời có thể nhận diện cá nhân lên GitHub. Không thu thập dữ liệu sức khỏe (PHI) trong nghiệp vụ nhà sách.

### 2. Kết quả định lượng

| Tiêu chí | Phân bố điểm 1, 2, 3, 4, 5 | Trung bình |
|---|---|---:|
| Dễ sử dụng và thao tác chức năng | 0, 0, 1, 8, 4 | 4,23/5 |
| Tốc độ tải trang và xử lý thao tác | 1, 1, 3, 5, 3 | 3,62/5 |
| Đánh giá tổng quát sản phẩm | 0, 1, 0, 6, 6 | 4,31/5 |
| Giao diện dễ nhìn, bố cục hợp lý | 0, 0, 0, 9, 4 | 4,31/5 |

Mẫu 13 người là nhỏ. Các điểm trung bình chỉ mô tả nhóm phản hồi đã thu thập, không được suy rộng thành đánh giá của toàn bộ khách hàng hoặc thị trường.

### 3. Phản hồi tích cực và vấn đề chính

- **Tích cực:** điểm giao diện/bố cục và đánh giá tổng quát đạt 4,31/5; mức dễ sử dụng đạt 4,23/5. Báo cáo trải nghiệm cũng ghi nhận hệ thống có các nghiệp vụ quản lý sách, nhập hàng, bán hàng, khách hàng/thành viên, tích điểm, thống kê, chấm công và quản lý kệ.
- **Vấn đề:** tốc độ đạt 3,62/5, thấp nhất trong bốn tiêu chí. Báo cáo phản hồi trực tiếp cũng nêu thao tác nhập thông tin còn thủ công và cần cải thiện tìm kiếm vị trí sách.

### 4. Ba cải tiến được ưu tiên

1. **P1 – Tối ưu tốc độ:** đo thời gian tải và xử lý trên một bộ dữ liệu/kịch bản cố định; xác định màn hình hoặc API chậm trước khi tối ưu; so sánh p50/p95 sau cải tiến.
2. **P1 – Giảm thao tác thủ công:** nghiên cứu tích hợp máy quét mã vạch và máy in hóa đơn; đây là đề xuất/backlog, chưa khẳng định đã triển khai.
3. **P1 – Cải thiện tra cứu vị trí sách:** hoàn thiện tìm kiếm theo mã sách, khu vực, dãy/kệ và thể loại; kiểm tra dữ liệu tồn sau khi chuyển vị trí.

Bổ sung song song: kiểm thử lại nghiệp vụ nhập/bán, phân quyền và đổi điểm để nâng độ tin cậy của dữ liệu.

**Minh chứng:** [Kết quả khảo sát đã tổng hợp](report/KET_QUA_KHAO_SAT.md), [Google Form](https://forms.gle/KiB4yzAJjXHqcG2j8), [Backlog](report/BACKLOG.md), [README](README.md), [video demo](https://drive.google.com/file/d/1UVahj_k3X556_hbujgJtjcTJxQke5k4p/view?usp=sharing).

**Khoảng trống cần nêu trung thực:** chưa có tài liệu chứng minh đầy đủ cách tuyển chọn, danh sách nhiệm vụ từng người thực hiện và bằng chứng đồng ý tham gia riêng. Nếu nhóm còn dữ liệu gốc, cần ẩn danh và bổ sung; không được tự dựng dữ liệu hoặc thông tin người trả lời.

---

## Câu 7. Thiết kế cơ sở dữ liệu và ERD (10 điểm)

### 1. Các thực thể chính và vai trò

| Nhóm | Thực thể | Vai trò |
|---|---|---|
| Tài khoản/xác thực | USERS, SESSIONS | Lưu tài khoản, vai trò, trạng thái và phiên |
| Danh mục sách | CATEGORIES, PRODUCTS | Phân loại và lưu thông tin sách |
| Kho | LOCATIONS, STOCK, MOVEMENTS | Vị trí, số lượng tồn và lịch sử biến động |
| Nhà cung cấp/chứng từ | SUPPLIERS, VOUCHERS | Nhà cung cấp và phiếu nhập/xuất/điều chỉnh |
| Bán hàng | ORDERS, CARTS | Đơn hàng và giỏ hàng |
| Vận hành | WORK_SHIFTS, CUSTOMER_POINTS, AUDIT, SETTINGS, BOMS | Ca làm, điểm thành viên, nhật ký, cấu hình và danh sách lưu |

### 2. Khóa chính, khóa ngoại và cardinality

- **USERS – SESSIONS:** một người dùng có thể có nhiều phiên; `sessions.user_id` tham chiếu `users.id`; xóa người dùng thì phiên bị xóa theo `ON DELETE CASCADE`.
- **CATEGORIES – PRODUCTS:** một thể loại có nhiều sách; `products.category_id` tham chiếu `categories.id`.
- **PRODUCTS – STOCK:** một sách có nhiều bản ghi tồn theo vị trí; `stock.product_id` tham chiếu `products.id`.
- **LOCATIONS – STOCK:** một vị trí chứa tồn của nhiều sách; `stock.location_id` tham chiếu `locations.id`.
- **STOCK:** khóa chính ghép `(product_id, location_id)`, đảm bảo mỗi cặp sách–vị trí chỉ có một dòng tồn; `quantity >= 0`.
- **USERS – ORDERS:** một tài khoản có thể có nhiều đơn; `orders.user_id` tham chiếu `users.id`, cho phép NULL khi xóa tài khoản để giữ đơn lịch sử.
- **ORDERS – VOUCHERS:** một đơn có thể được liên kết với chứng từ bán; `vouchers.order_id` tham chiếu `orders.id`; có partial unique index giới hạn tối đa một voucher loại sale cho một order.
- **VOUCHERS – MOVEMENTS:** một chứng từ có thể tạo nhiều dòng biến động kho; `movements.voucher_id` tham chiếu `vouchers.id`.
- **USERS – WORK_SHIFTS:** một nhân viên có nhiều ca; `work_shifts.employee_id` tham chiếu `users.id`; unique(employee_id, work_date, shift) tránh phân trùng cùng ca.
- **USERS – CUSTOMER_POINTS:** một khách có một bản ghi điểm; `customer_points.customer_id` vừa là PK vừa là FK đến USERS.

### 3. Quan hệ quan trọng được chọn: PRODUCTS – LOCATIONS qua STOCK

Đây là quan hệ nhiều–nhiều: một đầu sách có thể được đặt ở nhiều kệ/vị trí và một kệ có thể chứa nhiều đầu sách. Nhóm dùng STOCK làm bảng kết hợp, khóa ghép `(product_id, location_id)`.

Cách thiết kế này:
- Tránh lưu một cột vị trí duy nhất trong PRODUCTS, vì một sách có thể nằm ở nhiều vị trí.
- Tránh tạo nhiều dòng tồn trùng cho cùng một sách tại cùng một vị trí nhờ khóa ghép.
- Cho phép kiểm tra tồn theo từng vị trí hoặc tổng tồn theo sách.
- Kết hợp MOVEMENTS để lưu delta và balance, giúp truy vết lịch sử thay đổi thay vì chỉ ghi đè số lượng hiện tại.

### 4. Ràng buộc và lịch sử dữ liệu

- Unique: users.phone, users.email, categories.name, locations.name, products.sku.
- Check: products.price >= 0; stock.quantity >= 0; customer_points.points >= 0; settings.low_stock >= 0; role/status/type thuộc tập giá trị hợp lệ.
- Index: orders.status; movements.created_at; products.category_id; users.phone; work_shifts(employee_id, work_date).
- Lịch sử đơn: `orders.history` JSONB.
- Lịch sử kho: MOVEMENTS.
- Nhật ký thao tác: AUDIT với before_data/after_data JSONB.

Một số cấu trúc như lines, history, specs, permissions được lưu JSONB để linh hoạt. Trade-off là dễ mở rộng payload nhưng các phần tử bên trong JSONB không có đầy đủ FK/constraint như bảng quan hệ; backend phải validate kỹ.

### 5. Schema, migration và dữ liệu mẫu

- Schema bootstrap: [schema.sql](src/server/schema.sql).
- ERD: [ERD.md](report/ERD.md).
- Từ điển: [DATA_DICTIONARY.md](report/DATA_DICTIONARY.md).
- Seed: [seed.js](src/server/seed.js).
- Mã truy cập dữ liệu: thư mục [src/server](src/server).

Hiện repository dùng `schema.sql` với `CREATE TABLE IF NOT EXISTS` và seed dữ liệu tổng hợp; chưa có migration runner, migration versioning hoặc bảng schema_migrations. Script `migrate:data-local` là chuyển dữ liệu local, không phải quản lý phiên bản schema. Dữ liệu seed minh họa gồm danh mục, vị trí, nhà cung cấp và sách demo; không dùng dữ liệu khách hàng thật.

**Minh chứng:** [ERD](report/ERD.md), [Data Dictionary](report/DATA_DICTIONARY.md), [Database/Migration/Privacy](report/DATABASE_MIGRATIONS_AND_PRIVACY.md), [schema.sql](src/server/schema.sql), [seed.js](src/server/seed.js).

---

## Câu 8. Toàn vẹn, hiệu năng và bảo mật dữ liệu (7 điểm)

### 1. Luồng ghi dữ liệu được phân tích: bán hàng tại quầy (POS)

Luồng chính:
1. Frontend gửi `POST /api/action/pos.sale` kèm cookie phiên, header ứng dụng và payload các dòng sách.
2. Backend lấy người dùng hiện tại từ phiên và kiểm tra quyền `orders`.
3. Kiểm tra giỏ hàng có dòng hợp lệ, không vượt giới hạn; kiểm tra sách còn kinh doanh, số lượng là số nguyên dương và không trùng sách.
4. Backend tính tồn thực tế và lượng đã đặt; từ chối nếu tồn khả dụng không đủ.
5. Tạo bản ghi ORDERS; cập nhật STOCK theo vị trí; ghi MOVEMENTS.
6. Nếu có khách thành viên hợp lệ, cập nhật CUSTOMER_POINTS; ghi AUDIT.
7. Route gọi command bên trong `db.transaction`, do đó lỗi phát sinh trong transaction sẽ làm rollback các thay đổi thuộc transaction.

### 2. Validation và toàn vẹn

- Hàm `integer()` giới hạn số lượng là số nguyên hợp lệ; `product()` kiểm tra sách tồn tại và còn hoạt động; `validLines()` kiểm tra cấu trúc dòng hàng.
- Schema có CHECK cho giá không âm, số lượng tồn không âm, điểm không âm và các trường trạng thái/role.
- UNIQUE và FK ngăn một số dữ liệu trùng hoặc tham chiếu không tồn tại.
- STOCK có khóa ghép để không trùng sách–vị trí.
- Ghi MOVEMENTS và AUDIT để có thể kiểm tra biến động kho và thao tác.

### 3. Transaction và truy cập đồng thời

Route `POST /api/action/:action` thực thi `command()` bên trong `db.transaction()`. Trong POS, backend kiểm tra tồn trước rồi cập nhật số lượng và ghi movement.

**Rủi ro cần lưu ý:** đoạn đọc các vị trí tồn trong POS chưa thể hiện khóa `FOR UPDATE` tại câu SELECT tồn. CHECK quantity >= 0 là lớp bảo vệ cuối, nhưng để bảo đảm xử lý đồng thời chặt chẽ hơn cần khóa dòng tồn hoặc dùng câu UPDATE có điều kiện nguyên tử, kiểm tra số dòng cập nhật và bổ sung test hai giao dịch bán cùng lúc. Nhóm không khẳng định đã loại bỏ hoàn toàn race condition nếu chưa có test đồng thời.

### 4. Index và hiệu năng

Schema có index cho:
- `orders(status)`
- `movements(created_at)`
- `products(category_id)`
- `users(phone)`
- `work_shifts(employee_id, work_date)`

Các index này hỗ trợ tra cứu trạng thái đơn, lịch sử kho, lọc sản phẩm, tra cứu tài khoản và lịch nhân viên. Chưa có EXPLAIN/ANALYZE hoặc benchmark chuẩn hóa trong hồ sơ, nên chưa kết luận được mức cải thiện hiệu năng thực tế hay latency p50/p95.

### 5. Phân quyền và bảo mật

- Mật khẩu được băm bằng scrypt trong `security.js`; so sánh dùng timingSafeEqual.
- Token phiên ngẫu nhiên; database lưu digest SHA-256; cookie HttpOnly, SameSite=Strict và Secure phụ thuộc cấu hình HTTPS.
- `safeUser()` loại bỏ trường password trước khi trả dữ liệu người dùng.
- Hàm `owner()`, `permit()`, `requireUser()` kiểm tra quyền ở backend.
- Đăng ký nhân viên tạo tài khoản active=false; chỉ được đăng nhập sau khi quản lý duyệt.

**Rủi ro còn lại:** seed có mật khẩu mặc định dự phòng và ghi thông tin đăng nhập ra console/tệp first-login theo tài liệu rà soát. Cần loại bỏ cách cấp mật khẩu này trước khi triển khai công khai; bí mật phải cấu hình qua secret/environment và không ghi vào log.

### 6. Backup/restore

Có script `backup` và `restore`, cùng module `server/backup.js`. Tuy nhiên danh sách bảng trong backup hiện chưa khớp schema: có các tên bảng cũ như customers, memberships, order_items, employees, attendances, salaries; đồng thời thiếu một số bảng hiện tại như sessions, carts, boms, work_shifts, customer_points. Hàm export đang bắt lỗi bảng không tồn tại và trả mảng rỗng. Vì vậy, **không thể khẳng định backup hiện tại sao lưu đầy đủ database**. Cần đồng bộ danh sách bảng theo schema và kiểm thử restore end-to-end trên DB thử nghiệm trước khi dùng cho dữ liệu thật.

**Minh chứng:** [schema.sql](src/server/schema.sql), [service.js](src/server/service.js), [security.js](src/server/security.js), [app.js](src/server/app.js), [backup.js](src/server/backup.js), [ADR](report/ADR.md), [Test Cases](report/TEST_CASES.md), [Database/Migration/Privacy](report/DATABASE_MIGRATIONS_AND_PRIVACY.md).

---

## Câu 9. Thiết kế API (8 điểm)

API dùng HTTP/JSON; frontend và backend giao tiếp qua các endpoint `/api`. Request thay đổi dữ liệu cần `Content-Type: application/json` và header `x-app-request: nhom31`; endpoint cần đăng nhập sử dụng cookie `session`.

### Endpoint 1 – Đăng nhập

- **URI/phương thức:** `POST /api/login`.
- **Mục đích:** xác thực bằng số điện thoại và mật khẩu.
- **Request mẫu:**

```http
POST /api/login
Content-Type: application/json
x-app-request: nhom31

{
  "phone": "09XXXXXXXX",
  "password": "<password-demo>"
}
```

- **Response thành công:** HTTP 200, JSON chứa `user` đã loại bỏ trường password; server gửi cookie session HttpOnly.
- **Lỗi:** 401 nếu tài khoản không tồn tại hoặc mật khẩu sai; 403 nếu tài khoản chờ duyệt/đã khóa; 429 nếu vượt rate limit.
- **Bảo mật:** mật khẩu không được trả về; session token không được lưu dạng rõ trong DB mà lưu digest.

### Endpoint 2 – Lấy trạng thái ứng dụng

- **URI/phương thức:** `GET /api/state`.
- **Mục đích:** lấy dữ liệu ứng dụng theo phiên và vai trò hiện tại.
- **Request:** gửi cookie session nếu đã đăng nhập; không có request body.
- **Response:** JSON có user và dữ liệu được phép xem; ví dụ customer nhận cart/boms/orders của chính mình; owner/employee nhận các tập dữ liệu theo quyền.
- **Lỗi:** nếu không có phiên thì dữ liệu được trả theo luồng guest; quyền xem các tập dữ liệu được giới hạn ở service.
- **Bảo mật:** `state()` lọc dữ liệu theo role và permission, không dựa riêng vào ẩn/hiện giao diện.

### Endpoint 3 – Bán hàng tại quầy

- **URI/phương thức:** `POST /api/action/pos.sale` (endpoint dispatch `POST /api/action/{action}`, với action là `pos.sale`).
- **Mục đích:** tạo giao dịch POS, giảm tồn và tính điểm cho khách thành viên nếu hợp lệ.
- **Request mẫu:**

```http
POST /api/action/pos.sale
Content-Type: application/json
x-app-request: nhom31
Cookie: session=<session-cookie>

{
  "buyer_name": "Khách Demo",
  "buyer_phone": "09XXXXXXXX",
  "lines": [
    { "product_id": 1, "quantity": 2 }
  ]
}
```

- **Response thành công:** HTTP 200, object gồm `id`, `total`, `earned`, `message`.
- **Validation:** giỏ hàng phải có từ 1 đến 50 dòng; sách còn kinh doanh; số lượng hợp lệ; không trùng product; tồn khả dụng đủ; khách tích điểm phải hợp lệ.
- **Lỗi:** 400 với payload/validation không hợp lệ; 401 nếu chưa đăng nhập; 403 nếu không có quyền; 409 nếu sách không đủ tồn hoặc khách không hợp lệ theo nghiệp vụ.
- **Idempotency:** schema ORDERS có `request_key`, `request_hash` và unique(user_id, request_key) cho luồng đơn hàng; tuy nhiên POS hiện tự sinh request key phía server, chưa nhận idempotency key ổn định từ client. Vì vậy không khẳng định client retry POS luôn được chống tạo đơn trùng.

### Endpoint 4 – Nhập kho

- **URI/phương thức:** `POST /api/action/stock.receive`.
- **Mục đích:** tăng tồn tại vị trí kho và ghi movement/audit.
- **Request:** `product_id`, `quantity`; cần cookie phiên và quyền owner.
- **Response:** HTTP 200 với thông báo số lượng nhập và tồn hiện tại.
- **Validation/quyền:** sách phải tồn tại/còn kinh doanh; số lượng là số nguyên dương; action chỉ dành cho owner.

### Mã lỗi và hợp đồng

OpenAPI mô tả health, register, login, logout, state, shifts và action dispatcher. API_EXAMPLES bổ sung ví dụ payload và bảng lỗi HTTP. Các lỗi chính gồm 400 (validation/JSON/tham chiếu), 401 (chưa đăng nhập hoặc thông tin xác thực sai), 403 (không đủ quyền), 404 (API không tồn tại), 409 (trùng dữ liệu hoặc xung đột nghiệp vụ), 413 (body quá lớn), 429 (rate limit), 500 (lỗi hệ thống).

**Trade-off và hạn chế:** endpoint nghiệp vụ dùng một dispatcher `/api/action/{action}` thay vì URI riêng cho từng resource. Cách này thuận tiện cho kiến trúc command hiện tại nhưng OpenAPI chưa định nghĩa schema request/response riêng cho từng action; cần tách schema cho POS, nhập kho, khách hàng và quản lý nhân viên. API hiện chưa thể hiện pagination/versioning thống nhất cho mọi endpoint; không tuyên bố có nếu chưa triển khai.

**Minh chứng:** [OPENAPI.yaml](report/OPENAPI.yaml), [API Examples](report/API_EXAMPLES.md), [API Diagram](report/API_DIAGRAM.md), [app.js](src/server/app.js), [service.js](src/server/service.js), [security.js](src/server/security.js), [runtime test](src/tests/runtime.test.js).

---

## Câu 10. Phản biện tổng thể và kế hoạch sau Tuần 15 (10 điểm)

### 1. Tự đánh giá mức độ hoàn thành

PinkBook Manager đã hình thành ứng dụng web có frontend, backend và database; có các phân hệ cốt lõi của cửa hàng sách gồm sách, kho/nhập hàng, bán hàng, khách hàng/thành viên, nhân viên, ca làm/chấm công và thống kê. Nhóm đã chuẩn bị bộ hồ sơ SDLC gồm Project Charter, Backlog, SRS, RTM, C4/UML, ADR, ERD, Data Dictionary, OpenAPI, Test Cases, Test Results, kết quả khảo sát và AI_USAGE.

Nhóm đánh giá sản phẩm **đạt mức MVP phục vụ demo và đánh giá học phần**, nhưng **chưa đủ bằng chứng để kết luận sẵn sàng vận hành thương mại**. Các lý do chính: test chưa được chạy lại và lưu log trên commit cuối, coverage chưa đo, migration versioning chưa có, backup chưa khớp schema và chưa có benchmark tải.

### 2. Ba điểm mạnh

1. **Bao phủ nghiệp vụ cốt lõi:** kết nối các luồng sách, nhập kho, bán hàng, tồn kho, khách hàng/thành viên và nhân viên trong một ứng dụng.
2. **Có phân lớp kỹ thuật:** frontend React/Vite, backend Express và database adapter PGlite/PostgreSQL; có module security và kiểm tra quyền ở backend.
3. **Có hồ sơ truy vết:** SRS, Backlog, RTM, ADR, ERD, Data Dictionary, OpenAPI và test cases giúp giải thích quyết định và hỗ trợ bảo trì.

### 3. Ba hạn chế/rủi ro lớn

1. **Bằng chứng kiểm thử chưa khép kín:** chưa có log `npm test` gắn SHA cuối; coverage chưa đo; một số test âm và test backup/restore còn cần thực hiện.
2. **Rủi ro dữ liệu/vận hành:** migration chưa có versioning; danh sách bảng trong backup không đồng bộ schema; xử lý bán hàng đồng thời cần test và khóa dữ liệu chặt hơn.
3. **Hợp đồng API và hiệu năng:** endpoint dispatcher có schema tổng quát; chưa có benchmark p50/p95 hoặc tải đồng thời; khảo sát người dùng chỉ có 13 phản hồi.

### 4. Nợ kỹ thuật

- Bổ sung migration runner và schema version table; kiểm thử nâng cấp từ phiên bản trước.
- Đồng bộ backup TABLES với schema hiện tại, thêm các bảng bị thiếu, bỏ tên bảng cũ và chạy restore thử nghiệm.
- Thêm test phân quyền âm cho từng action; test bán vượt tồn, hai giao dịch đồng thời, gửi lặp, hủy hóa đơn và đổi điểm.
- Tích hợp công cụ coverage; công bố phần trăm chỉ sau khi chạy thực tế.
- Tách schema OpenAPI theo từng action, chuẩn hóa response và mã lỗi.
- Loại bỏ mật khẩu mặc định và không ghi thông tin đăng nhập ra console/tệp first-login.
- Bổ sung benchmark, logging và giám sát lỗi.

### 5. Mức độ sẵn sàng triển khai

- **Demo học phần:** có thể dùng bản demo trực tuyến và video hướng dẫn trong phạm vi môi trường hiện tại.
- **Vận hành cửa hàng thật:** chưa khuyến nghị trước khi xử lý P0 về mật khẩu mặc định, backup/restore, kiểm thử phân quyền, kiểm thử giao dịch đồng thời và xác minh test trên commit phát hành.
- **Mở rộng nhiều chi nhánh:** chưa nằm trong MVP và chưa có bằng chứng đồng bộ dữ liệu hoặc benchmark tải.

### 6. Roadmap sau Tuần 15

| Ưu tiên | Công việc | Kết quả cần đạt / bằng chứng |
|---|---|---|
| P0 | Chạy `npm ci`, `npm test` trên SHA phát hành; bổ sung test âm phân quyền, tồn kho và POS | TEST_RESULTS có SHA, Node, OS, ngày chạy, log và trạng thái |
| P0 | Sửa backup/restore khớp schema; thử restore sang DB trống | Báo cáo backup/restore, đối chiếu số bản ghi |
| P0 | Loại bỏ mật khẩu mặc định và log credential; rà soát secret/PII | Review bảo mật và checklist không có secret |
| P1 | Bổ sung migration versioning và kiểm thử upgrade | Migration scripts có thứ tự và kết quả upgrade |
| P1 | Đo coverage và tăng test nhánh lỗi | Coverage report gắn commit |
| P1 | Chuẩn hóa OpenAPI theo action; bổ sung validation và response schema | OpenAPI validate và test API |
| P1 | Benchmark các màn hình/API chậm; kiểm tra giao dịch đồng thời | Báo cáo p50/p95 và kết quả stress/concurrency test |
| P2 | Cải thiện tra cứu vị trí, giảm thao tác thủ công | Demo tính năng và phản hồi dùng thử mới |
| P2 | Nghiên cứu máy quét mã vạch, máy in hóa đơn, đa chi nhánh và thanh toán trực tuyến | Tài liệu phân tích khả thi; chỉ triển khai sau khi MVP ổn định |

### 7. Đóng góp và bài học cá nhân

| Thành viên | Đóng góp chính theo phân công | Bài học cá nhân |
|---|---|---|
| 173820_n33_tv1 | Khảo sát và phân tích nghiệp vụ; xác định yêu cầu/luồng; thiết kế sản phẩm và giao diện; phát triển frontend; phối hợp slide và báo cáo | Cần chuyển mọi yêu cầu thành acceptance criteria và test case ngay từ đầu; thiết kế giao diện phải được kiểm tra cùng dữ liệu và nghiệp vụ thực tế |
| 173820_n33_tv2 | Phát triển backend/API; kiểm thử các luồng nghiệp vụ; phối hợp tích hợp và hoàn thiện tài liệu | Cần kiểm tra cả trường hợp thành công, lỗi và truy cập đồng thời; transaction, phân quyền và backup phải có test thực tế chứ không chỉ mô tả trong tài liệu |

Hai thành viên cùng tham gia thống nhất yêu cầu, tích hợp, rà soát và bàn giao. Bảng phân công thể hiện vai trò chính, không tự quy đổi thành tỷ lệ phần trăm đóng góp. Để đáp ứng đầy đủ yêu cầu contribution report, nhóm cần gắn từng thành viên với các commit/PR cụ thể do chính thành viên thực hiện; nếu lịch sử hiện tại dùng chung một tài khoản commit thì chưa đủ căn cứ phân tách tác giả theo từng người.

**Minh chứng:** [PHAN_CONG.md](PHAN_CONG.md), [Backlog](report/BACKLOG.md), [ADR](report/ADR.md), [Test Cases](report/TEST_CASES.md), [Test Results](report/TEST_RESULTS.md), [Coverage & Improvements](report/TEST_COVERAGE_AND_IMPROVEMENTS.md), [lịch sử commit](https://github.com/daohailinh10-code/ktpmud-project/commits/submit/quan_ly_cua_hang_sach_173820_n33), [PR #99](https://github.com/fossbk-spec/ktpmud-project/pull/99).

---

## Xác nhận và checklist trước khi nộp PDF

- [ ] Điền họ tên/MSSV của thành viên ở trang thông tin đầu PDF trên MS Teams; không đưa các thông tin này vào GitHub công khai.
- [ ] Ghi đúng link PR và SHA commit cuối cùng dùng để chấm.
- [ ] Chạy `npm ci` và `npm test` trên đúng SHA; cập nhật TEST_RESULTS bằng log thực tế.
- [ ] Kiểm tra CI của PR và quyền truy cập các link minh chứng.
- [ ] Đảm bảo PDF Teams và commit GitHub mô tả cùng một phiên bản.
- [ ] Đính kèm dữ liệu khảo sát đã ẩn danh và slide/video demo theo yêu cầu.
- [ ] Kiểm tra README có bảng “Đã làm/Chưa làm”; không để credential, .env, secret hoặc PII trong repository.
- [ ] Đối chiếu phân công và link commit của từng thành viên; không tự nhận phần việc nếu không có bằng chứng.
