# Cheatsheet & Ma Trận Quyết Định: Lottie vs AVD vs Rive vs Native Canvas

> **Tài liệu tra cứu nhanh (Quick-Lookup Handbook) dành cho Mobile Architect & Lead Engineer**  
> **Chủ đề:** So sánh toàn diện 4 công nghệ hoạt họa trên Android, Cây quyết định kiến trúc (Decision Tree), Đánh đổi tài nguyên phần cứng (CPU, GPU, RAM, APK Size), và Chọn đúng công cụ cho từng bài toán.

---

## 1. MA TRẬN SO SÁNH TOÀN DIỆN 4 CÔNG NGHỆ HOẠT HỌA (COMPARISON MATRIX)

| Tiêu chí | 1. AnimatedVectorDrawable (AVD) | 2. Lottie (Airbnb) | 3. Rive (Rive.app) | 4. Native Compose Canvas |
| :--- | :--- | :--- | :--- | :--- |
| **Độ trễ Main Thread** | **0% (Chạy trên RenderThread)** | Vừa $\to$ Cao (Parse JSON & Canvas) | Thấp (C++ Runtime siêu tối ưu) | **0% (Vẽ trực tiếp ở Draw Phase)** |
| **Dung lượng APK** | **0 KB (Tích hợp sẵn Android OS)** | ~300 KB thư viện | ~2 MB C++ NDK Runtime | **0 KB (Tích hợp sẵn Compose)** |
| **Workflow thiết kế** | Android Studio Vector Asset | Adobe After Effects + Bodymovin | Rive Web Editor chuyên nghiệp | Không có (Dev tự viết code toán học) |
| **Hỗ trợ State Machine** | Không (Chỉ chạy tuyến tính A $\to$ B) | Giới hạn (Markers thủ công) | **Vô địch (State Machine tích hợp)** | Tùy biến tự code bằng Kotlin |
| **Hiệu năng trong Lazy List** | **Xuất sắc (Dùng vô tư)** | Kém (Drop frame nếu nhiều item) | Tốt | **Xuất sắc** |
| **Dung lượng file đồ họa** | Siêu nhẹ (~2 - 10 KB XML) | Trung bình (50 - 300 KB JSON) | **Siêu nhẹ (10 - 50 KB Binary)** | Không có file đồ họa |

---

## 2. CÂY QUYẾT ĐỊNH KIẾN TRÚC (DECISION TREE)

Sử dụng sơ đồ này trước khi quyết định đưa thư viện hoặc định dạng hoạt họa vào dự án:

```
Bạn cần làm loại hoạt họa nào?
│
├─► [1. Icon biến hình vi mô: Play ↔ Pause, Menu ↔ Back, Checkbox]
│        └──► CHỌN: AnimatedVectorDrawable (AVD)
│             (Lý do: 0% CPU Main Thread, 0 KB thư viện ngoài, mượt mà tuyệt đối)
│
├─► [2. Minh họa Onboarding, Màn hình Marketing, Trạng thái Trống (Empty State)]
│        └──► CHỌN: Lottie
│             (Lý do: Designer xuất thẳng từ After Effects, tích hợp cực nhanh, giàu biểu cảm)
│
├─► [3. Nhân vật hoạt hình tương tác phức tạp, Game 2D vi mô, Linh vật theo dõi con trỏ]
│        └──► CHỌN: Rive
│             (Lý do: State machine tích hợp sẵn, đổi trạng thái thời gian thực, file siêu nhẹ)
│
└─► [4. Biểu đồ tài chính Real-time, Sóng âm thanh Audio Waveform, Hiệu ứng hạt Canvas]
         └──► CHỌN: Native Compose Canvas (DrawScope)
              (Lý do: Dữ liệu động cập nhật liên tục từ Backend, kiểm soát từng pixel)
```

---

## 3. BẢNG SO SÁNH SAI vs ĐÚNG (ANTI-PATTERNS vs BEST PRACTICES)

### ❌ Sai lầm 1: Dùng Lottie chỉ để làm hiệu ứng biến đổi icon Play $\leftrightarrow$ Pause
```kotlin
// ❌ BAD: Kéo cả thư viện Lottie 300KB và file JSON 40KB chỉ để đổi hình icon 24dp!
LottieAnimation(composition = playPauseComposition, modifier = Modifier.size(24.dp))

// ✅ BEST PRACTICE: Dùng AnimatedVectorDrawable (AVD) thuần túy
val image = AnimatedImageVector.animatedVectorResource(R.drawable.avd_play_to_pause)
var atEnd by remember { mutableStateOf(false) }
Icon(
    painter = rememberAnimatedVectorPainter(image, atEnd),
    contentDescription = "Phát/Tạm dừng",
    modifier = Modifier.clickable { atEnd = !atEnd }.size(24.dp)
)
```

---

### ❌ Sai lầm 2: Bắt dev tự code hàng nghìn dòng Canvas để vẽ tranh minh họa nghệ thuật
```kotlin
// ❌ BAD: Designer vẽ một bức tranh Onboarding kỳ công, dev ngồi mò mẫm vẽ từng cung Bezier Path bằng Canvas -> Mất 2 tuần code mà vẫn xấu hơn bản gốc!

// ✅ BEST PRACTICE: Yêu cầu Designer xuất file Lottie hoặc Rive -> Dev nhúng đúng 3 dòng code chạy ngay chuẩn 100% pixel-perfect.
```

---

## 4. BỘ CÔNG THỨC THỰC CHIẾN ĂN LIỀN (READY RECIPES)

### Recipe: Sóng âm thanh thời gian thực bằng Native Compose Canvas (60-120 FPS)
Biểu diễn âm thanh microphone hoặc sóng nhạc đang phát mà không tốn bất kỳ tài nguyên asset nào:

```kotlin
@Composable
fun AudioWaveformCanvas(
    amplitudes: List<Float>, // Danh sách biên độ âm thanh từ 0.0f đến 1.0f
    modifier: Modifier = Modifier,
    waveColor: Color = MaterialTheme.colorScheme.primary
) {
    Canvas(modifier = modifier.fillMaxWidth().height(60.dp)) {
        val width = size.width
        val height = size.height
        val barCount = amplitudes.size.coerceAtLeast(1)
        val barWidth = (width / (barCount * 1.5f)).coerceAtLeast(4f)
        val gap = barWidth * 0.5f

        amplitudes.forEachIndexed { index, amp ->
            val barHeight = (amp * height).coerceAtLeast(4f)
            val x = index * (barWidth + gap)
            val y = (height - barHeight) / 2f

            drawRoundRect(
                color = waveColor,
                topLeft = Offset(x, y),
                size = Size(barWidth, barHeight),
                cornerRadius = CornerRadius(barWidth / 2, barWidth / 2)
            )
        }
    }
}
```

---

## 5. QUY TẮC CON SỐ BỎ TÚI (RULES OF THUMB)

* **1 thư viện:** Không nên cài đặt cả 2 thư viện Lottie VÀ Rive trong cùng một ứng dụng (chỉ chọn 1 công nghệ vector chính để tối ưu dung lượng APK).
* **0 dependency:** Luôn ưu tiên dùng AVD hoặc Compose Canvas cho các thành phần nằm trong Design System dùng chung.
* **60 FPS trên RenderThread:** Lợi thế tuyệt đối không công nghệ nào vượt qua được của `AnimatedVectorDrawable`.

---

## 6. CHECKLIST ĐÁNH GIÁ KIẾN TRÚC HOẠT HỌA (ARCHITECT PR CHECKLIST)

- [ ] **Lựa chọn đúng công cụ:** Không dùng Lottie cho các icon đơn giản (phải dùng AVD).
- [ ] **Đánh giá APK Size:** Thư viện đồ họa mới thêm vào không làm tăng kích thước bản build release vượt quá ngân sách cho phép (+<500KB).
- [ ] **Không nghẽn Main Thread:** Hoạt họa chạy mượt mà kể cả khi ứng dụng đang bận tải dữ liệu mạng hoặc ghi cơ sở dữ liệu Room dưới nền.
