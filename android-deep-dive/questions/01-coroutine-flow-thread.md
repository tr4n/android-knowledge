# Tổng Hợp Kỹ Thuật: Coroutine, Flow & Thread Trong Android

Tài liệu tổng hợp các vấn đề kỹ thuật cốt lõi về luồng (Thread), Kotlin Coroutines và Reactive Flow trong phát triển ứng dụng Android hiện đại.

---

## Mục lục

1. [Thread trong Android là gì? So sánh OS Thread, JVM Thread và Coroutine](#1-thread-trong-android-là-gì-so-sánh-os-thread-jvm-thread-và-coroutine)
2. [Cơ chế Main Thread (UI Thread): Looper, Handler và MessageQueue](#2-cơ-chế-main-thread-ui-thread-looper-handler-và-messagequeue)
3. [Hiện tượng ANR (Application Not Responding) và cách phòng tránh](#3-hiện-tượng-anr-application-not-responding-và-cách-phòng-tránh)
4. [Quy tắc Frame Budget (16ms / 8ms) và lý do Coroutines thay thế các giải pháp cũ](#4-quy-tắc-frame-budget-16ms--8ms-và-lý-do-coroutines-thay-thế-các-giải-pháp-cũ)
5. [Bản chất của từ khóa suspend bên dưới Bytecode JVM](#5-bản-chất-của-từ-khóa-suspend-bên-dưới-bytecode-jvm)
6. [CoroutineContext và các thành phần cấu thành](#6-coroutinecontext-và-các-thành-phần-cấu-thành)
7. [Phân biệt launch, async và runBlocking](#7-phân-biệt-launch-async-và-runblocking)
8. [Phân biệt coroutineScope và supervisorScope về lan truyền lỗi](#8-phân-biệt-coroutinescope-và-supervisorscope-về-lan-truyền-lỗi)
9. [Tại sao không nên sử dụng GlobalScope?](#9-tại-sao-không-nên-sử-dụng-globalscope)
10. [Structured Concurrency và cây phân cấp Job](#10-structured-concurrency-và-cây-phân-cấp-job)
11. [Cooperative Cancellation và xử lý tác vụ tính toán nặng](#11-cooperative-cancellation-và-xử-lý-tác-vụ-tính-toán-nặng)
12. [Thực thi dọn dẹp tài nguyên với withContext(NonCancellable) trong finally](#12-thực-thi-dọn-dẹp-tài-nguyên-với-withcontextnoncancellable-trong-finally)
13. [Phân biệt Job vs SupervisorJob và sai lầm phổ biến khi truyền vào launch con](#13-phân-biệt-job-vs-supervisorjob-và-sai-lầm-phổ-biến-khi-truyền-vào-launch-con)
14. [Cơ chế bắt ngoại lệ của CoroutineExceptionHandler](#14-cơ-chế-bắt-ngoại-lệ-của-coroutineexceptionhandler)
15. [Xử lý Shared Mutable State: Mutex, Atomic và limitedParallelism](#15-xử-lý-shared-mutable-state-mutex-atomic-và-limitedparallelism)
16. [Phân biệt các Dispatchers: Main, Main.immediate, Default, IO, Unconfined](#16-phân-biệt-các-dispatchers-main-mainimmediate-default-io-unconfined)
17. [Cơ chế chia sẻ Thread Pool giữa Dispatchers.IO và Dispatchers.Default](#17-cơ-chế-chia-sẻ-thread-pool-giữa-dispatchersio-và-dispatchersdefault)
18. [Cơ chế hoạt động và ứng dụng của limitedParallelism](#18-cơ-chế-hoạt-động-và-ứng-dụng-của-limitedparallelism)
19. [Cold Flow vs Hot Flow: Bản chất và kịch bản áp dụng](#19-cold-flow-vs-hot-flow-bản-chất-và-kịch-bản-áp-dụng)
20. [So sánh bộ ba: StateFlow vs SharedFlow vs Channel](#20-so-sánh-bộ-ba-stateflow-vs-sharedflow-vs-channel)
21. [Hiện tượng Backpressure và các chiến lược kiểm soát trong Flow](#21-hiện-tượng-backpressure-và-các-chiến-lược-kiểm-soát-trong-flow)
22. [Phân biệt các Flattening Operators: flatMapConcat, flatMapMerge, flatMapLatest](#22-phân-biệt-các-flattening-operators-flatmapconcat-flatmapmerge-flatmaplatest)
23. [So sánh các toán tử kết hợp: combine, zip, merge](#23-so-sánh-các-toán-tử-kết-hợp-combine-zip-merge)
24. [Nguyên lý Context Preservation Invariant và vai trò của flowOn](#24-nguyên-lý-context-preservation-invariant-và-vai-trò-của-flowon)
25. [Vấn đề rò rỉ tài nguyên khi thu thập Flow bằng lifecycleScope.launch](#25-vấn-đề-rò-rỉ-tài-nguyên-khi-thu-thập-flow-bằng-lifecyclescopelaunch)
26. [repeatOnLifecycle, flowWithLifecycle và collectAsStateWithLifecycle](#26-repeatonlifecycle-flowwithlifecycle-và-collectasstatewithlifecycle)
27. [Cơ chế stateIn và SharingStarted.WhileSubscribed(5000) trong ViewModel](#27-cơ-chế-statein-và-sharingstartedwhilesubscribed5000-trong-viewmodel)
28. [Mô hình xử lý sự kiện một lần (One-Time Events) từ ViewModel lên UI](#28-mô-hình-xử-lý-sự-kiện-một-lần-one-time-events-từ-viewmodel-lên-ui)
29. [Nguyên tắc Unit Test Coroutines: TestDispatchers, runTest và TestScope](#29-nguyên-tắc-unit-test-coroutines-testdispatchers-runtest-và-testscope)
30. [Kỹ thuật Unit Test Flow với thư viện Turbine](#30-kỹ-thuật-unit-test-flow-với-thư-viện-turbine)

---

### 1. Thread trong Android là gì? So sánh OS Thread, JVM Thread và Coroutine

#### Bản chất kỹ thuật
- **OS Thread (Kernel-level Thread):** Là luồng do nhân hệ điều hành Linux quản lý và điều phối (`clone()` system call). Mỗi OS Thread sở hữu một vùng nhớ Stack riêng (thường từ 1MB đến 8MB trên Linux/Android). Việc chuyển ngữ cảnh (Context Switching) giữa các OS Thread đòi hỏi chuyển đổi quyền giữa User Mode và Kernel Mode, lưu/phục hồi registers, program counter và làm mất hiệu lực CPU cache (L1/L2 cache misses).
- **JVM Thread (Java Thread):** Trên môi trường Android Runtime (ART), một `java.lang.Thread` có quan hệ ánh xạ xấp xỉ 1:1 với một Native Linux Thread thông qua thư viện POSIX threads (`pthreads`). Do đó, tạo ra nhiều `Thread` sẽ tiêu tốn đáng kể bộ nhớ RAM và làm tăng tải cho bộ điều phối CPU của hệ điều hành.
- **Kotlin Coroutine:** Là **User-space Computation** (luồng tính toán mức người dùng), còn được gọi là luồng siêu nhẹ (lightweight thread). Coroutine được quản lý hoàn toàn ở tầng thư viện ứng dụng mà không cần sự can thiệp của OS kernel. Nhiều coroutines có thể cùng chạy và luân phiên nhau trên một tập hợp số lượng nhỏ các OS Threads thông qua cơ chế tạm ngưng (`suspend`) và tiếp tục (`resume`).

#### Bảng so sánh

| Tiêu chí | OS / JVM Thread | Kotlin Coroutine |
|---|---|---|
| **Cơ chế điều phối** | Preemptive (Hệ điều hành ngắt cưỡng bức) | Cooperative (Chủ động nhường quyền qua điểm `suspend`) |
| **Dung lượng Stack** | Cố định (~1MB mặc định) | Rất nhỏ (~vài chục bytes đối với State Machine object) |
| **Chi phí Context Switch** | Tốn kém (Chuyển quyền Kernel mode, đổi Page Tables/Registers) | Rất rẻ (Chỉ là một lời gọi hàm thông thường trên JVM) |
| **Số lượng tối đa** | Vài trăm đến hàng nghìn (bị giới hạn bởi RAM và OS) | Hàng trăm nghìn đến hàng triệu mà không gây OOM |
| **Blocking vs Suspending** | Block sẽ khóa hoàn toàn thread bên dưới | Suspend chỉ giải phóng thread cho coroutine khác dùng |

```kotlin
// Khởi tạo 100,000 Threads -> Gây OutOfMemoryError hoặc cạn kiệt tài nguyên OS
// repeat(100_000) { Thread { Thread.sleep(1000L) }.start() }

// Khởi tạo 100,000 Coroutines -> Chạy mượt mà, chỉ tốn vài chục MB RAM
import kotlinx.coroutines.*

fun runThousandsCoroutines() = runBlocking {
    repeat(100_000) {
        launch {
            delay(1000L) // Tạm ngưng, không block thread bên dưới
        }
    }
}
```

---

### 2. Cơ chế Main Thread (UI Thread): Looper, Handler và MessageQueue

#### Bản chất kỹ thuật
Trong ứng dụng Android, quá trình khởi động tiến trình (`ActivityThread.main()`) sẽ thiết lập luồng chính thành một vòng lặp sự kiện tuần tự để tiếp nhận các tương tác người dùng, xử lý vòng đời Activity và điều phối vẽ đồ họa.

```
                      ┌─────────────────────────────────────────┐
                      │              Main Thread                │
                      │                                         │
   Thread khác ──► Handler.sendMessage()                        │
                      │        │                                │
                      ▼        ▼                                │
                 [MessageQueue: Hàng đợi ưu tiên theo timestamp] │
                               │                                │
                               ▼ (lấy msg tiếp theo)            │
                         Looper.loop()                          │
                               │                                │
                               ▼                                │
                      msg.target.dispatchMessage(msg)           │
                               │                                │
                               ▼                                │
                        Thực thi trên Main                      │
                      └─────────────────────────────────────────┘
```

1. **`MessageQueue`**: Một danh sách liên kết đơn chứa các đối tượng `Message` hoặc `Runnable`. Các message được sắp xếp theo thời gian kích hoạt (`when`). Khi hàng đợi rỗng hoặc chưa đến giờ kích hoạt message tiếp theo, thread sẽ đi vào trạng thái ngủ dựa trên cơ chế `epoll` của nhân Linux, tránh ngốn 100% CPU.
2. **`Looper`**: Vòng lặp vô tận (`for(;;)`) gắn liền với một Thread thông qua `ThreadLocal`. Hàm `Looper.loop()` liên tục gọi `queue.next()` để lấy message ra xử lý.
3. **`Handler`**: Cầu nối 2 chiều:
   - Cho phép các background threads đẩy `Message` hoặc `Runnable` vào `MessageQueue` của Main Thread thông qua `sendMessage()` hoặc `post()`.
   - Nhận và xử lý message khi đến lượt (`handleMessage()`).
4. **`Choreographer`**: Bộ điều phối nhịp đập hiển thị giao diện, nhận tín hiệu VSYNC từ phần cứng màn hình (thường mỗi 16.6ms cho 60Hz hoặc 8.3ms cho 120Hz) và đẩy một frame callback vào `MessageQueue` để yêu cầu đo đạc (`measure`), bố cục (`layout`) và vẽ (`draw`) lại giao diện.

---

### 3. Hiện tượng ANR (Application Not Responding) và cách phòng tránh

#### Bản chất kỹ thuật
ANR xảy ra khi hệ thống Android phát hiện Main Thread không phản hồi kịp thời các sự kiện đầu vào hoặc các thành phần hệ thống đang chờ đợi. Cơ chế giám sát ANR nằm ở hệ thống `system_server` (thông qua `ActivityManagerService` và `InputManagerService`). Khi một sự kiện được gửi tới ứng dụng, hệ thống kích hoạt một bộ đếm thời gian (timer). Nếu ứng dụng không xử lý xong và không báo cáo lại trước khi timer hết hạn, hộp thoại ANR sẽ xuất hiện.

#### Các ngưỡng thời gian kích hoạt ANR phổ biến:
- **Input Dispatching Timeout (Chạm/Phím bấm):** Không xử lý xong trong vòng **5 giây**.
- **BroadcastReceiver:** Hàm `onReceive()` không hoàn thành trong vòng **10 giây** (foreground broadcast) hoặc **60 giây** (background broadcast).
- **Service:** Không hoàn thành các hàm vòng đời trong vòng **20 giây** (foreground service) hoặc **200 giây** (background service).
- **ContentProvider:** Hàm `onCreate()` không hoàn thành trong vòng **10 giây**.

#### Nguyên nhân chính gây ANR:
1. Thực hiện tác vụ I/O (Đọc ghi File, Shared Preferences phiên bản cũ, truy vấn SQLite) trên Main Thread.
2. Gọi network request trực tiếp trên Main Thread (Android hiện đại sẽ ném `NetworkOnMainThreadException`).
3. Tranh chấp khóa (Lock Contention) hoặc Deadlock: Main Thread chờ đợi một synchronized lock hoặc mutex đang bị một background thread nắm giữ.
4. Vòng lặp vô hạn hoặc thuật toán xử lý dữ liệu lớn (JSON parsing, giải mã ảnh kích thước lớn) trên Main Thread.

#### Cách phòng tránh bằng Coroutines:
Chuyển đổi hoàn toàn các tác vụ nặng ra khỏi Main Thread bằng cách chỉ định đúng `Dispatcher`:
```kotlin
// ANR Anti-pattern
fun loadDataBad() {
    val fileData = File("large_data.json").readText() // Block Main Thread!
    updateUi(fileData)
}

// Recommended Pattern
suspend fun loadDataGood(): String = withContext(Dispatchers.IO) {
    File("large_data.json").readText() // Chạy an toàn trên worker thread
}
```

---

### 4. Quy tắc Frame Budget (16ms / 8ms) và lý do Coroutines thay thế các giải pháp cũ

#### Bản chất kỹ thuật
- Màn hình tiêu chuẩn hiển thị ở tần số 60Hz (tương đương 60 khung hình/giây). Khoảng thời gian giữa hai chu kỳ VSYNC là:
  $$\frac{1000\text{ ms}}{60} \approx 16.66\text{ ms}$$
- Trên màn hình cao cấp 120Hz (ProMotion, Smooth Display), khoảng thời gian này rút ngắn còn:
  $$\frac{1000\text{ ms}}{120} \approx 8.33\text{ ms}$$
Nếu Main Thread bị chiếm dụng bởi bất kỳ tác vụ nào vượt quá khoảng thời gian này, hệ thống sẽ bỏ lỡ nhịp VSYNC tiếp theo, dẫn đến hiện tượng **rớt khung hình (Jank / Dropped Frame)**.

#### Sự tiến hóa của giải pháp xử lý bất đồng bộ trên Android:

```
[AsyncTask] (Memory leak, vòng đời lỏng lẻo, bị Deprecated)
    │
    ▼
[HandlerThread / ThreadPoolExecutor] (Quản lý phức tạp, Callback Hell)
    │
    ▼
[RxJava 2 / 3] (Mạnh mẽ nhưng học tập dốc, operator cồng kềnh, chi phí cấp phát object cao)
    │
    ▼
[Kotlin Coroutines & Flow] (Ngôn ngữ hỗ trợ cấp compiler, code tuần tự, Structured Concurrency)
```

1. **AsyncTask:** Rất dễ gây rò rỉ bộ nhớ (Memory Leak) vì giữ tham chiếu ngầm định tới `Activity`. Khó hủy tác vụ an toàn khi màn hình xoay. Đã bị deprecated từ Android 11.
2. **Callbacks / ThreadPool:** Gây ra hiện tượng Callback Hell, luồng xử lý bị phân mảnh, khó bắt lỗi (try-catch không thể bao bọc qua các thread khác nhau).
3. **RxJava:** Xử lý tốt luồng dữ liệu phản ứng nhưng độ dốc học tập cao, phát sinh lượng object trung gian lớn cho mỗi toán tử, và việc quản lý `CompositeDisposable` dễ bị thiếu sót.
4. **Kotlin Coroutines:** Viết mã bất đồng bộ theo phong cách tuần tự (sequential style), tích hợp chặt chẽ với cơ chế quản lý vòng đời Android (`lifecycleScope`, `viewModelScope`), kiểm soát lỗi tự nhiên qua `try-catch`, và được tối ưu ở mức trình biên dịch JVM.

---

### 5. Bản chất của từ khóa suspend bên dưới Bytecode JVM

#### Bản chất kỹ thuật
Một hàm được đánh dấu từ khóa `suspend` không làm biến đổi thread, mà được trình biên dịch Kotlin (kotlinc) tái cấu trúc hoàn toàn thông qua hai kỹ thuật:
1. **Continuation-Passing Style (CPS)**: Thêm một tham số ngầm định cuối cùng có kiểu `Continuation<T>` vào chữ ký hàm.
2. **Finite State Machine (Máy trạng thái hữu hạn)**: Gom toàn bộ thân hàm thành một lớp ẩn kế thừa từ `ContinuationImpl` có biến `label` để lưu vết vị trí thực thi.

#### Cơ chế chuyển đổi (Trước và Sau biên dịch)

Trước khi biên dịch (Kotlin source):
```kotlin
suspend fun fetchUserData(userId: String): UserData {
    val token = getToken()               // Điểm suspend 1
    val profile = getProfile(token, userId) // Điểm suspend 2
    return profile
}
```

Sau khi biên dịch (Mô phỏng Java Bytecode tương đương):
```java
// Chữ ký hàm thực tế: trả về Object để có thể trả về UserData hoặc hằng số COROUTINE_SUSPENDED
public static Object fetchUserData(String userId, Continuation<? super UserData> $completion) {
    // 1. Tạo hoặc tái sử dụng instance của State Machine
    FetchUserDataStateMachine sm;
    if ($completion instanceof FetchUserDataStateMachine) {
        sm = (FetchUserDataStateMachine) $completion;
        if ((sm.label & Integer.MIN_VALUE) != 0) {
            sm.label -= Integer.MIN_VALUE;
        } else {
            sm = new FetchUserDataStateMachine($completion);
        }
    } else {
        sm = new FetchUserDataStateMachine($completion);
    }

    // 2. Switch-case dựa vào biến label
    switch (sm.label) {
        case 0:
            sm.result = null;
            sm.userId = userId;
            sm.label = 1;
            Object res1 = getToken(sm);
            if (res1 == IntrinsicsKt.getCOROUTINE_SUSPENDED()) {
                return IntrinsicsKt.getCOROUTINE_SUSPENDED(); // Nhả Thread!
            }
            // Nếu có kết quả ngay thì fallthrough xuống case 1
        case 1:
            String token = (String) sm.result;
            sm.label = 2;
            Object res2 = getProfile(token, sm.userId, sm);
            if (res2 == IntrinsicsKt.getCOROUTINE_SUSPENDED()) {
                return IntrinsicsKt.getCOROUTINE_SUSPENDED(); // Nhả Thread!
            }
        case 2:
            UserData profile = (UserData) sm.result;
            return profile; // Hoàn thành
    }
}
```

- Khi gặp hàm `suspend` chưa hoàn thành, hàm trả về hằng số đặc biệt `COROUTINE_SUSPENDED`. Thread hiện tại được giải phóng ngay lập tức để làm việc khác.
- Khi tác vụ nền có kết quả, `continuation.resumeWith(result)` được gọi. Máy trạng thái được kích hoạt lại với `sm.label = 1`, nhảy thẳng vào `case 1` và khôi phục biến cục bộ từ object `sm` mà không cần giữ call stack trên thread.

---

### 6. CoroutineContext và các thành phần cấu thành

#### Bản chất kỹ thuật
`CoroutineContext` là một tập hợp các phần tử (`Element`) đóng vai trò cấu hình môi trường thực thi cho coroutine. Về mặt cấu trúc dữ liệu, nó tương tự như một mảng liên kết (Indexed Set) mà mỗi phần tử được định danh bởi một `Key` duy nhất.

Toán tử `+` được nạp chồng (overload) để gộp các phần tử vào context. Nếu một phần tử có cùng `Key` đã tồn tại, phần tử bên phải sẽ ghi đè phần tử bên trái:
```kotlin
val context = Dispatchers.IO + Job() + CoroutineName("NetworkWorker")
```

#### 4 thành phần cốt lõi:
1. **`Job`**: Quản lý vòng đời của coroutine (trạng thái `Active`, `Completing`, `Completed`, `Cancelling`, `Cancelled`) và cấu trúc quan hệ cha - con.
2. **`CoroutineDispatcher`**: Phân phối và chỉ định Thread nào sẽ thực thi tác vụ (ví dụ `Dispatchers.Main`, `Dispatchers.IO`).
3. **`CoroutineExceptionHandler`**: Xử lý các ngoại lệ không được bắt (uncaught exceptions) tại root coroutine.
4. **`CoroutineName`**: Đặt tên định danh cho coroutine, hỗ trợ việc debug và ghi log.

```kotlin
// Kế thừa context: Coroutine con kế thừa context từ cha, nhưng luôn tạo một Job mới
val parentJob = Job()
val scope = CoroutineScope(Dispatchers.Main + parentJob + CoroutineName("Parent"))

scope.launch(Dispatchers.IO) { // Ghi đè Dispatcher thành IO, kế thừa CoroutineName
    // this.coroutineContext[Job] là một Job con mới có quan hệ cha là parentJob
    println(coroutineContext[CoroutineName]?.name) // In ra: Parent
}
```

---

### 7. Phân biệt launch, async và runBlocking

#### Bản chất kỹ thuật
Đây là 3 Coroutine Builder phổ biến nhất để chuyển đổi từ môi trường đồng bộ sang thế giới coroutine:

| Đặc tính | `launch` | `async` | `runBlocking` |
|---|---|---|---|
| **Kiểu trả về** | `Job` | `Deferred<T>` (kế thừa từ `Job`) | Giá trị kiểu `T` |
| **Mục đích** | Tác vụ "Fire-and-forget" (không cần giá trị trả về) | Tác vụ tính toán trả về kết quả song song | Cầu nối chặn luồng phục vụ kiểm thử hoặc hàm `main` |
| **Hành vi luồng** | Không block luồng hiện tại | Không block luồng hiện tại | **Block (khóa) cứng** luồng hiện tại |
| **Cơ chế ném ngoại lệ** | Lan truyền lỗi lên cha ngay lập tức (Crash nếu không xử lý) | Đóng gói lỗi vào `Deferred`. Ngoại lệ chỉ ném ra khi gọi `.await()` | Ném ngoại lệ trực tiếp ra ngoài lời gọi |

```kotlin
// 1. launch: không cần kết quả
viewModelScope.launch {
    repository.analyticsLog("event_open")
}

// 2. async: chạy song song để ghép kết quả
viewModelScope.launch {
    val userDeferred = async { repository.getUser() }
    val configDeferred = async { repository.getConfig() }
    
    val user = userDeferred.await()
    val config = configDeferred.await()
    updateUi(user, config)
}

// 3. runBlocking: Chỉ dùng trong Unit Test hoặc hàm main Java bridge
@Test
fun testRepo() = runBlocking {
    val data = repository.getUser()
    assertEquals("Alice", data.name)
}
```

---

### 8. Phân biệt coroutineScope và supervisorScope về lan truyền lỗi

#### Bản chất kỹ thuật
Cả hai đều là các hàm suspend tạo ra một phạm vi quản lý con (`coroutineScope` builder), nhưng khác biệt cốt lõi ở **cơ chế lan truyền ngoại lệ**:

- **`coroutineScope` (Lan truyền hai chiều - Bidirectional):** Nếu một coroutine con bên trong nó gặp lỗi (ném Exception không phải `CancellationException`), lỗi đó sẽ lập tức hủy chính nó, hủy scope cha và **hủy toàn bộ các coroutine anh em khác**.
- **`supervisorScope` (Lan truyền một chiều - Unidirectional):** Sử dụng một `SupervisorJob` bên trong. Lỗi của một coroutine con sẽ được cô lập hoàn toàn tại nhánh con đó, **không làm hủy scope và không ảnh hưởng đến các coroutine anh em khác**.

```kotlin
// Kịch bản 1: coroutineScope -> 1 nhánh lỗi làm hủy cả khối
suspend fun fetchDashboardFailAll() = coroutineScope {
    val banner = async { api.getBanner() } // Sẽ bị cancel khi user bị lỗi
    val user = async { throw RuntimeException("Lỗi lấy User") }
    
    // Ném RuntimeException ra ngoài, banner bị hủy tự động
    Dashboard(banner.await(), user.await())
}

// Kịch bản 2: supervisorScope -> Cô lập lỗi
suspend fun fetchDashboardIsolate() = supervisorScope {
    val banner = async { api.getBanner() }
    val user = async { 
        try { api.getUser() } catch (e: Exception) { null } 
    }
    
    // Banner vẫn lấy thành công bình thường dù User gặp sự cố
    Dashboard(banner.await(), user.await())
}
```

---

### 9. Tại sao không nên sử dụng GlobalScope?

#### Bản chất kỹ thuật
`GlobalScope` là một singleton scope mức ứng dụng, tồn tại suốt vòng đời của cả tiến trình (process).
```kotlin
public object GlobalScope : CoroutineScope {
    override val coroutineContext: CoroutineContext
        get() = EmptyCoroutineContext
}
```

#### Các hệ quả nguy hiểm khi dùng `GlobalScope` trong Android:
1. **Phá vỡ Structured Concurrency:** `GlobalScope` hoạt động với `EmptyCoroutineContext`, không liên kết với bất kỳ cấu trúc cha nào.
2. **Gây rò rỉ bộ nhớ (Memory Leak):** Nếu bên trong `GlobalScope` giữ tham chiếu đến `Activity`, `View`, hoặc `ViewModel`, khi màn hình bị đóng (`onDestroy`), coroutine vẫn tiếp tục chạy ngầm và giữ chặt các object này trong RAM, khiến Garbage Collector không thể thu hồi.
3. **Lãng phí tài nguyên CPU và Mạng:** Các tác vụ fetch dữ liệu vẫn chạy ngầm dù kết quả trả về không còn màn hình nào lắng nghe.
4. **Rất khó kiểm thử (Unit Test):** Do không kiểm soát được scope và dispatcher, việc mock thời gian hay chờ đợi tác vụ hoàn tất trong test suite là bất khả thi.

#### Giải pháp chuẩn:
Sử dụng các scope gắn liền với vòng đời Android:
- `viewModelScope` trong `ViewModel` (tự động cancel khi `onCleared()`).
- `lifecycleScope` trong `Activity`/`Fragment` (tự động cancel khi `onDestroy()`).

---

### 10. Structured Concurrency và cây phân cấp Job

#### Bản chất kỹ thuật
Structured Concurrency đảm bảo rằng mọi tác vụ bất đồng bộ đều có phạm vi bắt đầu và kết thúc rõ ràng, ngăn chặn hoàn toàn các coroutine chạy mồ côi (orphaned coroutines).

```
                      [Parent CoroutineScope / Job]
                                   │
              ┌────────────────────┴────────────────────┐
              ▼                                         ▼
      [Child Job 1]                               [Child Job 2]
     (State: Active)                             (State: Active)
              │
      ┌───────┴───────┐
      ▼               ▼
 [Sub-child 1A]  [Sub-child 1B]
```

#### 3 Quy tắc then chốt của Structured Concurrency:
1. **Quan hệ cha - con (Parent-Child Hierarchy):** Khi một coroutine được khởi tạo từ một scope hoặc coroutine khác, `Job` của nó tự động trở thành con của `Job` cha.
2. **Cam kết hoàn thành (Completion Guarantee):** Coroutine cha chỉ được xem là hoàn tất (`Completed`) khi **tất cả** các coroutine con của nó đã hoàn tất.
3. **Hủy lan truyền (Cancellation Propagation):** Khi cha bị `cancel()`, lệnh hủy sẽ được kích hoạt đệ quy xuống toàn bộ cây coroutine con bên dưới.

---

### 11. Cooperative Cancellation và xử lý tác vụ tính toán nặng

#### Bản chất kỹ thuật
Việc hủy bỏ Coroutine là **hợp tác (Cooperative)**, nghĩa là hệ thống không thể đơn phương "giết chết" một coroutine đang chạy giữa chừng. Coroutine code phải tự giác kiểm tra trạng thái hủy để dừng lại.

Tất cả các hàm suspend trong thư viện chuẩn (`delay()`, `yield()`, `withContext()`, `await()`) đều tự động kiểm tra trạng thái hủy và ném ra `CancellationException`. Tuy nhiên, nếu coroutine thực thi một **vòng lặp CPU-bound** (tính toán nặng, mã hóa file, parse chuỗi), nó sẽ không bao giờ dừng nếu không có cơ chế kiểm tra chủ động.

```kotlin
// SAI LẦM: Coroutine không thể dừng dù đã gọi job.cancel()
val job = scope.launch(Dispatchers.Default) {
    var count = 0
    while (count < 1_000_000_000) {
        count++ // Không có điểm suspend nào để kiểm tra cancellation!
    }
    println("Done!") // Vẫn được in ra!
}
delay(100)
job.cancel()

// GIẢI PHÁP 1: Kiểm tra isActive
val job1 = scope.launch(Dispatchers.Default) {
    var count = 0
    while (isActive && count < 1_000_000_000) {
        count++
    }
}

// GIẢI PHÁP 2: Sử dụng ensureActive() (Ném CancellationException nếu đã bị cancel)
val job2 = scope.launch(Dispatchers.Default) {
    for (item in hugeList) {
        ensureActive() // Điểm chốt kiểm tra
        processItem(item)
    }
}

// GIẢI PHÁP 3: Sử dụng yield() (Vừa kiểm tra cancel, vừa nhường CPU cho tác vụ khác)
val job3 = scope.launch(Dispatchers.Default) {
    for (item in hugeList) {
        yield()
        processItem(item)
    }
}
```

---

### 12. Thực thi dọn dẹp tài nguyên với withContext(NonCancellable) trong finally

#### Bản chất kỹ thuật
Khi một coroutine bị hủy, nó ném ra `CancellationException`. Khối lệnh `try { ... } finally { ... }` vẫn sẽ được thực thi để đóng kết nối, giải phóng file hoặc giải phóng bộ nhớ.

Tuy nhiên, lúc này trạng thái của coroutine đã chuyển thành **`Cancelling`**. Nếu bên trong khối `finally` mà bạn lại gọi một hàm `suspend` thông thường (ví dụ: `delay()` hoặc gọi API thông báo log), hàm đó sẽ ngay lập tức ném tiếp một `CancellationException` và bị ngắt giữa chừng, không kịp hoàn thành tác vụ dọn dẹp.

#### Giải pháp: `withContext(NonCancellable)`
`NonCancellable` là một đối tượng `Job` đặc biệt luôn ở trạng thái `Active`, bảo vệ khối lệnh `finally` khỏi bị hủy tiếp:

```kotlin
val job = scope.launch {
    try {
        doLongRunningWork()
    } finally {
        // SAI: apiService.notifyCancelled() là suspend function -> sẽ bị ngắt ngay lập tức!
        // apiService.notifyCancelled()

        // ĐÚNG: Bọc trong withContext(NonCancellable)
        withContext(NonCancellable) {
            db.close()
            apiService.notifyCancelled() // Chạy an toàn cho đến khi hoàn tất
        }
    }
}
```

---

### 13. Phân biệt Job vs SupervisorJob và sai lầm phổ biến khi truyền vào launch con

#### Bản chất kỹ thuật
- **`Job` thông thường:** Lỗi ở 1 node con sẽ báo cáo lên cha, kích hoạt cơ chế hủy tất cả các anh em và hủy chính cha.
- **`SupervisorJob`:** Lỗi ở node con không lan truyền lên trên. Thất bại của một con được cô lập hoàn toàn.

#### Sai lầm phổ biến: Truyền `SupervisorJob()` vào `launch` con
```kotlin
// SAI LẦM PHỔ BIẾN:
val scope = CoroutineScope(Dispatchers.Main + Job())

scope.launch {
    // Truyền SupervisorJob() vào launch con
    launch(SupervisorJob()) { // KHÔNG CÓ TÁC DỤNG NHƯ MONG ĐỢI!
        throw RuntimeException("Crash!")
    }
    launch {
        delay(1000)
        println("Vẫn chạy?") // THỰC TẾ: BỊ HỦY LUÔN!
    }
}
```

**Tại sao sai?**
Khi truyền `SupervisorJob()` vào tham số context của `launch`, bạn đã tạo ra một `Job` mới và cắt đứt liên kết cha - con chuẩn mực. Coroutine con không chịu sự quản lý của scope nữa, nhưng ngoại lệ ném ra vẫn không có nơi xử lý và sẽ làm sập app (Crash). 

**Cách làm đúng:**
Dùng `supervisorScope { }` hoặc đặt `SupervisorJob` tại root của Scope:
```kotlin
// CÁCH 1: Dùng supervisorScope
suspend fun safeExecution() = supervisorScope {
    launch { throw RuntimeException("Lỗi con") } // Không làm ảnh hưởng coroutine dưới
    launch { 
        delay(500)
        println("Vẫn chạy bình thường!") 
    }
}

// CÁCH 2: SupervisorJob ở Root Scope
val safeScope = CoroutineScope(Dispatchers.Main + SupervisorJob())
```

---

### 14. Cơ chế bắt ngoại lệ của CoroutineExceptionHandler

#### Bản chất kỹ thuật
`CoroutineExceptionHandler` (CEH) là một thành phần tùy chọn trong `CoroutineContext` dùng để xử lý các **Uncaught Exceptions** (ngoại lệ chưa được bắt bởi try-catch).

#### Quy tắc hoạt động của CEH:
1. CEH **chỉ hoạt động khi được gắn tại Root Coroutine** (ngay trong `CoroutineScope` hoặc truyền vào `launch` cấp cao nhất). Nếu gắn CEH vào một coroutine con bên trong một scope khác, nó sẽ hoàn toàn bị bỏ qua vì lỗi luôn lan truyền ngược lên root trước.
2. CEH **không bắt được ngoại lệ trong `async`**: Ngoại lệ ném ra trong `async` sẽ được gói vào đối tượng `Deferred` và chỉ ném ra khi bạn gọi `.await()`. Nếu không gọi `.await()`, trong một `coroutineScope`, lỗi vẫn sẽ làm sập scope cha theo quy tắc Structured Concurrency.

```kotlin
// Khởi tạo handler
val handler = CoroutineExceptionHandler { _, exception ->
    println("Bắt được ngoại lệ không xử lý: $exception")
}

// ĐÚNG: Gắn vào Root Scope hoặc Root launch
val scope = CoroutineScope(Dispatchers.Main + SupervisorJob() + handler)
scope.launch {
    throw RuntimeException("Crash mạng!") // Sẽ được bắt bởi handler, không làm crash app
}

// SAI: Gắn vào launch con
scope.launch {
    launch(handler) { // Handler ở đây vô dụng! Ngoại lệ vẫn bay lên cha
        throw RuntimeException("Lỗi con")
    }
}
```

---

### 15. Xử lý Shared Mutable State: Mutex, Atomic và limitedParallelism

#### Bản chất kỹ thuật
Khi nhiều coroutines cùng đọc và ghi vào một biến chung từ nhiều background threads khác nhau, hiện tượng **Race Condition** sẽ xảy ra dẫn đến sai lệch dữ liệu.

```kotlin
// Ví dụ phát sinh Race Condition:
var counter = 0
withContext(Dispatchers.Default) {
    massiveRun {
        counter++ // Không an toàn thread!
    }
}
```

#### 3 Giải pháp giải quyết:

1. **`AtomicInteger` / `AtomicReference`:** Dành cho các giá trị số nguyên hoặc tham chiếu đơn giản, sử dụng tập lệnh phần cứng CPU (Compare-And-Swap - CAS) cực nhanh mà không cần khóa.
   ```kotlin
   val counter = AtomicInteger(0)
   counter.incrementAndGet()
   ```

2. **`Mutex` (Mutual Exclusion):** Khóa tạm ngưng (Suspending Lock). Khi một coroutine đang giữ khóa, các coroutine khác muốn truy cập sẽ bị **tạm ngưng (`suspend`)** thay vì khóa cứng thread như từ khóa `synchronized` của Java:
   ```kotlin
   val mutex = Mutex()
   var count = 0
   
   suspend fun safeIncrement() {
       mutex.withLock {
           count++
       }
   }
   ```

3. **`limitedParallelism(1)` (Thread Confinement):** Ép toàn bộ các thao tác chỉnh sửa state diễn ra tuần tự trên một dispatcher đơn luồng logic:
   ```kotlin
   val singleDispatcher = Dispatchers.Default.limitedParallelism(1)
   var count = 0
   
   suspend fun safeIncrement() = withContext(singleDispatcher) {
       count++
   }
   ```

---

### 16. Phân biệt các Dispatchers: Main, Main.immediate, Default, IO, Unconfined

#### Bản chất kỹ thuật

| Dispatcher | Thread Pool bên dưới | Số lượng Thread | Mục đích sử dụng |
|---|---|---|---|
| **`Dispatchers.Main`** | Android UI Loop (Main Thread) | 1 | Thao tác View, Compose State, Event Click. Luôn đưa message vào cuối queue của Handler. |
| **`Dispatchers.Main.immediate`** | Android UI Loop | 1 | Tối ưu hóa: Nếu đã ở sẵn trên Main Thread, chạy ngay lập tức mà **không cần đẩy vào MessageQueue**. |
| **`Dispatchers.Default`** | Shared Worker Pool | Bằng số lõi CPU (tối thiểu 2) | Tác vụ tính toán CPU-bound: Parse JSON lớn, mã hóa, xử lý đồ họa, sắp xếp danh sách lớn. |
| **`Dispatchers.IO`** | Elastic Pool (Co giãn linh hoạt) | Tối đa 64 threads (hoặc số lõi CPU nếu lớn hơn) | Tác vụ I/O-bound: Đọc/ghi File, SQLite/Room, gọi Network Retrofit. |
| **`Dispatchers.Unconfined`** | Luồng hiện tại của caller | Không cố định | Chạy trên thread hiện tại cho đến điểm suspend đầu tiên, sau đó resume trên thread của hàm suspend đó. Không khuyến khích dùng trong production code. |

```kotlin
// Khuyến nghị trong ViewModel Android:
viewModelScope.launch(Dispatchers.Main.immediate) {
    // Không mất công dispatch vào queue nếu đã ở Main Thread
    _uiState.value = UiState.Loading
    
    val result = withContext(Dispatchers.IO) {
        apiService.fetchData() // Tự động switch sang IO
    }
    
    _uiState.value = UiState.Success(result)
}
```

---

### 17. Cơ chế chia sẻ Thread Pool giữa Dispatchers.IO và Dispatchers.Default

#### Bản chất kỹ thuật
Nhiều lập trình viên nghĩ rằng `Dispatchers.IO` và `Dispatchers.Default` là hai Thread Pool tách biệt hoàn toàn. Tuy nhiên, bên dưới máy ảo JVM, cả hai đều chia sẻ chung một instance của bộ điều phối **`CoroutineScheduler`**.

`CoroutineScheduler` hoạt động theo thuật toán **Work-Stealing**:
- Khi một CPU worker thread hoàn thành công việc của mình, nó sẽ "đánh cắp" tác vụ từ hàng đợi cục bộ của các thread khác đang bận rộn để tối đa hóa hiệu suất CPU.
- `Dispatchers.Default` giới hạn số lượng luồng hoạt động đồng thời bằng số nhân CPU (để tránh lãng phí chi phí chuyển ngữ cảnh khi tính toán nặng).
- `Dispatchers.IO` sử dụng một wrapper bên ngoài gọi là `LimitingDispatcher`. Khi các tác vụ I/O bị block (ví dụ: đang chờ server phản hồi gói tin socket), `CoroutineScheduler` sẽ tự động cấp phát thêm các worker thread mới lên mức trần 64 threads mà không làm ảnh hưởng đến các slot CPU dành riêng cho `Dispatchers.Default`.
- Khi chuyển đổi giữa `Dispatchers.Default` và `Dispatchers.IO` bằng `withContext`, nếu có sẵn thread, coroutine có thể tiếp tục thực thi trên chính thread đó mà không cần đổi sang một thread vật lý khác, giúp giảm thiểu đáng kể chi phí Context Switch.

---

### 18. Cơ chế hoạt động và ứng dụng của limitedParallelism

#### Bản chất kỹ thuật
Được giới thiệu từ phiên bản `kotlinx-coroutines-core:1.6.0`, `limitedParallelism(parallelism: Int)` cho phép tạo ra một dispatcher mới với số lượng tác vụ chạy đồng thời tối đa được giới hạn nghiêm ngặt.

#### Ứng dụng thực tế:
1. **Kiểm soát tài nguyên hữu hạn (Throttling):** Giả sử bạn cần đồng bộ 1000 tấm ảnh, nhưng máy chủ chỉ cho phép tối đa 4 kết nối đồng thời:
   ```kotlin
   val imageSyncDispatcher = Dispatchers.IO.limitedParallelism(4)
   
   fun downloadImages(urls: List<String>) = viewModelScope.launch {
       urls.forEach { url ->
           launch(imageSyncDispatcher) {
               downloadFile(url) // Tối đa 4 ảnh được tải cùng lúc
           }
       }
   }
   ```
2. **Thay thế SingleThreadExecutor cho Database/File:**
   ```kotlin
   // Đảm bảo ghi file tuần tự mà không cần Mutex
   val singleThreadDispatcher = Dispatchers.IO.limitedParallelism(1)
   ```

---

### 19. Cold Flow vs Hot Flow: Bản chất và kịch bản áp dụng

#### Bản chất kỹ thuật

| Tiêu chí | Cold Flow (`Flow`) | Hot Flow (`StateFlow`, `SharedFlow`, `Channel`) |
|---|---|---|
| **Thời điểm phát dữ liệu** | Chỉ bắt đầu thực thi code khi có collector gọi hàm `.collect()` | Dữ liệu phát ra liên tục ngay cả khi chưa có ai lắng nghe |
| **Số lượng Subscriber** | Thường là **Unicast**: Mỗi collector mới sẽ kích hoạt một pipeline thực thi riêng từ đầu | **Multicast**: Một lần phát được phân phối tới đồng thời nhiều collector |
| **Lưu trữ State** | Không lưu trạng thái giá trị trước đó | `StateFlow` luôn lưu giá trị mới nhất (`.value`), `SharedFlow` lưu theo buffer `replay` |
| **Kịch bản thực tế** | Đọc file, truy vấn một danh sách từ Room, gọi API REST | Lưu trữ trạng thái UI (UiState), lắng nghe sự kiện push notification, bus sự kiện toàn app |

```kotlin
// COLD FLOW: Mỗi lần collect là một lần chạy lại từ đầu
val coldFlow = flow {
    println("Bắt đầu phát")
    emit(1)
    emit(2)
}
// collector 1 gọi collect -> in: "Bắt đầu phát", 1, 2
// collector 2 gọi collect -> in lại: "Bắt đầu phát", 1, 2

// HOT FLOW: Dữ liệu tồn tại độc lập
val hotFlow = MutableStateFlow("Init")
hotFlow.value = "Updated" // Phát dữ liệu dù chưa có collector nào
```

---

### 20. So sánh bộ ba: StateFlow vs SharedFlow vs Channel

#### Bản chất kỹ thuật

| Đặc tính | `StateFlow<T>` | `SharedFlow<T>` | `Channel<T>` |
|---|---|---|---|
| **Mô hình** | Multicast (Broadcast) | Multicast (Broadcast) | **Unicast** (Điểm - Điểm / Hàng đợi công việc) |
| **Giá trị ban đầu** | **Bắt buộc** có | Tùy chọn (mặc định không có) | Không có |
| **Giữ State** | Có (`.value`) | Không (chỉ lưu trong `replay` cache) | Không giữ state, là FIFO queue |
| **Conflation (Gộp giá trị)** | **Luôn luôn tự động conflate** (nếu giá trị mới `==` giá trị cũ thì không phát) | Tùy biến thông qua `extraBufferCapacity` | Không conflate (trừ khi dùng `Channel.CONFLATED`) |
| **Phân phối item** | Tất cả collectors cùng nhận item mới | Tất cả collectors cùng nhận item mới | **Chỉ đúng 1 receiver nhận được mỗi item** |
| **Mục đích thiết kế** | Biểu diễn **UI State** hiện tại | Luồng **Sự kiện phát thanh (Event Stream)** | Giao tiếp giữa các Coroutines (**Job Queue**) |

```kotlin
// Channel: Mỗi item chỉ tiêu thụ bởi 1 collector
val channel = Channel<Int>()
scope.launch {
    for (item in channel) println("Worker 1 nhận: $item")
}
scope.launch {
    for (item in channel) println("Worker 2 nhận: $item")
}
channel.send(1) // Chỉ Worker 1 HOẶC Worker 2 nhận, không bao giờ cả hai cùng nhận!
```

---

### 21. Hiện tượng Backpressure và các chiến lược kiểm soát trong Flow

#### Bản chất kỹ thuật
Backpressure xảy ra khi **Bên sản xuất (Producer)** phát ra dữ liệu với tốc độ nhanh hơn khả năng xử lý của **Bên tiêu thụ (Consumer)**. Nếu không có cơ chế điều tiết, hệ thống sẽ tràn bộ nhớ RAM hoặc nghẽn thread.

#### 4 Chiến lược kiểm soát trong Kotlin Flow:

1. **Suspending (Mặc định):** Producer sẽ tự động tạm ngưng (`suspend`) tại hàm `emit()` cho đến khi Consumer xử lý xong giá trị trước đó.
2. **`buffer()`:** Tạo một hàng đợi đệm trung gian để Producer có thể tiếp tục phát mà không phải chờ Consumer ngay lập tức:
   ```kotlin
   fastProducerFlow
       .buffer(capacity = 64, onBufferOverflow = BufferOverflow.DROP_OLDEST)
       .collect { slowConsumer(it) }
   ```
3. **`conflate()`:** Bỏ qua tất cả các giá trị trung gian trong khi Consumer đang bận, chỉ giữ lại và xử lý giá trị mới nhất khi Consumer sẵn sàng:
   ```kotlin
   sensorFlow
       .conflate()
       .collect { updateUi(it) }
   ```
4. **`collectLatest { }`:** Nếu một giá trị mới được phát ra trong khi giá trị cũ vẫn đang được xử lý, coroutine xử lý giá trị cũ sẽ bị **hủy ngay lập tức** để bắt đầu xử lý giá trị mới:
   ```kotlin
   searchQueryFlow
       .collectLatest { query ->
           searchApi(query) // Bị cancel nếu user gõ phím tiếp theo
       }
   ```

---

### 22. Phân biệt các Flattening Operators: flatMapConcat, flatMapMerge, flatMapLatest

#### Bản chất kỹ thuật
Khi một Flow phát ra các phần tử mà mỗi phần tử lại được biến đổi thành một Flow khác (Flow of Flows), ta cần làm phẳng (flatten) chúng thành một Flow duy nhất:

- **`flatMapConcat` (Tuần tự):** Chờ cho Flow con hiện tại phát và hoàn thành toàn bộ trước khi bắt đầu lắng nghe Flow con tiếp theo.
- **`flatMapMerge` (Song song):** Lắng nghe và gom kết quả của nhiều Flow con cùng một lúc (có thể cấu hình tham số `concurrency`).
- **`flatMapLatest` (Hủy cũ - lấy mới):** Khi Flow gốc phát ra một giá trị mới, Flow con đang chạy của giá trị trước đó sẽ bị **hủy ngay lập tức** để chuyển sang Flow con mới.

```kotlin
// Kịch bản Search gợi ý theo từ khóa người dùng gõ:
searchQueryFlow
    .flatMapLatest { query ->
        repository.searchStream(query) // Hủy request tìm kiếm cũ nếu từ khóa thay đổi
    }
```

---

### 23. So sánh các toán tử kết hợp: combine, zip, merge

#### Bản chất kỹ thuật

```
combine: [A1]--------[A2]------------->
         [B1]-----------------[B2]---->
Kết quả: [A1, B1]----[A2, B1]-[A2, B2]> (Phát mỗi khi BẤT KỲ luồng nào có giá trị mới)

zip:     [A1]--------[A2]------------->
         [B1]-----------------[B2]---->
Kết quả: [A1, B1]-------------[A2, B2]> (Ghép cặp 1-1, đợi đủ cả đôi)

merge:   [A1]--------[A2]------------->
         [B1]-----------------[B2]---->
Kết quả: [A1]--------[B1]-[A2]-[B2]---> (Trộn lẫn các emission trên cùng timeline)
```

- **`combine`:** Sử dụng phổ biến nhất trong Android ViewModel để tổng hợp UI State từ nhiều nguồn (ví dụ: gộp danh sách dữ liệu, bộ lọc filter, và trạng thái loading).
- **`zip`:** Chỉ ghép các phần tử theo thứ tự từng cặp 1-1 (item 1 với item 1, item 2 với item 2). Luồng sẽ kết thúc khi một trong hai nguồn kết thúc.
- **`merge`:** Trộn nhiều luồng cùng kiểu dữ liệu lại với nhau thành một luồng duy nhất mà không biến đổi hay ghép cặp dữ liệu.

---

### 24. Nguyên lý Context Preservation Invariant và vai trò của flowOn

#### Bản chất kỹ thuật
Nguyên lý bất biến bảo toàn Context (Context Preservation Invariant) trong Flow quy định rằng: **Một Flow không được phép thay đổi ngữ cảnh CoroutineContext của bên tiêu thụ (downstream collector)**.

Do đó, việc gọi `withContext` trực tiếp bên trong khối `flow { ... }` để đổi thread phát dữ liệu là **bị cấm tuyệt đối** và sẽ ném ra ngoại lệ `IllegalStateException`:

```kotlin
// SAI LẦM: Vi phạm Context Preservation
fun badFlow() = flow {
    withContext(Dispatchers.IO) { // Ném IllegalStateException lúc runtime!
        emit(fetchData())
    }
}
```

#### Giải pháp: Toán tử `flowOn`
`flowOn` cho phép chuyển đổi `CoroutineContext` cho phần **thượng nguồn (upstream)** nằm phía trên nó, mà không làm ảnh hưởng đến downstream:

```kotlin
// ĐÚNG:
fun goodFlow() = flow {
    val data = fetchData() // Chạy trên Dispatchers.IO
    emit(data)
}.flowOn(Dispatchers.IO)   // Chỉ áp dụng cho upstream bên trên

// Bên dưới collect trên Main Thread an toàn:
goodFlow().collect { data ->
    updateUi(data) // Vẫn chạy an toàn trên Main Thread!
}
```

---

### 25. Vấn đề rò rỉ tài nguyên khi thu thập Flow bằng lifecycleScope.launch

#### Bản chất kỹ thuật
Khi bạn gọi:
```kotlin
// NGUY HIỂM:
lifecycleScope.launch {
    viewModel.uiState.collect { state ->
        render(state)
    }
}
```
Coroutine này được gắn với `LifecycleOwner` của Activity/Fragment. Khi người dùng bấm phím Home hoặc chuyển sang màn hình khác, Activity rơi vào trạng thái `STOPPED`. Tuy nhiên, `lifecycleScope` chỉ bị hủy hoàn toàn khi Activity vào trạng thái `DESTROYED`.

#### Hậu quả:
1. Luồng Flow vẫn tiếp tục chạy ngầm, nhận dữ liệu mạng, truy vấn Room và cập nhật view dù màn hình không hề hiển thị.
2. Tiêu tốn pin và tài nguyên CPU một cách vô nghĩa.
3. Trong Fragment, nếu coroutine cập nhật các View binding khi view đã bị destroy (`onDestroyView`), ứng dụng sẽ bị **NullPointerException** hoặc **Crash**.

---

### 26. repeatOnLifecycle, flowWithLifecycle và collectAsStateWithLifecycle

#### Bản chất kỹ thuật
Để giải quyết triệt để vấn đề rò rỉ khi màn hình rơi vào background, Android Jetpack giới thiệu bộ giải pháp nhận biết vòng đời:

1. **`repeatOnLifecycle(Lifecycle.State.STARTED)`:**
   - Khi Activity/Fragment bước vào trạng thái `STARTED`, một coroutine mới sẽ được khởi chạy để thu thập Flow.
   - Khi Activity/Fragment rơi xuống `STOPPED` (vào background), coroutine này sẽ **tự động bị hủy (`cancel`)** ngay lập tức, giải phóng tài nguyên upstream.
   - Khi người dùng mở lại app (trở lại `STARTED`), nó sẽ **tự động khởi chạy lại coroutine mới** để thu thập dữ liệu mới nhất.

```kotlin
// Khuyến nghị trong Activity/Fragment:
viewLifecycleOwner.lifecycleScope.launch {
    viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.uiState.collect { state ->
            render(state)
        }
    }
}
```

2. **`flowWithLifecycle(lifecycle, State.STARTED)`:**
   Toán tử mở rộng tiện ích giúp bọc `repeatOnLifecycle` theo phong cách luồng:
   ```kotlin
   viewModel.uiState
       .flowWithLifecycle(viewLifecycleOwner.lifecycle, Lifecycle.State.STARTED)
       .onEach { render(it) }
       .launchIn(viewLifecycleOwner.lifecycleScope)
   ```

3. **`collectAsStateWithLifecycle()` trong Jetpack Compose:**
   Trong Compose, nếu dùng `collectAsState()`, luồng vẫn collect ngầm ở background. Chuẩn mực hiện đại bắt buộc dùng `collectAsStateWithLifecycle()` từ thư viện `androidx.lifecycle:lifecycle-runtime-compose`:
   ```kotlin
   @Composable
   fun MyScreen(viewModel: MyViewModel) {
       val uiState by viewModel.uiState.collectAsStateWithLifecycle()
       ScreenContent(uiState)
   }
   ```

---

### 27. Cơ chế stateIn và SharingStarted.WhileSubscribed(5000) trong ViewModel

#### Bản chất kỹ thuật
Để chuyển đổi một Cold Flow (từ Room hoặc Network) thành một Hot `StateFlow` trong ViewModel để UI hiển thị, ta sử dụng toán tử:

```kotlin
val uiState: StateFlow<UiState> = repository.getDataStream()
    .map { UiState.Success(it) }
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(stopTimeoutMillis = 5000),
        initialValue = UiState.Loading
    )
```

#### Tại sao lại là con số 5000ms (`stopTimeoutMillis = 5000`)?
- Khi người dùng **xoay màn hình (Configuration Change)**, Activity cũ sẽ bị `DESTROYED` và Activity mới được tạo lại ngay lập tức.
- Trong quá trình này, `repeatOnLifecycle` của Activity cũ hủy đăng ký subscriber, khiến số lượng subscriber của `StateFlow` giảm về 0.
- Nếu không có khoảng đệm 5000ms, Flow thượng nguồn (ví dụ truy vấn Room hoặc gọi API) sẽ bị dừng ngay lập tức và sau đó vài mili-giây lại phải khởi động lại từ đầu khi Activity mới hoàn tất kết nối, gây chớp nháy màn hình và lãng phí tài nguyên.
- Khoảng trễ **5 giây (Grace Period)** đảm bảo luồng thượng nguồn vẫn tiếp tục chạy trong khoảng thời gian xoay màn hình ngắn ngủi đó. Chỉ khi người dùng thực sự thoát khỏi ứng dụng quá 5 giây, luồng mới bị ngắt.

---

### 28. Mô hình xử lý sự kiện một lần (One-Time Events) từ ViewModel lên UI

#### Bản chất kỹ thuật
Các sự kiện như: hiển thị `Snackbar`, điều hướng màn hình (`Navigate`), hoặc hiển thị `Toast` là các sự kiện chỉ được thực thi **đúng một lần**.

#### Các anti-pattern phổ biến và rủi ro:
1. **`SingleLiveEvent` / Event Wrapper:** Không hoạt động nhất quán với Coroutines và Compose.
2. **`SharedFlow` làm Event:** Nếu sự kiện được phát ra trong lúc Activity đang xoay màn hình hoặc đang ở background (chưa có collector nào), sự kiện đó sẽ bị **nuốt chửng và mất hoàn toàn (Lost Event)**. Ngược lại nếu cấu hình `replay = 1`, khi xoay màn hình sự kiện sẽ bị kích hoạt lại một lần nữa ngoài ý muốn.

#### Hai giải pháp chuẩn mực theo khuyến nghị của Google:

**Giải pháp 1: Đưa Event vào làm một phần của UI State (Consumable Event)**
```kotlin
data class MyUiState(
    val isLoading: Boolean = false,
    val userMessage: String? = null // Event một lần
)

class MyViewModel : ViewModel() {
    fun onActionDone() {
        _uiState.update { it.copy(userMessage = "Thành công!") }
    }
    fun onUserMessageShown() {
        _uiState.update { it.copy(userMessage = null) } // Tiêu thụ xong thì xóa
    }
}
```

**Giải pháp 2: Sử dụng Channel (Hàng đợi đệm điểm-điểm)**
`Channel` đảm bảo sự kiện được đệm lại trong buffer nếu UI chưa sẵn sàng và chỉ được phân phối cho đúng một collector khi UI lắng nghe:
```kotlin
sealed interface UiEvent {
    data class ShowToast(val msg: String) : UiEvent
}

class MyViewModel : ViewModel() {
    private val _eventChannel = Channel<UiEvent>(Channel.BUFFERED)
    val events = _eventChannel.receiveAsFlow()
    
    fun triggerEvent() {
        viewModelScope.launch {
            _eventChannel.send(UiEvent.ShowToast("Đã lưu"))
        }
    }
}
```

---

### 29. Nguyên tắc Unit Test Coroutines: TestDispatchers, runTest và TestScope

#### Bản chất kỹ thuật
Trong môi trường Unit Test cục bộ trên máy tính (JVM Local Test), `Dispatchers.Main` không tồn tại vì không có Android OS `Looper`. Do đó, thư viện `kotlinx-coroutines-test` cung cấp các công cụ chuyên dụng.

#### Các thành phần kiểm thử cốt lõi:
1. **`runTest`:** Coroutine builder thay thế cho `runBlocking` trong unit test. Tự động bỏ qua thời gian trễ thực tế (`delay()` ảo hóa, chạy ngay lập tức) và kiểm tra các unhandled exceptions.
2. **`StandardTestDispatcher`:** Các coroutine con sẽ không chạy ngay lập tức mà được xếp hàng đợi. Ta phải chủ động điều phối thời gian bằng các hàm:
   - `advanceUntilIdle()`: Chạy tất cả các task đang xếp hàng cho đến khi hàng đợi rỗng.
   - `advanceTimeBy(millis)`: Tua nhanh thời gian ảo đúng `millis` mili-giây.
3. **`UnconfinedTestDispatcher`:** Chạy các coroutine con ngay lập tức (eagerly) tương tự như `Dispatchers.Unconfined`, rất tiện lợi cho các test case đơn giản không cần kiểm soát thứ tự vi mô.

```kotlin
class UserViewModelTest {
    // Rule thay thế Dispatchers.Main bằng TestDispatcher
    @get:Rule
    val mainDispatcherRule = MainDispatcherRule()

    @Test
    fun loadData_updatesUiStateToSuccess() = runTest {
        val viewModel = UserViewModel(FakeRepository())
        
        viewModel.loadUserData()
        advanceUntilIdle() // Tua nhanh toàn bộ coroutine
        
        assertEquals(UiState.Success, viewModel.uiState.value)
    }
}
```

---

### 30. Kỹ thuật Unit Test Flow với thư viện Turbine

#### Bản chất kỹ thuật
Thư viện `Turbine` của CashApp là tiêu chuẩn vàng để kiểm thử Kotlin Flow. Nó chuyển đổi luồng phát bất đồng bộ thành một chuỗi các lời gọi assert tuần tự có kiểm soát timeout.

#### Các kịch bản kiểm thử với Turbine:

```kotlin
@Test
fun testCounterFlow() = runTest {
    val flow = flowOf(1, 2, 3)

    // Sử dụng extension function .test { }
    flow.test {
        assertEquals(1, awaitItem())
        assertEquals(2, awaitItem())
        assertEquals(3, awaitItem())
        awaitComplete() // Kiểm tra luồng đã hoàn tất bình thường
    }
}

@Test
fun testErrorFlow() = runTest {
    val errorFlow = flow<Int> {
        emit(1)
        throw IllegalStateException("Lỗi dữ liệu")
    }

    errorFlow.test {
        assertEquals(1, awaitItem())
        val error = awaitError()
        assertTrue(error is IllegalStateException)
    }
}
```
`Turbine` giải quyết triệt để lỗi test bị treo (hanging test) khi kiểm thử các Hot Flow (`StateFlow` / `SharedFlow`) vốn không bao giờ tự động phát tín hiệu kết thúc (`complete`).

