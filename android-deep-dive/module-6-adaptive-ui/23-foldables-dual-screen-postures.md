# Cheatsheet & Best Practices: Foldables & Posture Recognition trong Jetpack Compose

> **Tài liệu tra cứu nhanh (Quick-Lookup Handbook) dành cho Mobile Engineer**  
> **Chủ đề:** Màn hình gập (Galaxy Z Fold, Z Flip, Pixel Fold), Cảm biến bản lề (Hinge Sensor), Tư thế gập (Tabletop, Book mode), và Vùng chết rãnh gập (Crease / Dead Zones).

---

## 1. BẢNG TRA CỨU NHANH TƯ THẾ THIẾT BỊ GẬP (POSTURES CHEATSHEET)

| Tư thế gập | Tên kỹ thuật (`FoldingFeature`) | Trạng thái bản lề | Thiết bị điển hình | Hành vi giao diện chuẩn |
| :--- | :--- | :--- | :--- | :--- |
| **Gập góc 90° đặt bàn** | **Tabletop / Flex Mode** | `State.HALF_OPENED` + `Orientation.HORIZONTAL` | Z Flip, Z Fold đặt trên bàn | **Nửa trên:** Màn hình xem (Video / Viewfinder)<br>**Nửa dưới:** Bảng điều khiển (Playback controls / Shutter) |
| **Gập góc dựng sách** | **Book Posture** | `State.HALF_OPENED` + `Orientation.VERTICAL` | Z Fold mở hé như cuốn sách | **Trái:** Danh mục / Trang trước<br>**Phải:** Nội dung / Trang sau |
| **Mở phẳng 180°** | **Flat Mode** | `State.FLAT` | Cầm hai tay mở rộng | Hiển thị 2 Pane song song hoặc Canvas toàn màn hình |

---

## 2. BẢNG SO SÁNH SAI vs ĐÚNG (ANTI-PATTERNS vs BEST PRACTICES)

### ❌ Sai lầm 1: Để chữ hoặc nút bấm đè lên rãnh gập (Hinge Crease Occlusion)
```kotlin
// ❌ BAD: Canh giữa toàn bộ layout -> Chữ hoặc nút bấm bị gãy đôi ngay rãnh gập vật lý!
Box(modifier = Modifier.fillMaxSize()) {
    Button(
        onClick = { /* record */ },
        modifier = Modifier.align(Alignment.Center) // Ngay giữa rãnh gập!
    ) { Text("Bắt đầu ghi âm") }
}

// ✅ BEST PRACTICE: Tách nội dung sang 2 bên hoặc neo theo 1 nửa màn hình khả dụng
// Tránh vùng hinge bounds hoàn toàn
val foldingFeature = rememberFoldingFeature()
Box(modifier = Modifier.fillMaxSize()) {
    if (foldingFeature?.isTabletop == true) {
        // Nửa dưới hiển thị nút bấm, không bao giờ bị cắt
        ControlPane(modifier = Modifier.align(Alignment.BottomCenter))
    }
}
```

---

### ❌ Sai lầm 2: Bỏ qua vùng cảm ứng chết quanh bản lề (Dead Touch Zone)
```kotlin
// ❌ BAD: Đặt thanh trượt Seekbar chạy xuyên qua giữa màn hình gập
Slider(
    value = progress,
    onValueChange = { progress = it },
    modifier = Modifier.fillMaxWidth().padding(horizontal = 16.dp)
    // Người dùng vuốt ngón tay qua rãnh gập bị gián đoạn cảm ứng (Touch dropped)!
)

// ✅ BEST PRACTICE: Neo thanh trượt trọn vẹn vào một nửa màn hình (Top hoặc Bottom pane)
ControlPanelInBottomHalf {
    Slider(
        value = progress,
        onValueChange = { progress = it },
        modifier = Modifier.fillMaxWidth()
    )
}
```

---

### ❌ Sai lầm 3: Reload lại dữ liệu hoặc khởi tạo lại Media Player khi gập/mở máy
```kotlin
// ❌ BAD: Gọi API hoặc khởi tạo Player trong Composable mà không giữ qua ViewModel/rememberSaveable
// Khi mở/gập máy, Activity nhận Configuration Change -> Video bị khựng hoặc phát lại từ đầu!
@Composable
fun VideoScreen() {
    val player = remember { ExoPlayer.Builder(context).build() } // Bị tạo lại khi unfold!
}

// ✅ BEST PRACTICE: Đưa Player và Playback State vào ViewModel sống sót qua vòng đời
@Composable
fun VideoScreen(viewModel: VideoPlayerViewModel) {
    val playbackState by viewModel.playbackState.collectAsStateWithLifecycle()
    // Video tiếp tục phát liền mạch không giật 1 khung hình khi gập/mở
}
```

---

## 3. BỘ CÔNG THỨC THỰC CHIẾN ĂN LIỀN (READY RECIPES)

### Recipe 1: Trích xuất FoldingFeature chính xác từ WindowManager
```kotlin
// dependencies: implementation("androidx.window:window:1.3.0")
@Composable
fun rememberFoldingFeature(): FoldingFeature? {
    val windowInfoTracker = WindowInfoTracker.getOrCreate(LocalContext.current)
    val activity = LocalContext.current as? Activity ?: return null
    
    val layoutInfo by windowInfoTracker
        .windowLayoutInfo(activity)
        .collectAsStateWithLifecycle(initialValue = null)

    return layoutInfo?.displayFeatures
        ?.filterIsInstance<FoldingFeature>()
        ?.firstOrNull()
}

// Extension helper kiểm tra nhanh tư thế
val FoldingFeature.isTabletop: Boolean
    get() = state == FoldingFeature.State.HALF_OPENED && orientation == FoldingFeature.Orientation.HORIZONTAL

val FoldingFeature.isBookPosture: Boolean
    get() = state == FoldingFeature.State.HALF_OPENED && orientation == FoldingFeature.Orientation.VERTICAL
```

---

### Recipe 2: Giao diện Video Player tự động vào Tabletop / Flex Mode
Đặt máy lên bàn: Nửa trên tự động thành màn hình chiếu, nửa dưới thành cụm điều khiển:

```kotlin
@Composable
fun PostureAwareVideoPlayer(
    videoContent: @Composable () -> Unit,
    controlContent: @Composable () -> Unit
) {
    val foldingFeature = rememberFoldingFeature()

    if (foldingFeature?.isTabletop == true) {
        // CHẾ ĐỘ ĐẶT BÀN: Chia đôi 2 nửa độc lập quanh rãnh gập
        Column(modifier = Modifier.fillMaxSize()) {
            Box(
                modifier = Modifier
                    .weight(1f)
                    .fillMaxWidth()
                    .background(Color.Black),
                contentAlignment = Alignment.Center
            ) {
                videoContent()
            }

            // Khoảng trống an toàn tránh rãnh gập vật lý
            Spacer(modifier = Modifier.height(with(LocalDensity.current) { foldingFeature.bounds.height().toDp() }))

            Box(
                modifier = Modifier
                    .weight(1f)
                    .fillMaxWidth()
                    .background(MaterialTheme.colorScheme.surface),
                contentAlignment = Alignment.Center
            ) {
                controlContent()
            }
        }
    } else {
        // CHẾ ĐỘ THƯỜNG: Video đè lên trên controls
        Box(modifier = Modifier.fillMaxSize()) {
            videoContent()
            controlContent()
        }
    }
}
```

---

## 4. QUY TẮC CON SỐ BỎ TÚI (RULES OF THUMB)

* **80° – 110°:** Khoảng góc gập lý tưởng nhất mà người dùng hay đặt máy ở tư thế Tabletop.
* **0 dp:** Chiều cao của rãnh gập trên các máy màn hình gập liền (Z Fold, Pixel Fold) — `bounds.height()` có thể bằng 0dp nhưng vị trí rãnh vẫn ngăn cách hai nửa màn hình.
* **> 0 dp:** Bề rộng/chiều cao bản lề vật lý trên các thiết bị 2 màn hình rời (Surface Duo).
* **300 ms:** Thời gian trễ (debounce) tối đa cần cấu hình khi lắng nghe sự kiện xoay/gập máy để tránh Layout Jitter.

---

## 5. CHECKLIST KIỂM DUYỆT FOLDABLES (PR CHECKLIST)

- [ ] **Test trên Emulator gập (7.6" Fold-in with outer display):** Thử chuyển đổi qua lại giữa màn hình trong và màn hình ngoài; app không bị crash.
- [ ] **Kiểm tra rãnh gập:** Không có bất kỳ dòng chữ (Text), nút bấm (Button), hay ô nhập liệu (TextField) nào bị đè ngay giữa nếp gấp.
- [ ] **Giữ nguyên trạng thái:** Khi gập hoặc mở máy giữa chừng, form đang nhập dở hoặc video đang phát không bị reset.
- [ ] **Hỗ trợ Flex/Tabletop mode:** Khi gập 90 độ đặt bàn, giao diện tự động chia 2 nửa chức năng hợp lý.
