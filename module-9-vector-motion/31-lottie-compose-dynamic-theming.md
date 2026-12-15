# Cheatsheet & Best Practices: Lottie Compose Deep Dive & Theming Động

> **Tài liệu tra cứu nhanh (Quick-Lookup Handbook) dành cho Mobile Engineer**  
> **Chủ đề:** Tích hợp Lottie trong Compose (`lottie-compose`), Thay đổi màu sắc theo Dark/Light theme thời gian thực (`Dynamic Properties`), Điều khiển tua khung hình theo cử chỉ (Interactive Scrubbing), và Quản lý Markers.

---

## 1. BẢNG TRA CỨU NHANH API LOTTIE COMPOSE (QUICK LOOKUP)

| Hàm / Thuộc tính | Mục đích sử dụng | Lưu ý hiệu năng |
| :--- | :--- | :--- |
| `rememberLottieComposition(...)` | Tải và giải mã file JSON (Raw res, Assets, URL) | Luôn bọc bằng `remember` để tránh parse lại JSON khi Recompose |
| `animateLottieCompositionAsState(...)` | Điều khiển tiến trình chạy tự động (Progress 0.0 $\to$ 1.0) | Đặt `isPlaying = false` khi Composable ra khỏi màn hình |
| `rememberLottieDynamicProperties(...)` | Đổi màu vector, đổi text bên trong Lottie theo code Kotlin | Cho phép 1 file JSON dùng chung cho cả Light & Dark Theme |
| `LottieAnimation(progress = { ... })` | Điều khiển tiến trình thủ công bằng ngón tay (Scrubbing) | Đọc progress dạng lambda để bỏ qua Recomposition |

---

## 2. BẢNG SO SÁNH SAI vs ĐÚNG (ANTI-PATTERNS vs BEST PRACTICES)

### ❌ Sai lầm 1: Hardcode màu trong file After Effects khiến Dark Mode bị chói lóa
```kotlin
// ❌ BAD: Dùng trực tiếp file JSON gốc -> Khi bật Dark Mode, nền app đen nhưng nhân vật hoạt họa vẫn mang màu trắng tinh chói mắt!
LottieAnimation(composition = composition)

// ✅ BEST PRACTICE: Dùng Dynamic Properties để đổi màu vector theo Material 3 ColorScheme
val primaryColor = MaterialTheme.colorScheme.primary.toArgb()
val dynamicProperties = rememberLottieDynamicProperties(
    rememberLottieDynamicProperty(
        property = LottieProperty.COLOR,
        value = primaryColor,
        keyPath = arrayOf("**", "Fill 1") // Đổi toàn bộ layer Fill 1 thành màu Theme!
    )
)
LottieAnimation(composition = composition, dynamicProperties = dynamicProperties)
```

---

### ❌ Sai lầm 2: Animation chạy ngầm vô tận khi người dùng đã chuyển tab (Battery Drain)
```kotlin
// ❌ BAD: iterations = LottieConstants.IterateForever không kiểm soát -> Ăn pin và CPU liên tục dưới nền!
val progress by animateLottieCompositionAsState(
    composition,
    iterations = LottieConstants.IterateForever
)

// ✅ BEST PRACTICE: Ngắt chạy hoạt họa khi Composable rơi vào trạng thái ẩn (Lifecycle-aware)
val isVisible = LocalLifecycleOwner.current.lifecycle.currentState.isAtLeast(Lifecycle.State.RESUMED)
val progress by animateLottieCompositionAsState(
    composition,
    isPlaying = isVisible, // Tự dừng khi app vào Background hoặc che khuất!
    iterations = LottieConstants.IterateForever
)
```

---

## 3. BỘ CÔNG THỨC THỰC CHIẾN ĂN LIỀN (READY RECIPES)

### Recipe 1: Lottie Onboarding tua tiến trình theo cử chỉ vuốt ngón tay (Scrubbing)
Khi người dùng vuốt `HorizontalPager`, animation Lottie tua mượt mà từng khung hình theo vị trí ngón tay:

```kotlin
// dependencies: implementation("com.airbnb.android:lottie-compose:6.5.0")
@Composable
fun InteractiveLottiePager(pagerState: PagerState) {
    val composition by rememberLottieComposition(LottieCompositionSpec.RawRes(R.raw.onboarding_anim))

    // Tính toán tiến trình từ 0.0f đến 1.0f dựa trên trang hiện tại và độ lệch ngón tay
    val progressProvider = {
        val totalPages = pagerState.pageCount.coerceAtLeast(1)
        val currentPage = pagerState.currentPage
        val pageOffset = pagerState.currentPageOffsetFraction
        ((currentPage + pageOffset) / (totalPages - 1).coerceAtLeast(1)).coerceIn(0f, 1f)
    }

    LottieAnimation(
        composition = composition,
        progress = progressProvider, // Truyền Lambda để vẽ mượt 120 FPS không Recompose!
        modifier = Modifier.size(300.dp)
    )
}
```

---

### Recipe 2: Một file Lottie chạy 3 trạng thái Intro $\to$ Loop $\to$ Outro theo Marker
```kotlin
@Composable
fun MarkerControlledLottie(status: OrderStatus) {
    val composition by rememberLottieComposition(LottieCompositionSpec.RawRes(R.raw.order_status))
    
    // Đọc frame tương ứng với Marker được gắn trong After Effects
    val targetRange = when (status) {
        OrderStatus.PENDING -> 0..30      // Marker: "intro"
        OrderStatus.SHIPPED -> 31..90     // Marker: "loop"
        OrderStatus.DELIVERED -> 91..120  // Marker: "outro"
    }

    val anim = rememberLottieAnimatable()
    LaunchedEffect(status) {
        anim.animate(
            composition = composition,
            clipSpec = LottieClipSpec.Frame(min = targetRange.first, max = targetRange.last)
        )
    }

    LottieAnimation(composition = composition, progress = { anim.progress })
}
```

---

## 4. QUY TẮC CON SỐ BỎ TÚI (RULES OF THUMB)

* **60 FPS:** Giới hạn tốc độ khung hình (Frame Rate) nên thiết lập khi Designer xuất file JSON từ Bodymovin (tránh xuất 120 FPS thừa thãi làm tăng dung lượng file).
* **< 150 KB:** Kích thước file JSON Lottie tối ưu cho di động (trên 500KB phải yêu cầu nén lại path).
* **KeyPath `arrayOf("**")`:** Đại diện cho toàn bộ các layer bên trong hệ thống phân cấp vector.

---

## 5. CHECKLIST LOTTIE COMPOSE (PR CHECKLIST)

- [ ] **Tương thích Dark Mode:** Đã áp dụng `rememberLottieDynamicProperties` hoặc kiểm tra xem animation có bị tương phản kém trên nền tối không.
- [ ] **Dừng chạy ngầm:** Animation không tiếp tục quay khi người dùng chuyển sang màn hình khác.
- [ ] **Dùng lambda `progress = { ... }`:** Không truyền giá trị thô gây Recomposition vòng tròn.
