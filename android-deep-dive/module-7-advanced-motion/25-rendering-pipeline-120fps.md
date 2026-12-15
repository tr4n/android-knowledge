# Cheatsheet & Best Practices: Tối Ưu Animation 120 FPS & Bỏ Qua Recomposition

> **Tài liệu tra cứu nhanh (Quick-Lookup Handbook) dành cho Mobile Engineer**  
> **Chủ đề:** Tối ưu hóa chuyển động đạt chuẩn 120 FPS (ProMotion / Smooth Display), 3 Phase trong Compose (Composition $\to$ Layout $\to$ Draw), `Modifier.graphicsLayer`, và triệt tiêu giật lag (Jank/Drop Frame).

---

## 1. BẢNG TRA CỨU NHANH FRAME BUDGET & 3 PHA COMPOSE (QUICK LOOKUP)

| Tần số quét (Refresh Rate) | Thời gian tối đa cho 1 Frame (Frame Budget) | Trạng thái hiển thị | Nguy cơ khi vượt quá ngưỡng |
| :--- | :--- | :--- | :--- |
| **60 Hz** | **16.6 ms** | Mượt mà tiêu chuẩn | Rớt khung hình (Jank) $\to$ Giật giật |
| **90 Hz** | **11.1 ms** | Mượt mà cận cao cấp | Rớt khung hình nhẹ |
| **120 Hz (Flagship)** | **8.3 ms** | Siêu mượt mà (ProMotion) | Drop frame thấy rõ ngay bằng mắt thường |

### Bảng tra cứu 3 Pha của Jetpack Compose (The 3 Phases of Compose):

```
State thay đổi
     │
     ├─► [Pha 1: COMPOSITION]  ──► Re-execute Composable functions (RẤT NẶNG - Tốn CPU)
     │        │
     ├─► [Pha 2: LAYOUT]       ──► Đo đạc & Định vị (Measure & Place) (NẶNG VỪA)
     │        │
     └─► [Pha 3: DRAW]         ──► Vẽ trực tiếp lên GPU Canvas (SIÊU NHẸ - 120 FPS)
```

| Modifier thường dùng | Pha bị kích hoạt lại | Đạt chuẩn 120 FPS? | Bản chất bên dưới |
| :--- | :--- | :--- | :--- |
| `Modifier.offset(x.dp, y.dp)` | **Layout Phase** | ❌ KHÔNG | Buộc Compose phải đo đạc và tính lại vị trí (Measure/Place) của mọi Node cha/con. |
| `Modifier.graphicsLayer { translationX = ... }` | **Draw Phase** | ✅ CÓ (120 FPS) | Không chạy lại Composition/Layout. Ghi trực tiếp ma trận biến đổi lên `RenderNode` trên GPU! |
| `Modifier.alpha(alpha)` | **Layout / Composition** | ❌ KHÔNG | Có thể gây recomposition nếu truyền value trực tiếp. |
| `Modifier.graphicsLayer { this.alpha = ... }` | **Draw Phase** | ✅ CÓ (120 FPS) | Thay đổi độ mờ bằng GPU Alpha Channel. |

---

## 2. BẢNG SO SÁNH SAI vs ĐÚNG (ANTI-PATTERNS vs BEST PRACTICES)

### ❌ Sai lầm 1: Đọc State hoạt họa trực tiếp trong thân Composable (Composition Leak)
```kotlin
// ❌ BAD: Mỗi frame (8.3ms), scrollOffset đổi -> CẢ HÀM COMPOSABLE BỊ RECOMPOSE 120 LẦN/GIÂY!
val scrollOffset by scrollState.offset // Đọc State tại Composition Phase
Box(
    modifier = Modifier
        .offset(y = scrollOffset.dp) // Kích hoạt lại cả Layout Phase
        .background(Color.Red)
)

// ✅ BEST PRACTICE: Đọc State bên trong Lambda của graphicsLayer -> 0 lần Recomposition!
Box(
    modifier = Modifier
        .graphicsLayer {
            // Đọc State trực tiếp tại Draw Phase: Hoàn toàn bỏ qua Composition & Layout!
            translationY = scrollState.offset.toFloat()
        }
        .background(Color.Red)
)
```

---

### ❌ Sai lầm 2: Tự tạo State hoạt họa không cần thiết cho các thao tác lặp lại
```kotlin
// ❌ BAD: Dùng animateFloatAsState kết hợp vòng lặp thủ công tạo rác bộ nhớ (GC Pressure)
val alpha by animateFloatAsState(targetValue = if (visible) 1f else 0f)

// ✅ BEST PRACTICE: Dùng rememberInfiniteTransition cho hiệu ứng lặp (Pulsing / Shimmer)
val infiniteTransition = rememberInfiniteTransition(label = "pulse")
val scale by infiniteTransition.animateFloat(
    initialValue = 0.95f,
    targetValue = 1.05f,
    animationSpec = infiniteRepeatable(
        animation = tween(800, easing = FastOutSlowInEasing),
        repeatMode = RepeatMode.Reverse
    ),
    label = "scale"
)
Box(modifier = Modifier.graphicsLayer { scaleX = scale; scaleY = scale })
```

---

## 3. BỘ CÔNG THỨC THỰC CHIẾN ĂN LIỀN (READY RECIPES)

### Recipe 1: Header co giãn khi cuộn (Collapsible Parallax Header) 120 FPS vững chắc
Bỏ qua 100% Recomposition khi cuộn `LazyColumn`:

```kotlin
@Composable
fun ParallaxHeaderList(scrollState: LazyListState) {
    Box(modifier = Modifier.fillMaxSize()) {
        // HEADER: Tịnh tiến và mờ dần thuần túy trên GPU
        Image(
            painter = painterResource(R.drawable.hero_banner),
            contentDescription = null,
            modifier = Modifier
                .fillMaxWidth()
                .height(260.dp)
                .graphicsLayer {
                    // Đọc firstVisibleItemScrollOffset tại Draw Phase!
                    val scrollY = scrollState.firstVisibleItemScrollOffset.toFloat()
                    translationY = -scrollY * 0.5f // Hiệu ứng Parallax chạy chậm hơn 50%
                    alpha = (1f - (scrollY / 500f)).coerceIn(0f, 1f)
                }
        )

        LazyColumn(state = scrollState, modifier = Modifier.fillMaxSize()) {
            item { Spacer(modifier = Modifier.height(260.dp)) }
            items(100) { index ->
                Text("Item #$index", modifier = Modifier.fillMaxWidth().padding(16.dp))
            }
        }
    }
}
```

---

### Recipe 2: Chèn nhãn Perfetto Trace để bắt thủ phạm gây giật lag
Đo đạc chính xác đoạn animation nào vượt quá 8.3ms trên điện thoại thật:

```kotlin
import androidx.tracing.trace

inline fun <T> traceFrame(sectionName: String, block: () -> T): T {
    return trace(sectionName) {
        block()
    }
}

// Cách dùng trong Custom Draw Modifier:
Modifier.drawWithContent {
    traceFrame("MyComplexAnimationDraw") {
        drawContent()
    }
}
```

---

## 4. QUY TẮC CON SỐ BỎ TÚI (RULES OF THUMB)

* **8.3 ms:** Giới hạn tối đa (Budget) cho 1 khung hình trên màn hình 120Hz.
* **0 Recomposition:** Mục tiêu bắt buộc cho các animation cuộn trang hoặc trượt vị trí liên tục.
* **graphicsLayer:** Luôn ưu tiên dùng `graphicsLayer` cho 5 thuộc tính: `translationX/Y`, `scaleX/Y`, `alpha`, `rotationZ`, và `shadowElevation`.

---

## 5. CHECKLIST KIỂM DUYỆT ANIMATION (PR CHECKLIST)

- [ ] **Không đọc State animation trong thân hàm Composable:** Phải đọc trong lambda modifier dạng `{ ... }`.
- [ ] **Dùng `graphicsLayer` thay cho `offset`:** Mọi phép tịnh tiến vị trí liên tục phải dùng GPU translation.
- [ ] **Không cấp phát đối tượng mới (Object allocation) trong Draw scope:** Không gọi `Paint()`, `Path()` hay `Color()` mới trong mỗi frame vẽ để chống Garbage Collection (GC) gây drop frame.
- [ ] **Test trên máy 120Hz thật:** Bật tính năng *"Show refresh rate"* trong Developer Options; số khung hình giữ vững 120FPS khi animation chạy.
