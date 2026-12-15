# 26. Android UX and Form Factors

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 18
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#549** (`Senior`) — Các nguyên tắc chính của Material Design 3 (Material You) là gì?
- **#550** (`Senior`) — Làm thế nào để triển khai Dynamic Colors (Material You)?
- **#551** (`Senior`) — Làm thế nào để tạo layout thích ứng cho tablet?
- **#552** (`Senior`) — Làm thế nào để hỗ trợ thiết bị gập (foldable)?
- **#553** (`Senior`) — Làm thế nào để triển khai hỗ trợ RTL (Right-to-Left)?
- **#554** (`Senior`) — Làm thế nào để triển khai Dark Theme?
- **#555** (`Senior`) — Các thực hành tốt nhất về khả năng tiếp cận trên Android là gì?
- **#556** (`Senior`) — Làm thế nào để triển khai animation UX mượt mà?
- **#557** (`Senior`) — Làm thế nào để xử lý trạng thái loading trong UX?
- **#558** (`Senior`) — Làm thế nào để xử lý lỗi theo cách thân thiện với UX?
- **#559** (`Senior`) — Làm thế nào để sử dụng Material Components hiệu quả?
- **#560** (`Senior`) — Làm thế nào để xử lý các mật độ màn hình khác nhau?
- **#561** (`Senior`) — Làm thế nào để triển khai thiết kế Empty State?
- **#562** (`Senior`) — Làm thế nào để kiểm thử UX và khả năng tiếp cận?
- **#563** (`Senior`) — WindowSizeClass là gì và sử dụng như thế nào?
- **#564** (`Senior`) — Làm thế nào để phát triển cho Wear OS?
- **#565** (`Senior`) — Làm thế nào để phát triển cho Android TV?
- **#566** (`Senior`) — Design token của Material 3 là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #549. Các nguyên tắc chính của Material Design 3 (Material You) là gì?
**Mức độ:** `Senior`

Material Design 3 (Material You) nhấn mạnh cá nhân hóa sâu và khả năng tiếp cận được cải thiện trong khi vẫn giữ tính nhất quán trực quan. Trụ cột chính: 1) Cá nhân hóa qua dynamic color lấy từ hình nền, 2) Khả năng tiếp cận mạnh hơn (độ tương phản, kích thước co giãn), 3) Component thích ứng cho nhiều kích thước màn hình, 4) Tính biểu cảm qua chuyển động tự nhiên, vừa phải. Kế thừa Material Design 2 với sự linh hoạt cao hơn.

### #550. Làm thế nào để triển khai Dynamic Colors (Material You)?
**Mức độ:** `Senior`

Trên Android 12+, sử dụng dynamicColorScheme() (hoặc dynamicDarkColorScheme) và fallback về lightColorScheme/darkColorScheme tĩnh khi không khả dụng. Màu tự động đồng bộ với hình nền người dùng. Tinh chỉnh thông qua ColorScheme.

### #551. Làm thế nào để tạo layout thích ứng cho tablet?
**Mức độ:** `Senior`

Kết hợp WindowSizeClass (Compact/Medium/Expanded), resource qualifier (ví dụ: layout-sw600dp), pattern master‑detail và navigation thích ứng (ví dụ: NavigationRail). Trong Compose, sử dụng BoxWithConstraints và configuration để điều chỉnh layout.

### #552. Làm thế nào để hỗ trợ thiết bị gập (foldable)?
**Mức độ:** `Senior`

Sử dụng Jetpack WindowManager để phát hiện nếp gấp/bản lề (WindowLayoutInfo, FoldingFeature) và thích ứng layout theo tư thế. Xử lý đa cửa sổ và thay đổi cấu hình. Kiểm thử với trình giả lập foldable.

### #553. Làm thế nào để triển khai hỗ trợ RTL (Right-to-Left)?
**Mức độ:** `Senior`

Bật supportsRtl trong manifest, sử dụng start/end (margin/padding), ưu tiên drawable autoMirrored, kiểm thử với Force RTL. Trong Compose, sử dụng LocalLayoutDirection. Thêm các ngoại lệ có chủ đích nếu cần.

### #554. Làm thế nào để triển khai Dark Theme?
**Mức độ:** `Senior`

Cung cấp theme ngày/đêm (themes.xml và biến thể night), dựa vào theme attribute, sử dụng parent DayNight. Trong Compose, dùng darkColorScheme() và tôn trọng tùy chọn hệ thống (isSystemInDarkTheme()). Kiểm thử qua AppCompatDelegate.

### #555. Các thực hành tốt nhất về khả năng tiếp cận trên Android là gì?
**Mức độ:** `Senior`

Cung cấp contentDescription, đảm bảo vùng cảm ứng ≥ 48dp, đáp ứng độ tương phản (≥ 4.5:1), hỗ trợ TalkBack và label rõ ràng, cấu trúc heading/phần, giữ thứ tự focus hợp lý và kiểm thử với Accessibility Scanner.

### #556. Làm thế nào để triển khai animation UX mượt mà?
**Mức độ:** `Senior`

Ưu tiên các transition nhất quán (shared element nếu cần), feedback tức thì (ripple, thay đổi state), đường cong easing phù hợp, thời lượng vừa phải (≈200–300 ms) và mục tiêu 60 fps. Trong Compose: AnimatedVisibility, animateContentSize, v.v.

### #557. Làm thế nào để xử lý trạng thái loading trong UX?
**Mức độ:** `Senior`

Hiển thị skeleton/placeholder, indicator (tròn/đường thẳng) hoặc shimmer; vô hiệu hóa tương tác, đặt timeout với thông báo rõ ràng, cung cấp pull‑to‑refresh khi phù hợp và ưu tiên loading từng phần theo section.

### #558. Làm thế nào để xử lý lỗi theo cách thân thiện với UX?
**Mức độ:** `Senior`

Viết thông báo rõ ràng và có thể hành động (không có stacktrace), cung cấp tùy chọn khôi phục (Retry, Contact), sử dụng Snackbar cho lỗi tạm thời và Dialog cho lỗi nghiêm trọng, xử lý chế độ offline và phân biệt empty state.

### #559. Làm thế nào để sử dụng Material Components hiệu quả?
**Mức độ:** `Senior`

Ưu tiên các component chuẩn (Button, Card, TextField, v.v.), tuân theo guideline và tập trung hóa theming (màu sắc, typography, hình dạng). Sử dụng Material3 (Compose hoặc Views) để có hành vi nhất quán và khả năng tiếp cận tích hợp.

### #560. Làm thế nào để xử lý các mật độ màn hình khác nhau?
**Mức độ:** `Senior`

Sử dụng dp cho layout và sp cho text, cung cấp drawable đa mật độ hoặc vector, sử dụng qualifier phù hợp và tránh pixel tuyệt đối. Kiểm thử trên nhiều bucket mật độ (mdpi, hdpi, xhdpi, v.v.).

### #561. Làm thế nào để triển khai thiết kế Empty State?
**Mức độ:** `Senior`

Kết hợp hình minh họa hữu ích, thông điệp giải thích, call‑to‑action phù hợp và phân biệt các trường hợp (không có dữ liệu, không có kết quả, lỗi). Tránh placeholder mơ hồ; một animation nhẹ có thể giúp ích.

### #562. Làm thế nào để kiểm thử UX và khả năng tiếp cận?
**Mức độ:** `Senior`

Kết hợp các công cụ tự động (Accessibility Scanner), kiểm thử thủ công (TalkBack), nghiên cứu người dùng, biến thể kích thước/mật độ, theme sáng/tối, RTL, trình giả lập mù màu, và xác minh vùng cảm ứng và độ tương phản.

### #563. WindowSizeClass là gì và sử dụng như thế nào?
**Mức độ:** `Senior`

WindowSizeClass phân loại cửa sổ (Compact/Medium/Expanded) để tự động thích ứng layout và navigation. Sử dụng calculateWindowSizeClass() (width/height) và thiết kế UI responsive tương thích với đa cửa sổ, foldable và ChromeOS.

### #564. Làm thế nào để phát triển cho Wear OS?
**Mức độ:** `Senior`

Sử dụng Compose for Wear OS (composable chuyên biệt), complications, tiles, layout cong (TimeText, CurvedRow), nhập liệu xoay (rotary), luôn bật (ambient), Health Services. Lưu ý hạn chế không gian và Wear Material.

### #565. Làm thế nào để phát triển cho Android TV?
**Mức độ:** `Senior`

Dựa vào Leanback (navigation/browse/playback), điều hướng D‑pad (focus), icon banner, intent filter cho TV, UI 10‑foot cho điều khiển từ xa, BrowseSupportFragment, Recommendations API và trình giả lập TV.

### #566. Design token của Material 3 là gì?
**Mức độ:** `Senior`

Các giá trị nguyên tử (màu sắc, typography, hình dạng, elevation) điều khiển theming. ColorScheme cung cấp hơn 40 token (ví dụ: primaryContainer, onSurface). Lợi ích: nhất quán, tập trung, hỗ trợ dynamic color.
