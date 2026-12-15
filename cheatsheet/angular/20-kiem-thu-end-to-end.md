# 20. Kiểm thử End-to-End

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#402** (`Mid-level`) — Cypress là gì?
- **#403** (`Mid-level`) — Tại sao Protractor không còn được bảo trì từ 2021?
- **#404** (`Mid-level`) — Sự khác biệt chính giữa Cypress và Playwright là gì?
- **#405** (`Mid-level`) — Vai trò của selector trong kiểm thử E2E là gì?
- **#406** (`Mid-level`) — Thuộc tính HTML nào nên ưu tiên cho selector kiểm thử trong Angular?
- **#407** (`Mid-level`) — async/await có nghĩa là gì trong bối cảnh kiểm thử Cypress?
- **#408** (`Mid-level`) — Sự khác biệt giữa cy.get() và cy.find() trong Cypress là gì?
- **#409** (`Mid-level`) — Khi nào nên sử dụng cy.intercept() để chặn các yêu cầu mạng?
- **#410** (`Mid-level`) — Vai trò của pattern Page Object trong kiểm thử E2E là gì?
- **#411** (`Mid-level`) — Tại sao nên tránh cy.wait() với thời gian cố định trong Cypress?
- **#412** (`Mid-level`) — Cách xử lý timeout trong kiểm thử Cypress cho ứng dụng Angular?
- **#413** (`Mid-level`) — Cách tiếp cận nào nên áp dụng để kiểm thử form reactive Angular với Cypress?
- **#414** (`Mid-level`) — Cách kiểm thử điều hướng và route trong Angular với Cypress?
- **#415** (`Mid-level`) — Lợi ích của việc duy trì file fixtures trong kiểm thử Cypress là gì?
- **#416** (`Mid-level`) — Cách tạo và tái sử dụng các lệnh tùy chỉnh trong Cypress?
- **#417** (`Mid-level`) — Chiến lược nào nên áp dụng để kiểm thử trong CI/CD với Cypress trong Angular?
- **#418** (`Mid-level`) — Cách debug và hiểu các selector thất bại trong Cypress?
- **#419** (`Mid-level`) — Cách tiếp cận nào nên dùng để kiểm thử các component động được tạo bởi *ngIf hoặc *ngFor trong Cypress?

---

## Câu hỏi & Câu trả lời nhanh

### #402. Cypress là gì?
**Mức độ:** `Mid-level`

Cypress là một framework kiểm thử E2E hiện đại dựa trên JavaScript chạy trực tiếp trong trình duyệt. Nó cung cấp API trực quan, tự động retry lệnh và debugging trực quan. Khác với Protractor (bị loại bỏ từ 2021), Cypress mang lại trải nghiệm developer vượt trội để kiểm thử các ứng dụng Angular hiện đại.

### #403. Tại sao Protractor không còn được bảo trì từ 2021?
**Mức độ:** `Mid-level`

Đội Angular đã ngừng bảo trì Protractor vào năm 2021 vì nó dựa trên Selenium WebDriver, một công nghệ ngày càng lỗi thời. Cypress và Playwright cung cấp kiến trúc hiện đại và hiệu năng cao hơn cho kiểm thử E2E. Khuyến nghị migration sang các công cụ này cho các dự án mới.

### #404. Sự khác biệt chính giữa Cypress và Playwright là gì?
**Mức độ:** `Mid-level`

Cypress chạy trong trình duyệt với kiến trúc đơn nhất, cung cấp tích hợp tối ưu nhưng chỉ hỗ trợ một trình duyệt mỗi phiên. Playwright sử dụng kiến trúc ngoài trình duyệt cho phép kiểm thử đa trình duyệt trong một phiên (Chrome, Firefox, Safari). Chọn Cypress cho Angular đơn trình duyệt hoặc Playwright cho kiểm thử đa trình duyệt phức tạp.

### #405. Vai trò của selector trong kiểm thử E2E là gì?
**Mức độ:** `Mid-level`

Selector là một biểu thức xác định các phần tử DOM cho các tương tác kiểm thử. Selector CSS, XPath và attribute data-testid là phổ biến. Sử dụng data-testid được khuyến nghị trong Angular để tránh phụ thuộc vào các class CSS hoặc cấu trúc HTML dễ thay đổi. Một selector tốt vẫn ổn định qua các lần refactoring.

### #406. Thuộc tính HTML nào nên ưu tiên cho selector kiểm thử trong Angular?
**Mức độ:** `Mid-level`

Thuộc tính data-testid được ưu tiên vì nó tách biệt logic kiểm thử khỏi style CSS và cấu trúc HTML. Sử dụng selector CSS trên class (.btn-primary) hoặc ID tạo ra phụ thuộc dễ vỡ với refactoring trực quan. data-testid vẫn ổn định qua các thay đổi thiết kế, cải thiện khả năng bảo trì kiểm thử E2E.

### #407. async/await có nghĩa là gì trong bối cảnh kiểm thử Cypress?
**Mức độ:** `Mid-level`

Cypress tự động xử lý các thao tác bất đồng bộ: mỗi lệnh (cy.get, cy.click) ngầm chờ hoàn thành hành động trước khi tiếp tục. Developers thường không cần async/await rõ ràng. Cypress tự động retry các lệnh thất bại đến khi timeout. Việc xử lý tự động này đơn giản hóa việc viết kiểm thử.

### #408. Sự khác biệt giữa cy.get() và cy.find() trong Cypress là gì?
**Mức độ:** `Mid-level`

cy.get() tìm kiếm toàn bộ DOM từ gốc. cy.find() tìm kiếm từ phần tử hiện tại, hữu ích cho chaining selector. Sử dụng cy.find() với selection cy.get() trước đó để điều hướng các phần tử lồng nhau. cy.get() phổ biến hơn cho selections ban đầu, cy.find() để tinh chỉnh.

### #409. Khi nào nên sử dụng cy.intercept() để chặn các yêu cầu mạng?
**Mức độ:** `Mid-level`

Sử dụng cy.intercept() để mock phản hồi API, xác thực gọi mạng hoặc mô phỏng lỗi. Tốt hơn cy.wait() chỉ chờ yêu cầu. cy.intercept() ghi lại các yêu cầu trước khi gửi, cho phép sửa đổi phản hồi hoặc xác minh header. Rất phù hợp để kiểm thử các trường hợp lỗi hoặc dữ liệu.

### #410. Vai trò của pattern Page Object trong kiểm thử E2E là gì?
**Mức độ:** `Mid-level`

Pattern Page Object đóng gói các selector và tương tác của một trang trong một class có thể tái sử dụng. Thay vì phân tán các selector khắp các kiểm thử, nhóm các phần tử và phương thức trong class PageObject. Điều này cải thiện khả năng bảo trì: thay đổi một selector một lần thay vì 50 lần. Ví dụ: class LoginPage với các phương thức fillUsername(), clickLogin().

### #411. Tại sao nên tránh cy.wait() với thời gian cố định trong Cypress?
**Mức độ:** `Mid-level`

cy.wait(5000) làm chậm kiểm thử một cách tùy ý mà không đảm bảo trạng thái thực tế. Ưu tiên cy.intercept() để chờ yêu cầu cụ thể hoặc cy.get() với retry tự động cho các phần tử. Kiểm thử trở nên không ổn định trên máy chậm hơn. Sử dụng cy.waitForAngular hoặc cy.get().should() để xác thực điều kiện thực tế thay vì độ trễ.

### #412. Cách xử lý timeout trong kiểm thử Cypress cho ứng dụng Angular?
**Mức độ:** `Mid-level`

Cấu hình timeout toàn cục trong cypress.config.ts hoặc cục bộ với cy.get().should(). Tăng timeout mặc định (4000ms) nếu animation Angular chậm. Sử dụng cy.intercept() để chờ yêu cầu thay vì cy.wait() cố định. Cải thiện kiểm thử thay vì tăng timeout một cách hệ thống.

### #413. Cách tiếp cận nào nên áp dụng để kiểm thử form reactive Angular với Cypress?
**Mức độ:** `Mid-level`

Sử dụng data-testid trên mỗi trường form và cy.intercept() để xác thực việc gửi. Kiểm thử validation bằng cách điền các trường với cy.get().type() và xác minh thông báo lỗi với cy.contains(). Cũng xác thực rằng form chính xác được gửi bằng cách bắt các yêu cầu POST. Tránh kiểm thử trực tiếp FormGroup trong E2E.

### #414. Cách kiểm thử điều hướng và route trong Angular với Cypress?
**Mức độ:** `Mid-level`

Sử dụng cy.visit() để điều hướng đến URL, sau đó xác minh component mong đợi hiển thị với cy.get().should(). Xác thực các tham số route với cy.url().should('include', '/expected-path'). Kiểm thử chuyển hướng và route guard (canActivate) bằng cách kiểm tra hành vi sau khi điều hướng.

### #415. Lợi ích của việc duy trì file fixtures trong kiểm thử Cypress là gì?
**Mức độ:** `Mid-level`

Fixtures JSON lưu trữ dữ liệu kiểm thử có thể tái sử dụng (người dùng, phản hồi API được mock). Tập trung hóa dữ liệu cải thiện khả năng bảo trì: sửa đổi một phản hồi API trong fixtures thay vì 20 kiểm thử. Sử dụng cy.fixture() để tải dữ liệu. Điều này làm cho các kiểm thử dễ đọc hơn và dễ thay đổi dữ liệu mà không cần refactor kiểm thử.

### #416. Cách tạo và tái sử dụng các lệnh tùy chỉnh trong Cypress?
**Mức độ:** `Mid-level`

Định nghĩa các lệnh tùy chỉnh trong support/commands.ts bằng Cypress.Commands.add(). Ví dụ: cy.loginAsAdmin() đóng gói điều hướng, nhập form và xác minh. Các lệnh giảm trùng lặp, cải thiện khả năng đọc và tập trung hóa logic có thể tái sử dụng. Sử dụng các lệnh trong tất cả kiểm thử yêu cầu xác thực.

### #417. Chiến lược nào nên áp dụng để kiểm thử trong CI/CD với Cypress trong Angular?
**Mức độ:** `Mid-level`

Cấu hình cypress run ở chế độ headless trong pipeline CI/CD. Sử dụng cypress run --record --parallel để tăng tốc với nhiều agent. Lưu trữ video và ảnh chụp màn hình lỗi để debug. Thêm các dịch vụ như Cypress Cloud hoặc tích hợp trong GitHub Actions. Xác thực kiểm thử cục bộ trước khi push. Quản lý timeout phù hợp với môi trường CI.

### #418. Cách debug và hiểu các selector thất bại trong Cypress?
**Mức độ:** `Mid-level`

Sử dụng Cypress Selector Playground để kiểm thử selector theo thời gian thực. Mở DevTools để kiểm tra DOM và điều chỉnh selector. Sử dụng cy.debug() hoặc cy.pause() để dừng thực thi và kiểm tra trạng thái. Video thực thi trong CI/CD giúp debug bất đồng bộ. Xác minh rằng cy.get() chờ tải DOM trước khi thất bại.

### #419. Cách tiếp cận nào nên dùng để kiểm thử các component động được tạo bởi *ngIf hoặc *ngFor trong Cypress?
**Mức độ:** `Mid-level`

Cypress tự động chờ render với cy.get(). Sử dụng cy.get() với data-testid để nhắm các phần tử được tạo bởi *ngFor. Xác minh điều kiện *ngIf với cy.get().should('exist') hoặc cy.get().should('not.exist'). Kiểm thử thay đổi runtime bằng cách cập nhật dữ liệu. Sử dụng cy.each() để duyệt các phần tử động.
