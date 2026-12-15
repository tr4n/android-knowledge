# 18. Testing trong Vue

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#340** (`Mid-level`) — Vitest là gì?
- **#341** (`Mid-level`) — Vai trò của Vue Test Utils là gì?
- **#342** (`Mid-level`) — Sự khác biệt chính giữa mount và shallowMount là gì?
- **#343** (`Mid-level`) — Làm thế nào để cấu hình Vitest trong một dự án Vue/Nuxt?
- **#344** (`Mid-level`) — Phương thức nào của wrapper cho phép tìm một phần tử bằng selector CSS của nó?
- **#345** (`Mid-level`) — Làm thế nào để xác minh rằng một component đã nhận một prop cụ thể?
- **#346** (`Mid-level`) — Phương thức nào cho phép kiểm thử rằng một component đã emit một sự kiện tùy chỉnh?
- **#347** (`Mid-level`) — Làm thế nào để mô phỏng một cú nhấp chuột của người dùng vào một nút trong bài kiểm thử?
- **#348** (`Mid-level`) — Làm thế nào để kiểm thử việc nhập văn bản trong một trường input?
- **#349** (`Mid-level`) — Tại sao sử dụng await nextTick trong các bài kiểm thử Vue?
- **#350** (`Mid-level`) — Làm thế nào để xử lý các thao tác bất đồng bộ trong các bài kiểm thử với flushPromises?
- **#351** (`Mid-level`) — Cách tiếp cận tốt nhất để mock một composable trong các bài kiểm thử là gì?
- **#352** (`Mid-level`) — Làm thế nào để mock một yêu cầu fetch API trong một component Vue?
- **#353** (`Mid-level`) — Phương thức nào cho phép truyền các props toàn cục cho tất cả các component trong các bài kiểm thử?
- **#354** (`Mid-level`) — Làm thế nào để kiểm thử một component sử dụng Composition API với setup?
- **#355** (`Mid-level`) — Làm thế nào để kiểm thử một store Pinia trong một component Vue?
- **#356** (`Mid-level`) — Snapshot test là gì và khi nào nên sử dụng nó?
- **#357** (`Mid-level`) — Vai trò của Playwright trong việc kiểm thử Vue là gì?
- **#358** (`Mid-level`) — Làm thế nào để cấu hình và diễn giải độ phủ mã với Vitest?
- **#359** (`Mid-level`) — Thực hành tốt nhất để tổ chức các bài kiểm thử trong một dự án Vue/Nuxt là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #340. Vitest là gì?
**Mức độ:** `Mid-level`

Vitest là một framework kiểm thử đơn vị hiện đại được thiết kế riêng cho các dự án Vite. Nó cung cấp khả năng tương thích native với các module ESM, hỗ trợ TypeScript tích hợp sẵn và thực thi cực nhanh nhờ tích hợp sâu với Vite. Vitest cung cấp một API tương thích với Jest, giúp dễ dàng di chuyển các dự án hiện có trong khi tận hưởng hiệu năng vượt trội.

### #341. Vai trò của Vue Test Utils là gì?
**Mức độ:** `Mid-level`

Vue Test Utils là thư viện kiểm thử chính thức cho Vue.js, cung cấp các tiện ích để mount và tương tác với các component Vue trong môi trường kiểm thử. Nó cung cấp các phương thức như mount và shallowMount để render component, cũng như các API để mô phỏng tương tác người dùng, kiểm tra props, bắt các sự kiện được emit và kiểm tra DOM đã render. Thư viện này rất cần thiết để kiểm thử các component Vue một cách độc lập.

### #342. Sự khác biệt chính giữa mount và shallowMount là gì?
**Mức độ:** `Mid-level`

mount render component đầy đủ cùng với tất cả các component con của nó một cách đệ quy, tạo ra một cây DOM hoàn chỉnh. shallowMount chỉ render component cấp cao nhất bằng cách tự động thay thế tất cả các component con bằng các stub rỗng. Sử dụng shallowMount cho các bài kiểm thử đơn vị nghiêm ngặt nơi sự cô lập là tối quan trọng và mount cho các bài kiểm thử tích hợp nơi cần xác minh các tương tác giữa component cha-con.

### #343. Làm thế nào để cấu hình Vitest trong một dự án Vue/Nuxt?
**Mức độ:** `Mid-level`

Cấu hình Vitest yêu cầu một file vitest.config.ts ở thư mục gốc của dự án để định nghĩa môi trường kiểm thử, các phép biến đổi file và các alias module. Đối với Vue, bạn cần chỉ định môi trường jsdom hoặc happy-dom để mô phỏng DOM, cấu hình plugin vue để biến đổi các file SFC và định nghĩa các alias đường dẫn khớp với cấu hình Vite hoặc Nuxt. Cấu hình này đảm bảo các component Vue được biên dịch và kiểm thử đúng cách trong một môi trường phù hợp.

### #344. Phương thức nào của wrapper cho phép tìm một phần tử bằng selector CSS của nó?
**Mức độ:** `Mid-level`

Phương thức find nhận một selector CSS và trả về một wrapper cho phần tử khớp đầu tiên được tìm thấy trong DOM đã render của component. Nó được dùng để định vị các phần tử theo class, ID, thuộc tính hoặc thẻ HTML. Nếu không tìm thấy phần tử nào, find trả về một wrapper rỗng thay vì ném ra lỗi, vì vậy bạn phải kiểm tra sự tồn tại bằng exists trước khi tương tác. Để tìm nhiều phần tử, hãy dùng findAll.

### #345. Làm thế nào để xác minh rằng một component đã nhận một prop cụ thể?
**Mức độ:** `Mid-level`

Phương thức props của wrapper trả về một đối tượng chứa tất cả các props được truyền vào component đã mount. Để xác minh một prop cụ thể, hãy truy cập thuộc tính tương ứng của đối tượng được trả về và sử dụng các assertion của Vitest như expect để so sánh giá trị. Cách tiếp cận này cho phép xác thực rằng các props được truyền đúng từ component cha đến component được kiểm thử và chúng chứa các giá trị mong đợi.

### #346. Phương thức nào cho phép kiểm thử rằng một component đã emit một sự kiện tùy chỉnh?
**Mức độ:** `Mid-level`

Phương thức emitted của wrapper trả về một đối tượng trong đó mỗi key tương ứng với tên của một sự kiện được emit và giá trị là một mảng chứa tất cả các đối số được truyền trong mỗi lần emit. Để xác minh rằng một sự kiện đã được emit, hãy kiểm tra rằng emitted chứa key của sự kiện và tùy chọn kiểm tra các đối số. Phương thức này rất cần thiết để kiểm thử giao tiếp từ con đến cha trong Vue.

### #347. Làm thế nào để mô phỏng một cú nhấp chuột của người dùng vào một nút trong bài kiểm thử?
**Mức độ:** `Mid-level`

Phương thức trigger của wrapper mô phỏng các sự kiện DOM gốc như click, input hoặc submit trên một phần tử. Để mô phỏng một cú nhấp, trước tiên hãy định vị phần tử bằng find rồi gọi trigger với tên sự kiện. Phương thức này trả về một promise phải được await để đảm bảo Vue đã hoàn tất cập nhật DOM phản ứng trước khi thực hiện các assertion. Trigger cũng có thể nhận một đối tượng tùy chọn để truyền dữ liệu bổ sung như các phím bổ trợ.

### #348. Làm thế nào để kiểm thử việc nhập văn bản trong một trường input?
**Mức độ:** `Mid-level`

Để kiểm thử việc nhập vào một trường input, hãy định vị phần tử bằng find rồi sử dụng setValue để đặt giá trị cho trường. setValue là một phương thức bất đồng bộ mô phỏng việc nhập của người dùng, kích hoạt các sự kiện input và change thích hợp, đồng thời cập nhật binding v-model nếu có. Luôn await setValue để đảm bảo các cập nhật phản ứng được áp dụng trước khi kiểm tra trạng thái component hoặc các sự kiện được emit.

### #349. Tại sao sử dụng await nextTick trong các bài kiểm thử Vue?
**Mức độ:** `Mid-level`

nextTick là cần thiết để chờ Vue hoàn tất xử lý tất cả các cập nhật phản ứng đang chờ và cập nhật virtual DOM. Sau khi sửa đổi dữ liệu phản ứng hoặc kích hoạt sự kiện, các thay đổi không được phản ánh ngay lập tức trong DOM đã render. Await nextTick đảm bảo tất cả các cập nhật bất đồng bộ từ hệ thống phản ứng được hoàn thành trước khi thực thi các assertion. Điều này rất quan trọng để tránh các kết quả âm tính giả trong kiểm thử.

### #350. Làm thế nào để xử lý các thao tác bất đồng bộ trong các bài kiểm thử với flushPromises?
**Mức độ:** `Mid-level`

flushPromises là một hàm tiện ích giải quyết tất cả các promise đang chờ trong hàng đợi microtask của JavaScript. Nó đặc biệt hữu ích sau khi kích hoạt các yêu cầu API hoặc các thao tác bất đồng bộ trong một component. Await flushPromises đảm bảo tất cả các promise đã được giải quyết được xử lý và các callback của chúng được thực thi, cho phép các assertion xác minh trạng thái cuối cùng của component sau khi tải dữ liệu bất đồng bộ.

### #351. Cách tiếp cận tốt nhất để mock một composable trong các bài kiểm thử là gì?
**Mức độ:** `Mid-level`

Để mock một composable, hãy sử dụng vi.mock với đường dẫn đến module chứa composable và trả về một hàm factory cung cấp các giá trị mock. Hàm được mock phải tái tạo chữ ký trả về của composable gốc với các giá trị được kiểm soát. Cách tiếp cận này cho phép kiểm thử component một cách độc lập mà không phụ thuộc vào triển khai composable thực sự, đặc biệt hữu ích cho các composable thực hiện cuộc gọi mạng hoặc truy cập các API bên ngoài.

### #352. Làm thế nào để mock một yêu cầu fetch API trong một component Vue?
**Mức độ:** `Mid-level`

Để mock fetch, hãy sử dụng vi.stubGlobal để thay thế hàm fetch toàn cục bằng một hàm mock trả về một promise đã được giải quyết với một đối tượng Response mô phỏng. Phản hồi được mock phải có một phương thức json trả về dữ liệu kiểm thử. Cách tiếp cận này cho phép kiểm thử hành vi của component đối với các phản hồi API khác nhau mà không cần thực hiện các yêu cầu mạng thực sự, giúp các bài kiểm thử nhanh, đáng tin cậy và mang tính xác định.

### #353. Phương thức nào cho phép truyền các props toàn cục cho tất cả các component trong các bài kiểm thử?
**Mức độ:** `Mid-level`

Hàm config.global của Vue Test Utils cho phép định nghĩa các cấu hình toàn cục áp dụng cho tất cả các component được mount trong các bài kiểm thử. Nó nhận các tùy chọn như mocks để mô phỏng các injectable toàn cục, plugins để đăng ký các plugin Vue, stubs để thay thế các component trên toàn cục và provide để tiêm các phụ thuộc. Sử dụng config.global.mocks để mock các thuộc tính instance toàn cục như router hoặc store, từ đó tránh lặp lại cấu hình trong mỗi bài kiểm thử.

### #354. Làm thế nào để kiểm thử một component sử dụng Composition API với setup?
**Mức độ:** `Mid-level`

Các component Composition API được kiểm thử giống hệt như các component Options API với mount hoặc shallowMount. Việc truy cập dữ liệu phản ứng được định nghĩa trong setup được thực hiện thông qua wrapper.vm, nhưng hãy cẩn thận vì các biến không được để lộ tường minh qua return thì không thể truy cập được. Để kiểm thử logic nội bộ, hãy ưu tiên các bài kiểm thử dựa trên hành vi quan sát được như DOM đã render, các sự kiện được emit hoặc các tác dụng phụ thay vì truy cập trực tiếp vào các ref nội bộ.

### #355. Làm thế nào để kiểm thử một store Pinia trong một component Vue?
**Mức độ:** `Mid-level`

Để kiểm thử một component sử dụng Pinia, hãy tạo một instance store kiểm thử với setActivePinia rồi hoặc truyền store thực thông qua global.plugins trong mount, hoặc mock các action và getter của store bằng vi.mock. Cách tiếp cận đầu tiên kiểm thử tích hợp thực sự trong khi cách thứ hai cô lập component. Đối với kiểm thử đơn vị nghiêm ngặt, hãy tạo một instance store được mock với createPinia và khởi tạo state với các giá trị được kiểm soát trước khi mount component.

### #356. Snapshot test là gì và khi nào nên sử dụng nó?
**Mức độ:** `Mid-level`

Một snapshot test bắt biểu diễn được tuần tự hóa của HTML đã render của một component và so sánh nó với các lần thực thi trong tương lai để phát hiện các thay đổi không mong muốn. Sử dụng toMatchSnapshot để tạo một snapshot ban đầu sẽ được lưu trong một file. Snapshot hữu ích để phát hiện các hồi quy trực quan vô tình trong các component UI ổn định, nhưng hãy cẩn thận đừng lạm dụng chúng vì chúng có thể trở nên dễ vỡ và tạo ra nhiều nhiễu trong các thay đổi giao diện hợp lệ.

### #357. Vai trò của Playwright trong việc kiểm thử Vue là gì?
**Mức độ:** `Mid-level`

Playwright là một framework kiểm thử E2E tự động hóa các trình duyệt thực để kiểm thử toàn bộ ứng dụng trong điều kiện gần với production. Khác với kiểm thử đơn vị bằng Vitest vốn kiểm thử các component độc lập, Playwright kiểm thử các hành trình người dùng hoàn chỉnh bằng cách tương tác với giao diện thông qua trình duyệt. Nó lý tưởng để xác thực các luồng quan trọng, kiểm thử tích hợp giữa các trang, xác minh khả năng tương thích đa trình duyệt và phát hiện các vấn đề mà kiểm thử đơn vị không thể nắm bắt.

### #358. Làm thế nào để cấu hình và diễn giải độ phủ mã với Vitest?
**Mức độ:** `Mid-level`

Độ phủ mã đo lường tỷ lệ phần trăm mã được thực thi bởi các bài kiểm thử. Trong Vitest, bật độ phủ bằng cách thêm coverage vào cấu hình test với một provider như c8 hoặc istanbul. Chạy các bài kiểm thử với tùy chọn coverage để tạo một báo cáo hiển thị các dòng, nhánh, hàm và câu lệnh được phủ. Độ phủ cao không đảm bảo chất lượng nhưng xác định mã chưa được kiểm thử. Hãy nhắm tới 80 phần trăm cho mã quan trọng trong khi ưu tiên chất lượng của các assertion hơn số lượng mã được phủ.

### #359. Thực hành tốt nhất để tổ chức các bài kiểm thử trong một dự án Vue/Nuxt là gì?
**Mức độ:** `Mid-level`

Cấu trúc được khuyến nghị là đặt các bài kiểm thử đơn vị bên cạnh các file được kiểm thử với phần mở rộng .spec.ts hoặc .test.ts, và nhóm các bài kiểm thử E2E trong một thư mục riêng như tests/e2e. Sử dụng describe để nhóm các bài kiểm thử liên quan và it cho từng trường hợp kiểm thử cụ thể. Tạo các helper kiểm thử có thể tái sử dụng trong thư mục test-utils để tránh trùng lặp. Cách tổ chức này giúp dễ bảo trì, cải thiện khả năng khám phá và cho phép thực thi có chọn lọc các tập con bài kiểm thử trong quá trình phát triển.
