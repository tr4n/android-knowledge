# Chuyên Đề 02: Kotlin Flow, Backpressure & Vòng Đời Android

> **Tài liệu tham chiếu:** [Kotlin Flow Specification — JetBrains](https://kotlinlang.org/docs/flow.html) & [Lifecycle-aware data collection — Android Developers](https://developer.android.com/topic/libraries/architecture/coroutines#lifecycle-aware)  
> **Thư viện chuẩn:** `kotlinx-coroutines-core:1.8.0+` | `androidx.lifecycle:lifecycle-runtime-ktx:2.8.0+`  
> **Mục tiêu:** Phân tích bản chất luồng dữ liệu phản ứng (Reactive Stream), cấu trúc hàng đợi Channel, cơ chế kiểm soát áp lực ngược (Backpressure), tính bất biến Context Preservation và kỹ thuật thu thập Flow nhận biết vòng đời.

---

## Danh Mục Các Vấn Đề Kỹ Thuật Trọng Tâm

| STT | Vấn đề kỹ thuật cốt lõi | Khái niệm then chốt |
|---|---|---|
| **Câu 11** | [Kiến trúc tam giác `StateFlow` vs `SharedFlow` vs `Channel`](#câu-11-phân-biệt-bản-chất-kiến-trúc-tam-giác-stateflow-vs-sharedflow-vs-channel) | Cold vs Hot, Unicast (Queue) vs Multicast (Broadcast), State vs Event |
| **Câu 12** | [Khi nào bắt buộc dùng `Channel` thay vì `SharedFlow`?](#câu-12-khi-nào-bắt-buộc-dùng-channel-thay-vì-sharedflow) | One-time Events, Single-Consumer Delivery, Fan-out Worker Pattern |
| **Câu 13** | [Hiện tượng Backpressure & 4 chiến lược kiểm soát](#câu-13-hiện-tượng-backpressure-trong-flow-là-gì-phân-tích-4-chiến-lược-xử-lý) | Producer-Consumer Imbalance, Suspension, BufferOverflow, Conflation |
| **Câu 14** | [Phân tích sâu Flattening Operators](#câu-14-phân-biệt-sự-khác-biệt-bản-chất-giữa-các-flattening-operators-flatmapconcat-flatmapmerge-và-flatmaplatest) | Sequential (`flatMapConcat`), Concurrent (`flatMapMerge`), Cancelling (`flatMapLatest`) |
| **Câu 15** | [So sánh các toán tử kết hợp: `combine`, `zip`, `merge`](#câu-15-so-sánh-3-toán-tử-kết-hợp-luồng-combine-zip-và-merge) | Emission Triggers, Lockstep Pairing, Interleaving Timeline |
| **Câu 16** | [Nguyên lý Context Preservation Invariant](#câu-16-nguyên-lý-bất-biến-context-preservation-invariant-trong-flow-là-gì) | Upstream/Downstream Isolation, `withContext` Violation, Runtime Check |
| **Câu 17** | [Bản chất kênh đệm trung gian của `flowOn`](#câu-17-toán-tử-flowon-giải-quyết-bài-toán-chuyển-đổi-context-bằng-channel-đệm-ngầm-như-thế-nào) | Channel Fusion, Inter-coroutine Buffer, Context Switching |
| **Câu 18** | [Vấn nạn rò rỉ thu thập Flow trong Android Lifecycle](#câu-18-tại-sao-thu-thập-flow-bằng-lifecyclescopelaunch-thông-thường-lại-gây-rò-rỉ-tài-nguyên) | Background Execution, STOPPED State Leak, Fragment View Crashes |
| **Câu 19** | [Cơ chế hủy và tái kích hoạt của `repeatOnLifecycle`](#câu-19-repeatonlifecycle-hoạt-động-ra-sao-bên-dưới-và-khác-biệt-gì-so-với-flowwithlifecycle) | Lifecycle Observer, State Boundary, Relaunch Coroutine |
| **Câu 20** | [Mô hình sản xuất chuẩn: `WhileSubscribed(5000)` & `repeatOnLifecycle`](#câu-20-mô-hình-phối-hợp-sản-xuất-chuẩn-cơ-chế-hoạt-động-của-stateinwhilesubscribed5000-kết-hợp-với-repeatonlifecycle) | 5-second Grace Period, Configuration Change Preservation, Upstream Stop |

---

### Câu 11: Phân biệt bản chất kiến trúc tam giác: `StateFlow` vs `SharedFlow` vs `Channel`?

#### 1. Đặt vấn đề
Trong hệ sinh thái Kotlin Coroutines, cả 3 thành phần này đều hỗ trợ xử lý dữ liệu bất đồng bộ nhưng được thiết kế dựa trên các mô hình truyền thông (Communication Models) hoàn toàn khác biệt.

#### 2. Bản chất bên dưới (Under the Hood)

| Đặc tính kiến trúc | `StateFlow<T>` | `SharedFlow<T>` | `Channel<T>` |
|---|---|---|---|
| **Mô hình truyền thông** | **Multicast** (Broadcast tới tất cả collector) | **Multicast** (Broadcast tới tất cả collector) | **Unicast** (Hàng đợi điểm-điểm: 1 item chỉ gửi tới **đúng 1 receiver**) |
| **Cold hay Hot?** | **Hot** (Tồn tại độc lập với collector) | **Hot** (Tồn tại độc lập với collector) | **Hot** (Dữ liệu có thể được đẩy vào ngay cả khi chưa có người nhận) |
| **Giá trị ban đầu** | **Bắt buộc** có (`initialValue`) | Không bắt buộc | Không có khái niệm giá trị ban đầu |
| **Lưu trữ trạng thái** | Luôn giữ giá trị hiện tại (`value`) | Không giữ trạng thái, trừ khi cấu hình `replay > 0` | Không giữ trạng thái, hoạt động như hàng đợi FIFO |
| **Khả năng Conflation** | **Luôn luôn conflate** (dùng `equals()`, nếu giá trị mới giống cũ thì không phát) | Tùy biến (mặc định không conflate) | Không conflate (trừ khi dùng `Channel.CONFLATED`) |
| **Mục đích thiết kế** | Đại diện cho **UI State** (Current State) | Đại diện cho **Event Stream** hoặc dữ liệu phát sóng đa hướng | Giao tiếp giữa các Coroutines (**Work Pipeline / Job Queue**) |

```
StateFlow & SharedFlow (Multicast / Broadcast):
Producer ──► [Buffer/State] ──┬──► Collector A (Nhận đủ)
                              ├──► Collector B (Nhận đủ)
                              └──► Collector C (Nhận đủ)

Channel (Unicast / Point-to-Point Queue):
Producer ──► [FIFO Queue]   ──┬──► Worker 1 (Lấy Item 1)
                              ├──► Worker 2 (Lấy Item 2)
                              └──► Worker 3 (Lấy Item 3)
                              (Không worker nào nhận trùng item của nhau!)
```

> **Key Takeaway:** `StateFlow` dùng cho trạng thái (State: "Trang web đang ở trang 2"), `SharedFlow` dùng cho luồng sự kiện phát sóng ("Có thông báo hệ thống mới tới tất cả người dùng"), và `Channel` dùng cho hàng đợi xử lý công việc ("Gửi tác vụ A cho một trong các worker xử lý").

---

### Câu 12: Khi nào bắt buộc dùng `Channel` thay vì `SharedFlow`?

#### 1. Đặt vấn đề
Nhiều kỹ sư sử dụng `SharedFlow(replay = 0)` để xử lý các sự kiện 1 lần (One-time events như: Navigation, Hiển thị Snackbar thông báo, Mở màn hình xác thực). Tuy nhiên, cách này tiềm ẩn rủi ro mất mát sự kiện (Event Loss) nghiêm trọng.

#### 2. Bản chất bên dưới (Under the Hood)
1. **Rủi ro mất sự kiện của `SharedFlow(replay = 0)`**:
   - `SharedFlow` là cơ chế phát sóng tức thời (Hot Broadcast).
   - Nếu ViewModel phát ra một sự kiện (ví dụ: `ShowToast`) vào thời điểm Activity/Fragment đang trong quá trình xoay màn hình (Configuration Change) hoặc chưa kịp subscribe:
   - Sự kiện đó sẽ **bị rơi vào hư không (dropped)** và biến mất vĩnh viễn!
2. **Cơ chế đệm bảo toàn của `Channel`**:
   - `Channel(Channel.BUFFERED)` sở hữu một hàng đợi đệm nội bộ (Queue buffer).
   - Khi ViewModel đẩy một Event vào Channel, Event đó nằm an toàn trong hàng đợi.
   - Khi UI hoàn tất khởi tạo và bắt đầu `receiveAsFlow().collect { }`, nó sẽ lấy đúng Event đang chờ trong hàng đợi ra xử lý.
   - **Mô hình tiêu thụ 1 lần (Single-Consumer Guarantee)**: Một Event được lấy ra khỏi Channel sẽ bị xóa khỏi hàng đợi, đảm bảo không bao giờ bị xử lý trùng lặp khi xoay màn hình.

#### 3. Mã nguồn minh họa
```kotlin
// MODEL UI EFFECT SỬ DỤNG CHANNEL:
sealed interface UiEffect {
    data class ShowSnackbar(val message: String) : UiEffect
    data class NavigateToDetail(val itemId: String) : UiEffect
}

class ProductViewModel : ViewModel() {
    // Channel đảm bảo không bao giờ mất sự kiện dù UI chưa kịp lắng nghe
    private val _effectChannel = Channel<UiEffect>(capacity = Channel.BUFFERED)
    val effectFlow = _effectChannel.receiveAsFlow()

    fun onCheckoutClicked() {
        viewModelScope.launch {
            // Sự kiện được xếp hàng an toàn, chỉ tiêu thụ đúng 1 lần
            _effectChannel.send(UiEffect.ShowSnackbar("Đặt hàng thành công!"))
        }
    }
}
```

> **Key Takeaway:** Sử dụng `Channel.receiveAsFlow()` cho các One-time Actions/Side-Effects cần bảo đảm gửi đến đích 100% và chỉ thực thi đúng 1 lần. Sử dụng `SharedFlow` khi cần truyền phát dữ liệu đến nhiều subscriber cùng lúc.

---

### Câu 13: Hiện tượng Backpressure trong Flow là gì? Phân tích 4 chiến lược xử lý?

#### 1. Đặt vấn đề
**Backpressure** (Áp lực ngược) xảy ra khi tốc độ phát dữ liệu của bên sản xuất (**Producer / Upstream**) nhanh hơn tốc độ xử lý của bên tiêu thụ (**Consumer / Downstream**). Ví dụ: Cảm biến phát tọa độ 60 lần/giây, nhưng tác vụ ghi vào SQLite mất 100ms cho mỗi bản ghi. Nếu không kiểm soát, hàng đợi bộ nhớ sẽ phình to và dẫn đến `OutOfMemoryError`.

#### 2. Bản chất 4 chiến lược kiểm soát Backpressure trong Kotlin Flow

```
                      PRODUCER (Phát 100 items/giây)
                                  │
                                  ▼
┌────────────────────────────────────────────────────────────────────────┐
│                        4 CHIẾN LƯỢC BACKPRESSURE                       │
│                                                                        │
│ 1. SUSPENSION:  Tạm ngưng Producer cho đến khi Consumer xong           │
│                 Producer ──► [Chờ] ──► Consumer                        │
│                                                                        │
│ 2. BUFFER:      Lưu vào hàng đợi đệm có giới hạn                       │
│                 Producer ──► [ [1] [2] [3] ] ──► Consumer              │
│                 Chính sách đầy: SUSPEND, DROP_OLDEST, DROP_LATEST      │
│                                                                        │
│ 3. CONFLATE:    Tự động bỏ qua các giá trị trung gian                  │
│                 Producer: 1, 2, 3 ──► [3] ──► Consumer (Chỉ lấy 3)     │
│                                                                        │
│ 4. LATEST:      Hủy tác vụ xử lý cũ của Consumer để chạy giá trị mới   │
│                 Consumer đang xử lý 1 ──► Bị Cancel ──► Xử lý 2        │
└────────────────────────────────────────────────────────────────────────┘
```

1. **Chiến lược Tạm ngưng (Suspension / Rendezvous)**:
   - Mặc định của Cold Flow. Lời gọi `emit()` là một hàm `suspend`.
   - Producer sẽ bị treo (suspend) tại dòng `emit()` cho đến khi Consumer hoàn thành khối lệnh trong `collect { }`.
   - **Đánh giá:** An toàn bộ nhớ tuyệt đối, nhưng làm chậm tốc độ tổng thể của Producer.
2. **Chiến lược Bộ đệm (`buffer`)**:
   - Tách rời Producer và Consumer sang hai Coroutine riêng biệt thông qua một Channel đệm.
   - Cú pháp: `.buffer(capacity = 64, onBufferOverflow = BufferOverflow.DROP_OLDEST)`.
   - Các chính sách khi tràn bộ đệm:
     - `BufferOverflow.SUSPEND`: Tạm dừng Producer khi đệm đầy.
     - `BufferOverflow.DROP_OLDEST`: Bỏ giá trị cũ nhất trong đệm để nhét giá trị mới vào.
     - `BufferOverflow.DROP_LATEST`: Bỏ qua giá trị vừa phát, giữ nguyên các giá trị đang có trong đệm.
3. **Chiến lược Gộp dữ liệu (`conflate`)**:
   - Là trường hợp đặc biệt của buffer với cấu hình: `buffer(capacity = 1, onBufferOverflow = BufferOverflow.DROP_OLDEST)`.
   - Nếu Consumer đang bận xử lý, toàn bộ các giá trị trung gian phát ra từ Producer sẽ bị ghi đè, Consumer xong việc sẽ nhận ngay giá trị mới nhất.
4. **Chiến lược Hủy và chạy lại (`collectLatest`)**:
   - Khi Producer phát ra giá trị mới trong lúc Consumer vẫn đang xử lý giá trị cũ:
   - Coroutine xử lý giá trị cũ của Consumer sẽ bị **hủy bỏ ngay lập tức (Cancel)**, và một coroutine mới được khởi động để xử lý giá trị vừa nhận.

#### 3. Mã nguồn minh họa
```kotlin
// Áp dụng conflate() cho thanh tiến trình tải file:
downloadProgressFlow() // Phát 1%, 2%, 3%... liên tục
    .conflate()        // UI vẽ chậm thì bỏ qua các % trung gian
    .collect { progress ->
        renderProgressBar(progress) // Không bao giờ bị lag UI
    }

// Áp dụng collectLatest cho chức năng tìm kiếm:
searchQueryFlow
    .debounce(300)
    .collectLatest { query ->
        // Nếu user gõ tiếp ký tự mới, API call của từ khóa trước bị CANCEL ngay!
        val results = searchApi.query(query)
        displayResults(results)
    }
```

> **Key Takeaway:** Với UI cập nhật liên tục (GPS, Animation, Progress), luôn ưu tiên `conflate()` hoặc `collectLatest` để loại bỏ độ trễ tồn đọng và giữ cho giao diện luôn phản ánh trạng thái mới nhất.

---

### Câu 14: Phân biệt sự khác biệt bản chất giữa các Flattening Operators: `flatMapConcat`, `flatMapMerge` và `flatMapLatest`?

#### 1. Đặt vấn đề
Khi một Flow phát ra các phần tử, và mỗi phần tử đó lại chuyển hóa thành một Flow con (Flow of Flows), chúng ta cần làm phẳng (flatten) chúng thành một Flow duy nhất.

#### 2. Bản chất bên dưới (Under the Hood)

| Operator | Cơ chế hoạt động | Tính chất đồng thời (Concurrency) | Thứ tự dữ liệu đầu ra |
|---|---|---|---|
| **`flatMapConcat`** | **Tuần tự 100%**: Thu thập toàn bộ dữ liệu từ Flow con hiện tại cho đến khi nó kết thúc (`complete`), sau đó mới bắt đầu thu thập Flow con tiếp theo. | $N = 1$ (Hoàn toàn tuần tự, không có song song). | Bảo toàn tuyệt đối thứ tự phát xạ. |
| **`flatMapMerge`** | **Song song đồng thời**: Thu thập từ nhiều Flow con cùng một lúc (cấu hình qua tham số `concurrency: Int`, mặc định 16). | $N \le 16$ (Đồng thời nhiều Flow con). | Các phần tử phát ra từ các Flow con bị xen kẽ (interleaved) tùy theo tốc độ hoàn thành. |
| **`flatMapLatest`** | **Chuyển đổi hủy bỏ**: Ngay khi Flow cha phát ra một phần tử mới, nó **hủy bỏ (cancel)** ngay lập tức Flow con trước đó và chuyển sang thu thập Flow con mới tạo. | $N = 1$ tại một thời điểm (Chỉ giữ duy nhất Flow con mới nhất). | Chỉ quan tâm kết quả của phần tử phát mới nhất. |

```
flatMapConcat (Tuần tự):
Flow 1: ───A1───A2───|
Flow 2:              ───B1───B2───| (Phải đợi Flow 1 xong mới chạy)

flatMapMerge (Song song):
Flow 1: ───A1───────A2───|
Flow 2: ──────B1───────B2───|
Output: ───A1──B1───A2─B2───| (Xen kẽ đồng thời)

flatMapLatest (Hủy tác vụ cũ):
Flow 1: ───A1───(Gặp item B -> Cancel A) 
Flow 2:         ───B1───B2───|
```

> **Key Takeaway:** Dùng `flatMapConcat` khi các tác vụ phải chạy tuần tự có thứ tự nghiêm ngặt; dùng `flatMapMerge` khi cần tải dữ liệu song song từ nhiều nguồn độc lập; dùng `flatMapLatest` cho luồng thao tác người dùng (User-driven events như search, filter, tab-switching).

---

### Câu 15: So sánh 3 toán tử kết hợp luồng: `combine`, `zip` và `merge`?

#### 1. Đặt vấn đề
Khi cần gom nhiều luồng dữ liệu độc lập thành một nguồn dữ liệu tổng hợp để cấp phát cho UI hoặc logic xử lý.

#### 2. Bản chất bên dưới (Under the Hood)

```
combine:
Flow A:  ──1────────2──────────3────►
Flow B:  ────"A"─────────"B"────────►
Output:  ────(1,"A")─(2,"A")─(2,"B")─(3,"B")► 
(Mỗi khi A hoặc B đổi -> Phát cặp mới nhất!)

zip:
Flow A:  ──1────────2──────────3────►
Flow B:  ────"A"─────────"B"────────►
Output:  ────(1,"A")─────(2,"B")────►
(Ghép cặp 1-1 đối ứng, 3 bị treo vì thiếu đối tác!)

merge:
Flow A:  ──1────────────3───────────►
Flow B:  ──────2────────────4───────►
Output:  ──1───2────────3───4───────►
(Trộn chung vào 1 luồng, cùng kiểu dữ liệu T)
```

1. **`combine(flowA, flowB) { a, b -> ... }`**:
   - **Điều kiện phát đầu tiên:** Chờ cho đến khi **cả 2 flow đều đã phát ít nhất 1 giá trị**.
   - **Hành vi tiếp theo:** Bất cứ khi nào **Flow A hoặc Flow B** phát giá trị mới, hàm biến đổi sẽ lập tức chạy lại với giá trị mới đó kết hợp với **giá trị mới nhất của luồng còn lại**.
   - **Use Case:** Form Validation (Email hợp lệ + Mật khẩu hợp lệ $\rightarrow$ Nút Đăng nhập Enabled), Filter + Search Keyword.
2. **`flowA.zip(flowB) { a, b -> ... }`**:
   - **Cơ chế ghép cặp nghiêm ngặt (Lockstep 1-1):** Phần tử thứ $i$ của Flow A **bắt buộc phải ghép đôi** với phần tử thứ $i$ của Flow B.
   - Nếu Flow A phát 10 phần tử nhưng Flow B mới phát 2 phần tử, các phần tử từ 3 đến 10 của Flow A sẽ bị giữ lại trong bộ đệm chờ đợi.
   - **Thời điểm hoàn thành:** Khi **một trong hai luồng hoàn tất**, toàn bộ luồng kết hợp sẽ dừng lại.
   - **Use Case:** Ghép danh sách dữ liệu từ hai API có cấu trúc mảng tương đồng.
3. **`merge(flowA, flowB)`**:
   - Yêu cầu Flow A và Flow B phải **cùng kiểu dữ liệu `T`**.
   - Không thực hiện ghép cặp, chỉ đơn thuần lắng nghe cả hai luồng và chuyển tiếp bất kỳ phần tử nào phát ra vào luồng chung.
   - **Use Case:** Hợp nhất luồng click từ nhiều nút khác nhau, hoặc gộp sự kiện refresh từ Swipe-to-refresh và FloatingActionButton.

> **Key Takeaway:** `combine` giữ trạng thái mới nhất của đa nguồn; `zip` yêu cầu đồng bộ thứ tự 1-1; `merge` gộp chung nhiều nguồn cùng kiểu.

---

### Câu 16: Nguyên lý bất biến Context Preservation Invariant trong Flow là gì?

#### 1. Đặt vấn đề
Tại sao đoạn code tưởng chừng rất hợp lý sau đây lại ném ra ngoại lệ `IllegalStateException` ngay khi vừa chạy?
```kotlin
// ANTI-PATTERN: Vi phạm nghiêm trọng nguyên lý Context Preservation
fun fetchUserData(): Flow<UserData> = flow {
    withContext(Dispatchers.IO) { // <--- CRASH TẠI ĐÂY!
        val data = apiService.getUser()
        emit(data) // IllegalStateException: Flow invariant is violated!
    }
}
```

#### 2. Bản chất bên dưới (Under the Hood)
1. **Định nghĩa nguyên lý Context Preservation (Bảo toàn ngữ cảnh)**:
   - Trong thiết kế Kotlin Flow: **Khối thu thập dữ liệu (`collect { }`) phải luôn luôn kiểm soát `CoroutineContext` thực thi của toàn bộ chuỗi Flow**.
   - Khối phát dữ liệu thượng nguồn (`flow { }` builder) **không bao giờ được phép tự ý thay đổi `CoroutineContext`** mà bên hạ nguồn đang dùng để gọi `collect`.
2. **Cơ chế kiểm tra tại Runtime**:
   - Bên trong hàm `emit()`, Flow Runtime kiểm tra:
     ```kotlin
     currentContext = coroutineContext
     if (currentContext[Job] !== collectorJob || currentContext[ContinuationInterceptor] !== collectorDispatcher) {
         throw IllegalStateException("Flow invariant is violated: Emission from another context...")
     }
     ```
   - Khi bạn bọc `emit()` trong `withContext(Dispatchers.IO)`, `ContinuationInterceptor` bị đổi sang `Dispatchers.IO`, trong khi downstream có thể đang chạy trên `Dispatchers.Main`. Runtime phát hiện sự vi phạm này và ném ngoại lệ ngay lập tức để bảo vệ an toàn luồng!

> **Key Takeaway:** Không bao giờ gọi `withContext` bên trong thân hàm `flow { }` builder. Để chuyển đổi luồng cho upstream, bắt buộc phải dùng toán tử `flowOn()`.

---

### Câu 17: Toán tử `flowOn` giải quyết bài toán chuyển đổi context bằng Channel đệm ngầm như thế nào?

#### 1. Đặt vấn đề
Nếu không được dùng `withContext`, làm thế nào để thực hiện tác vụ nặng trên `Dispatchers.IO` trong khi vẫn bảo đảm thu thập kết quả an toàn trên `Dispatchers.Main`?

#### 2. Bản chất bên dưới (Under the Hood)
Toán tử `flowOn(Dispatcher)` không đổi context trực tiếp tại chỗ, mà nó thực hiện **phân tách luồng thông qua một Channel trung gian (Channel Fusion)**:

```
┌────────────────────────────────────────────────────────┐
│                      flowOn Pipeline                   │
│                                                        │
│  flow {                                                │
│      emit(readDatabase()) // Chạy trên Dispatchers.IO  │
│  }                                                     │
│  .flowOn(Dispatchers.IO) ◄── RANH GIỚI PHÂN TÁCH       │
│           │                                            │
│           ▼ [Internal Buffered Channel]                │
│           │                                            │
│  .collect {                                            │
│      updateUI(it)         // Chạy trên Dispatchers.Main│
│  }                                                     │
└────────────────────────────────────────────────────────┘
```

1. **Khởi tạo Coroutine độc lập cho Upstream**:
   - `flowOn` khởi chạy một coroutine riêng biệt dành riêng cho khối upstream nằm phía trên nó, chạy với Dispatcher được chỉ định (ví dụ `Dispatchers.IO`).
2. **Cầu nối Channel không khóa**:
   - Dữ liệu được upstream `emit()` sẽ được ghi vào một `Channel` đệm nội bộ.
3. **Downstream thu thập dữ liệu độc lập**:
   - Coroutine của downstream (nơi gọi `collect`) tiếp tục chạy trên ngữ cảnh ban đầu của nó (ví dụ `Dispatchers.Main`) và đọc dữ liệu từ Channel ra.
   - Do hai bên chạy trên hai Coroutine tách biệt giao tiếp qua Channel, quy tắc bảo toàn ngữ cảnh Context Preservation được giữ vững 100%!
4. **Hiệu ứng chỉ tác động ngược dòng (Upstream only)**:
   - `flowOn` chỉ thay đổi context cho các toán tử **nằm phía trước nó**. Nó không có bất kỳ tác động nào lên các toán tử nằm phía sau nó!

```kotlin
flowOf(1, 2, 3)
    .map { calculate(it) }     // Chạy trên Dispatchers.Default
    .flowOn(Dispatchers.Default)
    .filter { filterLog(it) }  // Chạy trên Dispatchers.IO
    .flowOn(Dispatchers.IO)
    .collect { updateUi(it) }  // Chạy trên Dispatchers.Main (hoặc context của scope gọi collect)
```

> **Key Takeaway:** `flowOn` chia chuỗi pipeline thành các đoạn thực thi trên các ThreadPool khác nhau thông qua hàng đợi Channel đệm, chỉ tác động ngược lên thượng nguồn (upstream).

---

### Câu 18: Tại sao thu thập Flow bằng `lifecycleScope.launch` thông thường lại gây rò rỉ tài nguyên khi app vào background?

#### 1. Đặt vấn đề
Rất nhiều dự án Android sử dụng cú pháp sau trong Activity hoặc Fragment:
```kotlin
// ANTI-PATTERN: Thu thập Flow không an toàn theo vòng đời
class LocationActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        lifecycleScope.launch {
            locationTracker.getLocationUpdates().collect { location ->
                updateMap(location)
            }
        }
    }
}
```

#### 2. Bản chất bên dưới (Under the Hood)
1. **Cơ chế của `lifecycleScope`**:
   - `lifecycleScope` được liên kết với vòng đời của Activity/Fragment.
   - Coroutine này chỉ bị hủy (`cancel()`) khi Activity/Fragment rơi vào trạng thái **`DESTROYED`**.
2. **Hậu quả khi ứng dụng rơi vào Background (`STOPPED`)**:
   - Khi người dùng nhấn nút Home hoặc chuyển sang ứng dụng khác, Activity chuyển sang trạng thái `STOPPED`.
   - Màn hình giao diện UI hoàn toàn không còn hiển thị cho người dùng.
   - **Tuy nhiên, `lifecycleScope.launch` vẫn tiếp tục chạy ngầm!**
   - Vòng lặp `collect` vẫn tiếp tục yêu cầu phần cứng GPS định vị, tiếp tục nhận gói tin Socket mạng, tiêu hao băng thông 4G/5G và ngốn pin nghiêm trọng.
3. **Nguy cơ Crash với Fragment View**:
   - Trong Fragment, vòng đời của View (`viewLifecycleOwner`) kết thúc trước Fragment lifecycle.
   - Nếu thu thập Flow cập nhật giao diện trong khi View đã bị hủy $\rightarrow$ ứng dụng lập tức văng lỗi `NullPointerException` hoặc `IllegalStateException`!

> **Key Takeaway:** `lifecycleScope.launch` chỉ an toàn để tránh leak Activity khi bị destroy hoàn toàn, nhưng **hoàn toàn không an toàn** khi ứng dụng tạm ẩn vào background.

---

### Câu 19: `repeatOnLifecycle` hoạt động ra sao bên dưới và khác biệt gì so với `flowWithLifecycle`?

#### 1. Đặt vấn đề
Để khắc phục hoàn toàn vấn nạn chạy ngầm khi app ở background, Google giới thiệu API chuẩn mực: `repeatOnLifecycle`.

#### 2. Bản chất bên dưới (Under the Hood)
`repeatOnLifecycle(Lifecycle.State.STARTED)` hoạt động theo cơ chế **Hủy bỏ và Tái khởi động tự động (Cancel and Relaunch)**:

```
Activity State:    CREATED ──► STARTED ──► RESUMED ──► PAUSED ──► STOPPED ──► DESTROYED
                                  │                                  │
repeatOnLifecycle(STARTED):       ├──► [KHỞI CHẠY COROUTINE MỚI]     │
                                  │    - Bắt đầu collect GPS         │
                                  │                                  │
                                  │                                  ├──► [HỦY COROUTINE NGAY!]
                                  │                                  │    - Dừng hoàn toàn GPS
                                  │                                  │    - Giải phóng RAM/Pin
```

1. **Cơ chế nội bộ**:
   - `repeatOnLifecycle` đăng ký một `LifecycleEventObserver` vào Lifecycle của component.
   - Khi sự kiện `ON_START` xảy ra: Nó tự động khởi chạy một coroutine con mới và thực thi khối lệnh thu thập Flow.
   - Khi sự kiện `ON_STOP` xảy ra: Nó **lập tức cancel coroutine con đó**. Việc cancel này lan truyền lên upstream Flow, khiến Producer ngừng hoàn toàn việc phát dữ liệu!
   - Nếu người dùng mở lại app (`ON_START` lần nữa): Nó lại **tạo một coroutine mới toanh** và bắt đầu thu thập lại từ đầu.
2. **So sánh `repeatOnLifecycle` vs `flowWithLifecycle`**:
   - **`repeatOnLifecycle`**: Là một hàm `suspend` nhận vào một lambda block. Phù hợp khi cần thu thập **nhiều Flow cùng lúc** bên trong một scope duy nhất:
     ```kotlin
     viewLifecycleOwner.lifecycleScope.launch {
         viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
             launch { flowA.collect { ... } }
             launch { flowB.collect { ... } }
         }
     }
     ```
   - **`flowWithLifecycle`**: Là một toán tử mở rộng (Flow Operator) bọc bên ngoài một Flow đơn lẻ. Bên dưới nó sử dụng chính `repeatOnLifecycle`, tiện lợi cho cú pháp chuỗi (Chaining) khi chỉ cần collect 1 Flow duy nhất:
     ```kotlin
     userFlow
         .flowWithLifecycle(viewLifecycleOwner.lifecycle, Lifecycle.State.STARTED)
         .onEach { updateUi(it) }
         .launchIn(viewLifecycleOwner.lifecycleScope)
     ```

> **Key Takeaway:** `repeatOnLifecycle` chủ động ngắt hoàn toàn kết nối thu thập khi UI vào background và kết nối lại khi UI hiển thị, là tiêu chuẩn vàng để bảo vệ pin và tài nguyên hệ thống.

---

### Câu 20: Mô hình phối hợp sản xuất chuẩn: Cơ chế hoạt động của `stateIn(WhileSubscribed(5000))` kết hợp với `repeatOnLifecycle`?

#### 1. Đặt vấn đề
Trong mô hình kiến trúc chuẩn Clean Architecture:
- ViewModel chuyển đổi Cold Flow từ Data Layer thành Hot `StateFlow` thông qua toán tử `stateIn`.
- UI thu thập `StateFlow` này bằng `repeatOnLifecycle(STARTED)` (hoặc `collectAsStateWithLifecycle()` trong Jetpack Compose).
- Bài toán hóc búa xuất hiện khi thiết bị **xoay màn hình (Configuration Change)**: Activity cũ bị `DESTROY`, Activity mới được tạo trong vòng vài trăm mili-giây. Liệu upstream Flow ở ViewModel có bị dừng và restart lại từ đầu không?

#### 2. Bản chất bên dưới (Under the Hood)
Để giải quyết hoàn hảo bài toán này, Google thiết kế chính sách: **`SharingStarted.WhileSubscribed(5000)`**:

```
                       CHU TRÌNH XOAY MÀN HÌNH (CONFIGURATION CHANGE)
                       
Timeline: ────────(0ms)──────────────(100ms)────────────────────(400ms)────────────────►
Activity cũ:     [ON_STOP]
                    │
                    ▼ Collector hủy
ViewModel:       Số Subscribers = 0
                    │
                    ├──► [KÍCH HOẠT CỬA SỔ AN TOÀN 5 GIÂY (5-SECOND GRACE PERIOD)]
                    │    - Upstream Flow VẪN TIẾP TỤC CHẠY NGẦM!
                    │    - Chưa dừng vội!
                    │
Activity mới:                              [ON_START]
                                               │
                                               ▼ Collector mới kết nối lại
ViewModel:                                  Số Subscribers = 1
                                               │
                                               └──► Hủy bộ đếm 5 giây ──► Upstream chạy liền mạch!
```

1. **Cơ chế Cửa sổ hoãn hủy 5 giây (5-Second Grace Period)**:
   - Khi Activity cũ bị xoay, nó rơi vào `STOPPED` $\rightarrow$ `repeatOnLifecycle` hủy coroutine thu thập $\rightarrow$ Số lượng subscriber của `StateFlow` giảm về `0`.
   - Nhờ có cấu hình `stopTimeoutMillis = 5000L`, `WhileSubscribed` **không dừng upstream ngay lập tức**. Nó khởi động một bộ đếm thời gian trễ 5 giây.
   - Khi Activity mới vừa được tạo xong và bước vào `STARTED` (thường chỉ mất 100ms - 300ms), nó lập tức subscribe lại vào `StateFlow`.
   - Số lượng subscriber tăng lại từ `0` lên `1` $\rightarrow$ `WhileSubscribed` lập tức **hủy bộ đếm 5 giây**.
   - **Kết quả:** Upstream Flow không hề bị gián đoạn, không gọi lại API mạng, không query lại Database, dữ liệu hiển thị liên tục không bị giật lag!
2. **Kịch bản người dùng thoát ứng dụng thực sự**:
   - Người dùng bấm nút Home: Số subscriber về `0`.
   - Sau 5 giây trôi qua mà không có subscriber nào kết nối lại:
   - `WhileSubscribed` chính thức phát tín hiệu hủy upstream coroutine $\rightarrow$ ngắt kết nối Network, GPS và DB để bảo vệ pin thiết bị triệt để.

#### 3. Mã nguồn kiến trúc chuẩn mực

```kotlin
// 1. DATA LAYER: Cold Flow truy vấn dữ liệu từ Network / Database
class LocationRepository(private val client: FusedLocationClient) {
    fun streamLocation(): Flow<LocationPoint> = callbackFlow {
        val callback = object : LocationCallback() {
            override fun onLocationResult(result: LocationResult) {
                trySend(result.lastLocation.toPoint())
            }
        }
        client.requestUpdates(callback)
        awaitClose { client.removeUpdates(callback) } // Giải phóng khi upstream dừng!
    }
}

// 2. VIEWMODEL LAYER: Chuyển đổi thành StateFlow với WhileSubscribed(5000)
class MapViewModel(repository: LocationRepository) : ViewModel() {
    val locationUiState: StateFlow<LocationPoint?> = repository.streamLocation()
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(stopTimeoutMillis = 5000L),
            initialValue = null
        )
}

// 3. UI LAYER (COMPOSE): Thu thập an toàn theo vòng đời
@Composable
fun MapScreen(viewModel: MapViewModel) {
    // collectAsStateWithLifecycle bên dưới sử dụng chính repeatOnLifecycle(STARTED)!
    val locationState by viewModel.locationUiState.collectAsStateWithLifecycle()

    locationState?.let { location ->
        MapView(coordinates = location)
    }
}
```

> **Key Takeaway:** Cặp đôi hoàn hảo `SharingStarted.WhileSubscribed(5000)` tại ViewModel và `repeatOnLifecycle(STARTED)` (hoặc `collectAsStateWithLifecycle`) tại UI là tiêu chuẩn vàng xử lý trọn vẹn hai bài toán: vừa bảo toàn luồng dữ liệu qua Configuration Changes, vừa ngắt hoàn toàn tiêu thụ tài nguyên khi người dùng rời màn hình.

---

## Bảng Tổng Kết Kiến Trúc Kotlin Flow & Lifecycle

```
┌─────────────────────────────────┬────────────────────────────────────────┬───────────────────────────────────────┐
| Khái niệm                       | Bản chất bên dưới                      | Kịch bản ứng dụng tối ưu              |
├─────────────────────────────────┼────────────────────────────────────────┼───────────────────────────────────────┤
| StateFlow                       | Hot Multicast, Conflated, Initial Val  | Quản lý UI State trong ViewModel      |
| Channel                         | Hot Unicast, Point-to-Point Queue      | One-time Navigation / Snackbar Events |
| conflate()                      | Buffer size 1, drop oldest             | Sensor / Progress / Fast Stream       |
| flatMapLatest                   | Cancel previous inner flow on new emit | Search-as-you-type / Tab filtering    |
| flowOn                          | Tách Coroutine qua Buffered Channel    | Offload DB/Network sang IO Dispatcher |
| repeatOnLifecycle               | Cancel coroutine khi STOPPED, restart  | Thu thập Flow an toàn trên Android UI |
| WhileSubscribed(5000)           | Grace period 5 giây khi 0 subscriber   | Sống sót qua xoay màn hình (Rotation) |
└─────────────────────────────────┴────────────────────────────────────────┴───────────────────────────────────────┘
```
