# Cheatsheet & Best Practices: Accessibility (A11y) & Inclusive Motion

> **Tài liệu tra cứu nhanh (Quick-Lookup Handbook) dành cho Mobile Engineer**  
> **Chủ đề:** Khả năng tiếp cận cho người dùng yếu thế, Chế độ giảm chuyển động (`prefers-reduced-motion`), Thông báo cho Screen Reader (TalkBack Live Semantics), và Bảo toàn chuẩn Touch Target 48dp.

---

## 1. BẢNG TRA CỨU NHANH TIÊU CHUẨN TIẾP CẬN (A11Y CHEATSHEET)

| Tiêu chuẩn WCAG | Yêu cầu kỹ thuật trên Android | Cách xử lý trong Compose |
| :--- | :--- | :--- |
| **Giảm hoạt họa (Reduced Motion)** | Khi người dùng bật *"Remove animations"* trong Accessibility Settings, tắt toàn bộ hiệu ứng lắc lư | Chuyển toàn bộ `spring()` / `tween()` sang `snap()` hoặc `fadeIn()` tức thì |
| **Kích thước vùng bấm (Touch Target)** | Vùng cảm ứng tối thiểu đạt **48 x 48 dp** bất kể kích thước hình ảnh hiển thị | `Modifier.minimumInteractiveComponentSize()` |
| **Thông báo màn hình đọc (TalkBack)** | Khi hoạt họa kết thúc (ví dụ nút nổ checkmark), người khiếm thị phải nghe thấy trạng thái mới | `Modifier.semantics { liveRegion = LiveRegionMode.Polite }` |

---

## 2. BẢNG SO SÁNH SAI vs ĐÚNG (ANTI-PATTERNS vs BEST PRACTICES)

### ❌ Sai lầm 1: Bắt buộc người dùng bị rối loạn tiền đình phải xem hoạt họa bay lượn
```kotlin
// ❌ BAD: Ép buộc chạy animation lắc lư -> Người dùng nhạy cảm chuyển động sẽ bị chóng mặt, buồn nôn!
val offset by animateDpAsState(targetValue = target, animationSpec = spring())

// ✅ BEST PRACTICE: Kiểm tra cài đặt hệ thống để tự động chuyển sang thay đổi tức thì
val areAnimationsEnabled = rememberAreAnimationsEnabled()
val offset by animateDpAsState(
    targetValue = target,
    animationSpec = if (areAnimationsEnabled) spring() else snap() // Snap = nhảy ngay lập tức 0ms
)
```

---

### ❌ Sai lầm 2: Người dùng TalkBack không biết chuyện gì vừa xảy ra sau hoạt họa
```kotlin
// ❌ BAD: Nút chuyển từ icon Loading sang Checkmark, nhưng TalkBack hoàn toàn im lặng!
Icon(Icons.Default.Check, contentDescription = null)

// ✅ BEST PRACTICE: Dùng liveRegion và stateDescription để TalkBack tự động đọc lên loa
Box(
    modifier = Modifier.semantics {
        stateDescription = if (isSuccess) "Đã lưu thành công" else "Đang xử lý"
        liveRegion = LiveRegionMode.Polite // Tự động đọc khi trạng thái cập nhật
    }
) {
    // UI hiển thị
}
```

---

## 3. BỘ CÔNG THỨC THỰC CHIẾN ĂN LIỀN (READY RECIPES)

### Recipe 1: Helper tự động tôn trọng chế độ Giảm Hoạt Họa (Reduced Motion)
```kotlin
@Composable
fun rememberAreAnimationsEnabled(): Boolean {
    val context = LocalContext.current
    val resolver = context.contentResolver
    
    // Đọc cài đặt Animator duration scale của hệ điều hành
    val animationScale = Settings.Global.getFloat(
        resolver,
        Settings.Global.ANIMATOR_DURATION_SCALE,
        1.0f
    )
    return animationScale != 0f
}

// Wrapper AnimationSpec thích ứng:
@Composable
fun <T> adaptiveAnimation(defaultSpec: AnimationSpec<T>): AnimationSpec<T> {
    val enabled = rememberAreAnimationsEnabled()
    return if (enabled) defaultSpec else snap()
}
```

---

### Recipe 2: Bảo toàn Touch Target 48dp kể cả khi Component thu nhỏ
```kotlin
// Icon chỉ hiển thị 24dp nhưng vùng bấm luôn được mở rộng vô hình thành 48dp
Box(
    modifier = Modifier
        .minimumInteractiveComponentSize() // Tự động mở rộng touch bounds thành 48dp
        .clickable { onIconClick() },
    contentAlignment = Alignment.Center
) {
    Icon(
        imageVector = Icons.Default.Close,
        contentDescription = "Đóng hộp thoại",
        modifier = Modifier.size(24.dp)
    )
}
```

---

## 4. QUY TẮC CON SỐ BỎ TÚI (RULES OF THUMB)

* **48 x 48 dp:** Kích thước cảm ứng tối thiểu bắt buộc theo chuẩn WCAG 2.1 Level AA.
* **0 ms (`snap()`):** Thời lượng animation khi hệ thống bật chế độ *Remove animations*.
* **LiveRegionMode.Polite:** Chế độ đọc Screen Reader lịch sự (chờ máy đọc hết câu hiện tại rồi mới đọc thông báo mới, không ngắt lời thô bạo).

---

## 5. CHECKLIST TIẾP CẬN TRONG HOẠT HỌA (PR CHECKLIST)

- [ ] **Test với tính năng "Remove animations":** Bật trong *Settings -> Accessibility -> Text and display -> Remove animations*; app hoạt động trơn tru không bị kẹt hay treo animation.
- [ ] **Bật TalkBack kiểm thử:** Khi bấm nút thanh toán/lưu dữ liệu, TalkBack đọc to rõ ràng kết quả thành công/thất bại.
- [ ] **Touch Target:** Không có bất kỳ icon bấm được nào có kích thước vùng chạm thực tế nhỏ hơn 48x48dp.
