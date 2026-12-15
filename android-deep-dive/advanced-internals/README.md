# Chuyên Đề Kiến Trúc & Kỹ Thuật Chuyên Sâu: Android Modern Internals

> **Phạm vi nghiên cứu:** Kotlin Coroutines Internals, Dispatchers Architecture, Exception Handling, Reactive Flow, Backpressure Controls, Lifecycle-aware State Collection, Jetpack Compose 3 Phases, Smart Recomposition, MVCC Snapshot System, Skiko/Skia Graphics Pipeline, Stability System (@Stable, @Immutable) và Cạm bẫy hiệu năng.  
> **Nguyên tắc biên soạn:** Phân tích trực diện dựa trên hệ thống các câu hỏi kỹ thuật cốt lõi hay gặp nhất, giải thích bằng ngôn ngữ đơn giản, dễ hiểu, trực quan, tập trung vào bản chất máy ảo JVM, mô hình bộ nhớ, cơ chế điều phối luồng hệ điều hành và luồng vận hành thực tế.

---

## 1. Cấu Trúc Toàn Bộ Chuyên Đề

Toàn bộ hệ thống kiến thức được chia tách thành 5 tài liệu chuyên đề độc lập, đi sâu từ tầng nền tảng concurrency đến các mô hình đồ họa và hiệu năng runtime trong Jetpack Compose:

```
advanced-internals/
├── README.md                                      ◄── Bản đồ điều hướng & Ma trận kiến trúc tổng quan
│
├── [PHẦN 1: KOTLIN & CONCURRENCY NÂNG CAO]
│   ├── 01-coroutines-advanced-concurrency.md      ◄── Structured Concurrency, Dispatchers, Exceptions, Cancellation
│   └── 02-flow-mechanisms-backpressure-lifecycle.md◄── StateFlow vs SharedFlow vs Channel, Backpressure, Lifecycle
│
└── [PHẦN 2: JETPACK COMPOSE INTERNALS]
    ├── 03-compose-phases-and-rendering-pipeline.md ◄── 3 Pha: Composition, Layout, Drawing & Kỹ thuật 120 FPS
    ├── 04-compose-recomposition-snapshot-skia.md   ◄── Smart Recomposition, Bitmask $changed, MVCC Snapshot & Skiko/Skia
    └── 05-compose-stability-boxing-lambda-pitfalls.md◄── Tính ổn định @Stable, Strong Skipping, Bẫy Boxing & Lambda
```

---

## 2. Bảng Ma Trận So Sánh Kiến Trúc Cốt Lõi

### 2.1 Ma Trận Dispatchers & Luồng Hệ Điều Hành
| Dispatcher | ThreadPool bên dưới | Số lượng Thread tối đa | Thuật toán điều phối | Use Case chuẩn mực |
|---|---|---|---|---|
| **`Dispatchers.Default`** | `CoroutineScheduler` | Số lõi CPU (tối thiểu 2) | Work-Stealing | Tác vụ tính toán nặng (CPU-bound: JSON parsing, Math, Bitmap) |
| **`Dispatchers.IO`** | Chung `CoroutineScheduler` | 64 threads (hoặc số cores) | Elastic On-demand | Tác vụ chờ I/O chặn (Blocking I/O: File, SQLite, Retrofit sync) |
| **`Dispatchers.Main`** | Android UI Loop | 1 Thread (`Looper.main`) | `Handler.post()` | Thao tác UI, cập nhật Compose State |
| **`Dispatchers.Main.immediate`**| Android UI Loop | 1 Thread (`Looper.main`) | Queue Bypass nếu đang ở Main | Tối ưu hóa chu trình vẽ UI, tránh trễ 1 frame (16ms) |
| **`limitedParallelism(N)`** | Limiting Wrapper | Giới hạn chính xác $N$ slots | Lock-free FIFO Queue | Tránh Resource Contention, ghi tuần tự file/DB ($N = 1$) |

---

### 2.2 Ma Trận Tam Giác Phản Ứng: `StateFlow` vs `SharedFlow` vs `Channel`
| Đặc tính | `StateFlow<T>` | `SharedFlow<T>` | `Channel<T>` |
|---|---|---|---|
| **Cơ chế phân phối** | Multicast (Broadcast đa hướng) | Multicast (Broadcast đa hướng) | Unicast (Hàng đợi điểm-điểm: 1 item $\rightarrow$ 1 worker) |
| **Bản chất luồng** | Hot | Hot | Hot |
| **Quản lý trạng thái** | Luôn giữ giá trị hiện tại (`value`) | Không giữ (trừ khi cấu hình `replay`) | Hàng đợi FIFO, không lưu giữ trạng thái |
| **Conflation** | Luôn luôn conflate (bằng `equals`) | Tùy biến cấu hình | Mặc định không conflate |
| **Kịch bản tối ưu** | Biểu diễn UI State trong ViewModel | Luồng sự kiện broadcast cho nhiều nơi | Xử lý One-time Events (Navigation, Snackbar) |

---

### 2.3 Ma Trận 3 Pha Kết Xuất Jetpack Compose
| Pha (Phase) | Trách nhiệm chính | Đối tượng làm việc | Chi phí khi State biến đổi |
|---|---|---|---|
| **1. Composition** | "Hiển thị cái gì?" (What to show) | `SlotTable`, `Composer`, Cây `LayoutNode` | Nặng nhất — Chạy lại hàm Composable, đo lại và vẽ lại |
| **2. Layout** | "Đo và đặt ở đâu?" (Where to place) | `Constraints`, `Placeable`, `measure()`, `place()` | Trung bình — Bỏ qua Composition, chỉ đo và xếp lại tọa độ |
| **3. Drawing** | "Vẽ như thế nào?" (How to render) | `DrawScope`, `RenderNode`, `Canvas`, Skia | Nhẹ nhất — Bỏ qua cả Composition và Layout, GPU vẽ lại trực tiếp |

---

## 3. Chỉ Mục Tra Cứu Toàn Bộ 43 Câu Hỏi Kỹ Thuật Cốt Lõi

### PHẦN 1: KOTLIN & CONCURRENCY NÂNG CAO

#### Bài 01: Kotlin Coroutines & Concurrency ([Xem chi tiết](01-coroutines-advanced-concurrency.md))
- [x] **Câu 1**: [Structured Concurrency là gì và giải quyết bài toán cốt lõi nào trong quản trị tài nguyên bất đồng bộ?](01-coroutines-advanced-concurrency.md#câu-1-structured-concurrency-là-gì-và-giải-quyết-bài-toán-cốt-lõi-nào-trong-quản-trị-tài-nguyên-bất-đồng-bộ)
- [x] **Câu 2**: [So sánh `coroutineScope` và `supervisorScope` về cơ chế lan truyền lỗi (Bidirectional vs Unidirectional)?](01-coroutines-advanced-concurrency.md#câu-2-so-sánh-coroutinescope-và-supervisorscope-về-cơ-chế-lan-truyền-lỗi)
- [x] **Câu 3**: [Tại sao `GlobalScope` bị coi là anti-pattern nguy hiểm trong kiến trúc ứng dụng?](01-coroutines-advanced-concurrency.md#câu-3-tại-sao-globalscope-bị-coi-là-anti-pattern-nguy-hiểm-trong-kiến-trúc-ứng-dụng)
- [x] **Câu 4**: [Phân biệt bản chất hoạt động của các Dispatchers: `Dispatchers.Default`, `IO`, `Main`, `Main.immediate` và `Unconfined`?](01-coroutines-advanced-concurrency.md#câu-4-phân-biệt-bản-chất-hoạt-động-của-các-dispatchers-default-io-main-mainimmediate-và-unconfined)
- [x] **Câu 5**: [`Dispatchers.IO` chia sẻ worker threads với `Dispatchers.Default` như thế nào bên dưới máy ảo JVM?](01-coroutines-advanced-concurrency.md#câu-5-dispatchersio-chia-sẻ-worker-threads-với-dispatchersdefault-như-thế-nào-bên-dưới-máy-ảo-jvm)
- [x] **Câu 6**: [`limitedParallelism` hoạt động ra sao và giải quyết bài toán tranh chấp tài nguyên (Resource Contention) như thế nào?](01-coroutines-advanced-concurrency.md#câu-6-limitedparallelism-hoạt-động-ra-sao-và-giải-quyết-bài-toán-tranh-chấp-tài-nguyên-như-thế-nào)
- [x] **Câu 7**: [Tại sao truyền `SupervisorJob()` vào tham số context của `launch { }` con lại không có tác dụng cô lập lỗi?](01-coroutines-advanced-concurrency.md#câu-7-tại-sao-truyền-supervisorjob-vào-tham-số-context-của-launch--con-lại-không-có-tác-dụng-cô-lập-lỗi)
- [x] **Câu 8**: [`CoroutineExceptionHandler` bắt được ngoại lệ ở đâu và tại sao không bắt được lỗi trong builder `async`?](01-coroutines-advanced-concurrency.md#câu-8-coroutineexceptionhandler-bắt-được-ngoại-lệ-ở-đâu-và-tại-sao-không-bắt-được-lỗi-trong-builder-async)
- [x] **Câu 9**: [Cooperative Cancellation là gì? Làm sao để hủy kịp thời một vòng lặp tính toán nặng (CPU-bound)?](01-coroutines-advanced-concurrency.md#câu-9-cooperative-cancellation-là-gì-làm-sao-để-hủy-kịp-thời-một-vòng-lặp-tính-toán-nặng)
- [x] **Câu 10**: [Tại sao không thể gọi hàm `suspend` bình thường trong khối `finally` và cơ chế bảo vệ của `withContext(NonCancellable)` là gì?](01-coroutines-advanced-concurrency.md#câu-10-tại-sao-không-thể-gọi-hàm-suspend-bình-thường-trong-khối-finally-và-cơ-chế-bảo-vệ-của-withcontextnoncancellable-là-gì)

#### Bài 02: Kotlin Flow, Backpressure & Android Lifecycle ([Xem chi tiết](02-flow-mechanisms-backpressure-lifecycle.md))
- [x] **Câu 11**: [Phân biệt bản chất kiến trúc tam giác: `StateFlow` vs `SharedFlow` vs `Channel`?](02-flow-mechanisms-backpressure-lifecycle.md#câu-11-phân-biệt-bản-chất-kiến-trúc-tam-giác-stateflow-vs-sharedflow-vs-channel)
- [x] **Câu 12**: [Khi nào bắt buộc dùng `Channel` thay vì `SharedFlow`?](02-flow-mechanisms-backpressure-lifecycle.md#câu-12-khi-nào-bắt-buộc-dùng-channel-thay-vì-sharedflow)
- [x] **Câu 13**: [Hiện tượng Backpressure trong Flow là gì? Phân tích 4 chiến lược xử lý: Suspension, Buffering, Conflation và Cancellation?](02-flow-mechanisms-backpressure-lifecycle.md#câu-13-hiện-tượng-backpressure-trong-flow-là-gì-phân-tích-4-chiến-lược-xử-lý)
- [x] **Câu 14**: [Phân biệt sự khác biệt bản chất giữa các Flattening Operators: `flatMapConcat`, `flatMapMerge` và `flatMapLatest`?](02-flow-mechanisms-backpressure-lifecycle.md#câu-14-phân-biệt-sự-khác-biệt-bản-chất-giữa-các-flattening-operators-flatmapconcat-flatmapmerge-và-flatmaplatest)
- [x] **Câu 15**: [So sánh 3 toán tử kết hợp luồng: `combine`, `zip` và `merge` dưới góc độ điều kiện kích hoạt và dòng thời gian?](02-flow-mechanisms-backpressure-lifecycle.md#câu-15-so-sánh-3-toán-tử-kết-hợp-luồng-combine-zip-và-merge)
- [x] **Câu 16**: [Nguyên lý bất biến Context Preservation Invariant trong Flow là gì và tại sao không được dùng `withContext` trong `flow { }`?](02-flow-mechanisms-backpressure-lifecycle.md#câu-16-nguyên-lý-bất-biến-context-preservation-invariant-trong-flow-là-gì)
- [x] **Câu 17**: [Toán tử `flowOn` giải quyết bài toán chuyển đổi context bằng Channel đệm ngầm như thế nào?](02-flow-mechanisms-backpressure-lifecycle.md#câu-17-toán-tử-flowon-giải-quyết-bài-toán-chuyển-đổi-context-bằng-channel-đệm-ngầm-như-thế-nào)
- [x] **Câu 18**: [Tại sao thu thập Flow bằng `lifecycleScope.launch` thông thường lại gây rò rỉ tài nguyên khi app vào background?](02-flow-mechanisms-backpressure-lifecycle.md#câu-18-tại-sao-thu-thập-flow-bằng-lifecyclescopelaunch-thông-thường-lại-gây-rò-rỉ-tài-nguyên)
- [x] **Câu 19**: [`repeatOnLifecycle` hoạt động ra sao bên dưới và khác biệt gì so với `flowWithLifecycle`?](02-flow-mechanisms-backpressure-lifecycle.md#câu-19-repeatonlifecycle-hoạt-động-ra-sao-bên-dưới-và-khác-biệt-gì-so-với-flowwithlifecycle)
- [x] **Câu 20**: [Mô hình phối hợp sản xuất chuẩn: Cơ chế hoạt động của `stateIn(WhileSubscribed(5000))` kết hợp với `repeatOnLifecycle`?](02-flow-mechanisms-backpressure-lifecycle.md#câu-20-mô-hình-phối-hợp-sản-xuất-chuẩn-cơ-chế-hoạt-động-của-stateinwhilesubscribed5000-kết-hợp-với-repeatonlifecycle)

---

### PHẦN 2: JETPACK COMPOSE INTERNALS

#### Bài 03: 3 Giai Đoạn & Chu Trình Hiển Thị ([Xem chi tiết](03-compose-phases-and-rendering-pipeline.md))
- [x] **Câu 21**: [Compose vẽ một màn hình lên điện thoại như thế nào qua 3 bước (Composition $\rightarrow$ Layout $\rightarrow$ Drawing)?](03-compose-phases-and-rendering-pipeline.md#câu-1-compose-vẽ-một-màn-hình-lên-điện-thoại-như-thế-nào-qua-3-bước)
- [x] **Câu 22**: [`SlotTable` và `Gap Buffer` là gì? Tại sao Compose lại lưu giao diện vào một danh sách phẳng thay vì dùng Virtual DOM?](03-compose-phases-and-rendering-pipeline.md#câu-2-slottable-và-gap-buffer-là-gì-tại-sao-không-dùng-virtual-dom)
- [x] **Câu 23**: [`Composer` và `LayoutNode` làm nhiệm vụ gì trong pha Composition?](03-compose-phases-and-rendering-pipeline.md#câu-3-composer-và-layoutnode-làm-nhiệm-vụ-gì-trong-pha-composition)
- [x] **Câu 24**: [Single-Pass Measurement là gì? Tại sao Compose chỉ cần đo kích thước 1 lần duy nhất ($O(N)$)?](03-compose-phases-and-rendering-pipeline.md#câu-4-single-pass-measurement-là-gì-tại-sao-compose-chỉ-đo-1-lần-duy-nhất)
- [x] **Câu 25**: [Trong pha Layout, bước Đo (Measure) và bước Đặt vị trí (Place) khác nhau ra sao?](03-compose-phases-and-rendering-pipeline.md#câu-5-trong-pha-layout-bước-đo-measure-và-bước-đặt-vị-trí-place-khác-nhau-ra-sao)
- [x] **Câu 26**: [Khi nào thì nên dùng `SubcomposeLayout` và tại sao nó lại tốn tài nguyên hơn layout thường?](03-compose-phases-and-rendering-pipeline.md#câu-6-khi-nào-thì-nên-dùng-subcomposelayout-và-chi-phí-đánh-đổi-là-gì)
- [x] **Câu 27**: [Pha Drawing vẽ hình lên màn hình điện thoại như thế nào thông qua `Canvas` và `RenderNode`?](03-compose-phases-and-rendering-pipeline.md#câu-7-pha-drawing-vẽ-hình-lên-màn-hình-như-thế-nào-qua-canvas-và-rendernode)
- [x] **Câu 28**: [Kỹ thuật "Hoãn đọc State" (Deferring State Reads) là gì? Làm sao để đạt 120 FPS mượt mà?](03-compose-phases-and-rendering-pipeline.md#câu-8-kỹ-thuật-hoãn-đọc-state-deferring-state-reads-đạt-120-fps-là-gì)

#### Bài 04: Recomposition, Snapshot System & Skiko/Skia ([Xem chi tiết](04-compose-recomposition-snapshot-skia.md))
- [x] **Câu 29**: [Smart Recomposition là gì? Tại sao khi một biến thay đổi thì chỉ một nút nhỏ được vẽ lại?](04-compose-recomposition-snapshot-skia.md#câu-9-smart-recomposition-là-gì-tại-sao-chỉ-vẽ-lại-phạm-vi-nhỏ-nhất)
- [x] **Câu 30**: [Trình biên dịch Compose sinh ra các tham số ẩn `$composer`, `$changed` (bitmask) để làm gì?](04-compose-recomposition-snapshot-skia.md#câu-10-trình-biên-dịch-compose-sinh-ra-tham-số-ẩn-composer-và-changed-để-làm-gì)
- [x] **Câu 31**: [Hệ thống Snapshot System trong Compose hoạt động giống một cơ sở dữ liệu (MVCC) như thế nào?](04-compose-recomposition-snapshot-skia.md#câu-11-hệ-thống-snapshot-system-trong-compose-hoạt-động-như-một-cơ-sở-dữ-liệu-ra-sao)
- [x] **Câu 32**: [Hai cơ chế `readable()` và `writable()` theo dõi việc đọc/ghi dữ liệu State ra sao?](04-compose-recomposition-snapshot-skia.md#câu-12-hai-cơ-chế-readable-và-writable-theo-dõi-việc-đọcghi-state-ra-sao)
- [x] **Câu 33**: [`Snapshot.takeSnapshot()` và `takeMutableSnapshot()` khác nhau thế nào? Cơ chế phát hiện xung đột của `apply()`?](04-compose-recomposition-snapshot-skia.md#câu-13-phân-biệt-takesnapshot-takemutablesnapshot-và-cơ-chế-apply)
- [x] **Câu 34**: [3 chính sách so sánh State: `structuralEqualityPolicy`, `referentialEqualityPolicy` và `neverEqualPolicy`?](04-compose-recomposition-snapshot-skia.md#câu-14-so-sánh-3-chính-sách-structuralequality-referentialequality-và-neverequal)
- [x] **Câu 35**: [Skia và Skiko là gì? Tại sao Compose có thể chạy mượt mà trên cả Android, Desktop và iOS?](04-compose-recomposition-snapshot-skia.md#câu-15-skia-và-skiko-là-gì-tại-sao-compose-chạy-được-đa-nền-tảng)
- [x] **Câu 36**: [Luồng đi của một lệnh vẽ từ lúc viết code Composable đến khi chip GPU tính toán điểm ảnh (Rasterization)?](04-compose-recomposition-snapshot-skia.md#câu-16-luồng-đi-của-một-lệnh-vẽ-từ-code-composable-đến-gpu-rasterization)

#### Bài 05: Tính Ổn Định (@Stable, @Immutable) & Cạm Bẫy Hiệu Năng ([Xem chi tiết](05-compose-stability-boxing-lambda-pitfalls.md))
- [x] **Câu 37**: [Trong mắt Compose Compiler, các kiểu dữ liệu `Stable`, `Immutable` và `Unstable` khác nhau ở điểm nào?](05-compose-stability-boxing-lambda-pitfalls.md#câu-17-trong-mắt-compose-compiler-các-kiểu-dữ-liệu-stable-immutable-và-unstable-khác-nhau-ở-điểm-nào)
- [x] **Câu 38**: [Hai annotation `@Stable` và `@Immutable` dùng để làm gì? Điều gì xảy ra nếu bạn gắn `@Immutable` vào class có trường `var`?](05-compose-stability-boxing-lambda-pitfalls.md#câu-18-hai-annotation-stable-và-immutable-dùng-để-làm-gì)
- [x] **Câu 39**: [Tại sao `List<T>` trong Kotlin lại bị Compose coi là `Unstable`? 3 cách khắc phục đơn giản trong thực tế?](05-compose-stability-boxing-lambda-pitfalls.md#câu-19-tại-sao-listt-trong-kotlin-lại-bị-compose-coi-là-unstable)
- [x] **Câu 40**: [Chế độ Strong Skipping Mode (từ Kotlin 2.0+) hoạt động ra sao và giúp Composable bỏ qua việc vẽ lại như thế nào?](05-compose-stability-boxing-lambda-pitfalls.md#câu-20-chế-độ-strong-skipping-mode-từ-kotlin-20-hoạt-động-ra-sao)
- [x] **Câu 41**: [Cạm bẫy Ép kiểu ngầm (Boxing/Unboxing): Tại sao không nên dùng `mutableStateOf(0)` mà nên dùng `mutableIntStateOf(0)`?](05-compose-stability-boxing-lambda-pitfalls.md#câu-21-cạm-bẫy-ép-kiểu-ngầm-boxingunboxing-tại-sao-cần-mutableintstateof)
- [x] **Câu 22**: [Cạm bẫy Tạo lại Lambda (Lambda Reallocation): Sự khác biệt giữa Non-capturing và Capturing Lambda?](05-compose-stability-boxing-lambda-pitfalls.md#câu-22-cạm-bẫy-tạo-lại-lambda-lambda-reallocation)
- [x] **Câu 43**: [Tại sao truyền hàm dạng tham chiếu `onClick = viewModel::onItemClick` lại có thể làm Composable bị vẽ lại liên tục?](05-compose-stability-boxing-lambda-pitfalls.md#câu-23-tại-sao-truyền-hàm-dạng-tham-chiếu-viewmodelonclick-lại-tạo-ra-đối-tượng-mới)
