# 19. Unit Testing trong Angular

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#380** (`Mid-level`) — Vai trò chính của TestBed trong unit testing Angular là gì?
- **#381** (`Mid-level`) — Phương thức TestBed nào nên được sử dụng để lấy instance của service?
- **#382** (`Mid-level`) — Phương thức TestBed.createComponent() trả về gì?
- **#383** (`Mid-level`) — Vai trò của fixture.detectChanges() trong một bài test component là gì?
- **#384** (`Mid-level`) — Làm thế nào để tạo một Jasmine spy để mock một phương thức của service?
- **#385** (`Mid-level`) — Cú pháp Jasmine nào nên được sử dụng để xác minh rằng một phương thức spy đã được gọi với các đối số cụ thể?
- **#386** (`Mid-level`) — Làm thế nào để mock giá trị trả về của một phương thức spy?
- **#387** (`Mid-level`) — Sự khác biệt giữa spyOn() và jasmine.createSpyObj() là gì?
- **#388** (`Mid-level`) — Làm thế nào để test một service Angular không có dependencies?
- **#389** (`Mid-level`) — Làm thế nào để truy cập DOM gốc của một component trong một bài test?
- **#390** (`Mid-level`) — Chức năng của describe() trong Jasmine là gì?
- **#391** (`Mid-level`) — beforeEach() được sử dụng để làm gì trong các bài test Jasmine?
- **#392** (`Mid-level`) — Làm thế nào để test code bất đồng bộ với Jasmine và Angular?
- **#393** (`Mid-level`) — Hàm Jasmine nào nên được sử dụng để test Promises?
- **#394** (`Mid-level`) — Làm thế nào để mock HttpClient trong các bài test Angular?
- **#395** (`Mid-level`) — Phương thức ComponentFixture nào nên được sử dụng để đợi sự ổn định của component?
- **#396** (`Mid-level`) — Làm thế nào để test rằng một phương thức spy KHÔNG được gọi?
- **#397** (`Mid-level`) — Sự khác biệt giữa fixture.debugElement và fixture.nativeElement là gì?
- **#398** (`Mid-level`) — Làm thế nào để xác minh một spy đã được gọi bao nhiêu lần?
- **#399** (`Mid-level`) — Phương thức Jasmine nào nên được sử dụng để loại trừ một test khỏi việc thực thi tạm thời?
- **#400** (`Mid-level`) — Làm thế nào để test một component sử dụng Angular router?
- **#401** (`Mid-level`) — Đâu là phương pháp tốt nhất để test một service phụ thuộc vào một service khác?

---

## Câu hỏi & Câu trả lời nhanh

### #380. Vai trò chính của TestBed trong unit testing Angular là gì?
**Mức độ:** `Mid-level`

TestBed là tiện ích chính để cấu hình và tạo module testing Angular. Nó cho phép cấu hình providers, imports, declarations và khởi tạo các component trong môi trường test độc lập. TestBed tạo ra một bối cảnh test mô phỏng cách hoạt động của Angular NgModule, cho phép dependency injection và biên dịch component.

### #381. Phương thức TestBed nào nên được sử dụng để lấy instance của service?
**Mức độ:** `Mid-level`

TestBed.inject() là phương thức được khuyến nghị để lấy instance của service từ injector của module testing. Phương thức này thay thế cú pháp TestBed.get() cũ (đã deprecated) và cung cấp typing TypeScript tốt hơn. Nó truy cập các service được cung cấp trong cấu hình TestBed thông qua configureTestingModule.

### #382. Phương thức TestBed.createComponent() trả về gì?
**Mức độ:** `Mid-level`

createComponent() trả về một ComponentFixture, một wrapper bao quanh component cung cấp quyền truy cập đến instance của component (componentInstance), phần tử DOM của nó (nativeElement), DebugElement, và các phương thức test như detectChanges(). ComponentFixture là đối tượng trung tâm để test một component Angular.

### #383. Vai trò của fixture.detectChanges() trong một bài test component là gì?
**Mức độ:** `Mid-level`

detectChanges() kích hoạt thủ công change detection của Angular, cập nhật DOM của component dựa trên trạng thái hiện tại. Trong các bài test, change detection tự động bị vô hiệu hóa theo mặc định, vì vậy phương thức này phải được gọi rõ ràng sau khi sửa đổi thuộc tính component để các thay đổi được phản ánh trong template.

### #384. Làm thế nào để tạo một Jasmine spy để mock một phương thức của service?
**Mức độ:** `Mid-level`

jasmine.createSpyObj() tạo một đối tượng mock với nhiều phương thức được spy. Đối số đầu tiên là tên của spy (để debug), và đối số thứ hai là một mảng các tên phương thức cần mock. Đối tượng này sau đó có thể được cung cấp qua TestBed như một sự thay thế cho service thật, cho phép kiểm soát và xác minh các lệnh gọi phương thức.

### #385. Cú pháp Jasmine nào nên được sử dụng để xác minh rằng một phương thức spy đã được gọi với các đối số cụ thể?
**Mức độ:** `Mid-level`

toHaveBeenCalledWith() là matcher của Jasmine xác minh rằng một spy đã được gọi với các đối số chính xác được chỉ định. Nó sử dụng strict equality cho các kiểu nguyên thủy và deep equality cho đối tượng. Assertion này rất hữu ích để xác minh rằng các component gọi các service với dữ liệu chính xác.

### #386. Làm thế nào để mock giá trị trả về của một phương thức spy?
**Mức độ:** `Mid-level`

and.returnValue() cấu hình một spy để trả về một giá trị cụ thể khi được gọi. Đối với các service trả về Observable, thường sử dụng of() từ RxJS để tạo một Observable đồng bộ. Cách tiếp cận này cho phép kiểm soát hoàn toàn hành vi của service được mock trong các bài test.

### #387. Sự khác biệt giữa spyOn() và jasmine.createSpyObj() là gì?
**Mức độ:** `Mid-level`

spyOn() spy một phương thức hiện có của đối tượng thật, cho phép xác minh các lệnh gọi và mock hành vi của nó trong khi vẫn giữ đối tượng gốc. jasmine.createSpyObj() tạo một đối tượng mock hoàn toàn mới chỉ với các phương thức được chỉ định làm spy. spyOn() hữu ích cho các bài test tích hợp, trong khi createSpyObj() được ưa chuộng cho các unit test độc lập.

### #388. Làm thế nào để test một service Angular không có dependencies?
**Mức độ:** `Mid-level`

Đối với một service không có dependencies, nó có thể đơn giản được khởi tạo trực tiếp với new ServiceClass() mà không cần sử dụng TestBed. Cách tiếp cận này đơn giản và nhanh hơn việc cấu hình TestBed. Tuy nhiên, nếu service sử dụng dependency injection (ngay cả khi hiện không có dependencies), tốt hơn là sử dụng TestBed.configureTestingModule() để duy trì tính nhất quán và dễ dàng phát triển code trong tương lai.

### #389. Làm thế nào để truy cập DOM gốc của một component trong một bài test?
**Mức độ:** `Mid-level`

fixture.nativeElement trả về phần tử DOM gốc của component đang được test. Nó tương đương với HTMLElement của trình duyệt, cho phép sử dụng các API DOM chuẩn như querySelector(), textContent, v.v. Thuộc tính này hữu ích để xác minh rằng template được render đúng sau detectChanges().

### #390. Chức năng của describe() trong Jasmine là gì?
**Mức độ:** `Mid-level`

describe() tạo một test suite nhóm nhiều test liên quan (các khối it). Đối số đầu tiên là mô tả văn bản của suite, và đối số thứ hai là một hàm chứa các test. Các suite có thể được lồng nhau để tổ chức các test theo cấu trúc phân cấp. Mỗi suite có thể có các hook beforeEach/afterEach riêng.

### #391. beforeEach() được sử dụng để làm gì trong các bài test Jasmine?
**Mức độ:** `Mid-level`

beforeEach() thực thi code trước mỗi test (khối it) trong suite. Nó chủ yếu được sử dụng để khởi tạo TestBed, tạo fixtures của component, và cấu hình mocks. Điều này tránh trùng lặp code setup và đảm bảo mỗi test bắt đầu với trạng thái sạch và độc lập.

### #392. Làm thế nào để test code bất đồng bộ với Jasmine và Angular?
**Mức độ:** `Mid-level`

async() là một hàm Angular tạo ra một test zone đặc biệt cho code bất đồng bộ. Nó tự động đợi tất cả các thao tác bất đồng bộ (Promises, setTimeout, Observables) hoàn thành trước khi kết thúc bài test. Đây là cách tiếp cận được khuyến nghị để test các component với các thao tác async như gọi HTTP hoặc animation.

### #393. Hàm Jasmine nào nên được sử dụng để test Promises?
**Mức độ:** `Mid-level`

expectAsync() là hàm Jasmine dành riêng cho các assertion về Promises. Nó trả về một đối tượng với các matcher bất đồng bộ như toBeResolved(), toBeRejected(), toBeResolvedTo(value). Bài test phải await kết quả hoặc return Promise để Jasmine đợi việc giải quyết trước khi kết thúc test.

### #394. Làm thế nào để mock HttpClient trong các bài test Angular?
**Mức độ:** `Mid-level`

HttpClientTestingModule cung cấp một mock HttpClient hoàn chỉnh cho các bài test, với HttpTestingController để kiểm soát các request HTTP. Nó phải được import trong TestBed.configureTestingModule, sau đó sử dụng httpTestingController.expectOne(url) để chặn các request và kiểm soát các phản hồi với flush(data). Điều này tránh các cuộc gọi HTTP thực sự trong các bài test.

### #395. Phương thức ComponentFixture nào nên được sử dụng để đợi sự ổn định của component?
**Mức độ:** `Mid-level`

whenStable() trả về một Promise được giải quyết khi tất cả các tác vụ bất đồng bộ đang chờ (HTTP, timers, Promises) hoàn thành. Nó đặc biệt hữu ích trong các bài test async() để đợi component hoàn thành tất cả các thao tác async trước khi thực hiện assertion trên DOM hoặc trạng thái component.

### #396. Làm thế nào để test rằng một phương thức spy KHÔNG được gọi?
**Mức độ:** `Mid-level`

not.toHaveBeenCalled() là matcher Jasmine phủ định xác minh rằng một spy chưa bao giờ được gọi. Từ khóa not đảo ngược assertion. Việc xác minh này hữu ích để đảm bảo component không thực hiện các cuộc gọi không mong muốn đến service, ví dụ xác minh rằng service không được gọi nếu validation thất bại.

### #397. Sự khác biệt giữa fixture.debugElement và fixture.nativeElement là gì?
**Mức độ:** `Mid-level`

debugElement là một wrapper Angular bao quanh DOM hoạt động trên tất cả các nền tảng (web, mobile, server-side rendering) và cung cấp các phương thức cụ thể của Angular như query() và triggerEventHandler(). nativeElement là phần tử DOM gốc của trình duyệt (HTMLElement). debugElement được ưa chuộng cho các bài test đa nền tảng, trong khi nativeElement trực tiếp cho các bài test chỉ dành cho web.

### #398. Làm thế nào để xác minh một spy đã được gọi bao nhiêu lần?
**Mức độ:** `Mid-level`

toHaveBeenCalledTimes(n) là matcher của Jasmine xác minh rằng một spy đã được gọi chính xác n lần. Assertion này chính xác hơn toHaveBeenCalled() và cho phép phát hiện các cuộc gọi nhiều lần không mong muốn. Cách khác, spy.calls.count() trả về số lần gọi, nhưng matcher biểu cảm hơn.

### #399. Phương thức Jasmine nào nên được sử dụng để loại trừ một test khỏi việc thực thi tạm thời?
**Mức độ:** `Mid-level`

xit() (x là viết tắt của exclude) tạm thời vô hiệu hóa một test mà không xóa nó. Test sẽ hiển thị là pending trong kết quả. Điều này hữu ích trong quá trình phát triển để cô lập các test cụ thể hoặc tạm thời vô hiệu hóa các test bị hỏng. Cũng có xdescribe() để vô hiệu hóa toàn bộ test suite.

### #400. Làm thế nào để test một component sử dụng Angular router?
**Mức độ:** `Mid-level`

RouterTestingModule cung cấp một mock của RouterModule cho các bài test. Nó phải được import trong TestBed và tùy chọn cấu hình các route test với withRoutes(routes). Module này cho phép test điều hướng mà không cần thực sự tải các route, sử dụng một test router mô phỏng hành vi của Angular router thực sự.

### #401. Đâu là phương pháp tốt nhất để test một service phụ thuộc vào một service khác?
**Mức độ:** `Mid-level`

Cách tốt nhất là tạo một mock của service phụ thuộc với jasmine.createSpyObj() và cung cấp nó trong TestBed thông qua provider { provide: DependentService, useValue: mockService }. Điều này hoàn toàn cô lập service đang được test khỏi các dependencies của nó, cho phép một unit test thuần túy nơi chỉ logic của service được test được thực thi.
