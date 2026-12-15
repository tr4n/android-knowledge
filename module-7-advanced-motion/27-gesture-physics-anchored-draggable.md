# Cheatsheet & Best Practices: Cử Chỉ Vật Lý & AnchoredDraggable trong Compose

> **Tài liệu tra cứu nhanh (Quick-Lookup Handbook) dành cho Mobile Engineer**  
> **Chủ đề:** Cử chỉ vuốt kéo mượt mà, Thay thế `Swipeable` cũ bằng `AnchoredDraggable`, Vật lý lò xo (`SpringSpec`), Bảo toàn vận tốc ngón tay (`VelocityTracker`), và Nested Scrolling.

---

## 1. BẢNG TRA CỨU THÔNG SỐ VẬT LÝ LÒ XO (SPRING PHYSICS CHEATSHEET)

Trong hoạt họa di động hiện đại, **CẤM DÙNG** `tween(duration)` cho cử chỉ ngón tay. Bắt buộc dùng `spring()` vì lò xo bảo toàn vận tốc và có thể bị gián đoạn giữa chừng tự nhiên:

| Thông số | Giá trị chuẩn | Cảm giác tương tác mang lại | Use case thực tế |
| :--- | :--- | :--- | :--- |
| **DampingRatio** | `Spring.DampingRatioNoBouncy` (1.0f) | Dừng dứt khoát, không nẩy | Vuốt chuyển trang, BottomSheet thông thường |
| **DampingRatio** | `Spring.DampingRatioLowBouncy` (0.75f) | Nẩy nhẹ tự nhiên (Natural bounce) | Thả nút bấm, Swipe-to-dismiss, Rubber-band |
| **DampingRatio** | `Spring.DampingRatioMediumBouncy` (0.5f) | Nẩy tưng tưng vui mắt | Hiệu ứng chúc mừng, thả tim, game UI |
| **Stiffness** | `Spring.StiffnessHigh` (10,000) | Cực nhanh, bám sát ngón tay | Vuốt danh sách (Fling list) |
| **Stiffness** | `Spring.StiffnessMedium` (1,500) | Tốc độ vừa phải (Mặc định) | Kéo mở BottomSheet |
| **Stiffness** | `Spring.StiffnessLow` (200) | Chuyển động lững lờ, bay bổng | Bong bóng nổi, hiệu ứng trôi |

---

## 2. BẢNG SO SÁNH SAI vs ĐÚNG (ANTI-PATTERNS vs BEST PRACTICES)

### ❌ Sai lầm 1: Ép thời gian cố định bằng `tween()` khi người dùng thả ngón tay
```kotlin
// ❌ BAD: Dù người dùng vuốt rất mạnh hay vuốt nhẹ, animation vẫn chạy đúng 300ms -> Cảm giác bị khựng và giả tạo!
animateTo(targetValue, animationSpec = tween(durationMillis = 300))

// ✅ BEST PRACTICE: Dùng spring() kết hợp vận tốc ban đầu (Initial Velocity) từ ngón tay
val flingVelocity = velocityTracker.calculateVelocity().y
animatable.animateTo(
    targetValue = targetOffset,
    initialVelocity = flingVelocity, // Kế thừa toàn bộ động năng ngón tay!
    animationSpec = spring(stiffness = Spring.StiffnessMediumLow)
)
```

---

### ❌ Sai lầm 2: Dùng API `Swipeable` lỗi thời thay vì `AnchoredDraggable`
```kotlin
// ❌ BAD: Dùng Swipeable cũ (Đã deprecated từ Compose 1.4+) -> Rất khó xử lý kích thước động và nested scroll
Modifier.swipeable(...)

// ✅ BEST PRACTICE: Dùng AnchoredDraggable (Foundation API hiện đại)
val state = remember {
    AnchoredDraggableState(
        initialValue = DragAnchor.Collapsed,
        positionalThreshold = { distance -> distance * 0.5f },
        velocityThreshold = { 125.dp.toPx() },
        snapAnimationSpec = spring(),
        decayAnimationSpec = exponentialDecay()
    )
}
```

---

## 3. BỘ CÔNG THỨC THỰC CHIẾN ĂN LIỀN (READY RECIPES)

### Recipe: Vuốt để Xóa (Swipe-to-Reveal Action) chuẩn 120 FPS
Kéo sang trái để lộ nút Xóa, thả tay tự động hít vào mốc gần nhất:

```kotlin
enum class DragAnchor { Center, Revealed }

@OptIn(ExperimentalFoundationApi::class)
@Composable
fun SwipeableActionItem(
    onDelete: () -> Unit,
    content: @Composable () -> Unit
) {
    val density = LocalDensity.current
    val actionWidthPx = with(density) { 90.dp.toPx() }

    val state = remember {
        AnchoredDraggableState(
            initialValue = DragAnchor.Center,
            positionalThreshold = { distance -> distance * 0.5f },
            velocityThreshold = { 100.dp.toPx() },
            snapAnimationSpec = spring(dampingRatio = Spring.DampingRatioLowBouncy)
        )
    }

    // Cập nhật tọa độ các mốc neo (Anchors)
    LaunchedEffect(actionWidthPx) {
        state.updateAnchors(
            DraggableAnchors {
                DragAnchor.Center at 0f
                DragAnchor.Revealed at -actionWidthPx
            }
        )
    }

    Box(
        modifier = Modifier
            .fillMaxWidth()
            .height(72.dp)
    ) {
        // NÚT XÓA Ở PHÍA DƯỚI
        Box(
            modifier = Modifier
                .align(Alignment.CenterEnd)
                .width(90.dp)
                .fillMaxHeight()
                .background(Color(0xFFE53935))
                .clickable { onDelete() },
            contentAlignment = Alignment.Center
        ) {
            Icon(Icons.Default.Delete, contentDescription = "Xóa", tint = Color.White)
        }

        // PHẦN THÂN CARD Ở PHÍA TRÊN (Trượt theo cử chỉ tay)
        Box(
            modifier = Modifier
                .fillMaxSize()
                .graphicsLayer {
                    translationX = state.requireOffset() // Animate tại Draw Phase!
                }
                .anchoredDraggable(state = state, orientation = Orientation.Horizontal)
                .background(MaterialTheme.colorScheme.surface)
        ) {
            content()
        }
    }
}
```

---

## 4. QUY TẮC CON SỐ BỎ TÚI (RULES OF THUMB)

* **50% quãng đường (`distance * 0.5f`):** Ngưỡng dịch chuyển tối ưu để quyết định đối tượng sẽ chuyển sang trạng thái mới hay bật ngược về vị trí cũ.
* **100 – 150 dp/s:** Ngưỡng vận tốc ngón tay tối thiểu (`velocityThreshold`) để xem một cú vuốt là "vuốt nhanh dứt khoát" (Fling) kể cả khi chưa kéo tới 50% quãng đường.

---

## 5. CHECKLIST CỬ CHỈ VẬT LÝ (PR CHECKLIST)

- [ ] **Bảo toàn vận tốc:** Khi vuốt mạnh và thả tay, đối tượng tiếp tục bay theo quán tính ngón tay (không bị dừng khựng rồi mới chạy animation).
- [ ] **Không giật khung hình:** Offset dịch chuyển được cập nhật qua `Modifier.graphicsLayer { translationX = ... }` ở Draw Phase.
- [ ] **Hỗ trợ Cancel/Interruption:** Khi đối tượng đang nẩy lò xo, chạm ngón tay vào lập tức giữ lại được ngay (Interactive).
