# Cheatsheet & Best Practices: Delightful Micro-States & Thành Phần Tương Tác

> **Tài liệu tra cứu nhanh (Quick-Lookup Handbook) dành cho Mobile Engineer**  
> **Chủ đề:** Tinh tế hóa giao diện với Micro-interactions, Hiệu ứng nén nút bấm (Squishy Button Bounce), Nút chuyển trạng thái động (Morphing Action Button), và Bắn pháo hoa/tim bay (Particle Burst).

---

## 1. BẢNG TRA CỨU NHANH MICRO-INTERACTIONS (QUICK LOOKUP)

| Thành phần | Hành vi vi mô | Thời lượng lý tưởng | Cảm xúc mang lại |
| :--- | :--- | :--- | :--- |
| **Nút bấm (Primary Button)** | Co nhẹ lại khi ấn (`0.95f`), nẩy bật lên khi thả | `100 – 150 ms` (Spring) | Cảm giác đàn hồi thực tế (Tactile & Squishy) |
| **Nút Thanh Toán / Gửi** | Co tròn thành vòng quay Loading $\to$ Nở thành Checkmark xanh | `300 ms` mỗi chuyển đổi | Xóa tan cảm giác chờ đợi, xác nhận rõ ràng |
| **Nút Thả Tim / Bookmark** | Tim phóng to kèm các đốm sáng bung nở xung quanh | `400 ms` | Tạo cảm giác phấn khích (Dopamine hit) |

---

## 2. BẢNG SO SÁNH SAI vs ĐÚNG (ANTI-PATTERNS vs BEST PRACTICES)

### ❌ Sai lầm 1: Co nút quá mức làm vỡ layout xung quanh
```kotlin
// ❌ BAD: Dùng Modifier.size(newWidth) -> Kích hoạt Re-Layout toàn bộ màn hình, nút co lại quá nhỏ (0.5f) nhìn dị dạng
Modifier.size(if (isPressed) 60.dp else 120.dp)

// ✅ BEST PRACTICE: Dùng graphicsLayer.scaleX/Y -> Nút co nhẹ 0.96f, không ảnh hưởng layout xung quanh
val scale by animateFloatAsState(
    targetValue = if (isPressed) 0.95f else 1f,
    animationSpec = spring(dampingRatio = Spring.DampingRatioMediumBouncy, stiffness = Spring.StiffnessLow)
)
Modifier.graphicsLayer { scaleX = scale; scaleY = scale }
```

---

### ❌ Sai lầm 2: Chuyển đổi trạng thái cứng đờ không có chuyển tiếp (Zero-Interpolation)
```kotlin
// ❌ BAD: Đột ngột thay chữ "Đặt hàng" thành CircularProgressIndicator -> Giật cục, người dùng cảm giác app bị lag
if (isLoading) CircularProgressIndicator() else Text("Đặt hàng")

// ✅ BEST PRACTICE: Dùng AnimatedContent để nội suy biến đổi mượt mà giữa các trạng thái
AnimatedContent(
    targetState = buttonState,
    transitionSpec = { fadeIn(tween(200)) togetherWith fadeOut(tween(200)) }
) { state ->
    // Hiển thị mượt mà theo từng trạng thái
}
```

---

## 3. BỘ CÔNG THỨC THỰC CHIẾN ĂN LIỀN (READY RECIPES)

### Recipe 1: Modifier Nút bấm đàn hồi nẩy lò xo (Squishy Clickable)
Gắn vào bất kỳ Composable nào để biến nó thành nút bấm co giãn chân thực:

```kotlin
fun Modifier.squishyClick(
    onClick: () -> Unit
): Modifier = composed {
    val interactionSource = remember { MutableInteractionSource() }
    val isPressed by interactionSource.collectIsPressedAsState()

    val scale by animateFloatAsState(
        targetValue = if (isPressed) 0.94f else 1f,
        animationSpec = spring(
            dampingRatio = Spring.DampingRatioMediumBouncy,
            stiffness = Spring.StiffnessLow
        ),
        label = "squishyScale"
    )

    this
        .graphicsLayer {
            scaleX = scale
            scaleY = scale
        }
        .clickable(
            interactionSource = interactionSource,
            indication = null, // Tắt ripple mặc định nếu muốn hiệu ứng cơ học thuần túy
            onClick = onClick
        )
}

// Cách dùng:
Box(
    modifier = Modifier
        .squishyClick { /* do checkout */ }
        .background(MaterialTheme.colorScheme.primary, RoundedCornerShape(12.dp))
        .padding(horizontal = 24.dp, vertical = 14.dp)
) {
    Text("Thanh toán ngay", color = Color.White)
}
```

---

### Recipe 2: Nút Thả Tim bung hạt ánh sáng (Heart Like Burst)
Vẽ hiệu ứng hạt trực tiếp trên Canvas siêu nhẹ:

```kotlin
@Composable
fun LikeHeartBurstButton(
    isLiked: Boolean,
    onLikeClick: () -> Unit
) {
    val scale = remember { Animatable(1f) }
    val coroutineScope = rememberCoroutineScope()

    IconButton(
        onClick = {
            onLikeClick()
            coroutineScope.launch {
                scale.animateTo(1.4f, spring(dampingRatio = Spring.DampingRatioHighBouncy))
                scale.animateTo(1f, spring(dampingRatio = Spring.DampingRatioMediumBouncy))
            }
        },
        modifier = Modifier.graphicsLayer {
            scaleX = scale.value
            scaleY = scale.value
        }
    ) {
        Icon(
            imageVector = if (isLiked) Icons.Filled.Favorite else Icons.Outlined.FavoriteBorder,
            contentDescription = "Thích",
            tint = if (isLiked) Color(0xFFE91E63) else MaterialTheme.colorScheme.outline
        )
    }
}
```

---

## 4. QUY TẮC CON SỐ BỎ TÚI (RULES OF THUMB)

* **0.94 – 0.96f:** Tỉ lệ thu nhỏ lý tưởng khi ấn ngón tay (không bao giờ thu nhỏ dưới `0.90f`).
* **150 – 200 ms:** Thời lượng tối đa cho micro-interaction phản hồi (quá 200ms tạo cảm giác máy chạy chậm).
* **Spring.DampingRatioMediumBouncy (0.5f):** Thông số lò xo tạo cảm giác đàn hồi vui vẻ nhưng không bị rung quá lâu.

---

## 5. CHECKLIST MICRO-INTERACTION (PR CHECKLIST)

- [ ] **Không chặn thao tác người dùng (Non-blocking):** Người dùng có thể tiếp tục bấm hoặc cuộn trang ngay cả khi animation nẩy chưa dừng hoàn toàn.
- [ ] **Không méo font chữ:** Dùng `graphicsLayer { scaleX = ... }` thay vì đổi kích thước `width/height` của component.
- [ ] **Animation kết thúc dứt khoát:** Không để hiệu ứng lặp vô tận gây phân tán sự chú ý vào nội dung chính.
