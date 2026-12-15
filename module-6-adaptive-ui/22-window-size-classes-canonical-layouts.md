# Cheatsheet & Best Practices: Adaptive & Responsive UI trong Jetpack Compose

> **Tài liệu tra cứu nhanh (Quick-Lookup Handbook) dành cho Mobile Engineer**  
> **Chủ đề:** Window Size Classes, Canonical Layouts (List-Detail / Supporting Pane), Navigation Suite, Split-Screen & Multi-Window.

---

## 1. BẢNG TRA CỨU NHANH KÍCH THƯỚC & ĐIỂM NGẮT (BREAKPOINTS CHEATSHEET)

| Chiều rộng (Width) | Phân loại | Thiết bị thực tế | Bố cục chuẩn mực | Navigation chuẩn | Max Width nội dung |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **< 600 dp** | **Compact** | Phone dọc, màn hình ngoài Foldable | **1 Pane** (List $\to$ Detail trượt ngang) | `NavigationBar` (Đáy) | `fillMaxWidth()` |
| **600 – 839 dp** | **Medium** | Tablet 7–8", Foldable mở ra, Phone xoay ngang | **2 Pane nén** hoặc 1 Pane căn giữa | `NavigationRail` (Cạnh trái) | `600 dp` |
| **≥ 840 dp** | **Expanded** | Tablet 10–14", Desktop, Samsung DeX | **2–3 Pane** mở rộng song song | `PermanentNavigationDrawer` | `840 – 1200 dp` |

> 📌 **Quy tắc bỏ túi khi xoay ngang điện thoại (Landscape Phone):**
> * Khi xoay ngang: Chiều rộng biến thành `Expanded` ($\ge 840\text{dp}$), nhưng **chiều cao biến thành `Compact` ($< 480\text{dp}$)**.
> * **BẮT BUỘC:** Chuyển `NavigationBar` đáy sang `NavigationRail` cạnh trái ngay lập tức, nếu không thanh đáy sẽ chiếm 35% diện tích dọc màn hình.

---

## 2. BẢNG SO SÁNH SAI vs ĐÚNG (ANTI-PATTERNS vs BEST PRACTICES)

### ❌ Sai lầm 1: Dùng kích thước màn hình vật lý thay vì kích thước cửa sổ
```kotlin
// ❌ BAD: Dùng LocalConfiguration -> Vỡ layout khi chia đôi màn hình (Split-screen) hoặc chạy Samsung DeX
val screenWidth = LocalConfiguration.current.screenWidthDp
if (screenWidth >= 600) {
    TwoPaneLayout() // Chạy SAI BÉT khi người dùng chia đôi màn hình 50/50 trên Tablet!
}

// ✅ BEST PRACTICE: Đo đạc WindowMetrics thực tế từ Material 3 Adaptive Suite
val windowSizeClass = currentWindowAdaptiveInfo().windowSizeClass
if (windowSizeClass.windowWidthSizeClass == WindowWidthSizeClass.EXPANDED) {
    TwoPaneLayout() // Chuẩn xác 100% dù chia đôi màn hình, chạy floating window hay xoay máy
}
```

---

### ❌ Sai lầm 2: Kéo giãn văn bản toàn màn hình trên Tablet (Typographic Fatigue)
```kotlin
// ❌ BAD: Dòng chữ kéo dài 1200dp từ mép trái sang mép phải -> Người đọc cực kỳ mỏi mắt!
Text(
    text = articleBody,
    modifier = Modifier.fillMaxWidth().padding(16.dp)
)

// ✅ BEST PRACTICE: Khống chế độ rộng tối đa chuẩn 45 - 75 ký tự/dòng
Text(
    text = articleBody,
    modifier = Modifier
        .widthIn(max = 680.dp) // Không bao giờ cho dòng chữ dài quá 680dp
        .fillMaxWidth()
        .padding(16.dp)
)
```

---

### ❌ Sai lầm 3: Nút bấm đặt ở giữa đáy màn hình lớn (Vi phạm định luật Fitts)
```kotlin
// ❌ BAD: Nút CTA ở giữa đáy màn hình 12-inch -> Hai tay cầm mép máy không thể với tới!
Box(modifier = Modifier.fillMaxSize()) {
    Button(
        onClick = { onCheckout() },
        modifier = Modifier.align(Alignment.BottomCenter).fillMaxWidth()
    ) { Text("Thanh toán") }
}

// ✅ BEST PRACTICE: Đưa nút hành động về góc phải hoặc mép cạnh gần tầm với ngón cái
Box(modifier = Modifier.fillMaxSize()) {
    Button(
        onClick = { onCheckout() },
        modifier = Modifier
            .align(Alignment.BottomEnd) // Đặt ở góc phải trong tầm ngón cái tay phải
            .padding(24.dp)
            .widthIn(min = 200.dp, max = 320.dp)
    ) { Text("Thanh toán") }
}
```

---

### ❌ Sai lầm 4: Để Dialog hoặc BottomSheet tràn full 100% chiều ngang Tablet
```kotlin
// ❌ BAD: ModalBottomSheet giãn 1200dp trên màn hình máy tính bảng -> Nhìn rất dị dạng
ModalBottomSheet(onDismissRequest = onDismiss) {
    FilterContent()
}

// ✅ BEST PRACTICE: Giới hạn bề ngang tối đa của Dialog / Sheet trên màn hình lớn
ModalBottomSheet(
    onDismissRequest = onDismiss,
    modifier = Modifier.widthIn(max = 560.dp) // Neo tối đa 560dp
) {
    FilterContent()
}
```

---

## 3. BỘ CÔNG THỨC THỰC CHIẾN ĂN LIỀN (READY RECIPES)

### Recipe 1: Tự động chuyển đổi NavigationBar $\to$ NavigationRail (Chỉ 15 dòng)
Tự thích ứng Phone dọc $\to$ Phone ngang $\to$ Tablet mà không cần viết lệnh `if/else`:

```kotlin
// dependencies: implementation("androidx.compose.material3.adaptive:adaptive-navigation:1.0.0")
@Composable
fun AppAdaptiveScaffold(
    currentRoute: String,
    onNavigate: (String) -> Unit,
    content: @Composable () -> Unit
) {
    NavigationSuiteScaffold(
        navigationSuiteItems = {
            item(
                selected = currentRoute == "home",
                onClick = { onNavigate("home") },
                icon = { Icon(Icons.Default.Home, contentDescription = "Trang chủ") },
                label = { Text("Trang chủ") }
            )
            item(
                selected = currentRoute == "inbox",
                onClick = { onNavigate("inbox") },
                icon = { Icon(Icons.Default.Email, contentDescription = "Hộp thư") },
                label = { Text("Hộp thư") }
            )
        }
    ) {
        content()
    }
}
```

---

### Recipe 2: List-Detail 2-Pane hoàn chỉnh với BackHandler thông minh
Tự động gom 1 màn hình trên Phone và mở song song 2 cột trên Tablet/Foldable:

```kotlin
// dependencies: implementation("androidx.compose.material3.adaptive:adaptive-layout:1.0.0")
@OptIn(ExperimentalMaterial3AdaptiveApi::class)
@Composable
fun InboxAdaptiveScreen(
    emails: List<EmailItem>,
    selectedEmail: EmailItem?,
    onEmailSelect: (EmailItem) -> Unit
) {
    val navigator = rememberListDetailPaneScaffoldNavigator<Nothing>()

    // BackHandler 2 tầng:
    // Trên Phone: Đang xem Detail -> Bấm Back quay về List.
    // Trên Tablet (Cả 2 Pane cùng mở): Bấm Back thoát màn hình/ứng dụng bình thường.
    BackHandler(enabled = navigator.canNavigateBack()) {
        navigator.navigateBack()
    }

    ListDetailPaneScaffold(
        directive = navigator.scaffoldDirective,
        value = navigator.scaffoldValue,
        listPane = {
            AnimatedPane {
                EmailListPane(
                    emails = emails,
                    onItemClick = { email ->
                        onEmailSelect(email)
                        navigator.navigateTo(ListDetailPaneScaffoldRole.Detail)
                    }
                )
            }
        },
        detailPane = {
            AnimatedPane {
                if (selectedEmail != null) {
                    EmailDetailPane(email = selectedEmail)
                } else {
                    Box(Modifier.fillMaxSize(), Alignment.Center) {
                        Text("Chọn một email để xem nội dung", color = MaterialTheme.colorScheme.outline)
                    }
                }
            }
        }
    )
}
```

---

### Recipe 3: Adaptive LazyGrid (Tự tính số cột theo chiều rộng)
Tự biến đổi từ danh sách 1 cột trên Phone thành lưới 2 cột, 3 cột hoặc 4 cột trên Tablet:

```kotlin
@Composable
fun ProductAdaptiveGrid(products: List<Product>) {
    LazyVerticalGrid(
        // GridCells.Adaptive: Tự tính số cột sao cho mỗi cột tối thiểu 180dp
        columns = GridCells.Adaptive(minSize = 180.dp),
        contentPadding = PaddingValues(16.dp),
        horizontalArrangement = Arrangement.spacedBy(12.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        items(products, key = { it.id }) { product ->
            ProductCard(product)
        }
    }
}
```

---

## 4. QUY TẮC CON SỐ BỎ TÚI (RULES OF THUMB)

```
┌──────────────┬─────────────────────────────────────────────────────────────────────────┐
│ CON SỐ       │ Ý NGHĨA KỸ THUẬT & TRẢI NGHIỆM                                          │
├──────────────┼─────────────────────────────────────────────────────────────────────────┤
│ 48 x 48 dp   │ Kích thước cảm ứng tối thiểu (Touch Target) cho mọi Button/Icon clickable.│
│ 45 – 75 ký tự│ Độ dài dòng văn bản tối ưu cho mắt người (tương đương max-width ~640dp).│
│ 360 – 400 dp │ Bề rộng chuẩn của List Pane khi mở giao diện 2 cột trên màn hình lớn.   │
│ 560 dp       │ Bề rộng tối đa cho Dialogs, BottomSheet, và Login Form trên Tablet.     │
│ 600 dp       │ Điểm ngắt chuẩn (Breakpoint) chuyển đổi từ 1 Pane sang 2 Pane.          │
│ 840 dp       │ Điểm ngắt chuẩn chuyển sang bố cục 3 Pane hoặc mở rộng Navigation.       │
└──────────────┴─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. CHECKLIST KIỂM DUYỆT PR GIAO DIỆN (PR REVIEW CHECKLIST)

- [ ] **Không hardcode kích thước:** Không có `Modifier.width(400.dp)` cố định gây tràn viền trên màn hình 360dp.
- [ ] **Không dùng `LocalConfiguration` để quyết định layout:** Phải dùng `currentWindowAdaptiveInfo().windowSizeClass`.
- [ ] **Test trên Phone xoay ngang:** Giao diện không bị che khuất bởi BottomBar; nội dung cuộn bình thường.
- [ ] **Test chia đôi màn hình (Split-Screen 50/50):** Ứng dụng co về giao diện Compact mà không bị crash hay vỡ giao diện.
- [ ] **Nút Back hoạt động tự nhiên:** Bấm Back khi xem chi tiết trên điện thoại quay lại danh sách, không thoát đột ngột.
- [ ] **Giới hạn độ rộng Form/Dialog:** Form nhập liệu và Dialog trên máy tính bảng có `widthIn(max = 560.dp)`.
