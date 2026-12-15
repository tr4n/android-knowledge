# 27. Android Testing Advanced

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 18
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#567** (`Senior`) — Mock, Stub và Fake khác nhau như thế nào trong kiểm thử?
- **#568** (`Senior`) — Cách sử dụng MockK để mocking trong Kotlin?
- **#569** (`Senior`) — TDD (Test-Driven Development) là gì?
- **#570** (`Senior`) — Cách kiểm thử Coroutines với runTest?
- **#571** (`Senior`) — Cách kiểm thử Flow?
- **#572** (`Senior`) — Cách kiểm thử Room Database?
- **#573** (`Senior`) — Cách kiểm thử Compose UI?
- **#574** (`Senior`) — IdlingResource trong Espresso là gì?
- **#575** (`Senior`) — Cách tạo custom matchers Espresso?
- **#576** (`Senior`) — Screenshot Testing là gì?
- **#577** (`Senior`) — Cách viết integration tests?
- **#578** (`Senior`) — Cách viết End-to-End tests?
- **#579** (`Senior`) — Test Coverage là gì và cách đo lường?
- **#580** (`Senior`) — Cách kiểm thử dependency injection với Hilt?
- **#581** (`Senior`) — Cách kiểm thử hành vi permissions?
- **#582** (`Senior`) — Cách tổ chức tests trong dự án Android?
- **#583** (`Senior`) — Kover là gì?
- **#584** (`Senior`) — Maestro là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #567. Mock, Stub và Fake khác nhau như thế nào trong kiểm thử?
**Mức độ:** `Senior`

Mock xác minh các tương tác (ai gọi gì, bao nhiêu lần, với đối số nào). Stub trả về các phản hồi được định nghĩa sẵn mà không xác minh. Fake là một triển khai đơn giản hóa hoạt động được (ví dụ: repository trong bộ nhớ). Mock nhấn mạnh behavior verification, Stub hỗ trợ state verification, và Fake cung cấp các giải pháp thay thế nhẹ và thực tế.

### #568. Cách sử dụng MockK để mocking trong Kotlin?
**Mức độ:** `Senior`

MockK tập trung vào Kotlin: mockk<T>() tạo một double, every { ... } returns ... stub các phản hồi, verify { ... } kiểm tra các tương tác. Hỗ trợ coroutines (coEvery/coVerify), relaxed mocks và capture đối số thông qua slot.

### #569. TDD (Test-Driven Development) là gì?
**Mức độ:** `Senior`

TDD nghĩa là viết test trước code và lặp lại Red‑Green‑Refactor: test thất bại, code tối thiểu để pass, sau đó refactor mà không thay đổi hành vi. Lợi ích: độ phủ tốt hơn, thiết kế dễ test hơn, tài liệu sống.

### #570. Cách kiểm thử Coroutines với runTest?
**Mức độ:** `Senior`

runTest (kotlinx‑coroutines‑test) chạy coroutines một cách xác định với thời gian ảo: runTest {}, dùng TestDispatcher để thay thế Dispatchers.*, advanceUntilIdle() để tiến thời gian, runCurrent() cho các tác vụ tức thời.

### #571. Cách kiểm thử Flow?
**Mức độ:** `Senior`

Dùng runTest, collect (toList(), first()), xác minh thứ tự và giá trị, kiểm soát độ trễ qua TestDispatcher. Turbine cung cấp flow.test { awaitItem(); awaitComplete() } cho các assertion bất đồng bộ dễ đọc.

### #572. Cách kiểm thử Room Database?
**Mức độ:** `Senior`

Dùng DB in-memory (inMemoryDatabaseBuilder) để tăng tốc, instrumented tests khi cần Android framework, chạy DAO và xác minh kết quả, đóng sạch trong @After. Test migrations với MigrationTestHelper. Test suspend DAO với runTest.

### #573. Cách kiểm thử Compose UI?
**Mức độ:** `Senior`

Dùng createComposeRule() rồi setContent { ... }, định vị qua onNode/Tag/ContentDescription, thực hiện hành động với performClick/performTextInput, assert qua assert*. Dùng testTag mang ngữ nghĩa để nhận diện. JVM tests nhanh.

### #574. IdlingResource trong Espresso là gì?
**Mức độ:** `Senior`

IdlingResource cho Espresso biết khi nào ứng dụng đang idle để có thể tự động đồng bộ các tương tác UI. Triển khai isIdleNow() (trả về boolean) và registerIdleTransitionCallback() (thông báo chuyển sang idle). Dùng cho công việc bất đồng bộ (mạng, timer, animation) để tránh các lệnh Thread.sleep() dễ vỡ.

### #575. Cách tạo custom matchers Espresso?
**Mức độ:** `Senior`

Tạo matcher bằng cách extend BoundedMatcher<View, ViewType> và triển khai describeTo() (mô tả dễ đọc) và matchesSafely() (logic so khớp). Các trường hợp phổ biến: số lượng item RecyclerView, văn bản lỗi TextInputLayout, thuộc tính custom view.

### #576. Screenshot Testing là gì?
**Mức độ:** `Senior`

Screenshot testing chụp UI renders và so sánh với baseline để phát hiện regression hình ảnh. Công cụ: Paparazzi/Roborazzi (JVM nhanh). Quy trình: tạo baseline, chụp, so sánh pixel-by-pixel, fail khi có khác biệt. Hữu ích cho themes, mật độ, locales.

### #577. Cách viết integration tests?
**Mức độ:** `Senior`

Integration tests xác minh sự cộng tác giữa các thành phần (ví dụ: ViewModel + Repository + DB). Chiến lược: bao quát các flow end-to-end, ưu tiên triển khai thật (hoặc Fakes thực tế), hạn chế mocking, test DI (Hilt), chấp nhận chạy chậm hơn để có tín hiệu mạnh hơn.

### #578. Cách viết End-to-End tests?
**Mức độ:** `Senior`

E2E tests bao quát app end-to-end: kịch bản thực tế, UI-driven (Espresso/Compose), backend thật hoặc stub ổn định, ít về số lượng (kim tự tháp test), tích hợp CI. Mục tiêu: xác minh các đường đi quan trọng, không phải vét cạn mọi tính năng.

### #579. Test Coverage là gì và cách đo lường?
**Mức độ:** `Senior`

Test coverage đo tỷ lệ code được thực thi trong các test tự động. Nó được đánh giá bằng các công cụ như JaCoCo (Java/Kotlin), tạo báo cáo HTML qua ./gradlew jacocoTestReport. Các chỉ số chính bao gồm line coverage (dòng được thực thi) và branch coverage (đường đi điều kiện được test). Mục tiêu thực tế khoảng 70-80%, tập trung vào logic nghiệp vụ quan trọng hơn là theo đuổi 100%.

### #580. Cách kiểm thử dependency injection với Hilt?
**Mức độ:** `Senior`

Để test với Hilt: chú thích test class với @HiltAndroidTest, áp dụng HiltAndroidRule, thay thế modules dùng @TestInstallIn, inject doubles qua @BindValue, sau đó chạy instrumented tests. Mục tiêu: xác nhận các dependencies dự kiến được cung cấp.

### #581. Cách kiểm thử hành vi permissions?
**Mức độ:** `Senior`

Instrumented tests: điều khiển dialog hệ thống bằng UiAutomator, cấp qua GrantPermissionRule, bao gồm cả hai nhánh (cấp/từ chối), và xác minh các lệnh gọi (ví dụ checkSelfPermission) với Espresso-Intents khi liên quan.

### #582. Cách tổ chức tests trong dự án Android?
**Mức độ:** `Senior`

Bố cục khuyến nghị: test/ cho JVM unit tests, androidTest/ cho instrumented (UI/integration) tests. Phản chiếu cấu trúc production (cùng packages), đặt tên file ClassNameTest, chia sẻ tiện ích qua testFixtures hoặc helpers, và cấu hình CI để chạy suite unit/instrumented riêng biệt.

### #583. Kover là gì?
**Mức độ:** `Senior`

Kover là một Gradle plugin native Kotlin được thiết kế để đo độ phủ test một cách hiệu quả và hiện đại. Nó là một lựa chọn thay thế cho JaCoCo, cung cấp tích hợp tốt hơn với các dự án Kotlin Multiplatform và hiệu năng được cải thiện. Cách sử dụng bao gồm áp dụng plugin kover và chạy ./gradlew koverHtmlReport để tạo báo cáo HTML hiển thị độ phủ line và branch. Cũng cho phép cấu hình ngưỡng tối thiểu và loại trừ các file cụ thể khỏi phân tích.

### #584. Maestro là gì?
**Mức độ:** `Senior`

Maestro là một framework testing end-to-end hiện đại và khai báo cho ứng dụng Android và iOS. Nó dựa trên các kịch bản test dựa trên YAML (ví dụ: tapOn, assertVisible, scrollUntilVisible, inputText) để tự động hóa các hành trình người dùng hoàn chỉnh. Các điểm mạnh chính bao gồm thiết lập nhanh, đồng bộ UI ngầm định, thực thi CI/CD đáng tin cậy và hỗ trợ đa nền tảng. Nó bổ sung cho các công cụ như Espresso hay Compose Test bằng cách tập trung vào xác minh end-to-end đầy đủ.
