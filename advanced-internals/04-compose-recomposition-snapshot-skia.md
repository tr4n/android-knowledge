# Chuyên Đề 04: Jetpack Compose — Recomposition, Snapshot System & Đồ Họa Skiko/Skia

> **Tài liệu tham chiếu:** [Under the hood of Jetpack Compose — Jorge Castillo](https://jorgecoca.dev) & [Skiko Graphics Engine — JetBrains](https://github.com/JetBrains/skiko)  
> **Mục tiêu:** Giải thích dễ hiểu cơ chế tái kết xuất thông minh (Smart Recomposition), cách trình biên dịch dùng bitmask `$changed`, hệ thống quản lý trạng thái đa phiên bản MVCC (Snapshot System) và đường ống đồ họa Skia/Skiko từ CPU xuống GPU.

---

## Danh Mục Các Vấn Đề Kỹ Thuật Trọng Tâm

| STT | Câu hỏi kỹ thuật cốt lõi | Khái niệm then chốt |
|---|---|---|
| **Câu 9** | [Bản chất của Smart Recomposition](#câu-9-smart-recomposition-là-gì-tại-sao-chỉ-vẽ-lại-phạm-vi-nhỏ-nhất) | `RecomposeScope`, Thu hẹp phạm vi ảnh hưởng (Blast Radius) |
| **Câu 10** | [Vai trò của tham số ẩn `$composer` & `$changed`](#câu-10-trình-biên-dịch-compose-sinh-ra-tham-số-ẩn-composer-và-changed-để-làm-gì) | Bytecode Transformation, Bitmask 3-bit, Bỏ qua hàm (Skip) |
| **Câu 11** | [Mô hình Snapshot System & Kiến trúc MVCC](#câu-11-hệ-thống-snapshot-system-trong-compose-hoạt-động-như-một-cơ-sở-dữ-liệu-ra-sao) | Multi-Version Concurrency Control, `StateObject`, `StateRecord` |
| **Câu 12** | [Cơ chế theo dõi đọc/ghi `readable()` & `writable()`](#câu-12-hai-cơ-chế-readable-và-writable-theo-dõi-việc-đọcghi-state-ra-sao) | Tự động ghi nhận phụ thuộc, Không cần đăng ký listener thủ công |
| **Câu 13** | [Tạo nhánh Snapshot, Commit `apply()` & Xung đột](#câu-13-phân-biệt-takesnapshot-takemutablesnapshot-và-cơ-chế-apply) | Bản chụp cô lập, Phát hiện xung đột, `Snapshot.sendApplyNotifications()` |
| **Câu 14** | [3 chính sách so sánh State Mutation Policy](#câu-14-so-sánh-3-chính-sách-structuralequality-referentialequality-và-neverequal) | `structuralEqualityPolicy`, `referentialEqualityPolicy`, `neverEqualPolicy` |
| **Câu 15** | [Tầng đồ họa Skia & Skiko là gì?](#câu-15-skia-và-skiko-là-gì-tại-sao-compose-chạy-được-đa-nền-tảng) | C++ 2D Engine, HWUI trên Android, Cầu nối Skiko đa nền tảng |
| **Câu 16** | [Chu trình từ code vẽ đến điểm ảnh trên GPU](#câu-16-luồng-đi-của-một-lệnh-vẽ-từ-code-composable-đến-gpu-rasterization) | DrawScope $\rightarrow$ DisplayList $\rightarrow$ RenderThread $\rightarrow$ GPU Shaders |

---

### Câu 9: Smart Recomposition là gì? Tại sao chỉ vẽ lại phạm vi nhỏ nhất?

#### 1. Đặt vấn đề
Nếu màn hình của bạn có 50 nút bấm và danh sách 100 sản phẩm, khi người dùng bấm like một sản phẩm, liệu cả màn hình có phải chạy lại từ đầu không?

#### 2. Giải thích đơn giản, trực quan
Trong Compose, hiện tượng chạy lại hàm giao diện gọi là **Recomposition**. Tuy nhiên, Compose áp dụng cơ chế **Smart Recomposition (Tái bố cục thông minh)**: Nó chỉ chạy lại đúng hàm nhỏ nhất đọc biến bị thay đổi, còn các phần tử khác xung quanh được **bỏ qua hoàn toàn (Skip)**.

```
Ví dụ cấu trúc giao diện:
HomeScreen
  ├── Header()              ──► (Không đọc State -> BỎ QUA HOÀN TOÀN)
  ├── ProductList()         ──► (Không đọc State -> BỎ QUA HOÀN TOÀN)
  │     └── ProductCard()
  │           └── LikeButton(count) ◄── CHỈ MỖI NÚT NÀY CHẠY LẠI!
  └── Footer()              ──► (Không đọc State -> BỎ QUA HOÀN TOÀN)
```

#### 3. Bản chất bên dưới: `RecomposeScope`
Làm thế nào Compose biết được cần vẽ lại đúng nút đó?
- Trong quá trình biên dịch, Compose Compiler tự động bọc phần thân của mỗi hàm `@Composable` vào một phạm vi gọi là **`RecomposeScope`**.
- Khi `LikeButton` đọc biến `count.value`, Compose ghi chú lại: *"Cái RecomposeScope của LikeButton đang phụ thuộc vào biến count"*.
- Khi biến `count` tăng từ 1 lên 2, Compose không gọi lại `HomeScreen`, cũng không gọi lại `ProductList`. Nó kích hoạt thẳng hàm `LikeButton.recompose()`.

> **Key Takeaway:** Smart Recomposition chia nhỏ giao diện thành các `RecomposeScope` độc lập. Biến State đổi ở đâu thì chỉ cái Scope đọc nó bị vẽ lại, thu hẹp bán kính ảnh hưởng đến mức tối thiểu.

---

### Câu 10: Trình biên dịch Compose sinh ra tham số ẩn `$composer` và `$changed` để làm gì?

#### 1. Đặt vấn đề
Khi bạn viết code:
```kotlin
@Composable
fun UserGreeting(name: String) {
    Text(text = "Xin chào $name")
}
```
Sau khi được Compose Compiler biên dịch sang Java Bytecode, hàm đó thực tế trông như thế nào?

#### 2. Bản chất bên dưới (Decompiled Bytecode)
Trình biên dịch tự động chèn thêm 2 tham số ẩn:
```kotlin
// MÃ NGUỒN SAU KHI COMPOSE COMPILER BIẾN ĐỔI (DECOMPILED):
fun UserGreeting(name: String, $composer: Composer, $changed: Int) {
    // 1. Kiểm tra bitmask $changed xem giá trị "name" có giống lần trước không
    if (($changed and 0b0110) == 0b0010 && $composer.skipping) {
        // NẾU KHÔNG CÓ GÌ THAY ĐỔI -> BỎ QUA TOÀN BỘ THÂN HÀM!
        $composer.skipToGroupEnd()
        return
    }

    // 2. Nếu có thay đổi -> Mới thực sự chạy lệnh Text()
    Text("Xin chào $name", $composer, ...)
}
```

#### 3. Ý nghĩa của `$changed` (Kỹ thuật Bitmask):
- `$changed` là một số nguyên `Int` (32 bit).
- Trình biên dịch sử dụng **3 bit cho mỗi tham số** truyền vào hàm để mã hóa trạng thái của nó:
  - `0b001`: Tham số là hằng số hoặc không đổi.
  - `0b010`: Tham số đã thay đổi so với lần chạy trước.
  - `0b100`: Tham số chưa rõ, cần kiểm tra bằng hàm `equals()`.
- Việc dùng phép toán thao tác bit (`$changed and 0b0110`) trên thanh ghi CPU chỉ tốn **vài nano giây** (nhanh hơn hàng nghìn lần so với so sánh chuỗi hay duyệt cây đối tượng). Nếu nhận thấy tham số không đổi, nó thoát ra ngay (`skipToGroupEnd()`).

> **Key Takeaway:** Nhờ tham số bitmask `$changed`, Compose kiểm tra việc thay đổi dữ liệu ở cấp độ phần cứng CPU siêu tốc, cho phép bỏ qua hàng trăm hàm Composable mà không tốn tài nguyên.

---

### Câu 11: Hệ thống Snapshot System trong Compose hoạt động như một cơ sở dữ liệu ra sao?

#### 1. Đặt vấn đề
Nếu bạn đang hiển thị một danh sách 1000 phần tử trên màn hình, và một luồng nền (Background Thread) đang cập nhật dữ liệu cùng một lúc, làm thế nào để giao diện không bị hiện tượng xung đột dữ liệu (chỗ hiển thị dữ liệu mới, chỗ hiển thị dữ liệu cũ)?

#### 2. Bản chất bên dưới: Kiến trúc MVCC
Compose giải quyết bài toán này bằng cách áp dụng mô hình **MVCC (Multi-Version Concurrency Control)** — kỹ thuật quản trị đồng thời dùng trong các hệ cơ sở dữ liệu lớn như PostgreSQL hay Oracle:

```
                            MÔ HÌNH MVCC TRONG COMPOSE
                            
  [Biến MutableState]
          │
          └──► Danh sách liên kết StateRecord:
                ├── StateRecord (Phiên bản 1: giá trị = "An")  ◄── UI Thread đang đọc
                └── StateRecord (Phiên bản 2: giá trị = "Bình")◄── Luồng nền vừa ghi
```

- **`StateObject` & `StateRecord`:**
  - Mỗi một biến `mutableStateOf("An")` kế thừa từ giao diện `StateObject`.
  - Bên trong nó không lưu giá trị trực tiếp vào một biến đơn độc, mà lưu một **danh sách liên kết các phiên bản gọi là `StateRecord`**.
- **Không bao giờ khóa luồng (Non-blocking):**
  - Khi luồng UI đang vẽ phiên bản 1, nó nhìn thấy một "bản chụp" (Snapshot) cô lập của dữ liệu tại thời điểm đó.
  - Cùng lúc đó, luồng nền có thể ghi giá trị mới (tạo ra phiên bản 2) mà không hề làm gián đoạn hay phải chờ đợi luồng UI.
  - Khi luồng nền hoàn tất và cam kết (commit/apply), phiên bản 2 mới chính thức trở thành bản chụp toàn cục cho các khung hình tiếp theo.

> **Key Takeaway:** Snapshot System giống như một cơ sở dữ liệu MVCC nằm ngay trong RAM của điện thoại, giúp tách biệt hoàn toàn việc đọc và ghi dữ liệu đa luồng mà không cần dùng khóa (`lock`) gây giật màn hình.

---

### Câu 12: Hai cơ chế `readable()` và `writable()` theo dõi việc đọc/ghi State ra sao?

#### 1. Đặt vấn đề
Tại sao bạn không cần phải đăng ký listener (như `view.setOnClickListener` hay `livedata.observe`) mà Compose vẫn tự động biết khi nào cần vẽ lại?

#### 2. Bản chất bên dưới (Under the Hood)
Mỗi khi bạn truy cập vào một biến State, Compose Runtime chặn thao tác đó lại thông qua hai móc nối (hook) nội bộ:

```kotlin
// MÃ GIẢ NỘI BỘ BÊN TRONG COMPOSE MUTABLESTATE:
class SnapshotMutableState<T>(value: T) : StateObject {
    
    var value: T
        get() {
            // 1. MÓC ĐỌC (READ HOOK):
            val record = readable(firstRecord, currentSnapshot)
            return record.value
        }
        set(newValue) {
            // 2. MÓC GHI (WRITE HOOK):
            val record = writable(firstRecord, currentSnapshot)
            record.value = newValue
        }
}
```

1. **`readable(record, snapshot)` — Tự động lắng nghe:**
   - Khi một hàm `@Composable` chạy đến dòng `val currentName = userState.name`:
   - Hàm `readable()` lập tức chạy ngầm: *"Aha! Hàm ProfileScreen vừa mới đọc biến userState. Ta hãy ghi nhớ ID của ProfileScreen vào danh sách theo dõi của biến này!"*
2. **`writable(record, snapshot)` — Tự động thông báo:**
   - Khi bạn gán `userState.name = "Hoa"`:
   - Hàm `writable()` chạy ngầm: *"Biến userState vừa bị sửa! Hãy tìm tất cả các Composable đã từng đọc biến này và đánh dấu đỏ (Invalidate) để chúng vẽ lại ở khung hình tới!"*

> **Key Takeaway:** Bạn không cần viết code observer thủ công vì `readable()` và `writable()` tự động dò tìm mối quan hệ giữa giao diện và dữ liệu ngay khi code thực thi.

---

### Câu 13: Phân biệt `takeSnapshot()`, `takeMutableSnapshot()` và cơ chế `apply()`?

#### 1. Đặt vấn đề
Làm thế nào để tạo ra một môi trường thử nghiệm dữ liệu độc lập, nơi bạn có thể thay đổi các biến State mà giao diện bên ngoài chưa bị ảnh hưởng cho đến khi bạn đồng ý lưu lại?

#### 2. Bản chất bên dưới
Compose cho phép bạn tạo ra các "nhánh bản chụp" dữ liệu tương tự như tạo nhánh trong Git:

```
            GlobalSnapshot (Trục chính - UI đang hiển thị giá trị = 10)
                 │
                 ├──► takeMutableSnapshot() (Tạo nhánh mới)
                 │         │
                 │         ▼ Luồng nền sửa: giá trị = 20 (UI vẫn thấy 10!)
                 │         │
                 │         ▼ snapshot.apply() (Merge vào trục chính)
                 ▼
            GlobalSnapshot được cập nhật = 20
                 │
                 └──► Snapshot.sendApplyNotifications() (Báo UI vẽ lại)
```

1. **`Snapshot.takeSnapshot()` (Bản chụp chỉ đọc):**
   - Đóng băng dữ liệu tại một thời điểm. Bạn chỉ có thể đọc, không thể sửa đổi giá trị. Thường dùng khi cần tính toán dữ liệu mà không sợ bị luồng khác ghi đè giữa chừng.
2. **`Snapshot.takeMutableSnapshot()` (Bản chụp có thể sửa):**
   - Tạo ra một vùng làm việc độc lập. Mọi thay đổi bạn ghi vào State trong snapshot này **hoàn toàn vô hình** đối với phần còn lại của ứng dụng!
3. **Cơ chế Commit với `snapshot.apply()`:**
   - Khi bạn hoàn thành công việc và gọi `apply()`, Compose sẽ kiểm tra xung đột:
     - *Nếu không có xung đột:* Các thay đổi được hợp nhất (merge) vào `GlobalSnapshot`.
     - *Báo tin hiệu:* Compose kích hoạt `Snapshot.sendApplyNotifications()`, gửi tín hiệu đến toàn bộ hệ thống để các Composable liên quan bắt đầu Recompose.

---

### Câu 14: So sánh 3 chính sách: `structuralEquality`, `referentialEquality` và `neverEqual`?

#### 1. Đặt vấn đề
Khi bạn gọi:
```kotlin
val state = mutableStateOf(user, policy)
```
Tham số `policy` (Chính sách phát hiện thay đổi) quyết định khi nào thì Compose coi là giá trị đã thay đổi để kích hoạt Recomposition.

#### 2. Bảng so sánh 3 chính sách có sẵn:

| Chính sách | Toán tử kiểm tra | Cách thức hoạt động | Ví dụ / Khi nào nên dùng |
|---|---|---|---|
| **`structuralEqualityPolicy()`** *(Mặc định)* | `==` (Nội dung) | So sánh bằng hàm `equals()`. Nếu đối tượng mới có nội dung giống hệt đối tượng cũ, **không vẽ lại**. | Hầu hết các trường hợp thông thường (String, Int, Data class). |
| **`referentialEqualityPolicy()`** | `===` (Địa chỉ con trỏ) | So sánh ô nhớ. Chỉ khi con trỏ tham chiếu đến một đối tượng mới hoàn toàn thì mới vẽ lại. | Áp dụng cho các đối tượng lớn, phức tạp mà việc gọi `equals()` quá tốn thời gian tính toán. |
| **`neverEqualPolicy()`** | Luôn trả về `false` | Coi như **luôn luôn thay đổi**. Cứ mỗi lần gán `state.value = ...` là kích hoạt Recomposition, dù gán lại cùng một giá trị cũ! | Dùng khi muốn biến State đóng vai trò như một tín hiệu kích hoạt (Trigger/Signal) sự kiện. |

---

### Câu 15: Skia và Skiko là gì? Tại sao Compose chạy được đa nền tảng?

#### 1. Đặt vấn đề
Tại sao một đoạn code Compose viết bằng Kotlin không những vẽ được trên điện thoại Android mà còn chạy mượt mà trên máy tính để bàn (Desktop Windows/macOS/Linux) và cả iPhone (iOS)?

#### 2. Bản chất bên dưới (Under the Hood)
Bí quyết nằm ở thư viện đồ họa **Skia** và lớp cầu nối **Skiko**:

```
┌────────────────────────────────────────────────────────┐
│                   KIẾN TRÚC ĐỒ HỌA COMPOSE             │
│                                                        │
│   Compose UI Code (Box, Text, Button...)               │
│                     │                                  │
│                     ▼                                  │
│   SKIKO (Skia for Kotlin - Cầu nối Kotlin sang C++)    │
│                     │                                  │
│                     ▼                                  │
│   SKIA (Bộ thư viện đồ họa 2D viết bằng C++ của Google)│
│                     │                                  │
│       ┌─────────────┼─────────────┐                    │
│       ▼             ▼             ▼                    │
│   Android GPU    Apple Metal    Windows DirectX / Vulkan│
└────────────────────────────────────────────────────────┘
```

1. **Skia là gì?**
   - Skia là bộ công cụ kết xuất đồ họa 2D mã nguồn mở viết bằng C++ cực kỳ mạnh mẽ của Google, đang đứng sau Google Chrome, Android OS và Flutter.
   - Skia biết cách chuyển đổi các hình khối (hình chữ nhật, đường cong Bezier, văn bản) thành các lệnh tính toán phần cứng để nạp thẳng vào chip GPU.
2. **Skiko là gì?**
   - Skiko viết tắt của **Skia for Kotlin**.
   - Nó là lớp thư viện trung gian do JetBrains phát triển, giúp mã nguồn Kotlin có thể gọi trực tiếp các hàm C++ của Skia một cách trơn tru.
3. **Tại sao Compose không cần Android View cũ?**
   - Compose không hề sử dụng các thành phần `TextView`, `Button` hay `LinearLayout` của hệ điều hành Android.
   - Compose tự mình tính toán bố cục và nhờ Skia vẽ thẳng trực tiếp lên một mặt phẳng (Surface/Canvas) của GPU! Nhờ đó, trải nghiệm giao diện trên Android, Desktop hay iOS là hoàn toàn đồng nhất 100%.

> **Key Takeaway:** Skia là cỗ máy vẽ 2D bằng C++, còn Skiko là cầu nối đưa Skia vào Kotlin. Nhờ Skia vẽ trực tiếp lên GPU, Compose hoàn toàn thoát ly khỏi hệ thống View cũ và có thể chạy trên mọi nền tảng.

---

### Câu 16: Luồng đi của một lệnh vẽ từ code Composable đến GPU Rasterization?

#### 1. Đặt vấn đề
Toàn bộ hành trình từ khi một lập trình viên viết dòng lệnh vẽ hình tròn cho đến khi các bóng đèn LED trên màn hình thực sự phát sáng diễn ra như thế nào?

#### 2. Chi tiết 5 bước của đường ống đồ họa (Rendering Pipeline)

```
[BƯỚC 1: Main Thread]
Lập trình viên viết: Modifier.drawBehind { drawCircle(Color.Blue) }
Compose ghi lệnh vào DrawScope.
       │
       ▼
[BƯỚC 2: RenderNode Recording]
Compose gom các lệnh vẽ thành DisplayList và nạp vào đối tượng RenderNode của hệ thống.
       │
       ▼
[BƯỚC 3: Chuyển giao sang RenderThread]
Main Thread rảnh tay xử lý logic khác!
RenderThread nhận RenderNode và tối ưu hóa thứ tự vẽ (loại bỏ các hình bị che khuất).
       │
       ▼
[BƯỚC 4: Skia Engine]
Skia biên dịch các lệnh vẽ thành tập lệnh đổ bóng GPU (GPU Shaders).
       │
       ▼
[BƯỚC 5: GPU Rasterization]
Chip GPU (thông qua Vulkan / Metal / OpenGL) thực hiện Rasterization:
Tính toán màu sắc cho từng điểm ảnh vật lý (Pixel) và xuất hình ảnh ra màn hình với tần số 120Hz!
```

> **Key Takeaway:** Quá trình vẽ được phân tách rõ ràng: Main Thread chỉ ghi nhận ý định vẽ, RenderThread và Skia tối ưu hóa lệnh, còn GPU đảm nhiệm việc tô màu các pixel vật lý.
