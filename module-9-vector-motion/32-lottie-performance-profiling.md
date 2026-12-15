# Cheatsheet & Best Practices: Lottie Profiling, Caching & Tối Ưu Hiệu Năng

> **Tài liệu tra cứu nhanh (Quick-Lookup Handbook) dành cho Mobile Engineer**  
> **Chủ đề:** Tối ưu hóa bộ nhớ RAM, Triệt tiêu drop frame do Lottie, Cấu hình bộ nhớ đệm (`LottieCompositionCache`), Chế độ dựng hình (`RenderMode.HARDWARE` vs `SOFTWARE`), và Bảng quy chuẩn giao việc cho UX Designer.

---

## 1. BẢNG TRA CỨU CHẾ ĐỘ RENDER & HIỆU NĂNG LOTTIE (QUICK LOOKUP)

| Tiêu chí | `RenderMode.HARDWARE` (Mặc định) | `RenderMode.SOFTWARE` |
| :--- | :--- | :--- |
| **Cơ chế dựng hình** | Dùng GPU và RenderThread | Dùng CPU vẽ từng pixel lên Bitmap software |
| **Ưu điểm** | Nhanh, mượt mà 60-120 FPS | Hỗ trợ 100% các hiệu ứng phức tạp (Stroke Dash, Shadows) |
| **Nhược điểm** | Lỗi hiển thị nếu animation có nhiều Mask / Matte lồng nhau | CPU tăng vọt, dễ nóng máy và giật lag trên máy cấu hình yếu |
| **Khi nào nên chọn?** | 90% các animation vector thông thường | Khi GPU gặp lỗi artifact hoặc nét vẽ bị biến dạng |

---

## 2. BẢNG SO SÁNH SAI vs ĐÚNG (ANTI-PATTERNS vs BEST PRACTICES)

### ❌ Sai lầm 1: Nhét Lottie Animation vào từng phần tử của LazyColumn
```kotlin
// ❌ BAD: 50 phần tử trong danh sách cùng chạy Lottie -> CPU quá tải 100%, cuộn trang giật tung tóe!
LazyColumn {
    items(orders) { order ->
        LottieAnimation(composition) // Drop frame hàng loạt!
    }
}

// ✅ BEST PRACTICE: Dùng AnimatedVectorDrawable (AVD) siêu nhẹ trong List, chỉ dùng Lottie ở Header/Detail
LazyColumn {
    items(orders) { order ->
        // AVD chạy trên RenderThread độc lập, 0% CPU Main Thread!
        Icon(painter = rememberAnimatedVectorPainter(...), contentDescription = null)
    }
}
```

---

### ❌ Sai lầm 2: File JSON Lottie chứa ảnh Bitmap Base64 không nén (RAM Leak)
```
// ❌ BAD: Designer kéo file ảnh PNG 2MB vào After Effects rồi xuất JSON -> Chuỗi base64 khổng lồ!
"assets": [
  { "id": "image_0", "p": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA..." } // Tốn 50MB RAM khi giải nén!
]

// ✅ BEST PRACTICE: Yêu cầu Designer chuyển 100% sang Vector Shapes (Shape Layers)
// Không để sót bất kỳ raster bitmap nào bên trong file JSON Lottie.
```

---

## 3. BỘ CÔNG THỨC THỰC CHIẾN ĂN LIỀN (READY RECIPES)

### Recipe: Tải trước Lottie vào Bộ Nhớ Đệm (Preloading & Warm Cache)
Tải ngầm file Lottie vào RAM ở màn hình Splash/Home để khi người dùng mở đến màn hình Checkout/Success, animation nổ tức thì 0ms trễ:

```kotlin
object LottiePreloader {
    fun preload(context: Context, @RawRes rawRes: Int) {
        // Tải bất đồng bộ và tự động lưu vào LottieCompositionCache nội bộ
        LottieCompositionFactory.fromRawRes(context.applicationContext, rawRes)
            .addListener { composition ->
                Log.d("LottiePreloader", "Đã nạp sẵn Lottie: ${composition.duration} ms")
            }
    }
}

// Cách dùng trong Application hoặc Splash Screen:
class MainApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        // Nạp trước các animation quan trọng
        LottiePreloader.preload(this, R.raw.success_celebration)
        LottiePreloader.preload(this, R.raw.empty_cart)
    }
}
```

---

## 4. BẢNG CHECKLIST QUY CHUẨN XUẤT FILE DÀNH CHO UX DESIGNER

Gửi bảng này cho UI/UX Designer trước khi xuất file từ After Effects qua Bodymovin / DotLottie:

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│              CHECKLIST XUẤT FILE AFTER EFFECTS CHUẨN ANDROID MOBILE             │
├─────────────────────────────────────────────────────────────────────────────────┤
│ [x] 1. 100% VECTOR: Chuyển đổi toàn bộ Illustrator/Figma thành Shape Layers.    │
│     -> TUYỆT ĐỐI KHÔNG chứa file ảnh PNG / JPG bên trong file JSON.            │
│ [x] 2. HẠN CHẾ MASKS: Không lồng quá 2 lớp Track Matte / Clipping Mask.        │
│ [x] 3. TỐC ĐỘ KHUNG HÌNH: Xuất đúng 60 FPS (Không xuất 120 FPS thừa thãi).      │
│ [x] 4. THỜI LƯỢNG: Tối đa 2 – 4 giây cho một chu kỳ lặp lại (Loop).             │
│ [x] 5. TỐI ƯU HÓA ĐƯỜNG CONG (Bézier): Loại bỏ các điểm neo (Anchor points) thừa│
│ [x] 6. DUNG LƯỢNG FILE: Dưới 150 KB cho file JSON (.json) hoặc DotLottie (.lottie)│
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. CHECKLIST HIỆU NĂNG LOTTIE TRÊN ANDROID (PR CHECKLIST)

- [ ] **Đã cấu hình Cache:** Không gọi tải lại file từ internet mỗi khi mở màn hình.
- [ ] **Kiểm tra Memory Profiler:** Mức tiêu thụ RAM không tăng vọt quá 15MB khi animation chạy.
- [ ] **Không drop frame trên máy tầm trung:** Thử nghiệm trên thiết bị Android chip Snapdragon 6xx / Helio Gxx, khung hình giữ ổn định $\ge 55\text{ FPS}$.
