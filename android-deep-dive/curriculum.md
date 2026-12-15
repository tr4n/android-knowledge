# Curriculum — Android Modern Development

> Full roadmap 21 bài giảng, từ Coroutines cơ bản đến Advanced Patterns production-ready.

---

> 💡 **Tài liệu nền tảng chuẩn mực:**
> - [**Kotlin Coroutines & Flow — JetBrains Official Guide (Dịch chuẩn 1:1)**](official-coroutines-guide/README.md) bám sát cẩm nang cốt lõi ngôn ngữ từ JetBrains.
> - [**Android Coroutines & Flow — Google Official Guide (Dịch chuẩn 1:1)**](official-android-coroutines-flow/README.md) bám sát tài liệu chính thức từ Google Android Developers (`developer.android.com`).
> - [**Jetpack Compose State — Google Official Guide (Dịch chuẩn 1:1)**](official-android-compose-state/README.md) bám sát tài liệu chính thức về State, State Hoisting, Saving State, Phases & Snapshot System từ Google Android Developers.
> - [**Chuyên Đề Kiến Trúc & Kỹ Thuật Chuyên Sâu (System & Concurrency Internals)**](advanced-internals/README.md) phân tích chuyên sâu các vấn đề kỹ thuật cốt lõi: Structured Concurrency, Dispatchers, Backpressure, Operators và Vòng đời Android.

---

## Module 1 — Kotlin Coroutines & Flow Foundation
*Nền tảng bắt buộc. Phải nắm vững trước khi học các module tiếp theo.*

### Bài 01 — Coroutines Basics ✅
**File:** `module-1-coroutines-flow/01-coroutines-basics.md`  
**Mục tiêu:** Hiểu suspend functions, CPS state machine, CoroutineScope, CoroutineContext, Dispatcher, Structured Concurrency.  
**Key topics:**
- `suspend` keyword và Continuation-Passing Style (CPS) State Machine
- Thread Stack vs Heap Frame — tại sao coroutines siêu nhẹ
- `CoroutineScope` vs `GlobalScope` — Structured Concurrency
- `CoroutineContext` = `Job` + `CoroutineDispatcher` + `CoroutineExceptionHandler` + `CoroutineName`
- `Dispatchers.Main`, `IO`, `Default`, `Unconfined`
- Job Hierarchy & Cancellation Cascading
- `launch` vs `async`/`await`
- Production Clean Architecture & Unit Test với `StandardTestDispatcher`

---

### Bài 02 — Cold Flow vs Hot Flow ✅
**File:** `module-1-coroutines-flow/02-cold-flow-vs-hot-flow.md`  
**Mục tiêu:** Phân biệt Cold/Hot flow; thành thạo StateFlow và SharedFlow.  
**Key topics:**
- Cold Flow: lazy execution, independent per-collector
- Hot Flow: active independently, multicast
- `StateFlow<T>`: UI state holder, conflated, always has value
- `SharedFlow<T>`: event bus, configurable replay/buffer
- `stateIn()` và `shareIn()` operators
- `WhileSubscribed(5000)` pattern

---

### Bài 03 — Flow Operators Deep Dive ✅
**File:** `module-1-coroutines-flow/03-flow-operators.md`  
**Mục tiêu:** Thành thạo các operator biến đổi, lọc, làm phẳng, gộp luồng, backpressure và giữ vững Context Preservation.  
**Key topics:**
- Intermediate (cold/lazy) vs Terminal (suspend) operators
- Lazy evaluation pipeline & Flattening: `flatMapLatest`, `flatMapMerge`, `flatMapConcat`
- Combining: `combine` vs `zip` vs `merge`
- Backpressure & Time: `debounce`, `sample`, `conflate`, `buffer`
- Context Preservation Invariant & Ranh giới `flowOn`
- Triển khai E-Commerce Search-as-you-type và Unit Test với `Turbine`

---

### Bài 04 — Flow trong Android Lifecycle ✅
**File:** `module-1-coroutines-flow/04-flow-lifecycle-android.md`  
**Mục tiêu:** Collect Flow an toàn tuyệt đối theo vòng đời Android, tránh rò rỉ tài nguyên, pin, network khi app ở background.  
**Key topics:**
- Android Lifecycle states & Lifecycle-aware collection
- Tại sao `collectAsState()` trong Compose nguy hiểm khi vào background
- `collectAsStateWithLifecycle()` — Tiêu chuẩn vàng của Jetpack Compose
- `repeatOnLifecycle` trong Fragment/Activity
- Bản chất hoãn hủy 5 giây của `stateIn(WhileSubscribed(5000))` khi xoay màn hình
- Triển khai Live GPS Tracking an toàn và Compose UI Test

---

### Bài 05 — Flow Exception Handling & Testing ✅
**File:** `module-1-coroutines-flow/05-flow-exception-handling.md`  
**Mục tiêu:** Xử lý lỗi chuẩn mực theo nguyên lý Exception Transparency, triển khai retry exponential backoff và viết Unit Test Flow với Turbine.  
**Key topics:**
- Exception Transparency — tại sao `catch` chỉ bắt upstream mà không nuốt lỗi downstream
- `CancellationException` là control signal, không phải lỗi logic
- `catch`, `onCompletion` operators
- Exponential Backoff Retry kết hợp Jitter
- `SupervisorJob` vs `Job` trong việc cô lập ngoại lệ
- Triển khai Crypto Ticker với cache fallback và Unit Testing với `Turbine`

---

## Module 2 — Architecture & ViewModel
*Áp dụng Flow vào Clean Architecture thực tế.*

### Bài 06 — ViewModel + Flow + Compose (UDF) ✅
**File:** `module-2-architecture/06-viewmodel-flow-compose-udf.md`  
**Mục tiêu:** Xây dựng kiến trúc UDF hoàn chỉnh: UiState (SSOT), UiAction, UiEffect (Channel), Atomic CAS update.  
**Key topics:**
- Unidirectional Data Flow (UDF): UI Action → ViewModel → State Flow → Compose UI
- Consolidated `UiState` data class bất biến — xóa bỏ state fragmentation
- `UiEffect` One-time events: tại sao dùng `Channel(BUFFERED)` thay vì StateFlow/SingleLiveEvent
- Thread-safety với Atomic CAS: Bản chất của `MutableStateFlow.update { copy(...) }`
- Pure Kotlin ViewModel (100% không Android dependencies) & JVM Unit Test với `Turbine`

---

### Bài 07 — Domain Layer & Use Cases với Flow ✅
**File:** `module-2-architecture/07-domain-layer-usecases.md`  
**Mục tiêu:** Thiết kế Use Cases đơn nhiệm (Single Responsibility), tái sử dụng business logic, cô lập hoàn toàn khỏi Android framework.  
**Key topics:**
- Vai trò của Domain Layer theo Google Architecture Guidelines (khi nào nên / không nên dùng)
- Phân định rạch ròi: Business Logic vs UI Logic vs Data Logic
- Kotlin convention `operator fun invoke()` linh hoạt
- Use Case làm Orchestrator điều phối đa Repositories
- Threading độc lập với `@DefaultDispatcher` & JVM Unit Test siêu tốc (10ms)

---

### Bài 08 — Repository Pattern với Flow (Offline-First) ✅
**File:** `module-2-architecture/08-repository-pattern-flow.md`  
**Mục tiêu:** Xây dựng tầng Data Layer chuẩn mực với Single Source of Truth (SSOT), kiến trúc Offline-First (Room + Retrofit).  
**Key topics:**
- Repository Pattern & Single Source of Truth (SSOT)
- Reactive Sync Pipeline: Room `InvalidationTracker` tự động phát hiện thay đổi bảng và emit qua Flow
- Data Mappers: Entity (Room) $\leftrightarrow$ DTO (Retrofit) $\leftrightarrow$ Domain Model
- Chiến lược giải quyết xung đột (Conflict Resolution) & Cập nhật lạc quan (Optimistic Updates)
- Triển khai News Feed Offline-First và Unit Test với `Turbine`

---

### Bài 09 — Paging 3 + Flow (Offline Cache) ✅
**File:** `module-2-architecture/09-paging3-flow.md`  
**Mục tiêu:** Load và hiển thị tập dữ liệu lớn mượt mà, kết hợp phân trang mạng và cache offline với RemoteMediator trong Compose.  
**Key topics:**
- Kiến trúc Paging 3: `PagingSource`, `RemoteMediator`, `Pager`, `PagingData`
- Bản chất bắt buộc của `.cachedIn(viewModelScope)` — bảo tồn snapshot khi xoay màn hình
- Phối hợp Network + Room qua bảng `remote_keys` trong SQLite
- Tích hợp Compose UI với `collectAsLazyPagingItems()`, Stable item keys
- Xử lý LoadState (`refresh` fullscreen vs `append` footer indicator & retry)

---

## Module 3 — Jetpack Compose Foundation
*Tư duy Compose khác hoàn toàn với XML — phải hiểu từ gốc.*

### Bài 10 — Composable Functions ✅
**File:** `module-3-compose-foundation/10-composable-functions.md`  
**Mục tiêu:** Hiểu bản chất Composable, Function coloring, Slot Table / Gap Buffer, Slot API Design System.  
**Key topics:**
- `@Composable` type system transformer ($composer & $changed bitmask)
- Composable lifecycle: Enter Composition → Recompose 0..N → Leave Composition
- Cấu trúc dữ liệu bên dưới: Slot Table & Gap Buffer O(1) mutations
- Idempotent & side-effect free composable contracts
- Slot API pattern (`header`, `content`, `actions`) & Design System Card
- `CompositionLocal`: `staticCompositionLocalOf` vs `compositionLocalOf`

---

### Bài 11 — Compose State ✅
**File:** `module-3-compose-foundation/11-compose-state.md`  
**Mục tiêu:** Quản lý State chuẩn mực, Snapshot State System (MVCC), State Hoisting, derivedStateOf.  
**Key topics:**
- `State<T>` vs `MutableState<T>` & Snapshot State System (Read/Write Tracking)
- Vòng đời lưu trữ: `remember` (RAM) vs `rememberSaveable` (Bundle) vs `ViewModel`
- Custom `Saver` interface (`mapSaver`) cho data class phức tạp
- State Hoisting: Chuyển đổi Stateful thành Stateless Composable
- `derivedStateOf` — Bản chất tối ưu hóa debounce snapshot mutations
- Triển khai Smart Registration Form và Compose UI Test

---

### Bài 12 — Recomposition & Stability ✅
**File:** `module-3-compose-foundation/12-recomposition-stability.md`  
**Mục tiêu:** Tối ưu hóa Recomposition, triệt tiêu giật lag với Stability System và Compose Compiler Metrics.  
**Key topics:**
- Smart Recomposition & Tính Skippable vs Restartable
- Vấn nạn `List<T>` Unstable trong Kotlin và giải pháp `ImmutableList` (`kotlinx.collections.immutable`)
- `@Immutable` vs `@Stable` annotations & Strong Skipping Mode
- Ổn định lambdas với method references và `remember`
- Bật và phân tích file Compose Compiler Metrics (`app_release-composables.txt`)
- Triển khai High-Performance Transaction Feed đạt chuẩn Skippable 100%

---

### Bài 13 — Side Effects trong Compose ✅
**File:** `module-3-compose-foundation/13-side-effects.md`  
**Mục tiêu:** Quản lý tác dụng phụ chuẩn xác theo vòng đời Composition, giải quyết triệt để Stale Lambdas.  
**Key topics:**
- Bản chất Side-Effect trong Declarative UI và hiểm họa khi chạy trực tiếp trong Composable
- `LaunchedEffect(key)` — Coroutine gắn với Composition lifecycle
- `DisposableEffect(key)` — Bắt buộc cleanup với `onDispose { }`
- `SideEffect { }` — Chạy sau mỗi lần vẽ frame thành công (Analytics/Logging)
- `rememberUpdatedState` — Bắt giữ callback mới nhất mà không restart Effect (Fix Stale Lambda)
- Triển khai OTP Countdown Timer & Network Monitor và Compose UI Test

---

## Module 4 — Jetpack Compose Advanced

### Bài 14 — Compose Navigation ✅
**File:** `module-4-compose-advanced/14-navigation.md`  
**Mục tiêu:** Làm chủ Navigation 2.8+ Type-Safe với Kotlinx Serialization, Multiple Back Stacks, Deep Links.  
**Key topics:**
- Navigation 2.8+ Type-Safe với `@Serializable data class/object` routes
- Cơ chế Route Serialization & Bundle mapping ngầm định
- Quản lý Multiple Back Stacks (`saveState = true`, `restoreState = true`) cho BottomNavigation
- Trích xuất tham số an toàn trong ViewModel với `savedStateHandle.toRoute<T>()`
- Tích hợp Deep Links mở từ Web URL và Navigation UI Testing

---

### Bài 15 — Compose Animation ✅
**File:** `module-4-compose-advanced/15-animation.md`  
**Mục tiêu:** Animation vật lý tự nhiên, mượt mà 120Hz, tối ưu hóa Draw phase bằng graphicsLayer.  
**Key topics:**
- High-level APIs (`animate*AsState`, `AnimatedVisibility`, `AnimatedContent`)
- Low-level APIs (`updateTransition`, `rememberInfiniteTransition`, `Animatable`)
- Spring Physics: Cơ học lò xo (`stiffness`, `dampingRatio`) và bảo tồn vận tốc khi bị gián đoạn
- Tối ưu hóa GPU: Bỏ qua Recomposition & Layout phase với `Modifier.graphicsLayer`
- Triển khai Interactive Music Player Card và Compose UI Animation Test

---

### Bài 16 — Performance & Lazy Layouts ✅
**File:** `module-4-compose-advanced/16-performance-lazy-layouts.md`  
**Mục tiêu:** Đạt chuẩn hiệu năng 120fps mượt mà, tối ưu hóa Subcomposition và tạo Baseline Profiles.  
**Key topics:**
- Cơ chế Subcomposition & Item Prefetching trong Lazy Layouts
- Tái sử dụng Slot Table với `contentType` và `key = { it.id }`
- Tránh gián đoạn và tối ưu hóa cuộn với `derivedStateOf`
- Bản chất AOT của Baseline Profiles (loại bỏ độ trễ JIT, tăng tốc 40% khởi động)
- Triển khai High-Performance Social Feed và cấu hình Macrobenchmark

---

### Bài 17 — Compose Testing ✅
**File:** `module-4-compose-advanced/17-compose-testing.md`  
**Mục tiêu:** Viết kiểm thử tự động UI đáng tin cậy, làm chủ Cây ngữ nghĩa và Screenshot Testing.  
**Key topics:**
- Kiến trúc Semantics Tree (Cây ngữ nghĩa) & Merged vs Unmerged node tree
- Bốn trụ cột: Finders (`onNode`), Matchers, Actions (`performClick`), Assertions
- Tự động đồng bộ hóa (Auto-synchronization) & Điều khiển Virtual Clock
- Phân biệt `assertIsDisplayed()` vs `assertExists()`
- Triển khai Cart & Checkout UI Test và Screenshot Testing với Roborazzi trên JVM

---

## Module 5 — Advanced Patterns & Integration
*Các pattern nâng cao cấp Senior / Staff Architect: MVI State Machine, Hilt DI, Background Work bền vững & Reactive Database.*

### Bài 18 — MVI Architecture với Compose ✅
**File:** `module-5-advanced-patterns/18-mvi-architecture.md`  
**Mục tiêu:** Nắm vững Model-View-Intent (MVI), Finite State Machine (FSM), Pure Reducer `(State, Intent) -> State`, Sequential Intent Queue chống race conditions.  
**Key topics:**
- Bản chất toán học của Redux/MVI: $S_{n+1} = \text{reduce}(S_n, I)$
- Xử lý Intent tuần tự qua `Channel<Intent>(Channel.UNLIMITED)` loại bỏ Intent Storm
- Tách biệt State Transition vs Async Side-Effects
- Quản lý One-time Effects qua `Channel<EFFECT>.receiveAsFlow()`
- Xây dựng Shopping Cart & Voucher MVI Feature và Pure Reducer Unit Test (100% JVM)

---

### Bài 19 — Hilt + Flow + Compose: DI End-to-End ✅
**File:** `module-5-advanced-patterns/19-hilt-flow-compose.md`  
**Mục tiêu:** Dependency Injection cấp doanh nghiệp với Dagger Hilt, Component Hierarchy, bytecode tối ưu với `@Binds`, Custom Qualifiers và Multi-Module DI.  
**Key topics:**
- Phân cấp Hilt Component Hierarchy: `SingletonComponent` $\to$ `ActivityRetainedComponent` $\to$ `ViewModelComponent`
- Bytecode internals: `@Binds` (0 wrapper class, zero overhead) vs `@Provides`
- Quản lý CoroutineDispatchers với Custom Qualifiers (`@IoDispatcher`, `@DefaultDispatcher`)
- Hilt + Navigation Compose với `hiltViewModel()` scoped theo BackStack
- Hilt Integration Testing với `HiltAndroidRule`, `@TestInstallIn`, và Fake Module

---

### Bài 20 — WorkManager + Flow: Reliable Background Work ✅
**File:** `module-5-advanced-patterns/20-workmanager-flow.md`  
**Mục tiêu:** Tác vụ nền bền vững (Guaranteed Background Work) sống sót qua Reboot, quan sát tiến độ thời gian thực qua Flow và Expedited Work.  
**Key topics:**
- SQLite Persistence Layer nội bộ (`workdb`) bảo toàn công việc qua app kill và reboot
- Quan sát tiến độ thời gian thực dạng reactive stream qua `getWorkInfoByIdFlow()`
- Giới hạn hệ điều hành Android 14+, Doze Mode và cơ chế Expedited Work
- Assisted Injection với `@HiltWorker` và `@AssistedInject`
- Triển khai Background Image Processor và Automated Testing với `TestListenableWorkerBuilder`

---

### Bài 21 — Room + Flow: Reactive Database, WAL & Safe Migrations ✅
**File:** `module-5-advanced-patterns/21-room-flow.md`  
**Mục tiêu:** Cơ sở dữ liệu SQLite nâng cao với Room, Write-Ahead Logging (WAL), InvalidationTracker, quan hệ 1-N nguyên tử với `@Transaction` và Migration an toàn.  
**Key topics:**
- SQLite Write-Ahead Logging (WAL) mode: Đọc và ghi đồng thời không khóa database
- Cơ chế `InvalidationTracker`: Triggers, modification tracker table và Flow re-query cycle
- `@Transaction` bắt buộc cho quan hệ `@Relation` & `@Embedded` chống Phantom Reads
- Chiến lược Migration thủ công (Manual Migration v1 $\to$ v2) bảo toàn toàn vẹn dữ liệu
- Automated Database & Migration Testing với `MigrationTestHelper` và `inMemoryDatabaseBuilder`

---

## Module 6 — Adaptive & Responsive UI (Multi-Device Mastery)
*Kỹ nghệ xây dựng giao diện đa thiết bị thực chiến: Điện thoại nhỏ, Màn hình gập (Foldables), Tablets, ChromeOS & Chế độ Đa nhiệm tự do (Freeform/DeX).*

### Bài 22 — Window Size Classes & Canonical Layouts ✅
**File:** `module-6-adaptive-ui/22-window-size-classes-canonical-layouts.md`  
**Mục tiêu:** Làm chủ 3 cấp độ kích thước màn hình Compact/Medium/Expanded, triệt tiêu tư duy "kéo dãn UI", triển khai List-Detail & Supporting Pane với Material 3 Adaptive Suite.  
**Key topics:**
- Bản chất `WindowMetrics` vs `Configuration.screenWidthDp` trong Multi-window
- 3 chuẩn kích thước: `Compact` (<600dp), `Medium` (600-840dp), `Expanded` (>840dp)
- Canonical Layouts: List-Detail, Supporting Pane, Feed Layout
- Thư viện `androidx.compose.material3.adaptive`: `ListDetailPaneScaffold` & `ThreePaneScaffoldNavigator`
- Quản lý BackStack 2 tầng (Back navigation trên Phone vs Tablet)
- Triển khai Adaptive E-Commerce Inbox và Responsive UI Testing

---

### Bài 23 — Foldables, Dual-Screen & Posture Recognition ✅
**File:** `module-6-adaptive-ui/23-foldables-dual-screen-postures.md`  
**Mục tiêu:** Xử lý rãnh gập phần cứng (Hinge), tính toán vùng cảm ứng chết (Dead touch zones), nhận diện tư thế Tabletop/Book mode bằng WindowManager.  
**Key topics:**
- Cảm biến bản lề và `androidx.window:window`: `FoldingFeature`
- Postures: `HALF_OPENED` (Tabletop mode, Book mode) vs `FLAT`
- `separationBounds` & Occlusion Avoidance: Tránh rãnh gập cắt đôi nội dung
- Xử lý xung đột Layout Jitter khi gập/mở máy cực nhanh (Fold/Unfold storm)
- Triển khai Dual-Screen Video Player & Camera Dashboard

---

### Bài 24 — Adaptive Navigation & Đa Phương Thức Nhập Liệu ✅
**File:** `module-6-adaptive-ui/24-adaptive-navigation-input.md`  
**Mục tiêu:** Chuyển đổi linh hoạt cấu trúc điều hướng theo kích thước và hỗ trợ toàn diện Chuột, Bàn di chuột (Trackpad), Bàn phím cơ và Bút cảm ứng (Stylus).  
**Key topics:**
- `NavigationSuiteScaffold`: Tự động switch `NavigationBar` $\to$ `NavigationRail` $\to$ `PermanentNavigationDrawer`
- Pointer Hover States, Custom Cursor Icon và Mouse Scroll Wheel handling
- Hardware Keyboard Shortcuts: Focus Requesters và `Modifier.onKeyEvent`
- Stylus & Palm Rejection: Phân biệt Touch vs Stylus, Hover Preview Tooltips
- Xây dựng Desktop-class Productivity Dashboard trên Android Tablet

---

## Module 7 — Advanced Motion & Choreography
*Làm chủ đường ống dựng hình 120 FPS, Shared Element Transitions và cử chỉ vật lý tự nhiên.*

### Bài 25 — Kiến Trúc Render & Tối Ưu Hóa 120 FPS ✅
**File:** `module-7-advanced-motion/25-rendering-pipeline-120fps.md`  
**Mục tiêu:** Nắm vững VSYNC, RenderThread, Skia/Vulkan, bỏ qua Recomposition & Layout phase để animate trực tiếp tại Draw Phase trên GPU.  
**Key topics:**
- Vòng đời Frame: Choreographer $\to$ VSYNC $\to$ Compose 3 Phases $\to$ RenderThread
- Frame Budget: 16.6ms (60Hz) vs 8.3ms (120Hz ProMotion/Smooth Display)
- Bỏ qua Composition & Layout: Tại sao `Modifier.graphicsLayer { ... }` là cứu cánh cho 120 FPS
- Đo đạc thực chiến: Phân tích đồ thị Perfetto Trace, Systrace & Layout Inspector
- Xây dựng High-Frequency Stock Ticker Animation 120 FPS không drop frame

---

### Bài 26 — Shared Element Transitions (Navigation 2.8+) ✅
**File:** `module-7-advanced-motion/26-shared-element-transitions.md`  
**Mục tiêu:** Triển khai hoạt họa chuyển đổi phần tử dùng chung mượt mà cấp độ Apple/Google Store, khắc phục méo chữ và giật ảnh mạng.  
**Key topics:**
- `SharedTransitionLayout`, `sharedElement`, `sharedBounds` trong Navigation Compose
- Cơ chế Overlay Rendering và Spatial Coordinate Mapping
- Khắc phục lỗi kinh điển: Async Image (Coil/Glide) chưa load xong, Aspect Ratio mismatch
- Text Morphing: Tránh kéo dãn chữ dị dạng (Scale matrix vs Font size animation)
- Triển khai Product Hero Image Transition chuẩn Production

---

### Bài 27 — Cử Chỉ Vật Lý Phức Tạp & AnchoredDraggable ✅
**File:** `module-7-advanced-motion/27-gesture-physics-anchored-draggable.md`  
**Mục tiêu:** Thay thế Swipeable cũ bằng AnchoredDraggable, bảo toàn vận tốc ngón tay với Spring Physics và xử lý lồng ghép Nested Scrolling.  
**Key topics:**
- `AnchoredDraggable` API: Anchors, Drag thresholds & VelocityTracker
- Spring Physics vs Tween: Tại sao hoạt họa di động bắt buộc phải dùng vật lý lò xo
- Nested Scrolling Coordination: Phân chia touch priority giữa Child scroll và Parent gesture
- Hiệu ứng dây thun (Rubber-band overscroll) chuẩn mượt mà
- Xây dựng Interactive Swipe-to-Dismiss 2 chiều và BottomSheet 3 nấc vật lý

---

## Module 8 — Micro-interactions & Xúc Giác Tactile
*Nghệ thuật hoàn thiện sản phẩm triệu đô: Haptic feedback, button morphing, particle effects và chuẩn tiếp cận.*

### Bài 28 — Haptic Feedback Engine & Nghệ Thuật Thiết Kế Xúc Giác ✅
**File:** `module-8-micro-interactions/28-haptic-feedback-engine.md`  
**Mục tiêu:** Thiết kế hệ thống rung đa tầng từ phần cứng (LRA vs ERM), điều khiển biên độ và dạng sóng Waveform tạo xúc giác tinh tế.  
**Key topics:**
- Phần cứng rung: Linear Resonant Actuator (LRA) vs Eccentric Rotating Mass (ERM)
- `LocalHapticFeedback` vs `Vibrator` / `VibrationEffect.createWaveform()`
- Tactile UX Guide: Phản hồi Tick (picker wheel), Click (switch/slider), Double Buzz (error/warning)
- Tương thích ngược từ Android 8 đến Android 15 và xử lý phân mảnh thiết bị
- Triển khai Unified Haptic Engine cho ứng dụng Fintech/Banking

---

### Bài 29 — Delightful Micro-States & Tương Tác Sống Động ✅
**File:** `module-8-micro-interactions/29-delightful-micro-states.md`  
**Mục tiêu:** Biến các nút bấm khô khan thành thành phần tương tác giàu cảm xúc: Button morphing, Particle bursts và Custom Indication.  
**Key topics:**
- Morphing Action Button: Normal $\to$ Squishy Press $\to$ Loading Spinner $\to$ Checkmark
- Custom `Indication` & `RippleNode`: Tạo hiệu ứng co giãn bề mặt (Squishy scale down on press)
- Particle Burst Emitter: Bắn hạt pháo hoa/tim bay bằng Skia Canvas
- Tách bạch Motion State Machine ra khỏi Business Logic
- Xây dựng Trọn bộ Reusable Micro-Components cho Design System

---

### Bài 30 — Accessibility (A11y) & Inclusive Motion ✅
**File:** `module-8-micro-interactions/30-accessibility-inclusive-motion.md`  
**Mục tiêu:** Đảm bảo trải nghiệm tiếp cận cho người dùng nhạy cảm với chuyển động hoặc khiếm thị theo chuẩn WCAG.  
**Key topics:**
- Tôn trọng cài đặt hệ thống: `prefers-reduced-motion` (Tự động chuyển Motion sang Crossfade)
- Live Semantics cho Screen Readers: Cập nhật TalkBack khi micro-interaction kết thúc
- Touch Target: Đảm bảo vùng bấm luôn tối thiểu 48x48dp kể cả khi component thu nhỏ
- High Contrast & Dynamic Type scaling kết hợp với hoạt họa
- Triển khai Accessible Motion Modifier dùng chung cho toàn bộ app

---

## Module 9 — Rich Vector Motion: Lottie & Beyond
*Khai thác After Effects và đồ họa chuyển động thời gian thực: Tối ưu bộ nhớ, CPU, và ma trận lựa chọn công nghệ.*

### Bài 31 — Lottie Compose Deep Dive: Kỹ Thuật Động Hóa & Theming ✅
**File:** `module-9-vector-motion/31-lottie-compose-dynamic-theming.md`  
**Mục tiêu:** Nắm vững cơ chế render của Lottie JSON, đổi màu sắc theo Dark/Light theme thời gian thực và đồng bộ với cử chỉ cuộn trang.  
**Key topics:**
- Cơ chế Lottie Engine: Parse JSON $\to$ Layer Hierarchy $\to$ Canvas Draw Loop
- `rememberLottieDynamicProperties`: Đổi màu vector, text theo Material 3 ColorScheme
- Interactive Scrubbing: Đồng bộ tiến trình Lottie theo ScrollState hoặc Slider
- Quản lý Markers: Tích hợp Intro - Loop - Outro trong 1 file JSON duy nhất
- Triển khai Lottie Onboarding Pager tương tác thời gian thực

---

### Bài 32 — Lottie Profiling, Caching & Tối Ưu Hiệu Năng Bộ Nhớ ✅
**File:** `module-9-vector-motion/32-lottie-performance-profiling.md`  
**Mục tiêu:** Triệt tiêu hiện tượng drop frame và rò rỉ RAM do Lottie gây ra trong môi trường production triệu người dùng.  
**Key topics:**
- Nguyên nhân giật lag: Quá tải Main Thread do lạm dụng Masks & Mattes trong After Effects
- Bộ nhớ đệm đa tầng: `LottieCompositionCache`, Network vs Raw Asset Preloading
- `RenderMode.HARDWARE` vs `RenderMode.SOFTWARE` — Khi nào nên chọn cái nào?
- Checklist quy chuẩn xuất file After Effects dành cho UI/UX Designer
- Bắt lỗi Memory Leak từ nhúng Bitmap Asset qua Android Studio Memory Profiler

---

### Bài 33 — Ma Trận Quyết Định Kiến Trúc: Lottie vs AVD vs Rive vs Native Canvas ✅
**File:** `module-9-vector-motion/33-motion-decision-matrix.md`  
**Mục tiêu:** Đưa ra quyết định kiến trúc đúng đắn giữa 4 giải pháp chuyển động: AnimatedVectorDrawable, Lottie, Rive và Native Compose Canvas.  
**Key topics:**
- Phân tích chi tiết: CPU, GPU, Memory footprint, APK Size, Độ trễ khởi động
- **AnimatedVectorDrawable (AVD)**: Chạy trên RenderThread độc lập, 0% CPU main thread
- **Rive**: State Machine thời gian thực, dung lượng siêu nhẹ, tương lai của tương tác
- **Native Canvas**: Sức mạnh tuyệt đối cho biểu đồ và hiệu ứng thủ công
---

## Chuyên Đề Kiến Trúc & Kỹ Thuật Chuyên Sâu (System & Concurrency Internals)
*Phân tích tận gốc cơ chế máy ảo JVM, điều phối luồng OS, Work-Stealing, lan truyền ngoại lệ và xử lý áp lực ngược.*

### Bài AI-01 — Kotlin Coroutines & Kiến Trúc Đồng Thời Nâng Cao ✅
**File:** `advanced-internals/01-coroutines-advanced-concurrency.md`  
**Mục tiêu:** Nắm vững bản chất máy ảo của Structured Concurrency, Dispatchers Scheduler, Exception Propagation và Cooperative Cancellation.  
**Key topics:**
- Structured Concurrency & Job Hierarchy — Completion Guarantee và Cascading Cancellation
- `coroutineScope` vs `supervisorScope` — Ranh giới thất bại hai chiều vs một chiều
- `GlobalScope` Anti-pattern — Rủi ro rò rỉ bộ nhớ và phá vỡ cấu trúc
- Dispatchers Internals — Work-Stealing Pool (`Default`), Elastic Pool (`IO`), Queue Bypass (`Main.immediate`), Thread jumping (`Unconfined`)
- `Dispatchers.IO` & `Default` Worker sharing — `CoroutineScheduler` mechanics
- `limitedParallelism` — Kiểm soát tranh chấp tài nguyên (Resource Contention) không cần cấp phát ThreadPool mới
- `SupervisorJob` Pitfall — Tại sao truyền `SupervisorJob` vào `launch` con là vô tác dụng
- `CoroutineExceptionHandler` Scope — Vị trí hợp lệ và lý do `async` đóng gói ngoại lệ
- Cooperative Cancellation — Cancellation Checkpoints, `ensureActive()`, `yield()`
- Dọn dẹp tài nguyên trong `finally` — Cơ chế bảo vệ của `withContext(NonCancellable)`

---

### Bài AI-02 — Kotlin Flow, Backpressure & Vòng Đời Android ✅
**File:** `advanced-internals/02-flow-mechanisms-backpressure-lifecycle.md`  
**Mục tiêu:** Làm chủ kiến trúc luồng phản ứng, ma trận StateFlow/SharedFlow/Channel, 4 chiến lược kiểm soát Backpressure và kỹ thuật thu thập Flow nhận biết vòng đời.  
**Key topics:**
- Kiến trúc tam giác — `StateFlow` vs `SharedFlow` vs `Channel` (Cold/Hot, Unicast/Multicast, State/Event)
- Khi nào bắt buộc dùng `Channel` thay vì `SharedFlow` — One-time events và single-consumer guarantee
- Hiện tượng Backpressure — 4 chiến lược kiểm soát: Suspension, Buffering, Conflation (`conflate`), Cancellation (`collectLatest`)
- Flattening Operators — `flatMapConcat` (tuần tự), `flatMapMerge` (song song), `flatMapLatest` (hủy tác vụ cũ)
- Combining Operators — `combine`, `zip`, `merge`
- Context Preservation Invariant — Tại sao cấm `withContext` trong `flow { }` builder
- Toán tử `flowOn` — Tách rời execution context thông qua kênh đệm ngầm Channel
- Nguy cơ thu thập Flow bằng `lifecycleScope.launch` khi app vào background (`STOPPED`)
- `repeatOnLifecycle` vs `flowWithLifecycle` — Tự động hủy và tái kích hoạt coroutine
---

### Bài AI-03 — Jetpack Compose 3 Giai Đoạn & Chu Trình Hiển Thị ✅
**File:** `advanced-internals/03-compose-phases-and-rendering-pipeline.md`  
**Mục tiêu:** Hiểu sâu cách Compose biến State thành điểm ảnh trên màn hình, cấu trúc dữ liệu SlotTable (Gap Buffer), thuật toán Single-Pass Measure và kỹ thuật hoãn đọc State đạt 120 FPS.  
**Key topics:**
- 3 bước vẽ màn hình: Composition ("hiển thị gì?"), Layout ("đo và đặt ở đâu?"), Drawing ("vẽ thế nào?")
- `SlotTable` & `Gap Buffer` — Cấu trúc mảng phẳng, Positional Memoization, tại sao không dùng Virtual DOM
- `Composer` & `LayoutNode` — Cây giao diện thực tế thay thế hệ thống Android View cũ
- Thuật toán Single-Pass Measurement $O(N)$ — Loại bỏ hoàn toàn lỗi Multi-pass $O(2^N)$ của View cũ
- Đo đạc (Measure) vs Đặt vị trí (Place) — Lan truyền `Constraints` và tọa độ `placeRelative()`
- `SubcomposeLayout` — Bản chất, trường hợp áp dụng (`LazyColumn`, `BoxWithConstraints`) và chi phí đánh đổi
- Pha Drawing & Graphics Pipeline — Ghi nhận `DisplayList`, `RenderNode`, `RenderThread` và GPU
- Hoãn đọc State (Deferring State Reads) — Đọc State dạng Lambda, bỏ qua Composition/Layout, nhảy thẳng sang Draw đạt 120 FPS

---

### Bài AI-04 — Jetpack Compose Recomposition, Snapshot System & Skiko/Skia ✅
**File:** `advanced-internals/04-compose-recomposition-snapshot-skia.md`  
**Mục tiêu:** Nắm vững cơ chế Smart Recomposition, phân tích bytecode tham số ẩn `$changed` (bitmask), kiến trúc MVCC Snapshot System và đường ống đồ họa Skia/Skiko.  
**Key topics:**
- Smart Recomposition — Chia nhỏ thành các `RecomposeScope` độc lập, thu hẹp bán kính ảnh hưởng
- Compiler Bytecode Transformation — Ý nghĩa của tham số ẩn `$composer` và bitmask 3-bit `$changed` để skip hàm
- Snapshot State System (MVCC) — `StateObject`, `StateRecord`, danh sách liên kết phiên bản
- Cơ chế theo dõi đọc/ghi tự động — `readable()` và `writable()` hook
- Quản lý bản chụp — `takeSnapshot()`, `takeMutableSnapshot()`, commit với `apply()` và `sendApplyNotifications()`
- 3 Chính sách so sánh biến đổi — `structuralEqualityPolicy`, `referentialEqualityPolicy`, `neverEqualPolicy`
- Tầng đồ họa Skia & Skiko — C++ 2D Graphics Engine, HWUI trên Android, cầu nối Skiko đa nền tảng
- Luồng đồ họa từ Composable đến GPU — DrawScope $\rightarrow$ DisplayList $\rightarrow$ RenderThread $\rightarrow$ Skia Shaders $\rightarrow$ GPU Rasterization

---

### Bài AI-05 — Jetpack Compose Tính Ổn Định (@Stable, @Immutable) & Cạm Bẫy Hiệu Năng ✅
**File:** `advanced-internals/05-compose-stability-boxing-lambda-pitfalls.md`  
**Mục tiêu:** Làm chủ hệ thống phân loại tính ổn định, hiểu bản chất hợp đồng `@Stable`/`@Immutable`, giải mã bẫy `List<T>`, tối ưu với Strong Skipping Mode và triệt tiêu 3 cạm bẫy hiệu năng runtime.  
**Key topics:**
- Phân loại tính ổn định của Compiler — `Stable`, `Immutable` và `Unstable`, điều kiện để một Composable được Skippable
- Hợp đồng kỹ thuật `@Stable` và `@Immutable` — Hậu quả đóng băng giao diện (Stale UI) khi "nói dối" trình biên dịch
- Vấn nạn `List<T>` Unstable dưới tầng JVM — 3 giải pháp chuẩn mực (`ImmutableList`, Wrapper class, Strong Skipping)
- Strong Skipping Mode (Kotlin 2.0+) — Cơ chế so sánh con trỏ `===` cho Unstable parameters và tự động memoize Lambda
- Cạm bẫy Ép kiểu ngầm (Primitive Boxing) — Áp lực bộ nhớ Heap và GC churn khi dùng `mutableStateOf(0)`, giải pháp với `mutableIntStateOf(0)`
- Cạm bẫy Tạo lại Lambda (Lambda Reallocation) — Non-capturing (Singleton) vs Capturing (Tạo mới liên tục)
- Cạm bẫy Method References — Tại sao `viewModel::onClick` tạo instance `Function` mới ở mỗi chu kỳ và cách phòng ngừa

---

## Prerequisites

```
Kotlin cơ bản → OOP/FP concepts → Coroutines basics (Bài 01) → Compose Basics (Bài 10) → Advanced Motion & Adaptive (Bài 22+)
```

## Ký hiệu trạng thái

| Ký hiệu | Nghĩa |
|---------|-------|
| ✅ | Hoàn chỉnh đầy đủ 6 phần |
| 🔄 | Đang viết |
| 🔲 | Chưa viết |
| 🔁 | Cần cập nhật |

