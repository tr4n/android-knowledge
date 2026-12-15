# Chuyên Đề 01: Kotlin Coroutines & Kiến Trúc Đồng Thời Nâng Cao

> **Tài liệu tham chiếu:** [Kotlin Coroutines Specification — JetBrains](https://kotlinlang.org/docs/coroutines-overview.html) & [Android Coroutines Best Practices — Google](https://developer.android.com/kotlin/coroutines)  
> **Thư viện chuẩn:** `kotlinx-coroutines-core:1.8.0+` | `kotlinx-coroutines-android:1.8.0+`  
> **Mục tiêu:** Phân tích bản chất hoạt động bên dưới tầng máy ảo JVM, mô hình bộ nhớ, cơ chế điều phối luồng OS, thuật toán Work-Stealing, cấu trúc Job Hierarchy và nguyên lý lan truyền ngoại lệ.

---

## Danh Mục Các Vấn Đề Kỹ Thuật Trọng Tâm

| STT | Vấn đề kỹ thuật cốt lõi | Khái niệm then chốt |
|---|---|---|
| **Câu 1** | [Bản chất của Structured Concurrency](#câu-1-structured-concurrency-là-gì-và-giải-quyết-bài-toán-cốt-lõi-nào-trong-quản-trị-tài-nguyên-bất-đồng-bộ) | Job Hierarchy, Lifecycle Binding, Resource Leak Prevention |
| **Câu 2** | [So sánh `coroutineScope` vs `supervisorScope`](#câu-2-so-sánh-coroutinescope-và-supervisorscope-về-cơ-chế-lan-truyền-lỗi) | Bidirectional vs Unidirectional Failure Propagation |
| **Câu 3** | [Nguy cơ tiềm ẩn của `GlobalScope`](#câu-3-tại-sao-globalscope-bị-coi-là-anti-pattern-nguy-hiểm-trong-kiến-trúc-ứng-dụng) | Unstructured Concurrency, Memory Leak, OutOfMemoryError |
| **Câu 4** | [Phân tích bản chất các Dispatchers](#câu-4-phân-biệt-bản-chất-hoạt-động-của-các-dispatchers-default-io-main-mainimmediate-và-unconfined) | Work-Stealing, Elastic Pool, Looper/Handler Queue Bypass |
| **Câu 5** | [Cơ chế chia sẻ Thread giữa `IO` và `Default`](#câu-5-dispatchersio-chia-sẻ-worker-threads-với-dispatchersdefault-như-thế-nào-bên-dưới-máy-ảo-jvm) | Limiting Dispatcher, CoroutineScheduler, Task Offloading |
| **Câu 6** | [Điều phối phân luồng với `limitedParallelism`](#câu-6-limitedparallelism-hoạt-động-ra-sao-và-giải-quyết-bài-toán-tranh-chấp-tài-nguyên-như-thế-nào) | Concurrency Throttling, Resource Contention, Lock-free Queue |
| **Câu 7** | [Sai lầm phổ biến khi dùng `SupervisorJob`](#câu-7-tại-sao-truyền-supervisorjob-vào-tham-số-context-của-launch--con-lại-không-có-tác-dụng-cô-lập-lỗi) | Broken Parent-Child Relationship, Job Context Replacement |
| **Câu 8** | [Cơ chế hoạt động của `CoroutineExceptionHandler`](#câu-8-coroutineexceptionhandler-bắt-được-ngoại-lệ-ở-đâu-và-tại-sao-không-bắt-được-lỗi-trong-builder-async) | Root Coroutine, Uncaught Exception, Deferred Encapsulation |
| **Câu 9** | [Cooperative Cancellation & CPU-bound Loops](#câu-9-cooperative-cancellation-là-gì-làm-sao-để-hủy-kịp-thời-một-vòng-lặp-tính-toán-nặng) | Cancellation Checkpoints, `ensureActive()`, `yield()` |
| **Câu 10**| [Dọn dẹp tài nguyên & `NonCancellable` Context](#câu-10-tại-sao-không-thể-gọi-hàm-suspend-bình-thường-trong-khối-finally-và-cơ-chế-bảo-vệ-của-withcontextnoncancellable-là-gì) | Clean-up in `finally`, Active State Check, Atomic Resume |

---

### Câu 1: Structured Concurrency là gì và giải quyết bài toán cốt lõi nào trong quản trị tài nguyên bất đồng bộ?

#### 1. Đặt vấn đề
Trong mô hình bất đồng bộ truyền thống (Threads, ThreadPoolExecutor, RxJava), các tác vụ chạy nền thường có vòng đời độc lập với phạm vi gọi chúng. Nếu một tác vụ bị lỗi hoặc giao diện người dùng bị đóng, các tác vụ con vẫn tiếp tục âm thầm tiêu thụ CPU, RAM, mạng và giữ tham chiếu tới các đối tượng không còn sử dụng, gây rò rỉ bộ nhớ (Memory Leak) và tiêu tốn pin.

#### 2. Bản chất bên dưới (Under the Hood)
**Structured Concurrency** là nguyên lý kiến trúc ràng buộc vòng đời của các coroutine vào một cây phân cấp thứ bậc (**Job Hierarchy**):
- **Quan hệ Cha - Con (Parent-Child)**: Mỗi coroutine mới được khởi tạo từ một `CoroutineScope` hoặc một coroutine cha sẽ trở thành một `Job` con của `Job` cha đó.
- **Ràng buộc hoàn thành (Completion Guarantee)**: Coroutine cha không bao giờ chuyển sang trạng thái `Completed` chừng nào vẫn còn ít nhất một coroutine con đang trong trạng thái `Active`.
- **Ràng buộc hủy lan truyền (Cancellation Cascading)**: Khi coroutine cha bị hủy (`cancel()`), lệnh hủy sẽ tự động đệ quy và lan truyền xuống toàn bộ cây coroutine con.
- **Ràng buộc ngoại lệ (Exception Propagation)**: Khi một coroutine con gặp sự cố (ném ra Exception không phải `CancellationException`), nó sẽ tự động báo cáo lên cha, kích hoạt cơ chế hủy tất cả các coroutine anh em và chính bản thân cha để tránh trạng thái dữ liệu dở dang (Inconsistent State).

```
                                  [Parent Scope / Job]
                                    │               │
                     ┌──────────────┴───────────────┴──────────────┐
                     ▼                                             ▼
             [Child Coroutine 1]                           [Child Coroutine 2]
             (Job: Active)                                 (Job: Active)
                     │
         ┌───────────┴───────────┐
         ▼                       ▼
   [Sub-child 1A]          [Sub-child 1B]
```

#### 3. Mã nguồn minh họa
```kotlin
// RECOMMENDED PATTERN: Structured Concurrency đảm bảo an toàn vòng đời
suspend fun fetchUserProfile(userId: String): UserProfile = coroutineScope {
    // 2 coroutine con được quản lý chặt chẽ trong phạm vi của coroutineScope
    val detailsDeferred = async { apiService.getDetails(userId) }
    val avatarDeferred = async { apiService.getAvatar(userId) }

    // Nếu getDetails lỗi -> avatarDeferred tự động bị cancel ngay lập tức!
    // coroutineScope không bao giờ return chừng nào cả 2 chưa xong hoặc 1 nhánh bị lỗi.
    UserProfile(
        details = detailsDeferred.await(),
        avatar = avatarDeferred.await()
    )
}
```

> **Key Takeaway:** Structured Concurrency biến các tác vụ bất đồng bộ thành các khối lệnh có điểm bắt đầu và điểm kết thúc rõ ràng, ngăn chặn hoàn toàn hiện tượng coroutine chạy mồ côi (orphaned execution) và rò rỉ tài nguyên.

---

### Câu 2: So sánh `coroutineScope` và `supervisorScope` về cơ chế lan truyền lỗi?

#### 1. Đặt vấn đề
Khi một coroutine con trong một nhóm tác vụ bị sập (throw Exception), hệ thống cần quyết định: liệu có nên dừng toàn bộ các tác vụ liên quan hay chỉ cô lập lỗi tại tác vụ đó và cho phép các tác vụ khác tiếp tục?

#### 2. Bản chất bên dưới (Under the Hood)
Sự khác biệt cốt lõi nằm ở loại `Job` quản lý bên trong scope:

| Tiêu chí | `coroutineScope` | `supervisorScope` |
|---|---|---|
| **Loại Job bên dưới** | Chuẩn `JobImpl` | `SupervisorJobImpl` |
| **Cơ chế lan truyền lỗi** | **Hai chiều (Bidirectional)** | **Một chiều (Unidirectional)** |
| **Khi 1 nhánh con lỗi** | Hủy tất cả nhánh con khác $\rightarrow$ Hủy chính scope $\rightarrow$ Ném lỗi ra ngoài caller | Cô lập lỗi tại con bị lỗi $\rightarrow$ Các nhánh con khác tiếp tục chạy bình thường |
| **Khi chính scope bị hủy** | Hủy toàn bộ cây con | Hủy toàn bộ cây con |
| **Use Case điển hình** | Các tác vụ phụ thuộc lẫn nhau (Parallel Decomposition: cần đủ cả A và B) | Các tác vụ độc lập (Ví dụ: Tải feed ảnh, xử lý nhiều item trên UI, xử lý request độc lập trên Server) |

```
coroutineScope (Bidirectional):
Child 1 (FAILED) ──► (Báo lỗi lên) ──► Parent Scope (CANCELLED)
                                            │
                                            └──► (Hủy xuống) ──► Child 2 (CANCELLED)

supervisorScope (Unidirectional):
Child 1 (FAILED) ──► (Bị chặn lại) ──X Parent Scope (STILL ACTIVE)
                                            │
                                            └──► Child 2 (STILL RUNNING bình thường)
```

#### 3. Mã nguồn minh họa
```kotlin
// 1. coroutineScope: Một con chết, cả nhà chết
suspend fun loadDashboardData() = coroutineScope {
    val stats = async { fetchCriticalStats() } // Giả sử hàm này throw IOException
    val news = async { fetchNewsFeed() }

    // Khi stats sập -> news bị CANCEL ngay lập tức -> coroutineScope throw IOException
    Dashboard(stats.await(), news.await())
}

// 2. supervisorScope: Cô lập thất bại
suspend fun syncIndependentUserData() = supervisorScope {
    launch {
        // Tác vụ A lỗi chỉ ghi log, không làm ảnh hưởng tác vụ B
        try {
            syncAnalytics()
        } catch (e: Exception) {
            logError(e)
        }
    }
    launch {
        // Tác vụ B vẫn chạy trọn vẹn bình thường
        syncPreferences()
    }
}
```

> **Key Takeaway:** Sử dụng `coroutineScope` khi một mắt xích thất bại khiến toàn bộ kết quả trở nên vô nghĩa (All-or-Nothing). Sử dụng `supervisorScope` khi các tác vụ vận hành độc lập và lỗi ở nhánh này không được phép làm gián đoạn nhánh khác.

---

### Câu 3: Tại sao `GlobalScope` bị coi là anti-pattern nguy hiểm trong kiến trúc ứng dụng?

#### 1. Đặt vấn đề
`GlobalScope` là một scope tĩnh cấp tiến trình (Process-wide), nhưng việc gọi `GlobalScope.launch { ... }` là một trong những sai lầm thiết kế phổ biến nhất.

#### 2. Bản chất bên dưới (Under the Hood)
1. **Phá vỡ Structured Concurrency**: `GlobalScope` không có `Job` cha quản lý. Nó vận hành trên `EmptyCoroutineContext` và gắn trực tiếp vào vòng đời của toàn bộ Process/Application:
   ```kotlin
   public object GlobalScope : CoroutineScope {
       override val coroutineContext: CoroutineContext
           get() = EmptyCoroutineContext
   }
   ```
2. **Nguy cơ rò rỉ bộ nhớ (Memory Leak)**: Nếu coroutine bên trong `GlobalScope` giữ tham chiếu đến ViewModel, Activity, Fragment hoặc bất kỳ đối tượng nào có vòng đời ngắn hơn Application, các đối tượng này sẽ không thể được Garbage Collector (GC) thu hồi cho đến khi coroutine hoàn tất.
3. **Không thể hủy theo vòng đời**: Khi người dùng đóng màn hình (Activity/Fragment `onDestroy`), các coroutine chạy trên `GlobalScope` vẫn tiếp tục tiêu tốn CPU, tài nguyên mạng và SQLite/Room.
4. **Khó kiểm thử (Untestable)**: Trong Unit Test, `StandardTestDispatcher` không thể kiểm soát hay skip thời gian của các coroutine được bắn vào `GlobalScope`, dẫn đến hiện tượng test chạy chập chờn (Flaky tests).

#### 3. Mã nguồn so sánh
```kotlin
// ANTI-PATTERN: Rò rỉ tài nguyên và phá hủy tính toàn vẹn kiến trúc
class UserProfileViewModel(private val repository: UserRepository) : ViewModel() {
    fun updateUserEmail(email: String) {
        GlobalScope.launch(Dispatchers.IO) {
            // Nguy hiểm: Không thể bị cancel khi ViewModel bị clear (onCleared)!
            // Giữ tham chiếu ngầm đến ViewModel và Repository!
            repository.saveEmail(email)
        }
    }
}

// RECOMMENDED PATTERN: Ràng buộc chặt chẽ vào lifecycle của ViewModel
class UserProfileViewModel(private val repository: UserRepository) : ViewModel() {
    fun updateUserEmail(email: String) {
        viewModelScope.launch {
            // Tự động bị cancel khi ViewModel onCleared()
            // Đảm bảo Clean Architecture và Unit Test dễ dàng với TestDispatcher
            repository.saveEmail(email)
        }
    }
}
```

> **Key Takeaway:** Không bao giờ sử dụng `GlobalScope` trong business logic. Luôn sử dụng các scope có vòng đời xác định (`viewModelScope`, `lifecycleScope`) hoặc tự xây dựng một Application-level Scope được inject thông qua Dependency Injection.

---

### Câu 4: Phân biệt bản chất hoạt động của các Dispatchers: `Default`, `IO`, `Main`, `Main.immediate` và `Unconfined`?

#### 1. Đặt vấn đề
Việc chọn sai Dispatcher là nguyên nhân trực tiếp dẫn đến hiện tượng giật lag UI (Jank), nghẽn ThreadPool (Thread Starvation) hoặc rò rỉ luồng.

#### 2. Bản chất bên dưới (Under the Hood)

| Dispatcher | ThreadPool bên dưới | Kích thước Pool (Max Threads) | Cơ chế điều phối (Scheduling) | Trường hợp sử dụng tối ưu |
|---|---|---|---|---|
| **`Dispatchers.Default`** | `CoroutineScheduler` (Work-Stealing Pool) | Bằng số lõi CPU (tối thiểu 2) | Thuật toán **Work-Stealing**: Các worker threads nhàn rỗi tự động "đánh cắp" tác vụ từ hàng đợi cục bộ của worker khác. | Tác vụ tính toán nặng (CPU-bound): Parsing JSON lớn, mã hóa mật mã, xử lý ảnh bitmap, thuật toán. |
| **`Dispatchers.IO`** | Dùng chung `CoroutineScheduler` với `Default` | Co giãn linh hoạt (Elastic), tối đa **64 threads** (hoặc bằng số core nếu lớn hơn). | Tác vụ được đánh dấu là non-CPU tasks. Cho phép tạo thêm thread mới khi các thread hiện tại bị chặn (blocking). | Tác vụ chặn I/O (Blocking I/O): Đọc/ghi File, gọi Retrofit/OkHttp đồng bộ, truy vấn SQLite/Room. |
| **`Dispatchers.Main`** | Android UI Event Loop (`Looper.getMainLooper()`) | 1 Thread duy nhất (`main`) | Gửi `Runnable` vào hàng đợi `MessageQueue` của Android thông qua `Handler.post()`. | Cập nhật Compose State, thao tác UI View, xử lý sự kiện click. |
| **`Dispatchers.Main.immediate`** | Android UI Event Loop | 1 Thread duy nhất (`main`) | **Queue Bypass**: Nếu thread hiện tại **đã là Main Thread**, nó thực thi khối code trực tiếp (sync execution) mà không cần post vào `MessageQueue`. | Tối ưu hóa chu trình vẽ UI, hạn chế trễ 1 frame (16ms/8ms) không cần thiết. |
| **`Dispatchers.Unconfined`** | Không có pool cố định | Không cố định | Bắt đầu chạy trên **thread hiện tại của người gọi**. Khi gặp điểm suspend, nó sẽ **resume trên bất kỳ thread nào** hoàn tất tác vụ suspend đó. | Unit testing vi mô hoặc tác vụ siêu nhẹ không chạm vào shared state/UI. **Cảnh báo:** Có nguy cơ Stack Overflow nếu lặp đệ quy. |

```
Dispatchers.Main vs Dispatchers.Main.immediate:

Main:
Caller (Main Thread) ──► Handler.post(Runnable) ──► Vào cuối MessageQueue ──► Đợi lượt kế tiếp (Trễ 1 vòng Loop)

Main.immediate:
Caller (Main Thread) ──► isCurrentThreadMain()? ──► YES ──► Thực thi NGAY LẬP TỨC (Bypass Queue, Zero Delay)
```

> **Key Takeaway:** Luôn ưu tiên `Dispatchers.Main.immediate` khi cần dispatch về Main Thread để tránh overhead đẩy vào MessageQueue của Looper.

---

### Câu 5: `Dispatchers.IO` chia sẻ worker threads với `Dispatchers.Default` như thế nào bên dưới máy ảo JVM?

#### 1. Đặt vấn đề
Hầu hết lập trình viên lầm tưởng `Dispatchers.IO` và `Dispatchers.Default` là hai ThreadPool hoàn toàn riêng biệt. Thực tế, chúng chia sẻ chung một hạ tầng điều phối luồng gọi là **`CoroutineScheduler`**.

#### 2. Bản chất bên dưới (Under the Hood)
1. **Kiến trúc `CoroutineScheduler`**:
   JetBrains thiết kế một ThreadPool hiệu năng cao riêng biệt thay thế cho `ForkJoinPool` của Java standard library. Trong scheduler này:
   - Các threads được chia làm 2 trạng thái: `CPU worker` và `Blocking worker`.
   - Giới hạn số `CPU worker` bằng với số lõi CPU (`corePoolSize`).
   - Giới hạn số `Blocking worker` có thể tăng lên đến `maxPoolSize` (mặc định 64 threads).
2. **Cơ chế chuyển đổi trạng thái Thread không tốn phí Context-Switch**:
   Khi một coroutine chạy trên `Dispatchers.Default` chuyển sang `Dispatchers.IO` bằng `withContext(Dispatchers.IO)`:
   - Worker thread hiện tại không bị hủy và không cần chuyển giao tác vụ sang một OS ThreadPool khác.
   - Scheduler chỉ đơn thuần chuyển đổi nhãn trạng thái của worker thread từ `CPU worker` sang `Blocking worker`.
   - Khi worker thread bị block bởi tác vụ đọc/ghi đĩa hoặc socket mạng, Scheduler lập tức kích hoạt hoặc spawn thêm một worker khác để đảm bảo nhóm CPU tasks trên `Dispatchers.Default` không bao giờ bị "bỏ đói" (Thread Starvation).

```
                      ┌───────────────────────────────────────────────┐
                      │              CoroutineScheduler               │
                      │                                               │
                      │   [Worker 1]    [Worker 2]      [Worker 3]    │
                      └───────┬─────────────┬───────────────┬─────────┘
                              │             │               │
        Dispatchers.Default   │ (CPU Task)  │               │
                              ▼             │               │
                      [JSON Parsing]        ▼ (Blocking IO) │ (Blocking IO)
        Dispatchers.IO                [Read File]     [Socket Network]
```

> **Key Takeaway:** Việc switch giữa `Dispatchers.Default` và `Dispatchers.IO` cực kỳ nhẹ nhàng (lightweight) vì chúng chia sẻ chung một Worker Pool, không tạo ra chi phí hủy/tạo Thread ở tầng hệ điều hành.

---

### Câu 6: `limitedParallelism` hoạt động ra sao và giải quyết bài toán tranh chấp tài nguyên như thế nào?

#### 1. Đặt vấn đề
Khi thực hiện các tác vụ I/O nặng (ví dụ: tải 500 ảnh cùng lúc hoặc ghi log vào file SQLite), nếu để `Dispatchers.IO` chạy tối đa 64 threads, hệ thống sẽ gặp hiện tượng **Resource Contention** (tranh chấp CPU cache, nghẽn I/O bus, cạn kiệt file descriptors). Trước đây, lập trình viên thường dùng `Executors.newFixedThreadPool(n).asCoroutineDispatcher()`, nhưng cách này tạo thêm một ThreadPool độc lập trong RAM, gây lãng phí tài nguyên.

#### 2. Bản chất bên dưới (Under the Hood)
Từ `kotlinx.coroutines 1.6.0+`, toán tử `limitedParallelism(parallelism: Int)` được giới thiệu:
- **Không cấp phát ThreadPool mới**: Nó là một **Limiting Dispatcher** bọc bên ngoài `Dispatchers.IO` hoặc `Dispatchers.Default`.
- **Hàng đợi không khóa (Lock-free Queue)**: Nó duy trì một hàng đợi nội bộ. Khi số lượng tác vụ đang chạy đạt đến giới hạn `parallelism`, các tác vụ tiếp theo sẽ được xếp hàng và chỉ được đẩy vào pool worker bên dưới khi có một slot được giải phóng.
- **Thực thi tuần tự an toàn tuyệt đối với `limitedParallelism(1)`**: Tạo ra một luồng thực thi tuần tự (FIFO) tương tự như SingleThreadExecutor, nhưng **không giữ cố định bất kỳ thread vật lý nào**. Tác vụ 1 có thể chạy trên Thread A, tác vụ 2 có thể chạy trên Thread B, nhưng chúng **không bao giờ chạy đồng thời**!

#### 3. Mã nguồn minh họa
```kotlin
class TransactionLogger {
    // Dispatcher chỉ cho phép duy nhất 1 tác vụ ghi file tại một thời điểm
    // Thay thế hoàn toàn synchronized hoặc Mutex cho tác vụ I/O tuần tự!
    private val singleThreadDispatcher = Dispatchers.IO.limitedParallelism(1)

    // Dispatcher giới hạn tải ảnh đồng thời tối đa 4 tác vụ để không nghẽn băng thông
    private val imageDownloadDispatcher = Dispatchers.IO.limitedParallelism(4)

    suspend fun writeLog(entry: String) = withContext(singleThreadDispatcher) {
        // Đảm bảo thread-safety tuyệt đối mà không cần dùng Mutex hay ReentrantLock
        fileOutputStream.write(entry.toByteArray())
    }

    suspend fun downloadThumbnail(url: String) = withContext(imageDownloadDispatcher) {
        httpClient.download(url)
    }
}
```

> **Key Takeaway:** Sử dụng `Dispatchers.IO.limitedParallelism(1)` để đồng bộ hóa truy cập tài nguyên dùng chung mà không tốn chi phí blocking lock, và dùng `limitedParallelism(N)` để kiểm soát tải mà không lãng phí tài nguyên bộ nhớ.

---

### Câu 7: Tại sao truyền `SupervisorJob()` vào tham số context của `launch { }` con lại không có tác dụng cô lập lỗi?

#### 1. Đặt vấn đề
Đây là một trong những lỗi nghiêm trọng nhất trong thiết kế concurrency:
```kotlin
// SAI LẦM: Lập trình viên kỳ vọng child1 lỗi sẽ không làm sập child2
val scope = CoroutineScope(Dispatchers.Default)
scope.launch(SupervisorJob()) { // <--- VÔ TÁC DỤNG!
    val child1 = launch { throw RuntimeException("Error") }
    val child2 = launch { delay(1000) }
}
```

#### 2. Bản chất bên dưới (Under the Hood)
1. **Cơ chế ghi đè Job trong CoroutineContext**:
   Khi bạn gọi `scope.launch(SupervisorJob())`, một `SupervisorJob` được tạo ra làm context cho coroutine cha này.
2. **Tuy nhiên, `launch` builder luôn tự động tạo ra một `StandaloneCoroutine`**:
   `StandaloneCoroutine` nội bộ kế thừa từ `JobImpl` (chuẩn `Job`), và nó tự gán chính nó làm **Parent Job** cho tất cả các coroutine con sinh ra bên trong thân hàm (`child1`, `child2`).
3. **Cây quan hệ thực tế bên trong bộ nhớ**:
   ```
   [Scope] 
     │
     ▼
   [SupervisorJob()] (Nằm ở tham số truyền vào)
     │
     ▼
   [Parent Coroutine: StandaloneCoroutine - KIỂU JOB THƯỜNG!] ◄── LỖI Ở ĐÂY!
     │                                                     │
     ▼                                                     ▼
   [child1: Job thường] (FAIL)                           [child2: Job thường]
   ```
   - Khi `child1` lỗi $\rightarrow$ nó báo cáo lên cha trực tiếp của nó là `Parent Coroutine` (`JobImpl`).
   - `JobImpl` có cơ chế lan truyền lỗi hai chiều $\rightarrow$ lập tức hủy `child2` và hủy chính nó!
   - `SupervisorJob()` ở trên cùng chỉ bảo vệ `Scope` không bị hủy, nhưng **toàn bộ bên trong thân `launch` vẫn bị sập hoàn toàn**!

#### 3. Giải pháp chuẩn mực
Bắt buộc phải sử dụng `supervisorScope { }` builder để biến chính scope nội bộ thành một `SupervisorCoroutine`:
```kotlin
// RECOMMENDED PATTERN: Sử dụng supervisorScope để thiết lập ranh giới cô lập lỗi thực sự
val scope = CoroutineScope(Dispatchers.Default)
scope.launch {
    supervisorScope {
        launch { 
            // Child 1 lỗi sẽ được cô lập hoàn toàn tại đây
            throw RuntimeException("Child 1 failed") 
        }
        launch {
            // Child 2 vẫn tiếp tục chạy hoàn tất mà không bị hủy!
            delay(1000)
            println("Child 2 completed successfully")
        }
    }
}
```

> **Key Takeaway:** Không bao giờ truyền `SupervisorJob()` vào context của một coroutine con. Để cô lập lỗi giữa các coroutine anh em, luôn bọc chúng bên trong hàm `supervisorScope { }`.

---

### Câu 8: `CoroutineExceptionHandler` bắt được ngoại lệ ở đâu và tại sao không bắt được lỗi trong builder `async`?

#### 1. Đặt vấn đề
Nhiều kỹ sư thắc mắc tại sao đã khai báo `CoroutineExceptionHandler` nhưng ứng dụng vẫn bị crash khi chạy `async` hoặc khi gắn handler vào một coroutine con.

#### 2. Bản chất bên dưới (Under the Hood)

#### Cơ chế 1: Vị trí hợp lệ của `CoroutineExceptionHandler` (CEH)
CEH chỉ hoạt động như một **Uncaught Exception Handler cấp cuối cùng** (tương tự `Thread.setDefaultUncaughtExceptionHandler`).
- Coroutines tuân theo quy tắc: Một coroutine con **luôn ủy quyền xử lý ngoại lệ cho cha của nó**.
- Do đó, nếu bạn gắn CEH vào một coroutine con (`child`), CEH đó sẽ bị **bỏ qua hoàn toàn**, vì lỗi được chuyển thẳng lên cha!
- **Quy tắc:** CEH chỉ có tác dụng khi được gắn vào **Root Coroutine** (Coroutine trực tiếp của Scope) hoặc truyền vào tham số của `supervisorScope` / `CoroutineScope`.

```
Gắn CEH ở con (VÔ TÁC DỤNG):
Scope ──► Parent ──► Child (Gắn CEH ở đây) 
                      │
                      └──► [Ngoại lệ xảy ra] ──► Báo lỗi lên Parent ──► CRASH! (CEH bị bỏ qua)

Gắn CEH ở Root / Scope (HỢP LỆ):
Scope (Gắn CEH ở đây) ──► Parent ──► Child
  ▲                         │          │
  │                         └──◄───────┘ (Báo lỗi lên)
  └──► [CEH bắt được ngoại lệ an toàn]
```

#### Cơ chế 2: Tại sao `async` không kích hoạt `CoroutineExceptionHandler`?
- Builder `launch` trả về `Job`: Mục đích là "Fire-and-forget". Khi có lỗi không được try/catch, nó coi đây là ngoại lệ không bắt được (uncaught) và kích hoạt CEH hoặc làm crash ứng dụng.
- Builder `async` trả về `Deferred<T>`: Mục đích là trả về kết quả hoặc đóng gói thất bại.
- **Bản chất bên trong `Deferred`**: Khi tác vụ trong `async` ném ngoại lệ, `Deferred` sẽ **bắt giữ và đóng gói ngoại lệ đó vào trạng thái nội bộ của nó**. Ngoại lệ đó chỉ được giải phóng (re-thrown) khi và chỉ khi có ai đó gọi hàm `.await()`.
- Do ngoại lệ đã được đóng gói an toàn chờ gọi `await()`, nó không phải là "uncaught exception" tại thời điểm xảy ra $\rightarrow$ `CoroutineExceptionHandler` sẽ **không bao giờ được kích hoạt** bởi `async`!

#### 3. Mã nguồn minh họa
```kotlin
val handler = CoroutineExceptionHandler { _, exception ->
    println("Caught: $exception")
}

val scope = CoroutineScope(SupervisorJob() + handler)

// 1. Với launch: CEH kích hoạt thành công
scope.launch {
    throw RuntimeException("Lỗi từ launch được CEH bắt an toàn!")
}

// 2. Với async: CEH hoàn toàn bị bỏ qua!
val deferred = scope.async {
    throw RuntimeException("Lỗi từ async")
}

// Lỗi chỉ ném ra tại điểm gọi await():
scope.launch {
    try {
        deferred.await()
    } catch (e: Exception) {
        println("Bắt lỗi async thành công qua try/catch tại await: ${e.message}")
    }
}
```

> **Key Takeaway:** CEH chỉ dành cho `launch` ở cấp độ Root Coroutine. Với `async`, bắt buộc phải xử lý lỗi bằng `try/catch` bọc quanh lời gọi `.await()`.

---

### Câu 9: Cooperative Cancellation là gì? Làm sao để hủy kịp thời một vòng lặp tính toán nặng?

#### 1. Đặt vấn đề
Khi gọi `job.cancel()`, coroutine không dừng lại ngay lập tức như lệnh `Thread.stop()` của Java (lệnh này đã bị deprecated vì gây lỗi hỏng bộ nhớ). Coroutines hủy bỏ dựa trên cơ chế **hợp tác (Cooperative)**.

#### 2. Bản chất bên dưới (Under the Hood)
1. **Cancellation Checkpoint (Điểm kiểm tra hủy)**:
   Khi `cancel()` được gọi, trạng thái của `Job` chuyển sang `Cancelling`.
   Tuy nhiên, code trong coroutine vẫn tiếp tục chạy cho đến khi chạm vào một **điểm kiểm tra hủy**.
   Tất cả các hàm `suspend` tiêu chuẩn của thư viện (`delay`, `withContext`, `yield`, `await`) đều tự động kiểm tra trạng thái của Job trước và sau khi thực thi. Nếu Job đã bị hủy, chúng lập tức ném ra ngoại lệ **`CancellationException`**.
2. **Vấn đề với CPU-bound Loops**:
   Nếu coroutine đang chạy một vòng lặp tính toán thuần túy (không chứa bất kỳ hàm `suspend` nào), nó sẽ **không bao giờ bị hủy**, tiếp tục chiếm dụng CPU vô thời hạn dù Scope đã bị cancel!

#### 3. Ba giải pháp hủy kịp thời cho vòng lặp nặng

| Kỹ thuật | Cách thức hoạt động | Ưu điểm / Khi nào nên dùng |
|---|---|---|
| **`ensureActive()`** | Kiểm tra `job.isActive`. Nếu `false`, ném ngay `CancellationException`. | Nhẹ nhất, không đổi thread, kiểm tra tức thì ở mỗi chu kỳ lặp. |
| **`yield()`** | Vừa kiểm tra hủy, vừa chủ động **nhường quyền thực thi CPU** cho các coroutine khác trong pool nếu có. | Phù hợp cho vòng lặp tính toán rất nặng, tránh độc chiếm thread. |
| **`isActive`** | Thuộc tính Boolean. Kiểm tra bằng `while (isActive)`. | Cho phép thoát vòng lặp một cách mềm mại để thực hiện thêm logic dọn dẹp trước khi kết thúc. |

#### 4. Mã nguồn so sánh
```kotlin
// ANTI-PATTERN: Coroutine không thể bị hủy dù scope đã cancel!
fun CoroutineScope.computePrimesBad() = launch(Dispatchers.Default) {
    var num = 2
    while (num < 10_000_000) {
        // Tính số nguyên tố liên tục: Không có suspension point
        // Gọi job.cancel() bên ngoài thì vòng lặp này VẪN CHẠY TIẾP!
        if (isPrime(num)) println(num)
        num++
    }
}

// RECOMMENDED PATTERN: Hợp tác hủy với ensureActive() hoặc yield()
fun CoroutineScope.computePrimesGood() = launch(Dispatchers.Default) {
    var num = 2
    while (num < 10_000_000) {
        // Điểm kiểm tra: Nếu bị cancel -> ném CancellationException dừng ngay lập tức!
        ensureActive() 

        // Hoặc dùng yield() để nhường CPU cho các tác vụ khác:
        // yield()

        if (isPrime(num)) println(num)
        num++
    }
}
```

> **Key Takeaway:** Hủy trong coroutine là sự phối hợp hai chiều. Với các tác vụ CPU-bound không có hàm suspend, bắt buộc phải chèn `ensureActive()` hoặc `yield()` vào thân vòng lặp.

---

### Câu 10: Tại sao không thể gọi hàm `suspend` bình thường trong khối `finally` và cơ chế bảo vệ của `withContext(NonCancellable)` là gì?

#### 1. Đặt vấn đề
Khi một coroutine bị hủy, nó thường cần dọn dẹp tài nguyên trong khối `finally`:
```kotlin
try {
    performNetworkStream()
} finally {
    // Nếu gọi hàm suspend ở đây:
    socket.closeConnectionSuspending() // <--- NÉM CancellationException NGAY LẬP TỨC!
}
```

#### 2. Bản chất bên dưới (Under the Hood)
1. **Tại sao hàm suspend trong `finally` thất bại?**
   - Khi coroutine bước vào khối `finally` do bị hủy, trạng thái của `Job` hiện tại đã là **`Cancelling`**.
   - Mọi hàm `suspend` tiêu chuẩn khi bắt đầu thực thi đều có cơ chế bảo vệ: kiểm tra `coroutineContext[Job]?.isActive`.
   - Vì `isActive == false`, hàm `suspend` sẽ **từ chối thực thi và lập tức ném tiếp một `CancellationException`**!
   - Kết quả: Các lệnh dọn dẹp bất đồng bộ bên dưới (ghi log audit, đóng kết nối socket, lưu cache) bị bỏ qua hoàn toàn.
2. **Cơ chế hoạt động của `withContext(NonCancellable)`**:
   - `NonCancellable` là một đối tượng `Job` đặc biệt luôn luôn ở trạng thái `Active` (`isActive == true`).
   - Khi bọc code dọn dẹp trong `withContext(NonCancellable)`:
     ```kotlin
     public object NonCancellable : AbstractCoroutine<Unit>(EmptyCoroutineContext, true)
     ```
   - Context của khối lệnh tạm thời được thay thế bằng một Job không thể bị hủy. Các hàm `suspend` bên trong kiểm tra `isActive` sẽ nhận giá trị `true` và hoàn tất tác vụ dọn dẹp một cách an toàn.

#### 3. Mã nguồn minh họa
```kotlin
suspend fun downloadLargeFileAndSave(url: String, targetFile: File) {
    val tempFile = File.createTempFile("download", ".tmp")
    try {
        downloadStream(url, tempFile)
        tempFile.copyTo(targetFile, overwrite = true)
    } finally {
        // ĐẢM BẢO HOÀN TẤT DỌN DẸP BẤT ĐỒNG BỘ:
        withContext(NonCancellable) {
            // Dù coroutine cha đã bị hủy, tác vụ suspend dọn dẹp vẫn được chạy trọn vẹn
            tempFile.delete()
            analyticsService.sendCancellationMetricSuspending()
        }
    }
}
```

> [!CAUTION]
> Tuyệt đối không sử dụng `withContext(NonCancellable)` cho business logic thông thường hoặc các tác vụ kéo dài, vì nó vô hiệu hóa hoàn toàn khả năng kiểm soát vòng đời của Coroutines! Chỉ sử dụng nó độc quyền bên trong các khối `finally` để dọn dẹp tài nguyên.

---

## Bảng Tổng Kết Kiến Trúc Coroutines Nâng Cao

```
┌───────────────────────────┬──────────────────────────────────┬───────────────────────────────────────┐
| Khái niệm                 | Cơ chế dưới tầng máy ảo JVM      | Nguy cơ nếu hiểu sai                  |
├───────────────────────────┼──────────────────────────────────┼───────────────────────────────────────┤
| Structured Concurrency    | Cây phân cấp Job, cascade cancel | Rò rỉ coroutine chạy mồ côi (Leak)    |
| supervisorScope           | Job một chiều cô lập lỗi con     | Đổ vỡ toàn bộ màn hình khi 1 mục lỗi  |
| limitedParallelism(1)     | Lock-free Queue, chia sẻ Thread  | Tranh chấp file / SQLite corruption   |
| Cooperative Cancel        | Cancellation Checkpoints         | Vòng lặp CPU-bound chạy vô tận        |
| withContext(NonCancellable| Active-stub Job Context          | Rò rỉ file tạm / không đóng socket    |
└───────────────────────────┴──────────────────────────────────┴───────────────────────────────────────┘
```
