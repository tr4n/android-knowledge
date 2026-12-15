# Chuyên Đề 03: Jetpack Compose — 3 Giai Đoạn & Chu Trình Hiển Thị

> **Tài liệu tham chiếu:** [Jetpack Compose Phases — Android Developers](https://developer.android.com/develop/ui/compose/phases)  
> **Mục tiêu:** Giải thích dễ hiểu từng bước Compose biến dữ liệu thành hình ảnh hiển thị trên điện thoại, cấu trúc bộ nhớ SlotTable, thuật toán đo đạc 1 lần duy nhất và kỹ thuật hoãn đọc State đạt 120 FPS mượt mà.

---

## Danh Mục Các Vấn Đề Kỹ Thuật Trọng Tâm

| STT | Câu hỏi kỹ thuật cốt lõi | Khái niệm then chốt |
|---|---|---|
| **Câu 1** | [Chu trình 3 bước vẽ màn hình](#câu-1-compose-vẽ-một-màn-hình-lên-điện-thoại-như-thế-nào-qua-3-bước) | Composition $\rightarrow$ Layout $\rightarrow$ Drawing, Chuỗi tác động |
| **Câu 2** | [Bản chất của `SlotTable` & `Gap Buffer`](#câu-2-slottable-và-gap-buffer-là-gì-tại-sao-không-dùng-virtual-dom) | Mảng tuyến tính phẳng, Trình soạn thảo văn bản, Positional Memoization |
| **Câu 3** | [Vai trò của `Composer` & `LayoutNode`](#câu-3-composer-và-layoutnode-làm-nhiệm-vụ-gì-trong-pha-composition) | Cây giao diện thực tế, Quản lý trạng thái, Thay thế Android View |
| **Câu 4** | [Thuật toán Single-Pass Measurement $O(N)$](#câu-4-single-pass-measurement-là-gì-tại-sao-compose-chỉ-đo-1-lần-duy-nhất) | Đo kích thước 1 lần, Chấm dứt Multi-pass $O(2^N)$ của View cũ |
| **Câu 5** | [Phân biệt bước Đo (Measure) & Đặt vị trí (Place)](#câu-5-trong-pha-layout-bước-đo-measure-và-bước-đặt-vị-trí-place-khác-nhau-ra-sao) | Lan truyền `Constraints`, Tọa độ `placeRelative()`, Không đo lại |
| **Câu 6** | [Bản chất và chi phí của `SubcomposeLayout`](#câu-6-khi-nào-thì-nên-dùng-subcomposelayout-và-chi-phí-đánh-đổi-là-gì) | Đo kích thước trước rồi mới Compose, `LazyColumn`, `BoxWithConstraints` |
| **Câu 7** | [Cơ chế vẽ với `Canvas` & `RenderNode`](#câu-7-pha-drawing-vẽ-hình-lên-màn-hình-như-thế-nào-qua-canvas-và-rendernode) | Ghi nhận `DisplayList`, Tăng tốc phần cứng GPU, RenderThread |
| **Câu 8** | [Kỹ thuật "Hoãn đọc State" đạt 120 FPS](#câu-8-kỹ-thuật-hoãn-đọc-state-deferring-state-reads-đạt-120-fps-là-gì) | Đọc State dạng Lambda, Bỏ qua Composition/Layout, Nhảy thẳng sang Draw |

---

### Câu 1: Compose vẽ một màn hình lên điện thoại như thế nào qua 3 bước?

#### 1. Đặt vấn đề
Khi bạn thay đổi một biến trạng thái (ví dụ tăng số lượt like), làm thế nào Compose biết được chữ số mới cần đổi màu gì, nằm ở đâu và hiển thị ra các điểm ảnh (pixel) trên màn hình?

#### 2. Giải thích đơn giản, trực quan
Mỗi một khung hình (frame) trong Compose được tạo ra qua **3 bước tuần tự**, giống như quy trình xây một ngôi nhà:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        3 BƯỚC VẼ MÀN HÌNH COMPOSE                      │
│                                                                        │
│  1. COMPOSITION         2. LAYOUT                 3. DRAWING           │
│  "Hiển thị cái gì?"     "Đo và đặt ở đâu?"        "Vẽ như thế nào?"    │
│  (What to show)         (Where to place)          (How to render)      │
│         │                      │                         │             │
│         ▼                      ▼                         ▼             │
│  Lên danh sách các      Xác định kích thước       Gửi lệnh vẽ màu sắc, │
│  phần tử UI và gom      (Measure) và tọa độ X,Y   đường nét lên chip đồ│
│  vào cây LayoutNode     (Place) cho từng phần tử  họa GPU của máy      │
└────────────────────────────────────────────────────────────────────────┘
```

1. **Bước 1 — Composition (Nội dung):**
   - Compose chạy các hàm `@Composable` của bạn.
   - Kết quả: Tạo ra một cây danh sách các phần tử gọi là cây **`LayoutNode`** (ví dụ: màn hình có 1 cột Column, bên trong có 1 ảnh Image và 1 chữ Text).
2. **Bước 2 — Layout (Vị trí & Kích thước):**
   - Compose đi qua từng phần tử trên cây `LayoutNode` để:
     - **Đo kích thước (Measure):** Phần tử này chiếm bao nhiêu chiều rộng và chiều cao (Width, Height).
     - **Đặt vị trí (Place):** Đặt phần tử này tại tọa độ $(X, Y)$ nào trên màn hình.
3. **Bước 3 — Drawing (Vẽ hình):**
   - Sau khi đã biết kích thước và vị trí, Compose chuyển các lệnh vẽ (chữ màu đen, nền màu trắng, bo góc 8dp) xuống chip đồ họa (GPU) để biến thành hàng triệu điểm ảnh sáng trên màn hình.

> **Quy tắc vàng về hiệu năng:** Compose theo dõi xem biến dữ liệu của bạn được đọc ở bước nào. Khi biến đổi, Compose **chỉ chạy lại từ bước đó trở đi** và bỏ qua các bước trước, giúp tiết kiệm tối đa pin và CPU!

---

### Câu 2: `SlotTable` và `Gap Buffer` là gì? Tại sao không dùng Virtual DOM?

#### 1. Đặt vấn đề
Các thư viện UI nền web như React thường dùng mô hình **Virtual DOM** (tạo ra một cây đối tượng ảo trong bộ nhớ, sau đó so sánh cây cũ với cây mới qua thuật toán Tree-Diffing). Tại sao Jetpack Compose không dùng cây Virtual DOM?

#### 2. Bản chất bên dưới (Under the Hood)
Compose không tạo ra cây đối tượng ảo phân nhánh phức tạp vì việc tạo hàng ngàn đối tượng Java/Kotlin trên bộ nhớ Heap sẽ khiến trình dọn rác (Garbage Collector) bị quá tải và gây giật khung hình.

Thay vào đó, Compose Runtime sử dụng một mảng phẳng duy nhất gọi là **`SlotTable`**, áp dụng cấu trúc dữ liệu **`Gap Buffer`** (tương tự như cách một trình soạn thảo văn bản quản lý chuỗi ký tự khi bạn gõ phím):

```
VÍ VỤ VỀ GAP BUFFER TRONG BỘ NHỚ CỦA COMPOSE:

Mảng phẳng ban đầu:
Index:   [ 0 ]      [ 1 ]      [ 2 ]        [ 3 ] [ 4 ] [ 5 ]      [ 6 ]
Dữ liệu: [Group1]   [Text("A")] [State(10)]  [  KHOẢNG TRỐNG   ]    [Button]
                                             ▲                  ▲
                                             │── GAP (Trống) ───│

Khi thêm mới một Text("B") vào vị trí số 3:
Dữ liệu: [Group1]   [Text("A")] [State(10)]  [Text("B")] [ TRỐNG ]  [Button]
                                                         ▲       ▲
                                                         └──GAP──┘
```

- **Gap Buffer là gì?** Nó là một mảng bộ nhớ tuyến tính có một "khoảng trống" (Gap) ở giữa. Khi Compose duyệt qua code:
  - Nếu gặp hàm `remember { mutableStateOf(0) }`, Compose ghi giá trị `0` vào một ô trống (slot).
  - Khi cần chèn thêm phần tử mới, Compose chỉ cần di chuyển khoảng trống (Gap) đến vị trí cần chèn và ghi đè vào, không cần cấp phát lại toàn bộ mảng.
- **Positional Memoization (Ghi nhớ theo vị trí dòng code):**
  - Compose nhớ giá trị của `remember` không phải bằng chìa khóa (key) chuỗi ký tự, mà bằng **thứ tự xuất hiện của nó trong `SlotTable`**.
  - Nhờ vậy, tốc độ đọc và ghi trạng thái trong Compose đạt mức $O(1)$ cực kỳ nhanh, gần như không tốn chi phí so sánh phân nhánh như Virtual DOM.

> **Key Takeaway:** `SlotTable` là một mảng phẳng sử dụng kỹ thuật Gap Buffer, giúp Compose ghi nhớ trạng thái theo vị trí dòng code và chèn/xóa phần tử giao diện siêu tốc với mức tiêu thụ bộ nhớ tối thiểu.

---

### Câu 3: `Composer` và `LayoutNode` làm nhiệm vụ gì trong pha Composition?

#### 1. Đặt vấn đề
Hàm `@Composable` của chúng ta thực chất không trả về bất kỳ giá trị nào (`Unit`). Vậy các nút giao diện thực sự được tạo ra ở đâu?

#### 2. Giải thích đơn giản
1. **`Composer` (Người chỉ huy dàn nhạc):**
   - Khi bạn đánh dấu một hàm bằng `@Composable`, Compose Compiler sẽ tự động chèn thêm một tham số ẩn vào hàm: `$composer: Composer`.
   - Đối tượng `Composer` này đóng vai trò như một người ghi chép: nó di chuyển dọc theo `SlotTable`, kiểm tra xem code của bạn đã chạy chưa, dữ liệu có thay đổi không, và ghi nhận những gì cần vẽ.
2. **`LayoutNode` (Khối giao diện thực tế):**
   - `LayoutNode` chính là đối tượng đại diện cho một phần tử giao diện trên màn hình (thay thế cho lớp `android.view.View` cũ).
   - Một cây `LayoutNode` chứa thông tin về: Kích thước, tọa độ, các Modifier (padding, background, click), và danh sách các node con bên trong.
3. **`Applier` (Người thợ thi công):**
   - Khi `Composer` hoàn thành việc tính toán những thay đổi, nó ra lệnh cho `Applier` gắn thêm node con vào cây `LayoutNode` hoặc tháo dỡ các node cũ không còn dùng nữa.

```
Hàm của bạn:
@Composable fun MyScreen() {
    Column {
        Text("Hello")
    }
}
      │
      ▼ (Dưới sự điều khiển của Composer)
CÂY GIAO DIỆN THỰC TẾ:
LayoutNode (Column)
    └── LayoutNode (Text)
```

---

### Câu 4: Single-Pass Measurement là gì? Tại sao Compose chỉ đo 1 lần duy nhất?

#### 1. Đặt vấn đề
Trong hệ thống View cũ của Android (`XML`), nếu bạn lồng các `LinearLayout` có thuộc tính `layout_weight` hoặc các `RelativeLayout` phức tạp, ứng dụng thường xuyên bị giật lag (drop frame). Lý do là vì hệ thống bị dính lỗi **Multi-pass Measurement** (Đo lặp đi lặp lại nhiều lần).

#### 2. Bản chất bên dưới (Under the Hood)
- **Cơn ác mộng của View cũ ($O(2^N)$):**
  - Một View cha đo View con lần 1 $\rightarrow$ View con đo các cháu $\rightarrow$ View cha thấy chưa vừa ý, bắt View con đo lại lần 2 với kích thước khác.
  - Càng lồng nhiều tầng layout, số lần gọi hàm `onMeasure()` tăng theo cấp số nhân ($2^N$). Với cây View sâu 5 tầng, hệ thống có thể phải thực hiện hàng chục phép tính toán đo đạc cho 1 khung hình!
- **Thuật toán Single-Pass của Compose ($O(N)$):**
  - Compose đưa ra một quy tắc bất biến: **Mỗi `LayoutNode` chỉ được phép đo các con của nó đúng 1 lần duy nhất trong 1 khung hình.**
  - Nếu bạn cố tình gọi `measurable.measure()` lần thứ hai trên cùng một phần tử con, Compose sẽ văng lỗi `IllegalStateException` ngay lập tức!
  - Nhờ quy tắc này, thời gian đo đạc toàn bộ màn hình của Compose luôn tăng tuyến tính theo số lượng phần tử ($O(N)$), màn hình dù phức tạp đến đâu cũng không bao giờ bị nghẽn CPU do đo lặp lại.

```
QUY TẮC SINGLE-PASS MEASUREMENT TRONG COMPOSE:

     Parent (Gửi giới hạn kích thước Constraints xuống)
       │
       ▼
     Child (Nhận Constraints -> Tự đo chính mình ĐÚNG 1 LẦN -> Báo kích thước lên Parent)
       │
       ▼
     Parent (Đọc kích thước -> Quyết định tọa độ đặt vị trí X, Y)
```

> **Key Takeaway:** Compose cam kết Single-Pass Measurement ($O(N)$) bằng cách cấm đo lặp lại, loại bỏ hoàn toàn hiện tượng suy giảm hiệu năng khi lồng ghép nhiều tầng giao diện.

---

### Câu 5: Trong pha Layout, bước Đo (Measure) và bước Đặt vị trí (Place) khác nhau ra sao?

#### 1. Đặt vấn đề
Nhiều bạn nghĩ rằng pha Layout chỉ làm một việc là tính toán vị trí. Thực chất nó được tách biệt rạch ròi thành hai bước kế tiếp nhau.

#### 2. Giải thích chi tiết

```
PHA LAYOUT GỒM 2 BƯỚC:

1. BƯỚC ĐO (MEASUREMENT PASS):
   Constraints(minW, maxW, minH, maxH) ──► measure() ──► Cho ra Placeable(Width, Height)

2. BƯỚC ĐẶT VỊ TRÍ (PLACEMENT PASS):
   placeable.placeRelative(x, y) ──► Chỉ định tọa độ X, Y trên màn hình
```

1. **Bước Đo — Measurement Pass (`measure()`):**
   - Node cha gửi xuống cho Node con một khoảng giới hạn kích thước gọi là **`Constraints`** (ví dụ: *"Con chỉ được rộng từ 100px đến 300px"*).
   - Node con dựa vào nội dung của mình (chữ dài hay ngắn, ảnh to hay nhỏ) để chốt kích thước thực tế: `Placeable` (ví dụ rộng 200px, cao 50px).
2. **Bước Đặt vị trí — Placement Pass (`placeRelative()`):**
   - Node cha sau khi đã cầm trên tay kích thước của tất cả các con, nó sẽ tính toán bố cục để đặt từng con vào vị trí: `placeable.placeRelative(x, y)`.

#### 3. Tại sao sự phân chia này lại quan trọng đối với hiệu năng?
Nếu bạn di chuyển một phần tử (ví dụ kéo vuốt ngón tay để kéo một card), **kích thước của card đó hoàn toàn không đổi**.
Compose sẽ **bỏ qua bước Đo (Measure)** và nhảy thẳng vào bước Đặt vị trí (Placement), giúp CPU chỉ tốn vài phép cộng trừ tọa độ siêu nhẹ!

---

### Câu 6: Khi nào thì nên dùng `SubcomposeLayout` và chi phí đánh đổi là gì?

#### 1. Đặt vấn đề
Thông thường, Compose phải chạy xong pha Composition (biết có bao nhiêu phần tử) rồi mới chuyển sang pha Layout (đo kích thước). Nhưng có những trường hợp: **phải đo kích thước xong thì mới biết cần vẽ cái gì!**

#### 2. Bản chất bên dưới (Under the Hood)
**`SubcomposeLayout`** là một công cụ đặc biệt cho phép **hoãn pha Composition của một nhóm con cho đến khi pha Layout của cha đã có số đo kích thước**.

```
QUY TRÌNH CỦA SUBCOMPOSELAYOUT (VÍ DỤ TRONG LAZYCOLUMN):

1. Màn hình điện thoại cao 800px.
2. LazyColumn vào pha Layout -> Đo được không gian hiển thị là 800px.
3. BÂY GIỜ MỚI SUBCOMPOSE:
   - Đo Item 0 (cao 100px) -> Vẽ.
   - Đo Item 1 (cao 100px) -> Vẽ.
   - ... Đến Item 7 (vừa đủ 800px).
4. Dừng lại! Không thèm Compose các Item từ 8 đến 1000 để tiết kiệm bộ nhớ!
```

#### 3. Hai use-case phổ biến:
- **`LazyColumn` / `LazyRow`:** Chỉ khởi tạo và vẽ các item thực sự vừa với màn hình, khi cuộn đến đâu mới Compose đến đó.
- **`BoxWithConstraints`:** Đọc kích thước khung chứa (`maxWidth`, `maxHeight`) để quyết định giao diện hiển thị cho điện thoại dọc hay ngang.

#### 4. Chi phí đánh đổi (Performance Cost):
- `SubcomposeLayout` phá vỡ luồng đi 1 chiều thẳng băng thông thường. Nó phải tạm dừng, đo đạc rồi quay ngược lại tạo thêm Composition con.
- **Cảnh báo:** Không lạm dụng `SubcomposeLayout` cho các UI thông thường nếu không cần thiết, vì nó tốn CPU hơn layout chuẩn khoảng 2 đến 3 lần.

---

### Câu 7: Pha Drawing vẽ hình lên màn hình như thế nào qua `Canvas` và `RenderNode`?

#### 1. Đặt vấn đề
Sau khi đã biết kích thước và vị trí, Compose chuyển lệnh vẽ xuống phần cứng điện thoại bằng cách nào?

#### 2. Bản chất bên dưới (Under the Hood)
Compose không vẽ từng điểm ảnh bằng CPU (vì CPU vẽ rất chậm). Thay vào đó:
1. **Ghi lại danh sách lệnh vẽ (`DisplayList`):**
   - Khi bạn viết `Modifier.drawWithContent { ... }` hoặc `Modifier.background(Color.Red)`, Compose sử dụng một `DrawScope` để ghi nhận các lệnh vẽ (ví dụ: *"vẽ hình tròn bán kính 20, tô màu đỏ"*).
   - Trên Android hiện đại (API 29+), các lệnh này được đóng gói vào một đối tượng gọi là **`RenderNode`**.
2. **Bàn giao cho luồng đồ họa phần cứng (`RenderThread`):**
   - Các lệnh vẽ không chạy trên Main Thread của ứng dụng, mà được đẩy sang **`RenderThread`**.
   - `RenderThread` chuyển các lệnh này sang thư viện đồ họa **Skia** để nói chuyện trực tiếp với chip GPU qua tập lệnh Vulkan hoặc OpenGL ES.
   - Chip GPU với hàng ngàn nhân xử lý song song sẽ tô màu hàng triệu điểm ảnh trên màn hình trong chớp mắt.

```
Compose UI (Main Thread) 
  ──► Tạo DisplayList trên RenderNode 
  ──► Đẩy sang RenderThread 
  ──► Skia Engine 
  ──► GPU (Vulkan/OpenGL) ──► Điểm ảnh trên màn hình
```

---

### Câu 8: Kỹ thuật "Hoãn đọc State" (Deferring State Reads) đạt 120 FPS là gì?

#### 1. Đặt vấn đề
Đây là bài toán kinh điển nhất trong tối ưu hiệu năng Compose: Làm sao để làm hiệu ứng cuộn trang (Scroll) hoặc làm động (Animation) thay đổi liên tục 60 hay 120 lần mỗi giây mà máy không hề bị nóng hay giật lag?

#### 2. Bản chất kỹ thuật
Hãy so sánh hai cách viết code khi làm hiệu ứng dịch chuyển tọa độ theo biến State `scrollOffset`:

```kotlin
// ❌ CÁCH VIẾT TỆ: Đọc State ở pha Composition
@Composable
fun BadScrollItem(scrollOffset: Int) {
    // scrollOffset được đọc TRỰC TIẾP tại đây (pha Composition)
    Box(
        modifier = Modifier
            .offset(x = 0.dp, y = scrollOffset.dp) // Nhận giá trị thô Dp
            .background(Color.Blue)
    )
}
```

**Hậu quả:** Mỗi khi ngón tay cuộn làm `scrollOffset` tăng 1 đơn vị:
- Compose buộc phải chạy lại từ đầu: **Composition $\rightarrow$ Layout $\rightarrow$ Drawing**.
- Cả hàm `BadScrollItem` bị Recompose 120 lần/giây $\rightarrow$ Drop frame, giật lag!

---

```kotlin
// ✅ CÁCH VIẾT CHUẨN: Hoãn đọc State sang pha Layout hoặc Drawing bằng LAMBDA
@Composable
fun GoodScrollItem(scrollOffsetState: State<Int>) {
    // Ở pha Composition: KHÔNG HỀ ĐỌC GIÁ TRỊ CỦA STATE!
    // Chúng ta chỉ truyền một cái LAMBDA { ... }
    Box(
        modifier = Modifier
            // 1. Nếu cần đổi vị trí: Đọc ở bước Placement của Layout phase
            .offset { IntOffset(x = 0, y = scrollOffsetState.value) }
            
            // 2. HOẶC đỉnh cao hơn: Đọc thẳng ở pha Drawing qua graphicsLayer
            .graphicsLayer {
                translationY = scrollOffsetState.value.toFloat()
            }
            .background(Color.Blue)
    )
}
```

#### 3. Tại sao cách viết thứ 2 lại siêu mượt 120 FPS?
1. **Ở pha Composition:** Compose chỉ nhìn thấy một khối lambda `{ ... }`, nó chưa mở ra đọc giá trị vội. Vì không đọc State ở đây, Composable **không bao giờ bị Recompose** khi bạn cuộn trang!
2. **Nếu dùng `.offset { IntOffset(...) }`:** Giá trị State chỉ được đọc bên trong bước **Placement**. Compose nhảy cóc qua Composition và bước Measure, chỉ cập nhật lại tọa độ $X, Y$.
3. **Nếu dùng `.graphicsLayer { translationY = ... }`:** Giá trị State chỉ được đọc ở **pha Drawing**. Compose nhảy cóc qua cả Composition và Layout, chỉ báo GPU dịch chuyển `RenderNode` đi vài pixel. Tiêu tốn 0% thời gian tính toán layout của CPU!

```
BẢNG SO SÁNH HIỆU NĂNG KHI STATE BIẾN ĐỔI:

Đọc ở Composition:   COMPOSITION ──► LAYOUT ──► DRAWING  (Nặng nhất - Dễ drop frame)
Đọc ở Layout lambda: [BỎ QUA]    ──► LAYOUT ──► DRAWING  (Rất nhẹ)
Đọc ở Draw lambda:   [BỎ QUA]    ──► [BỎ QUA] ──► DRAWING (Nhẹ nhất - Đạt chuẩn 120 FPS)
```

> **Key Takeaway:** Bất cứ khi nào một biến State thay đổi với tần suất cao (cuộn màn hình, animation, kéo thả), luôn truyền State dưới dạng Lambda vào các modifier nhận biết pha (`offset { }`, `graphicsLayer { }`) để bỏ qua pha Composition và giữ khung hình 120 FPS ổn định.
