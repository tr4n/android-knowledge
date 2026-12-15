# 15. Mã đặc thù theo nền tảng

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#294** (`Mid-level`) — Nên dùng thuộc tính nào để xác định ứng dụng đang chạy trên iOS hay Android?
- **#295** (`Mid-level`) — Cú pháp đúng để dùng Platform.select nhằm áp dụng các kiểu khác nhau theo nền tảng là gì?
- **#296** (`Mid-level`) — Làm thế nào để tạo một component với các triển khai khác nhau cho iOS và Android bằng cách dùng phần mở rộng tệp?
- **#297** (`Mid-level`) — Thuộc tính Platform nào cho phép kiểm tra phiên bản hệ điều hành?
- **#298** (`Mid-level`) — Lợi thế chính của việc dùng phần mở rộng tệp (.ios.js/.android.js) so với Platform.select là gì?
- **#299** (`Mid-level`) — Làm thế nào để xử lý kiểu shadow theo hướng cross-platform, biết rằng iOS và Android dùng các thuộc tính khác nhau?
- **#300** (`Mid-level`) — Nên dùng phần mở rộng tệp nào cho mã native dành riêng cho iOS với TypeScript?
- **#301** (`Mid-level`) — Làm thế nào để kiểm tra thiết bị là iPad chứ không phải iPhone bằng Platform API?
- **#302** (`Mid-level`) — Giá trị của khóa 'default' trong Platform.select là gì và khi nào nó được dùng?
- **#303** (`Mid-level`) — Làm thế nào để truy cập các hằng số native đặc thù theo nền tảng thông qua Platform?
- **#304** (`Mid-level`) — Làm thế nào để xử lý hành vi nút back của Android vốn không tồn tại trên iOS?
- **#305** (`Mid-level`) — Sự khác biệt giữa Platform.select và một điều kiện if (Platform.OS === 'ios') là gì?
- **#306** (`Mid-level`) — Làm thế nào để định nghĩa các font tùy chỉnh khác nhau tùy theo nền tảng?
- **#307** (`Mid-level`) — Làm thế nào để kiểm tra ứng dụng đang chạy trên Apple TV bằng Platform API?
- **#308** (`Mid-level`) — Nên áp dụng cách tiếp cận nào để dùng một API native chỉ có trên một nền tảng?
- **#309** (`Mid-level`) — Làm thế nào để dùng Platform.select cho các kiểu lồng nhau trong một đối tượng StyleSheet?
- **#310** (`Mid-level`) — Làm thế nào để xử lý các quyền theo cách đặc thù cho từng nền tảng?
- **#311** (`Mid-level`) — Làm thế nào để xử lý hành vi bàn phím khác nhau giữa iOS và Android?

---

## Câu hỏi & Câu trả lời nhanh

### #294. Nên dùng thuộc tính nào để xác định ứng dụng đang chạy trên iOS hay Android?
**Mức độ:** `Mid-level`

Platform.OS trả về một chuỗi cho biết hệ điều hành hiện tại: 'ios' cho iOS và 'android' cho Android. Thuộc tính này là phương pháp trực tiếp nhất để kiểm tra nền tảng đang chạy và điều chỉnh hành vi của ứng dụng cho phù hợp.

### #295. Cú pháp đúng để dùng Platform.select nhằm áp dụng các kiểu khác nhau theo nền tảng là gì?
**Mức độ:** `Mid-level`

Platform.select nhận một đối tượng với các khóa 'ios', 'android' và tùy chọn 'default'. Phương pháp này cho phép định nghĩa các giá trị đặc thù theo nền tảng một cách khai báo và ngắn gọn, đặc biệt hữu ích cho các kiểu và cấu hình.

### #296. Làm thế nào để tạo một component với các triển khai khác nhau cho iOS và Android bằng cách dùng phần mở rộng tệp?
**Mức độ:** `Mid-level`

React Native tự động phát hiện các tệp có phần mở rộng .ios.js và .android.js trong quá trình bundling. Bằng cách tạo hai tệp như Button.ios.js và Button.android.js, việc import 'Button' sẽ tự động tải phiên bản phù hợp theo nền tảng, mà không cần điều kiện rõ ràng trong mã.

### #297. Thuộc tính Platform nào cho phép kiểm tra phiên bản hệ điều hành?
**Mức độ:** `Mid-level`

Platform.Version trả về phiên bản hệ điều hành. Trên iOS, đó là một chuỗi như '14.5', trong khi trên Android, đó là một số nguyên biểu thị API level (ví dụ 30 cho Android 11). Thông tin này hữu ích để kích hoạt các tính năng chỉ có trên một số phiên bản nhất định.

### #298. Lợi thế chính của việc dùng phần mở rộng tệp (.ios.js/.android.js) so với Platform.select là gì?
**Mức độ:** `Mid-level`

Phần mở rộng tệp cho phép tách biệt mã hoàn toàn, lý tưởng cho các triển khai rất khác nhau giữa các nền tảng. Bundler chỉ bao gồm mã cho nền tảng đích, giảm kích thước bundle. Platform.select thích hợp hơn cho các biến thể nhỏ trong cùng một tệp.

### #299. Làm thế nào để xử lý kiểu shadow theo hướng cross-platform, biết rằng iOS và Android dùng các thuộc tính khác nhau?
**Mức độ:** `Mid-level`

iOS dùng shadowColor, shadowOffset, shadowOpacity và shadowRadius cho bóng đổ, trong khi Android chỉ dùng elevation. Platform.select cho phép định nghĩa các thuộc tính này một cách có điều kiện trong cùng một đối tượng kiểu, đảm bảo hiển thị trực quan nhất quán trên cả hai nền tảng.

### #300. Nên dùng phần mở rộng tệp nào cho mã native dành riêng cho iOS với TypeScript?
**Mức độ:** `Mid-level`

Phần mở rộng .ios.tsx kết hợp việc phát hiện nền tảng (.ios) với hỗ trợ TypeScript và JSX (.tsx). React Native và Metro Bundler nhận diện quy ước này và tự động tải tệp phù hợp khi bundling cho iOS, đồng thời tận dụng việc định kiểu của TypeScript.

### #301. Làm thế nào để kiểm tra thiết bị là iPad chứ không phải iPhone bằng Platform API?
**Mức độ:** `Mid-level`

Platform.isPad là một giá trị boolean chỉ có trên iOS, trả về true nếu ứng dụng đang chạy trên iPad. Thuộc tính này hữu ích để điều chỉnh giao diện người dùng cho màn hình lớn hơn của máy tính bảng, ví dụ bằng cách hiển thị nhiều cột hơn hoặc điều hướng khác.

### #302. Giá trị của khóa 'default' trong Platform.select là gì và khi nào nó được dùng?
**Mức độ:** `Mid-level`

Khóa 'default' trong Platform.select được dùng làm giá trị dự phòng khi không có khóa nào đặc thù cho nền tảng hiện tại được cung cấp. Điều này đặc biệt hữu ích cho việc hỗ trợ web với React Native Web hoặc cho các nền tảng tương lai, tránh được các giá trị undefined.

### #303. Làm thế nào để truy cập các hằng số native đặc thù theo nền tảng thông qua Platform?
**Mức độ:** `Mid-level`

Platform.constants chứa thông tin native đặc thù cho mỗi nền tảng. Trên Android, điều này bao gồm Brand, Manufacturer, Model, Version, v.v. Trên iOS, có interfaceIdiom, systemName, osVersion. Các hằng số này cung cấp quyền truy cập vào chi tiết thiết bị không thể truy cập bằng cách khác.

### #304. Làm thế nào để xử lý hành vi nút back của Android vốn không tồn tại trên iOS?
**Mức độ:** `Mid-level`

BackHandler là một module React Native dành riêng cho Android cho phép chặn các sự kiện nút back phần cứng. BackHandler.addEventListener được dùng để lắng nghe sự kiện 'hardwareBackPress'. Trên iOS, module này tồn tại nhưng các sự kiện không bao giờ được kích hoạt.

### #305. Sự khác biệt giữa Platform.select và một điều kiện if (Platform.OS === 'ios') là gì?
**Mức độ:** `Mid-level`

Platform.select mang tính khai báo và ngắn gọn hơn cho các giá trị đơn giản, lý tưởng trong các đối tượng kiểu. Điều kiện if cung cấp sự linh hoạt hơn cho logic phức tạp với nhiều câu lệnh. Cả hai đều được đánh giá lúc chạy, nên không có sự khác biệt đáng kể về hiệu năng.

### #306. Làm thế nào để định nghĩa các font tùy chỉnh khác nhau tùy theo nền tảng?
**Mức độ:** `Mid-level`

Thuộc tính fontFamily có các giá trị khác nhau tùy theo nền tảng: trên iOS, đó là tên PostScript của font (ví dụ 'Helvetica-Bold'), trên Android, đó là tên tệp không có phần mở rộng. Platform.select cho phép chỉ định giá trị đúng cho từng hệ thống trong các kiểu.

### #307. Làm thế nào để kiểm tra ứng dụng đang chạy trên Apple TV bằng Platform API?
**Mức độ:** `Mid-level`

Platform.isTV là một giá trị boolean trả về true nếu ứng dụng đang chạy trên Apple TV hoặc Android TV. Thuộc tính này cho phép điều chỉnh giao diện cho màn hình tivi, ví dụ sửa đổi điều hướng để hoạt động với điều khiển từ xa.

### #308. Nên áp dụng cách tiếp cận nào để dùng một API native chỉ có trên một nền tảng?
**Mức độ:** `Mid-level`

Kiểm tra Platform.OS trước khi dùng API giúp tránh lỗi trên nền tảng nơi API không tồn tại. Đối với những khác biệt đáng kể, việc tạo các tệp riêng (.ios.js/.android.js) với một triển khai thay thế hoặc một no-op trên nền tảng kia sẽ dễ bảo trì hơn.

### #309. Làm thế nào để dùng Platform.select cho các kiểu lồng nhau trong một đối tượng StyleSheet?
**Mức độ:** `Mid-level`

Platform.select có thể trả về một đối tượng kiểu hoàn chỉnh sẽ được hợp nhất với phần còn lại của StyleSheet. Nó có thể được dùng trực tiếp làm giá trị của một thuộc tính kiểu, hoặc spread vào một đối tượng kiểu để hợp nhất các thuộc tính đặc thù theo nền tảng.

### #310. Làm thế nào để xử lý các quyền theo cách đặc thù cho từng nền tảng?
**Mức độ:** `Mid-level`

Các quyền hoạt động khác nhau trên iOS và Android. iOS yêu cầu mô tả trong Info.plist, Android yêu cầu các quyền trong AndroidManifest.xml. Các thư viện như react-native-permissions cung cấp một API thống nhất nhưng yêu cầu cấu hình native riêng biệt cho từng nền tảng.

### #311. Làm thế nào để xử lý hành vi bàn phím khác nhau giữa iOS và Android?
**Mức độ:** `Mid-level`

KeyboardAvoidingView nhận một prop behavior với các giá trị khác nhau theo nền tảng: 'padding' hoạt động tốt hơn trên iOS, 'height' trên Android. Platform.select cho phép định nghĩa hành vi phù hợp. Ngoài ra, Android có thể dùng android:windowSoftInputMode trong AndroidManifest.xml.
