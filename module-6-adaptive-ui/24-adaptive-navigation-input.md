# Cheatsheet & Best Practices: Chuột, Bàn phím cơ & Bút Stylus trên Android Tablet

> **Tài liệu tra cứu nhanh (Quick-Lookup Handbook) dành cho Mobile Engineer**  
> **Chủ đề:** Hỗ trợ thiết bị ngoại vi trên Tablet, ChromeOS & Samsung DeX: Con trỏ chuột (Mouse Pointer & Hover), Bàn di chuột (Trackpad), Bút cảm ứng (Stylus & Hover Preview), Phím tắt (Hardware Keyboard Shortcuts).

---

## 1. BẢNG TRA CỨU NHANH PHƯƠNG THỨC NHẬP LIỆU (INPUT CHEATSHEET)

| Phương thức | Thiết bị | Hành vi người dùng mong đợi | Modifier / API cần dùng trong Compose |
| :--- | :--- | :--- | :--- |
| **Cảm ứng (Touch)** | Ngón tay | Chạm, vuốt nhanh, giữ | `Modifier.clickable`, `combinedClickable` |
| **Chuột (Mouse)** | Chuột ngoài, Trackpad | Rê chuột (Hover), con lăn cuộn, nhấp chuột phải | `Modifier.hoverable`, `pointerHoverIcon`, `onPointerEvent` |
| **Bàn phím cơ (Keyboard)** | Bàn phím Bluetooth, Type Cover | Điều hướng bằng phím Tab/Mũi tên, phím tắt (Ctrl+C, Ctrl+Enter) | `Modifier.onPreviewKeyEvent`, `Modifier.focusable` |
| **Bút cảm ứng (Stylus)** | S-Pen, Pixel Pen | Rê đầu bút (Hover preview), độ đậm nhạt theo lực nhấn | `pointerType == PointerType.Stylus`, `currentEvent.pressure` |

---

## 2. BẢNG SO SÁNH SAI vs ĐÚNG (ANTI-PATTERNS vs BEST PRACTICES)

### ❌ Sai lầm 1: Nút bấm không đổi màu/icon khi rê chuột qua (No Hover State)
```kotlin
// ❌ BAD: Chỉ xử lý click cảm ứng -> Người dùng cắm chuột vào rê qua không thấy phản hồi gì (như màn hình chết)
Box(
    modifier = Modifier
        .clickable { onClick() }
        .padding(12.dp)
) { Text("Chỉnh sửa") }

// ✅ BEST PRACTICE: Đổi con trỏ chuột thành hình bàn tay (Hand Cursor) và đổi màu nền khi hover
val interactionSource = remember { MutableInteractionSource() }
val isHovered by interactionSource.collectIsHoveredAsState()

Box(
    modifier = Modifier
        .hoverable(interactionSource)
        .pointerHoverIcon(PointerIcon.Hand) // Đổi hình con trỏ chuột
        .background(
            if (isHovered) MaterialTheme.colorScheme.surfaceVariant else Color.Transparent,
            RoundedCornerShape(8.dp)
        )
        .clickable(interactionSource = interactionSource, indication = null) { onClick() }
        .padding(12.dp)
) { Text("Chỉnh sửa") }
```

---

### ❌ Sai lầm 2: Người dùng cắm bàn phím ngoài bấm nút Tab không di chuyển được tiêu điểm (Focus Trap)
```kotlin
// ❌ BAD: Dùng clickable thông thường không cấu hình Focus -> Người dùng gõ bàn phím Tab bị kẹt cứng!
Row(modifier = Modifier.clickable { selectItem() }) {
    Text("Mục số 1")
}

// ✅ BEST PRACTICE: Bật Focusable và vẽ viền nổi bật khi đối tượng được chọn bằng bàn phím
var isFocused by remember { mutableStateOf(false) }
Row(
    modifier = Modifier
        .onFocusChanged { isFocused = it.isFocused }
        .focusable() // Cho phép phím Tab bắt được
        .border(
            width = if (isFocused) 2.dp else 0.dp,
            color = if (isFocused) MaterialTheme.colorScheme.primary else Color.Transparent,
            shape = RoundedCornerShape(8.dp)
        )
        .clickable { selectItem() }
) {
    Text("Mục số 1")
}
```

---

### ❌ Sai lầm 3: Không bắt phím tắt phổ thông (Ctrl + S để Lưu, Enter để Gửi)
```kotlin
// ❌ BAD: Buộc người dùng đang gõ bàn phím ngoài phải nhấc tay lên chạm màn hình để bấm nút Gửi
TextField(value = message, onValueChange = { message = it })
Button(onClick = { onSend() }) { Text("Gửi") }

// ✅ BEST PRACTICE: Lắng nghe tổ hợp phím tắt Ctrl + Enter hoặc Enter để gửi tin nhắn ngay
TextField(
    value = message,
    onValueChange = { message = it },
    modifier = Modifier.onPreviewKeyEvent { event ->
        if (event.type == KeyEventType.KeyDown && 
            event.key == Key.Enter && 
            event.isCtrlPressed) {
            onSend()
            true // Đã tiêu thụ sự kiện
        } else {
            false
        }
    }
)
```

---

## 3. BỘ CÔNG THỨC THỰC CHIẾN ĂN LIỀN (READY RECIPES)

### Recipe 1: Tooltip xem trước khi rê đầu bút Stylus (Hover Preview)
Rê bút S-Pen / Pixel Pen lại gần ảnh mà không cần chạm màn hình, ảnh tự phóng to xem trước:

```kotlin
@OptIn(ExperimentalComposeUiApi::class)
@Composable
fun StylusHoverPreviewImage(
    thumbnailUrl: String,
    modifier: Modifier = Modifier
) {
    var isStylusHovering by remember { mutableStateOf(false) }

    Box(
        modifier = modifier
            .pointerInput(Unit) {
                awaitPointerEventScope {
                    while (true) {
                        val event = awaitPointerEvent()
                        // Kiểm tra xem sự kiện có phải từ đầu bút Stylus không
                        val isStylus = event.changes.any { it.type == PointerType.Stylus }
                        isStylusHovering = isStylus && event.type == PointerEventType.Move
                    }
                }
            }
    ) {
        AsyncImage(model = thumbnailUrl, contentDescription = null)
        
        if (isStylusHovering) {
            Surface(
                tonalElevation = 8.dp,
                shape = RoundedCornerShape(12.dp),
                modifier = Modifier.align(Alignment.TopEnd).padding(8.dp)
            ) {
                Text("Xem nhanh chi tiết (Hovering)", modifier = Modifier.padding(8.dp))
            }
        }
    }
}
```

---

### Recipe 2: Bộ lắng nghe phím tắt toàn màn hình (Global Keyboard Shortcuts)
Tích hợp phím tắt `Ctrl + F` (Tìm kiếm) và `Esc` (Đóng hộp thoại) cho máy tính bảng:

```kotlin
@Composable
fun DesktopShortcutsHandler(
    onSearch: () -> Unit,
    onEscape: () -> Unit,
    content: @Composable () -> Unit
) {
    val focusRequester = remember { FocusRequester() }

    Box(
        modifier = Modifier
            .fillMaxSize()
            .focusRequester(focusRequester)
            .focusable()
            .onKeyEvent { event ->
                if (event.type == KeyEventType.KeyDown) {
                    when {
                        event.isCtrlPressed && event.key == Key.F -> {
                            onSearch(); true
                        }
                        event.key == Key.Escape -> {
                            onEscape(); true
                        }
                        else -> false
                    }
                } else false
            }
    ) {
        content()
    }

    LaunchedEffect(Unit) {
        focusRequester.requestFocus()
    }
}
```

---

## 4. QUY TẮC CON SỐ BỎ TÚI (RULES OF THUMB)

* **48 x 48 dp:** Kích thước bấm tối thiểu khi thao tác bằng ngón tay.
* **32 x 32 dp:** Kích thước bấm tối thiểu chấp nhận được khi có con trỏ chuột chính xác (Mouse input).
* **PointerIcon.Hand:** Luôn luôn gán cho mọi Button, Hyperlink hoặc Card có thể nhấp chuột được.
* **PointerIcon.Text:** Tự động gán cho vùng văn bản có thể chọn hoặc ô nhập liệu.

---

## 5. CHECKLIST ĐA PHƯƠNG THỨC NHẬP LIỆU (PR CHECKLIST)

- [ ] **Rê chuột qua Button:** Con trỏ chuột đổi sang `Hand` và button đổi màu nhẹ (hover highlight).
- [ ] **Nhấn phím Tab:** Tiêu điểm (Focus highlight) di chuyển tuần tự qua các ô nhập liệu và nút bấm một cách rõ ràng.
- [ ] **Hỗ trợ phím tắt cơ bản:** Các tác vụ chính hỗ trợ phím `Enter` / `Ctrl+Enter` / `Esc`.
- [ ] **Bút cảm ứng không vẽ nhầm:** Đặt lòng bàn tay lên màn hình khi viết bằng bút không gây kích hoạt nút bấm nhầm (Palm Rejection).
