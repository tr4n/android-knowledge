# Chuyên Đề 05: Jetpack Compose — Tính Ổn Định (@Stable, @Immutable) & Cạm Bẫy Hiệu Năng

> **Tài liệu tham chiếu:** [Compose Performance Stability — Android Developers](https://developer.android.com/develop/ui/compose/performance/stability) & [Strong Skipping Mode — Jetpack Compose](https://developer.android.com/develop/ui/compose/performance/stability/strongskipping)  
> **Mục tiêu:** Giải thích dễ hiểu hệ thống tính ổn định (Stability System), bản chất hợp đồng `@Stable`/`@Immutable`, tại sao `List<T>` bị coi là Unstable, cách Strong Skipping Mode cứu vớt hiệu năng và cách tránh 3 cạm bẫy: Boxing số nguyên, Tạo lại Lambda và Method References.

---

## Danh Mục Các Vấn Đề Kỹ Thuật Trọng Tâm

| STT | Câu hỏi kỹ thuật cốt lõi | Khái niệm then chốt |
|---|---|---|
| **Câu 17** | [Phân loại `Stable`, `Immutable` & `Unstable`](#câu-17-trong-mắt-compose-compiler-các-kiểu-dữ-liệu-stable-immutable-và-unstable-khác-nhau-ở-điểm-nào) | Quy tắc suy luận tính ổn định, Khả năng bỏ qua Composable (Skippable) |
| **Câu 18** | [Hợp đồng kỹ thuật của `@Stable` & `@Immutable`](#câu-18-hai-annotation-stable-và-immutable-dùng-để-làm-gì) | Lời hứa với trình biên dịch, Hậu quả khi "nói dối" trình biên dịch |
| **Câu 19** | [Tại sao `List<T>` bị xem là `Unstable` & 3 cách xử lý](#câu-19-tại-sao-listt-trong-kotlin-lại-bị-compose-coi-là-unstable) | Bản chất JVM Collection Interface, `ImmutableList`, Bọc data class |
| **Câu 20** | [Bản chất của Strong Skipping Mode (Kotlin 2.0+)](#câu-20-chế-độ-strong-skipping-mode-từ-kotlin-20-hoạt-động-ra-sao) | So sánh địa chỉ con trỏ `===`, Tự động bọc `remember` cho Lambda |
| **Câu 21** | [Cạm bẫy Ép kiểu ngầm (Boxing/Unboxing)](#câu-21-cạm-bẫy-ép-kiểu-ngầm-boxingunboxing-tại-sao-cần-mutableintstateof) | `MutableState<Int>` vs `mutableIntStateOf`, Tiết kiệm bộ nhớ Heap |
| **Câu 22** | [Cạm bẫy Tạo lại Lambda (Lambda Reallocation)](#câu-22-cạm-bẫy-tạo-lại-lambda-lambda-reallocation) | Non-capturing (Singleton) vs Capturing (Tạo mới liên tục) |
| **Câu 23** | [Cạm bẫy Hàm tham chiếu `viewModel::onClick`](#câu-23-tại-sao-truyền-hàm-dạng-tham-chiếu-viewmodelonclick-lại-tạo-ra-đối-tượng-mới) | Function Reference sinh instance mới ở mỗi chu kỳ, Cách khắc phục |

---

### Câu 17: Trong mắt Compose Compiler, các kiểu dữ liệu `Stable`, `Immutable` và `Unstable` khác nhau ở điểm nào?

#### 1. Đặt vấn đề
Làm thế nào Compose Compiler biết được một Composable có cần phải chạy lại hay không khi giao diện cha bị Recompose?

#### 2. Giải thích đơn giản
Để quyết định một Composable có thể **bỏ qua (Skip)** hay không, trình biên dịch kiểm tra các tham số truyền vào và phân loại chúng thành 3 nhóm:

```
┌────────────────────────────────────────────────────────────────────────┐
│                     HỆ THỐNG PHÂN LOẠI ĐỘ ỔN ĐỊNH                     │
│                                                                        │
│ 1. IMMUTABLE (Bất biến 100%):                                          │
│    - Giá trị KHÔNG BAO GIỜ thay đổi sau khi tạo ra.                    │
│    - Ví dụ: Int, Float, String, Data class chỉ có trường `val`.        │
│    - Kết quả: ✅ BỎ QUA ĐƯỢC (Skippable) nếu giá trị equals() giống nhau│
│                                                                        │
│ 2. STABLE (Ổn định & Theo dõi được):                                   │
│    - Dữ liệu có thể thay đổi, NHƯNG khi thay đổi thì Compose BIẾT ĐƯỢC.│
│    - Ví dụ: MutableState<T>.                                           │
│    - Kết quả: ✅ BỎ QUA ĐƯỢC (Skippable)                               │
│                                                                        │
│ 3. UNSTABLE (Không ổn định):                                           │
│    - Dữ liệu có thể bị ai đó sửa lén bên trong mà Compose không biết.  │
│    - Ví dụ: Class có trường `var`, List<T>, Set<T>, Map<T>.            │
│    - Kết quả: ❌ KHÔNG THỂ BỎ QUA (Mỗi lần cha vẽ là con phải vẽ lại!) │
└────────────────────────────────────────────────────────────────────────┘
```

> **Quy tắc cốt lõi:** Một Composable chỉ có thể được **Skip** (bỏ qua không vẽ lại) nếu **tất cả** các tham số truyền vào nó đều là kiểu `Stable` hoặc `Immutable`!

---

### Câu 18: Hai annotation `@Stable` và `@Immutable` dùng để làm gì?

#### 1. Đặt vấn đề
Nếu bạn tạo ra một class nhưng trình biên dịch hiểu lầm rằng nó là `Unstable`, làm sao để can thiệp?

#### 2. Bản chất kỹ thuật
Hai annotation này là **lời hứa (Contract)** của bạn với trình biên dịch:
- **`@Immutable`**: Bạn cam đoan với trình biên dịch: *"Tôi thề danh dự rằng class này bất biến 100%, không thuộc tính nào bị thay đổi sau khi khởi tạo!"*
- **`@Stable`**: Bạn cam đoan: *"Class này có thể thay đổi, nhưng mỗi khi thuộc tính của nó thay đổi, hệ thống Compose State sẽ phát thông báo để vẽ lại!"*

#### 3. Điều gì sẽ xảy ra nếu bạn "nói dối" trình biên dịch?
Đây là lỗi cực kỳ nguy hiểm có thể dẫn đến hiện tượng **giao diện bị đơ (Stale UI)**:

```kotlin
// ❌ CẢNH BÁO NGUY HIỂM: NÓI DỐI TRÌNH BIÊN DỊCH!
@Immutable 
data class User(
    val name: String,
    var age: Int // <--- CÓ TRƯỜNG 'var' THAY ĐỔI ĐƯỢC!
)

@Composable
fun UserProfile(user: User) {
    Text("Tên: ${user.name}, Tuổi: ${user.age}")
}
```

**Kịch bản lỗi xảy ra:**
1. Bạn sửa tuổi: `user.age = 30`.
2. Giao diện cha Recompose và truyền đối tượng `user` vào hàm `UserProfile`.
3. Vì bạn gắn mác `@Immutable`, Compose Compiler tin tưởng tuyệt đối: *"Ồ, đối tượng User này bất biến, chắc chắn tuổi không thể đổi, ta hãy BỎ QUA (Skip) hàm này!"*
4. **Hậu quả:** Màn hình vẫn hiển thị tuổi cũ! Dữ liệu trong RAM đã đổi nhưng giao diện không thèm vẽ lại!

> **Key Takeaway:** Chỉ gắn `@Immutable` khi tất cả các thuộc tính thực sự là `val` và bất biến. Đừng bao giờ gắn annotation này để "lừa" trình biên dịch bỏ qua Recomposition.

---

### Câu 19: Tại sao `List<T>` trong Kotlin lại bị Compose coi là `Unstable`?

#### 1. Đặt vấn đề
Hầu hết lập trình viên đều ngạc nhiên: *"Rõ ràng tôi khai báo `val items: List<String>` là danh sách chỉ đọc (Read-only), tại sao Compose vẫn coi nó là Unstable?"*

#### 2. Bản chất máy ảo JVM (Under the Hood)
Trong ngôn ngữ Kotlin, `List<T>` chỉ là một **Giao diện chỉ đọc (Read-only Interface)**, chứ không phải là kiểu bất biến (Immutable).
Dưới máy ảo JVM, đối tượng thực sự nằm trong RAM thường là một `java.util.ArrayList` (Khả biến - Mutable)!

```
KỊCH BẢN THAY ĐỔI LÉN TRONG BỘ NHỚ:

Code Kotlin:
val myList: List<String> = arrayListOf("Cam", "Táo")

Một luồng khác chạy ngầm:
(myList as ArrayList).add("Xoài") ◄── SỬA ĐỔI LÉN TRONG RAM!
                                      Địa chỉ ô nhớ của myList KHÔNG ĐỔI!
```

- Vì Compose Compiler không có cách nào biết được liệu bên dưới `List<T>` có bị ai đó ép kiểu và sửa đổi ngầm hay không, Compiler đành phải đưa ra kết luận an toàn nhất: **Đánh dấu `List<T>` là `Unstable`!**
- Hậu quả: Mọi Composable nhận `List<T>` đều không thể Skip, mỗi khi cha Recompose là danh sách lại phải vẽ lại toàn bộ.

#### 3. Ba cách khắc phục chuẩn mực trong dự án thực tế:

```kotlin
// CÁCH 1: Dùng thư viện kotlinx.collections.immutable (KHUYÊN DÙNG NHẤT)
// Cần thêm dependency: org.jetbrains.kotlinx:kotlinx-collections-immutable:0.3.7
@Composable
fun ProductList(items: ImmutableList<String>) { // ✅ STABLE 100%
    LazyColumn { items(items) { Text(it) } }
}

// CÁCH 2: Bọc List bên trong một data class có @Immutable
@Immutable
data class ProductListWrapper(val items: List<String>)

@Composable
fun ProductList(wrapper: ProductListWrapper) { // ✅ STABLE
    LazyColumn { items(wrapper.items) { Text(it) } }
}

// CÁCH 3: Tận dụng Strong Skipping Mode (Mặc định từ Kotlin 2.0.20+)
// Với Strong Skipping Mode, bạn có thể giữ nguyên List<String> mà vẫn Skip được!
```

---

### Câu 20: Chế độ Strong Skipping Mode (từ Kotlin 2.0+) hoạt động ra sao?

#### 1. Đặt vấn đề
Việc phải chuyển đổi toàn bộ `List` thành `ImmutableList` hoặc bọc class thủ công rất tốn công sức. Từ phiên bản Kotlin 2.0.20+, Google đã kích hoạt mặc định chế độ **Strong Skipping Mode**.

#### 2. Bản chất kỹ thuật
Strong Skipping Mode thay đổi hoàn toàn hai quy tắc cốt lõi của Compose Compiler:

1. **Quy tắc 1: Cho phép Composable có tham số Unstable vẫn được BỎ QUA (Skip):**
   - Trước đây: Nếu tham số là Unstable (như `List<String>`), Composable bị ép phải chạy lại 100%.
   - Bây giờ: Compose so sánh tham số Unstable bằng **toán tử địa chỉ con trỏ (`===`)**:
     - Nếu bạn truyền vào cùng một tham chiếu danh sách cũ (`list1 === list2`), Compose sẽ **bỏ qua Recomposition**!
2. **Quy tắc 2: Tự động ghi nhớ mọi hàm Lambda (Auto-memoization):**
   - Mọi lambda bạn viết bên trong Composable đều được trình biên dịch tự động bọc trong hàm `remember` ngầm. Nhờ đó, instance của lambda không bị tạo lại mỗi lần chạy.

> **Key Takeaway:** Strong Skipping Mode giải phóng lập trình viên khỏi việc gắn annotation `@Immutable` thủ công khắp nơi, cho phép Compose bỏ qua Recomposition một cách thông minh hơn dựa trên so sánh con trỏ ô nhớ (`===`).

---

### Câu 21: Cạm bẫy Ép kiểu ngầm (Boxing/Unboxing): Tại sao cần `mutableIntStateOf`?

#### 1. Đặt vấn đề
Rất nhiều code mẫu trên mạng vẫn viết:
```kotlin
var count by remember { mutableStateOf(0) }
```
Tại sao cách viết này lại gây lãng phí bộ nhớ và làm chậm ứng dụng?

#### 2. Bản chất máy ảo: Bài toán Ép kiểu ngầm (Primitive Boxing)
- Trong Kotlin/Java, số nguyên `0` là một kiểu nguyên thủy (`primitive int`), nó chỉ chiếm đúng **4 bytes** bộ nhớ.
- Khi bạn viết `mutableStateOf(0)`, kiểu dữ liệu thực tế được tạo ra là `MutableState<java.lang.Integer>`.
- Máy ảo Java buộc phải đóng gói số nguyên 4 bytes vào một đối tượng đối ứng trên bộ nhớ Heap gọi là `java.lang.Integer`:
  - Một đối tượng `Integer` trên Heap chiếm từ **16 đến 24 bytes** (bao gồm Object Header, Padding và con trỏ ô nhớ).
  - Tốn bộ nhớ gấp **4 đến 6 lần**!
  - Khi biến `count` tăng liên tục (ví dụ đếm giờ, animation, tọa độ vuốt): Máy ảo liên tục tạo ra hàng ngàn đối tượng `Integer` tạm thời rồi vứt bỏ, gây áp lực khủng khiếp lên trình dọn rác (GC Churn), dẫn đến các đợt dừng ứng dụng ngắn (GC Pause) làm giật khung hình!

```
SO SÁNH BỘ NHỚ HEAP:

mutableStateOf(0):
[Heap Memory] ──► Tạo Object MutableState ──► Trỏ sang Object Integer(0) (Tốn ~24 bytes)

mutableIntStateOf(0):
[Heap Memory] ──► Tạo Primitive Snapshot IntState (Lưu trực tiếp số 4 bytes, ZERO BOXING!)
```

#### 3. Giải pháp chuẩn mực:
Luôn sử dụng các hàm State chuyên dụng cho kiểu nguyên thủy:
- `mutableIntStateOf(0)` thay cho `mutableStateOf(0)`
- `mutableFloatStateOf(0f)` thay cho `mutableStateOf(0f)`
- `mutableLongStateOf(0L)` thay cho `mutableStateOf(0L)`
- `mutableDoubleStateOf(0.0)` thay cho `mutableStateOf(0.0)`

---

### Câu 22: Cạm bẫy Tạo lại Lambda (Lambda Reallocation)?

#### 1. Đặt vấn đề
Tại sao một hàm Composable con nhận tham số là một sự kiện click lại bị vẽ lại liên tục dù dữ liệu không hề đổi?

#### 2. Bản chất JVM Bytecode: Non-capturing vs Capturing Lambda

```kotlin
@Composable
fun HomeScreen() {
    var count by remember { mutableIntStateOf(0) }

    // 1. NON-CAPTURING LAMBDA (Lambda không bắt biến bên ngoài):
    // Trong thân lambda KHÔNG dùng biến cục bộ nào của HomeScreen.
    // JVM tạo ra đối tượng này dưới dạng SINGLETON (Chỉ tạo 1 lần duy nhất trong RAM).
    MyButton(onClick = { println("Click") }) // ✅ CỰC KỲ TỐI ƯU!

    // 2. CAPTURING LAMBDA (Lambda có bắt biến bên ngoài):
    // Thân lambda truy cập vào biến `count`.
    // Mỗi khi HomeScreen Recompose, JVM BUỘC PHẢI TẠO MỘT INSTANCE MỚI TOANH TRONG HEAP!
    MyButton(onClick = { println("Đã click: $count") }) // ❌ Tạo mới liên tục!
}
```

- **Hậu quả của Capturing Lambda:**
  - Vì mỗi lần chạy lại, JVM lại tạo ra một đối tượng `Function` mới ở một địa chỉ ô nhớ khác trong RAM (`lambda_v1 !== lambda_v2`).
  - Khi `MyButton` so sánh tham số đầu vào, nó thấy con trỏ ô nhớ đã đổi $\rightarrow$ `MyButton` buộc phải Recompose lại, dù giao diện của nó không hề thay đổi gì!

#### 3. Cách khắc phục:
1. **Bọc lambda bằng `remember` (nếu chưa bật Strong Skipping):**
   ```kotlin
   val onClick = remember(count) { { println("Đã click: $count") } }
   ```
2. **Kích hoạt Strong Skipping Mode:** Trình biên dịch sẽ tự động memoize các lambda này vào `SlotTable` thay bạn.

---

### Câu 23: Tại sao truyền hàm dạng tham chiếu `viewModel::onClick` lại tạo ra đối tượng mới?

#### 1. Đặt vấn đề
Nhiều lập trình viên rất thích cú pháp viết tắt dạng tham chiếu phương thức (Method Reference):
```kotlin
@Composable
fun ProfileScreen(viewModel: ProfileViewModel) {
    // Viết ngắn gọn thay vì { viewModel.onSave() }
    SaveButton(onSave = viewModel::onSave)
}
```
Tại sao cách viết này lại có thể âm thầm làm giảm hiệu năng?

#### 2. Bản chất bên dưới (Decompiled Code)
Khi bạn viết `viewModel::onSave`, trình biên dịch Kotlin chuyển đổi dòng này thành:
```java
// CODE JAVA THỰC TẾ TRÊN MÁY ẢO:
SaveButton(new Function0() {
    @Override
    public void invoke() {
        viewModel.onSave();
    }
});
```
- Mỗi khi `ProfileScreen` bị Recompose, câu lệnh `new Function0()` lại được thực thi!
- Một đối tượng hàm mới được cấp phát trong bộ nhớ Heap.
- Khi truyền vào `SaveButton`, Compose so sánh tham chiếu và thấy đối tượng hàm mới khác đối tượng hàm cũ (`newFunction !== oldFunction`) $\rightarrow$ kích hoạt Recompose `SaveButton` một cách không cần thiết!

#### 3. Giải pháp chuẩn mực:
```kotlin
// CÁCH 1: Viết dạng Lambda thông thường (Compose Compiler tối ưu tốt hơn)
SaveButton(onSave = { viewModel.onSave() })

// CÁCH 2: Nếu hàm con rất nặng, bọc tường minh bằng remember
val onSave = remember(viewModel) { { viewModel.onSave() } }
SaveButton(onSave = onSave)
```

---

## Bảng Tổng Kết Cạm Bẫy Hiệu Năng & Giải Pháp

```
┌─────────────────────────────────┬──────────────────────────────────┬────────────────────────────────────────┐
| Cạm bẫy hiệu năng               | Nguyên nhân gốc rễ               | Giải pháp chuẩn xác                    |
├─────────────────────────────────┼──────────────────────────────────┼────────────────────────────────────────┤
| List<T> làm mất Skippable       | Collection interface là Unstable | Dùng ImmutableList hoặc bọc @Immutable |
| Boxing số nguyên                | mutableStateOf(0) tạo Integer    | Thay bằng mutableIntStateOf(0)         |
| Capturing Lambda tạo mới        | Closure giữ biến cục bộ          | Dùng Strong Skipping hoặc remember     |
| Method Reference tạo mới        | viewModel::action sinh Function  | Viết lambda { viewModel.action() }     |
| Nói dối @Immutable              | Class có trường 'var' bên trong  | Đảm bảo 100% trường dữ liệu là 'val'   |
└─────────────────────────────────┴──────────────────────────────────┴────────────────────────────────────────┘
```
