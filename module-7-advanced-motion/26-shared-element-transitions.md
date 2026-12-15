# Cheatsheet & Best Practices: Shared Element Transitions trong Navigation Compose 2.8+

> **Tài liệu tra cứu nhanh (Quick-Lookup Handbook) dành cho Mobile Engineer**  
> **Chủ đề:** Chuyển đổi phần tử dùng chung (Shared Element) giữa các màn hình, `SharedTransitionLayout`, `sharedElement`, `sharedBounds`, xử lý ảnh mạng (Async Image/Coil), và chống méo chữ (Text stretching).

---

## 1. BẢNG TRA CỨU NHANH API SHARED TRANSITIONS (QUICK LOOKUP)

| Modifier / API | Mục đích sử dụng | Khi nào nên dùng? | Cách hoạt động ngầm định |
| :--- | :--- | :--- | :--- |
| `Modifier.sharedElement(...)` | Chuyển đổi phần tử có **cùng cấu trúc & nội dung** | Hình ảnh đại diện, avatar, icon chính | Vẽ đè một bản sao lên màn hình đích và nội suy kích thước + vị trí |
| `Modifier.sharedBounds(...)` | Chuyển đổi phần tử có **nội dung con khác nhau** | Thẻ (Card) đóng $\to$ Toàn bộ màn hình chi tiết mở rộng | Đồng thời crossfade nội dung bên trong trong khi biến đổi khung bao (Bounds) |
| `SharedTransitionLayout` | Khung chứa gốc bắt buộc | Bọc quanh toàn bộ `NavHost` | Cung cấp ngữ cảnh tọa độ chung (Shared Coordinate Space) |

---

## 2. BẢNG SO SÁNH SAI vs ĐÚNG (ANTI-PATTERNS vs BEST PRACTICES)

### ❌ Sai lầm 1: Méo chữ khi phóng to (Text Stretching / Distortion)
```kotlin
// ❌ BAD: Dùng sharedElement trực tiếp cho Text -> Toàn bộ bitmap chữ bị kéo giãn dị dạng trong lúc bay!
Text(
    text = product.title,
    modifier = Modifier.sharedElement(
        state = rememberSharedContentState(key = "title_${product.id}"),
        animatedVisibilityScope = this
    )
)

// ✅ BEST PRACTICE: Dùng sharedBounds kết hợp skipToLookaheadSize() để chữ tự ngắt dòng tự nhiên
Text(
    text = product.title,
    modifier = Modifier.sharedBounds(
        sharedContentState = rememberSharedContentState(key = "title_${product.id}"),
        animatedVisibilityScope = this,
        resizeMode = SharedTransitionScope.ResizeMode.RemeasureToBounds // Đo đạc lại chữ theo khung mới!
    )
)
```

---

### ❌ Sai lầm 2: Ảnh mạng (Async Image) chưa kịp load gây chớp nháy trắng màn hình
```kotlin
// ❌ BAD: Màn hình đích gọi load ảnh mới toanh -> Đang bay thì ảnh biến thành màn hình trắng chờ load!
AsyncImage(
    model = product.imageUrl,
    contentDescription = null,
    modifier = Modifier.sharedElement(...)
)

// ✅ BEST PRACTICE: Chia sẻ Memory Cache Key của Coil giữa 2 màn hình để ảnh hiển thị tức thì
AsyncImage(
    model = ImageRequest.Builder(LocalContext.current)
        .data(product.imageUrl)
        .memoryCacheKey(product.imageUrl) // Cùng 1 key trong bộ nhớ đệm!
        .placeholderMemoryCacheKey(product.imageUrl)
        .build(),
    contentDescription = null,
    modifier = Modifier.sharedElement(...)
)
```

---

## 3. BỘ CÔNG THỨC THỰC CHIẾN ĂN LIỀN (READY RECIPES)

### Recipe: Toàn bộ cấu hình Shared Element E-Commerce (Chuẩn mực 20 dòng)
Từ thẻ sản phẩm (List Card) bung nở thành ảnh Hero trên màn hình chi tiết:

```kotlin
// dependencies: implementation("androidx.navigation:navigation-compose:2.8.0")
@Composable
fun AppNavigation() {
    val navController = rememberNavController()

    // 1. Khung chứa bao quanh NavHost
    SharedTransitionLayout {
        NavHost(navController = navController, startDestination = "list") {
            composable("list") {
                ProductListScreen(
                    onProductClick = { id -> navController.navigate("detail/$id") },
                    sharedTransitionScope = this@SharedTransitionLayout,
                    animatedVisibilityScope = this@composable
                )
            }
            composable("detail/{id}") { backStackEntry ->
                val id = backStackEntry.arguments?.getString("id") ?: ""
                ProductDetailScreen(
                    productId = id,
                    onBack = { navController.popBackStack() },
                    sharedTransitionScope = this@SharedTransitionLayout,
                    animatedVisibilityScope = this@composable
                )
            }
        }
    }
}

// 2. Thẻ sản phẩm ở màn hình Danh Sách
@Composable
fun SharedTransitionScope.ProductCard(
    product: Product,
    onClick: () -> Unit,
    animatedVisibilityScope: AnimatedVisibilityScope
) {
    Card(
        modifier = Modifier
            .clickable(onClick = onClick)
            .sharedBounds(
                sharedContentState = rememberSharedContentState(key = "card_${product.id}"),
                animatedVisibilityScope = animatedVisibilityScope
            )
    ) {
        AsyncImage(
            model = product.imageUrl,
            contentDescription = null,
            modifier = Modifier
                .fillMaxWidth()
                .height(180.dp)
                .sharedElement(
                    state = rememberSharedContentState(key = "image_${product.id}"),
                    animatedVisibilityScope = animatedVisibilityScope
                )
        )
    }
}
```

---

## 4. QUY TẮC CON SỐ BỎ TÚI (RULES OF THUMB)

* **Key duy nhất (Unique Key):** Khóa định danh `key = "image_${id}"` phải giống nhau 100% giữa 2 màn hình.
* **350 – 400 ms:** Thời lượng chuyển đổi lý tưởng cho hiệu ứng bung nở Shared Element (dùng `spring(stiffness = Spring.StiffnessMediumLow)`).
* **Clip Bounds:** Luôn kiểm tra `clipInOverlayDuringTransition` để tránh ảnh bay vượt ra ngoài viền thanh Toolbar khi chuyển màn hình.

---

## 5. CHECKLIST SHARED ELEMENT (PR CHECKLIST)

- [ ] **Khóa định danh (Key):** Đã gắn tiền tố rõ ràng (`card_id`, `image_id`) tránh trùng lặp khi danh sách dài.
- [ ] **Bộ nhớ đệm ảnh (Image Cache):** Ảnh ở màn hình đích không bị giật hay load lại từ đầu nhờ cùng `memoryCacheKey`.
- [ ] **Thao tác Back cực nhanh (Fast Gesture):** Khi người dùng vuốt Back ngay lập tức khi màn hình vừa mở, animation tự đảo chiều mượt mà không crash.
