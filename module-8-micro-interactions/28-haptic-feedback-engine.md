# Cheatsheet & Best Practices: Haptic Feedback Engine & Xúc Giác Tactile

> **Tài liệu tra cứu nhanh (Quick-Lookup Handbook) dành cho Mobile Engineer**  
> **Chủ đề:** Phản hồi xúc giác (Haptics), Điều khiển mô-tơ rung phần cứng (LRA vs ERM), `VibrationEffect` Waveform, và Thiết kế âm học xúc giác (Tactile UX Design).

---

## 1. BẢNG TRA CỨU NHANH HIỆU ỨNG RUNG THEO HÀNH VI (HAPTIC CHEATSHEET)

| Thao tác người dùng | Cảm giác rung mong muốn | API chuẩn (Android 10+) | Dạng sóng Waveform (Fallback Android 8+) |
| :--- | :--- | :--- | :--- |
| **Cuộn bánh xe chọn ngày/giờ (Picker wheel)** | **Tick siêu nhẹ (Bén, giòn)** | `HapticFeedbackConstants.CLOCK_TICK` | Thời lượng: `10ms`, Biên độ: `40/255` |
| **Bật/Tắt Switch, Chạm Slider** | **Click dứt khoát** | `HapticFeedbackConstants.CONFIRM` | Thời lượng: `20ms`, Biên độ: `120/255` |
| **Nhấn giữ (Long press), Xóa dữ liệu** | **Heavy Click (Nặng, trầm)** | `HapticFeedbackConstants.LONG_PRESS` | Thời lượng: `40ms`, Biên độ: `200/255` |
| **Giao dịch thất bại / Nhập sai OTP** | **Cảnh báo kép (Double Buzz)** | `HapticFeedbackConstants.REJECT` | 2 nhịp: `[30ms rung, 50ms nghỉ, 40ms rung]` |

---

## 2. BẢNG SO SÁNH SAI vs ĐÚNG (ANTI-PATTERNS vs BEST PRACTICES)

### ❌ Sai lầm 1: Dùng hàm `vibrator.vibrate(500)` cổ điển gây giật thót người dùng
```kotlin
// ❌ BAD: Rung 500ms không kiểm soát biên độ -> Mô-tơ gầm rú ầm ĩ, gây khó chịu cực kỳ!
val vibrator = context.getSystemService(Context.VIBRATOR_SERVICE) as Vibrator
vibrator.vibrate(500)

// ✅ BEST PRACTICE: Dùng VibrationEffect với điều khiển biên độ (Amplitude Control)
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
    vibrator.vibrate(VibrationEffect.createPredefined(VibrationEffect.EFFECT_CLICK))
} else {
    vibrator.vibrate(VibrationEffect.createOneShot(20, 100)) // 20ms, lực vừa phải
}
```

---

### ❌ Sai lầm 2: Rung liên tục mỗi pixel khi vuốt thanh cuộn (Haptic Storm)
```kotlin
// ❌ BAD: Mỗi khi offset cuộn thay đổi 1 pixel lại gọi rung -> Quá tải mô-tơ, nóng máy và ngốn pin!
Slider(value = value, onValueChange = { 
    value = it
    haptic.performHapticFeedback(HapticFeedbackType.TextHandleMove) // Quá nhiều!
})

// ✅ BEST PRACTICE: Chỉ phát rung khi giá trị chạm qua các mốc bậc thang (Discrete steps)
var previousStep by remember { mutableIntStateOf(0) }
Slider(value = value, onValueChange = { 
    value = it
    val currentStep = (it * 10).toInt()
    if (currentStep != previousStep) {
        previousStep = currentStep
        haptic.performHapticFeedback(HapticFeedbackType.TextHandleMove) // Chỉ rung đúng 10 lần!
    }
})
```

---

## 3. BỘ CÔNG THỨC THỰC CHIẾN ĂN LIỀN (READY RECIPES)

### Recipe: Trình quản lý Haptic đa tầng tương thích mọi phiên bản Android
Đóng gói logic an toàn, tự động kiểm tra phần cứng và rơi rớt an toàn (Graceful fallback):

```kotlin
class AppHapticManager(private val context: Context) {
    private val vibrator: Vibrator? = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
        val vibratorManager = context.getSystemService(Context.VIBRATOR_MANAGER_SERVICE) as? VibratorManager
        vibratorManager?.defaultVibrator
    } else {
        @Suppress("DEPRECATION")
        context.getSystemService(Context.VIBRATOR_SERVICE) as? Vibrator
    }

    /** Nhấp nhẹ khi chạm mốc slider hoặc cuộn số */
    fun tick() {
        vibrateSafely(durationMs = 12, amplitude = 50, predefinedEffect = VibrationEffect.EFFECT_TICK)
    }

    /** Nhấp dứt khoát khi bật toggle hoặc bấm nút thành công */
    fun click() {
        vibrateSafely(durationMs = 25, amplitude = 140, predefinedEffect = VibrationEffect.EFFECT_CLICK)
    }

    /** Nhịp rung kép cảnh báo lỗi nhập liệu hoặc từ chối */
    fun errorBuzz() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q && vibrator?.hasAmplitudeControl() == true) {
            val timings = longArrayOf(0, 30, 60, 40)
            val amplitudes = intArrayOf(0, 180, 0, 220)
            vibrator.vibrate(VibrationEffect.createWaveform(timings, amplitudes, -1))
        } else {
            @Suppress("DEPRECATION")
            vibrator?.vibrate(longArrayOf(0, 40, 60, 40), -1)
        }
    }

    private fun vibrateSafely(durationMs: Long, amplitude: Int, predefinedEffect: Int) {
        if (vibrator?.hasVibrator() != true) return

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            vibrator.vibrate(VibrationEffect.createPredefined(predefinedEffect))
        } else if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O && vibrator.hasAmplitudeControl()) {
            vibrator.vibrate(VibrationEffect.createOneShot(durationMs, amplitude))
        } else {
            @Suppress("DEPRECATION")
            vibrator.vibrate(durationMs)
        }
    }
}
```

---

## 4. QUY TẮC CON SỐ BỎ TÚI (RULES OF THUMB)

* **10 – 15 ms:** Thời lượng tối ưu cho rung nhấp nhẹ (Tick).
* **20 – 30 ms:** Thời lượng tối ưu cho cú click nút bấm.
* **> 100 ms:** Tuyệt đối tránh trong trải nghiệm thông thường (chỉ dùng cho chuông báo thức hoặc cuộc gọi đến).
* **`hasAmplitudeControl()`:** Luôn kiểm tra tính năng điều khiển biên độ trước khi tạo rung dạng sóng.

---

## 5. CHECKLIST XÚC GIÁC (PR CHECKLIST)

- [ ] **Tôn trọng cài đặt hệ thống:** Không rung nếu người dùng đã tắt rung hệ thống trong mục *Settings -> Sound & vibration*.
- [ ] **Kiểm tra phần cứng tồn tại:** Luôn có `vibrator?.hasVibrator() == true` để không crash trên Tablet giá rẻ không có mô-tơ rung.
- [ ] **Không rung liên tục khi cuộn (Debounce):** Thao tác kéo trượt mượt mà chỉ rung khi chạm các mốc cụ thể.
