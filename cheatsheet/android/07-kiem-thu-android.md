# 07. Kiểm thử Android

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 28
- **Phân bố mức độ:** Junior: 28 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#169** (`Junior`) — JUnit là gì?
- **#170** (`Junior`) — Annotation @Test được sử dụng để làm gì?
- **#171** (`Junior`) — Annotation @Before được sử dụng để làm gì?
- **#172** (`Junior`) — Annotation @After được sử dụng để làm gì?
- **#173** (`Junior`) — Assertion trong testing là gì?
- **#174** (`Junior`) — Sự khác biệt giữa assertEquals và assertTrue là gì?
- **#175** (`Junior`) — Các assertion JUnit phổ biến là gì?
- **#176** (`Junior`) — Sự khác biệt giữa unit test cục bộ và instrumented test là gì?
- **#177** (`Junior`) — Đặt unit test cục bộ ở đâu?
- **#178** (`Junior`) — Đặt instrumented test ở đâu?
- **#179** (`Junior`) — Espresso là gì?
- **#180** (`Junior`) — onView() hoạt động như thế nào trong Espresso?
- **#181** (`Junior`) — Method perform() làm gì trong Espresso?
- **#182** (`Junior`) — Method check() làm gì trong Espresso?
- **#183** (`Junior`) — Làm thế nào để kiểm tra một cú nhấp chuột vào nút với Espresso?
- **#184** (`Junior`) — Làm thế nào để kiểm tra nhập văn bản với Espresso?
- **#185** (`Junior`) — Test runner là gì?
- **#186** (`Junior`) — AndroidX Test là gì?
- **#187** (`Junior`) — Tại sao unit test lại quan trọng?
- **#188** (`Junior`) — Robolectric là gì?
- **#189** (`Junior`) — Làm thế nào để xác minh một View được hiển thị với Espresso?
- **#190** (`Junior`) — Làm thế nào để xác minh văn bản View với Espresso?
- **#191** (`Junior`) — Đâu là thực hành tốt nhất để đặt tên test?
- **#192** (`Junior`) — Nguyên tắc AAA là gì?
- **#193** (`Junior`) — Làm thế nào để test rằng một exception được ném ra?
- **#194** (`Junior`) — Test phải được cô lập có nghĩa là gì?
- **#195** (`Junior`) — Làm thế nào để test RecyclerView với Espresso?
- **#196** (`Junior`) — Sự khác biệt giữa assertEquals và assertSame là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #169. JUnit là gì?
**Mức độ:** `Junior`

JUnit là một framework unit testing cho Java và Kotlin. Đây là tiêu chuẩn để viết và thực thi các test tự động. JUnit 4 sử dụng annotation (@Test, @Before, @After) để định nghĩa các test và vòng đời của chúng. Các test JUnit nhanh vì chúng chạy trên JVM cục bộ mà không cần emulator Android.

### #170. Annotation @Test được sử dụng để làm gì?
**Mức độ:** `Junior`

@Test đánh dấu một method là unit test. Method sẽ được thực thi bởi test runner. Không có @Test, method sẽ bị bỏ qua. Ví dụ: @Test fun testAddition() { assertEquals(4, 2 + 2) }. Mỗi @Test phải độc lập và không phụ thuộc vào thứ tự thực thi.

### #171. Annotation @Before được sử dụng để làm gì?
**Mức độ:** `Junior`

@Before đánh dấu một method được thực thi TRƯỚC mỗi test (@Test). Hữu ích để khởi tạo các đối tượng chung, tạo mock, reset trạng thái. Ví dụ: @Before fun setUp() { viewModel = MyViewModel() }. Nếu bạn có 5 test, @Before chạy 5 lần. Thay thế: @BeforeClass cho một lần thực thi trước tất cả các test.

### #172. Annotation @After được sử dụng để làm gì?
**Mức độ:** `Junior`

@After đánh dấu một method được thực thi SAU mỗi test (@Test). Hữu ích để dọn dẹp tài nguyên: đóng file, kết nối DB, giải phóng bộ nhớ. Ví dụ: @After fun tearDown() { database.close() }. @After chạy ngay cả khi test thất bại. Thay thế: @AfterClass để dọn dẹp sau tất cả các test.

### #173. Assertion trong testing là gì?
**Mức độ:** `Junior`

Một assertion xác minh rằng một điều kiện là true. Nếu false, test thất bại. Ví dụ: assertEquals(expected, actual) kiểm tra sự bằng nhau, assertTrue(condition) kiểm tra là true, assertNotNull(object) kiểm tra đối tượng không null. Assertion là trái tim của test: chúng định nghĩa những gì phải được xác minh.

### #174. Sự khác biệt giữa assertEquals và assertTrue là gì?
**Mức độ:** `Junior`

assertEquals(expected, actual) so sánh hai giá trị và thất bại nếu khác nhau. Thông báo lỗi chi tiết: 'Expected 5 but was 3'. assertTrue(condition) kiểm tra một biểu thức boolean là true. Thông báo chung: 'Expected true but was false'. assertEquals được ưu tiên vì cung cấp nhiều thông tin hơn. Ví dụ: assertEquals(5, list.size) vs assertTrue(list.size == 5).

### #175. Các assertion JUnit phổ biến là gì?
**Mức độ:** `Junior`

Các assertion chính: assertEquals(expected, actual) cho sự bằng nhau, assertNotEquals() cho sự không bằng nhau, assertTrue()/assertFalse() cho boolean, assertNull()/assertNotNull() cho tính null, assertSame()/assertNotSame() cho danh tính đối tượng (cùng tham chiếu), assertArrayEquals() cho mảng, assertThrows() cho exception. Tất cả đều chấp nhận thông báo tùy chọn làm tham số cuối cùng.

### #176. Sự khác biệt giữa unit test cục bộ và instrumented test là gì?
**Mức độ:** `Junior`

Test CỤC BỘ (src/test/): chạy trên JVM cục bộ, RẤT NHANH (mili giây), không cần emulator, kiểm tra logic nghiệp vụ thuần túy. Test INSTRUMENTED (src/androidTest/): chạy trên emulator/thiết bị thật, CHẬM HƠN (giây), cần thiết để kiểm tra các thành phần Android (Context, Activity, Views). Quy tắc: ưu tiên test cục bộ khi có thể.

### #177. Đặt unit test cục bộ ở đâu?
**Mức độ:** `Junior`

Test cục bộ đi vào src/test/java/ (hoặc src/test/kotlin/). Cấu trúc: src/test/java/com/example/app/MyTestTest.kt. Quy ước: hậu tố tên với 'Test'. Các test này chạy trên JVM cục bộ mà không có Android framework. Để test code sử dụng Context hoặc Views, hãy sử dụng src/androidTest/ thay thế.

### #178. Đặt instrumented test ở đâu?
**Mức độ:** `Junior`

Instrumented test đi vào src/androidTest/java/ (hoặc src/androidTest/kotlin/). Cấu trúc: src/androidTest/java/com/example/app/MyInstrumentedTest.kt. Các test này có quyền truy cập đầy đủ vào Android framework (Context, Activity, Views). Chúng yêu cầu emulator hoặc thiết bị thật để chạy. Chậm hơn nhưng thiết yếu để test UI và các thành phần Android.

### #179. Espresso là gì?
**Mức độ:** `Junior`

Espresso là framework UI testing của Android được phát triển bởi Google. Nó cho phép kiểm tra giao diện người dùng: nhấp vào nút, xác minh văn bản, tương tác phức tạp. Cú pháp lưu loát: onView(withId(R.id.button)).perform(click()).check(matches(isDisplayed())). Espresso tự động đợi UI ở trạng thái idle (đồng bộ hóa tự động). Đây là một instrumented test (src/androidTest/).

### #180. onView() hoạt động như thế nào trong Espresso?
**Mức độ:** `Junior`

onView(matcher) chọn một View trong UI theo tiêu chí (matcher). Ví dụ: onView(withId(R.id.button)) chọn theo ID, onView(withText('Login')) theo văn bản, onView(withContentDescription('Icon')) theo mô tả. Trả về một ViewInteraction để chuỗi perform() (hành động) và check() (xác minh). Nếu nhiều view khớp, hãy sử dụng onView(allOf(...)).

### #181. Method perform() làm gì trong Espresso?
**Mức độ:** `Junior`

perform(action) thực thi một HÀNH ĐỘNG trên View đã chọn. Các hành động phổ biến: click() (nhấp), typeText('văn bản') (nhập văn bản), replaceText('văn bản') (thay thế văn bản), clearText() (xóa), scrollTo() (cuộn đến), swipeLeft()/swipeRight(), closeSoftKeyboard(). Ví dụ: onView(withId(R.id.input)).perform(typeText('Hello'), closeSoftKeyboard()).

### #182. Method check() làm gì trong Espresso?
**Mức độ:** `Junior`

check(assertion) xác minh (ASSERTS) trạng thái của View đã chọn. Các assertion phổ biến: matches(matcher) kiểm tra một matcher khớp, doesNotExist() kiểm tra View không tồn tại. Matchers: isDisplayed(), isEnabled(), isChecked(), withText('văn bản'), hasErrorText('lỗi'). Ví dụ: onView(withId(R.id.title)).check(matches(withText('Chào mừng'))).

### #183. Làm thế nào để kiểm tra một cú nhấp chuột vào nút với Espresso?
**Mức độ:** `Junior`

Sử dụng onView() để chọn nút, sau đó perform(click()). Ví dụ đầy đủ: onView(withId(R.id.loginButton)).perform(click()). Sau đó, xác minh kết quả mong đợi bằng check(). Ví dụ: sau khi nhấp, xác minh văn bản xuất hiện: onView(withId(R.id.welcomeText)).check(matches(isDisplayed())). Espresso tự động đợi UI ổn định.

### #184. Làm thế nào để kiểm tra nhập văn bản với Espresso?
**Mức độ:** `Junior`

Sử dụng perform(typeText('văn bản')) để nhập văn bản vào EditText. Ví dụ: onView(withId(R.id.emailInput)).perform(typeText('test@example.com')). Thường được theo sau bởi closeSoftKeyboard() để đóng bàn phím. Sau đó xác minh bằng check(matches(withText('...'))) hoặc verifyText(). Thay thế: replaceText('văn bản') để thay thế văn bản hiện có, clearText() để xóa.

### #185. Test runner là gì?
**Mức độ:** `Junior`

Test runner là thành phần THỰC THI các test. JUnit sử dụng runner mặc định. Android sử dụng AndroidJUnitRunner cho instrumented test. Runner: phát hiện các test (@Test), khởi tạo môi trường, thực thi các test theo thứ tự, thu thập kết quả (thành công/thất bại), tạo báo cáo. Cấu hình trong build.gradle: testInstrumentationRunner 'androidx.test.runner.AndroidJUnitRunner'.

### #186. AndroidX Test là gì?
**Mức độ:** `Junior`

AndroidX Test là thư viện hiện đại của Google cho việc testing Android. Nó cung cấp: AndroidJUnitRunner (test runner), Espresso (UI test), API chung cho test cục bộ và instrumented, ActivityScenario để test Activities, FragmentScenario cho Fragments. Thay thế các API test cũ. Phụ thuộc: androidx.test.ext:junit, androidx.test.espresso:espresso-core.

### #187. Tại sao unit test lại quan trọng?
**Mức độ:** `Junior`

Unit test: PHÁT HIỆN bug sớm (trước khi sản xuất), TÀI LIỆU HÓA code (test cho thấy cách sử dụng code), TẠO ĐIỀU KIỆN refactoring (test đảm bảo hành vi vẫn đúng), CẢI THIỆN chất lượng code (code có thể test = code có cấu trúc tốt). Nhanh để thực thi, chúng cung cấp phản hồi ngay lập tức. Rẻ hơn bug trong sản xuất.

### #188. Robolectric là gì?
**Mức độ:** `Junior`

Robolectric là một framework cho phép chạy test Android trên JVM cục bộ (không cần emulator). Nó mô phỏng framework Android: Context, Activities, Views, v.v. Ưu điểm: NHANH như test cục bộ nhưng có quyền truy cập vào các thành phần Android. Nhược điểm: mô phỏng không chính xác 100%, một số hành vi có thể khác với emulator thực. Hữu ích để test code Android mà không có sự chậm chạp của instrumented test.

### #189. Làm thế nào để xác minh một View được hiển thị với Espresso?
**Mức độ:** `Junior`

Sử dụng check(matches(isDisplayed())). Ví dụ đầy đủ: onView(withId(R.id.welcomeText)).check(matches(isDisplayed())). isDisplayed() kiểm tra View có hiển thị trên màn hình (không phải GONE hoặc INVISIBLE). Để xác minh View KHÔNG được hiển thị, sử dụng check(matches(not(isDisplayed()))) hoặc check(doesNotExist()) nếu nó hoàn toàn không tồn tại.

### #190. Làm thế nào để xác minh văn bản View với Espresso?
**Mức độ:** `Junior`

Sử dụng check(matches(withText('văn bản mong đợi'))). Ví dụ: onView(withId(R.id.title)).check(matches(withText('Chào mừng'))). Để xác minh văn bản CHỨA một phần, sử dụng containsString(): check(matches(withText(containsString('Chào')))). Để bỏ qua chữ hoa/thường, sử dụng regex hoặc chuyển đổi sang lowercase trước khi so sánh.

### #191. Đâu là thực hành tốt nhất để đặt tên test?
**Mức độ:** `Junior`

Tên test = mô tả hành vi được test. Định dạng phổ biến: 1) testMethod_Condition_ExpectedResult (testLogin_EmptyEmail_ShowsError), 2) method_Condition_Result (login_EmptyEmail_ShowsError), 3) should...When... (shouldShowError_WhenEmailIsEmpty). Tránh: test1, test2. Mục tiêu: NGAY LẬP TỨC hiểu test kiểm tra gì và tại sao thất bại.

### #192. Nguyên tắc AAA là gì?
**Mức độ:** `Junior`

AAA cấu trúc test thành 3 giai đoạn: 1) ARRANGE (chuẩn bị): khởi tạo các đối tượng, dữ liệu, mock. 2) ACT (hành động): thực thi hành động để test (gọi method). 3) ASSERT (xác minh): xác minh kết quả với các assertion. Ví dụ: // Arrange: val calculator = Calculator() // Act: val result = calculator.add(2, 3) // Assert: assertEquals(5, result). Giúp test dễ đọc và có cấu trúc.

### #193. Làm thế nào để test rằng một exception được ném ra?
**Mức độ:** `Junior`

Trong JUnit 4, sử dụng @Test(expected = Exception::class). Ví dụ: @Test(expected = IllegalArgumentException::class) fun testInvalidInput() { calculator.divide(5, 0) }. Trong JUnit 5, sử dụng assertThrows<Type> { code }. Để xác minh thông báo: val exception = assertThrows<IllegalArgumentException> { ... }; assertEquals('thông báo', exception.message). Test pass NẾU exception được ném ra.

### #194. Test phải được cô lập có nghĩa là gì?
**Mức độ:** `Junior`

Test cô lập = độc lập với các test khác. KHÔNG được: phụ thuộc vào thứ tự thực thi, chia sẻ trạng thái có thể thay đổi với các test khác, phụ thuộc vào môi trường bên ngoài (file, DB, mạng). Mỗi test phải có thể chạy độc lập và theo bất kỳ thứ tự nào. Sử dụng @Before để reset trạng thái trước mỗi test. Sự cô lập đảm bảo test đáng tin cậy và có thể tái tạo.

### #195. Làm thế nào để test RecyclerView với Espresso?
**Mức độ:** `Junior`

Sử dụng onView(withId(R.id.recyclerView)) với các hành động cụ thể: scrollToPosition(index) để cuộn, RecyclerViewActions.actionOnItemAtPosition(index, click()) để nhấp vào một item. Để xác minh một item chứa văn bản: onView(withId(R.id.recyclerView)).perform(scrollToPosition(5)).check(matches(hasDescendant(withText('văn bản')))). Yêu cầu dependency espresso-contrib.

### #196. Sự khác biệt giữa assertEquals và assertSame là gì?
**Mức độ:** `Junior`

assertEquals so sánh GIÁ TRỊ với .equals() (sự bằng nhau logic). assertSame so sánh THAM CHIẾU với == (danh tính đối tượng: cùng một thể hiện trong bộ nhớ). Ví dụ: val a = 'hello'; val b = 'hello'; assertEquals(a, b) ✓ (cùng giá trị), assertSame(a, b) có thể thất bại (tham chiếu khác nhau). Đối với primitive và String, thường giống nhau nhờ pool. Đối với object, khác nhau.
