# 29. Monorepo & Chia sẻ mã

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 18
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#576** (`Senior`) — Monorepo là gì trong bối cảnh phát triển React Native?
- **#577** (`Senior`) — Vai trò chính của Yarn workspaces trong một monorepo React Native là gì?
- **#578** (`Senior`) — Làm thế nào để cấu hình một monorepo cơ bản với Yarn workspaces cho React Native?
- **#579** (`Senior`) — Việc hoisting dependency có thể gây ra vấn đề gì trong một monorepo React Native?
- **#580** (`Senior`) — Nx là gì và nó mang lại lợi thế chính nào so với chỉ dùng Yarn workspaces?
- **#581** (`Senior`) — Caching của Nx hoạt động như thế nào và tại sao nó đặc biệt hữu ích trong CI/CD?
- **#582** (`Senior`) — React Native Web là gì và nó tích hợp vào chiến lược chia sẻ mã như thế nào?
- **#583** (`Senior`) — Làm thế nào để xử lý các component đặc thù theo nền tảng trong một package dùng chung của monorepo?
- **#584** (`Senior`) — Cần cấu hình Metro nào để phân giải các package trong một monorepo có workspaces?
- **#585** (`Senior`) — Sự khác biệt giữa package private và public trong một monorepo React Native là gì?
- **#586** (`Senior`) — Lợi thế chính của việc dùng internal packages thay vì các thư mục dùng chung đơn giản là gì?
- **#587** (`Senior`) — Làm thế nào để cấu trúc một package component UI dùng chung giữa React Native và React Native Web?
- **#588** (`Senior`) — Khái niệm affected trong Nx là gì và làm thế nào để sử dụng nó một cách hiệu quả?
- **#589** (`Senior`) — Làm thế nào để quản lý phiên bản các package nội bộ trong một monorepo (chiến lược versioning)?
- **#590** (`Senior`) — Làm thế nào để cấu hình TypeScript cho một monorepo React Native với nhiều package?
- **#591** (`Senior`) — Vai trò của trường nohoist trong Yarn workspaces là gì và khi nào nên sử dụng nó?
- **#592** (`Senior`) — Làm thế nào để chia sẻ logic nghiệp vụ giữa ứng dụng mobile và web trong một monorepo mà không trùng lặp?
- **#593** (`Senior`) — Những thách thức chính khi sử dụng native modules của bên thứ ba trong một monorepo React Native là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #576. Monorepo là gì trong bối cảnh phát triển React Native?
**Mức độ:** `Senior`

Monorepo là một kiến trúc trong đó nhiều dự án hoặc package được lưu trữ trong một kho Git duy nhất. Trong bối cảnh React Native, điều này cho phép chia sẻ mã giữa ứng dụng mobile, ứng dụng web (React Native Web) và các package tiện ích. Lợi ích bao gồm quản lý dependency tập trung, refactoring nguyên tử và tính nhất quán của mã giữa các nền tảng.

### #577. Vai trò chính của Yarn workspaces trong một monorepo React Native là gì?
**Mức độ:** `Senior`

Yarn workspaces cho phép quản lý nhiều package trong một kho duy nhất với một node_modules được hoisting tại thư mục gốc. Điều này giảm trùng lặp dependency, cho phép symlinking tự động giữa các package cục bộ và tạo thuận lợi cho các script toàn cục. Trong một monorepo React Native, điều này cho phép tự động liên kết các package dùng chung với cả ứng dụng mobile và web.

### #578. Làm thế nào để cấu hình một monorepo cơ bản với Yarn workspaces cho React Native?
**Mức độ:** `Senior`

Cấu hình cơ bản yêu cầu một package.json ở thư mục gốc với trường workspaces xác định các pattern của package. Thông thường, packages/* hoặc apps/* được dùng cho các ứng dụng và packages/* cho các thư viện dùng chung. Trường private phải được đặt thành true để tránh xuất bản nhầm package gốc. Metro bundler cũng cần được cấu hình để phân giải các symlink một cách chính xác.

### #579. Việc hoisting dependency có thể gây ra vấn đề gì trong một monorepo React Native?
**Mức độ:** `Senior`

Việc hoisting dependency có thể gây ra vấn đề khi Metro bundler hoặc các công cụ native tìm dependency trong node_modules cục bộ của package thay vì ở thư mục gốc. Điều này có thể dẫn đến lỗi phân giải module, đặc biệt với các native modules vốn mong đợi tìm thấy dependency của chúng ở một đường dẫn cụ thể. Giải pháp thường liên quan đến việc cấu hình nohoist hoặc điều chỉnh trong metro.config.js.

### #580. Nx là gì và nó mang lại lợi thế chính nào so với chỉ dùng Yarn workspaces?
**Mức độ:** `Senior`

Nx là một hệ thống build thông minh cho monorepo, bổ sung caching build, thực thi song song với đồ thị dependency và affected commands để chỉ build lại những gì đã thay đổi. Khác với Yarn workspaces vốn chỉ quản lý dependency, Nx tối ưu hóa thời gian build bằng cách ghi nhớ (memoize) kết quả và chỉ chạy lại các tác vụ bị ảnh hưởng bởi các thay đổi.

### #581. Caching của Nx hoạt động như thế nào và tại sao nó đặc biệt hữu ích trong CI/CD?
**Mức độ:** `Senior`

Nx tính một hash dựa trên các tệp nguồn, cấu hình và dependency cho mỗi tác vụ. Nếu hash khớp với một lần thực thi trước đó, Nx sẽ tái sử dụng kết quả đã được cache. Với Nx Cloud, cache này được chia sẻ giữa các nhà phát triển và CI, tránh việc build lại các package không thay đổi. Trên các monorepo lớn, điều này có thể giảm thời gian CI tới 70-80%.

### #582. React Native Web là gì và nó tích hợp vào chiến lược chia sẻ mã như thế nào?
**Mức độ:** `Senior`

React Native Web là một bản triển khai các component React Native cho trình duyệt. Nó cho phép sử dụng cùng các component (View, Text, StyleSheet) trên iOS, Android và web. Trong một monorepo, ta tạo các package dùng chung sử dụng API React Native, sau đó React Native Web dịch chúng thành các phần tử DOM trên web. Điều này có thể cho phép chia sẻ tới 90% mã giữa các nền tảng.

### #583. Làm thế nào để xử lý các component đặc thù theo nền tảng trong một package dùng chung của monorepo?
**Mức độ:** `Senior`

Chiến lược được khuyến nghị sử dụng các phần mở rộng tệp đặc thù theo nền tảng (.ios.tsx, .android.tsx, .web.tsx) hoặc Platform.select/Platform.OS cho logic có điều kiện. Bundler (Metro hoặc webpack) tự động phân giải đúng tệp dựa trên nền tảng đích. Đối với các khác biệt lớn hơn, có thể tạo các package riêng với một package giao diện chung.

### #584. Cần cấu hình Metro nào để phân giải các package trong một monorepo có workspaces?
**Mức độ:** `Senior`

Metro cần được cấu hình để theo các symlink do Yarn workspaces tạo ra và phân giải module từ thư mục gốc của monorepo. Điều này bao gồm cấu hình watchFolders để bao gồm thư mục gốc và các package, và extraNodeModules để trỏ tới node_modules gốc. Nếu không có cấu hình này, Metro không thể tìm thấy các dependency được hoisting lên thư mục gốc.

### #585. Sự khác biệt giữa package private và public trong một monorepo React Native là gì?
**Mức độ:** `Senior`

Một package private (private: true trong package.json) sẽ không bao giờ được xuất bản lên npm và chỉ được dùng trong monorepo. Điều này điển hình cho các ứng dụng mobile và web. Một package public có thể được xuất bản lên npm để các dự án khác tái sử dụng. Các package shared utilities thường là private để dùng nội bộ, trong khi một design system có thể là public.

### #586. Lợi thế chính của việc dùng internal packages thay vì các thư mục dùng chung đơn giản là gì?
**Mức độ:** `Senior`

Internal packages mang lại sự cô lập rõ ràng với package.json riêng, cho phép định nghĩa dependency và export một cách tường minh. Điều này cho phép versioning độc lập, các quy tắc TypeScript/ESLint riêng và phân tách trách nhiệm tốt hơn. Khác với các thư mục dùng chung, package áp đặt một API công khai rõ ràng qua trường exports và có thể dễ dàng tách thành các package npm riêng.

### #587. Làm thế nào để cấu trúc một package component UI dùng chung giữa React Native và React Native Web?
**Mức độ:** `Senior`

Cấu trúc được khuyến nghị bao gồm một tệp index với các export công khai, các component chỉ dùng API React Native tương thích web và các tệp đặc thù nền tảng cho các hành vi khác nhau. package.json nên có trường main trỏ tới điểm vào chính và react-native cho các phân giải cụ thể. Các component nên tránh các API native thuần túy mà không có fallback web.

### #588. Khái niệm affected trong Nx là gì và làm thế nào để sử dụng nó một cách hiệu quả?
**Mức độ:** `Senior`

Lệnh nx affected phân tích đồ thị dependency và chỉ xác định những dự án bị ảnh hưởng bởi các thay đổi kể từ một tham chiếu Git (thường là main). Nó cho phép thực thi các tác vụ (build, test, lint) chỉ trên các package đã sửa đổi và các package phụ thuộc vào chúng. Trong CI, điều này giảm đáng kể thời gian pipeline bằng cách tránh build/test lại các package không thay đổi.

### #589. Làm thế nào để quản lý phiên bản các package nội bộ trong một monorepo (chiến lược versioning)?
**Mức độ:** `Senior`

Có hai chiến lược chính. Fixed/locked versioning sử dụng một phiên bản duy nhất cho tất cả package, giúp đơn giản hóa việc phát hành nhưng buộc phải tăng phiên bản ngay cả với các package không thay đổi. Independent versioning cho phép phiên bản khác nhau cho từng package với các công cụ như Lerna hoặc Changesets. Đối với các package nội bộ không xuất bản, phiên bản có thể giữ ở 0.0.0 hoặc dùng workspace:* cho các dependency.

### #590. Làm thế nào để cấu hình TypeScript cho một monorepo React Native với nhiều package?
**Mức độ:** `Senior`

Cấu hình sử dụng project references của TypeScript với một tsconfig.json gốc định nghĩa các tham chiếu đến các package. Mỗi package có tsconfig.json riêng kế thừa một cấu hình cơ sở chung. Trường paths trong tsconfig cho phép import bằng alias. Composite và declaration phải được bật để cho phép build tăng dần và sinh kiểu (type).

### #591. Vai trò của trường nohoist trong Yarn workspaces là gì và khi nào nên sử dụng nó?
**Mức độ:** `Senior`

Trường nohoist ngăn một số dependency bị hoisting lên thư mục gốc, buộc chúng phải ở lại node_modules cục bộ của package. Điều này rất quan trọng đối với React Native vì Metro và các công cụ native (CocoaPods, Gradle) mong đợi tìm thấy một số dependency ở các đường dẫn cụ thể. Nếu không có nohoist, react-native, metro và native modules có thể không được tìm thấy chính xác.

### #592. Làm thế nào để chia sẻ logic nghiệp vụ giữa ứng dụng mobile và web trong một monorepo mà không trùng lặp?
**Mức độ:** `Senior`

Chiến lược được khuyến nghị là tạo các package riêng cho logic nghiệp vụ thuần túy (hooks, services, stores) mà không phụ thuộc UI. Các package này chỉ chứa mã JavaScript/TypeScript tiêu chuẩn có thể chạy ở bất cứ đâu. Sau đó các package UI import logic này và điều chỉnh nó cho nền tảng của mình. Một package api-client, một package state-management và các custom hook dùng chung là những ví dụ phổ biến.

### #593. Những thách thức chính khi sử dụng native modules của bên thứ ba trong một monorepo React Native là gì?
**Mức độ:** `Senior`

Các native modules của bên thứ ba đặt ra nhiều thách thức trong một monorepo. Hoisting có thể phá vỡ các liên kết đến các tệp native iOS/Android. Autolinking có thể không tìm thấy module nếu react-native bị hoisting. Các tệp Podfile và build.gradle phải được cấu hình để tìm dependency ở thư mục gốc. Các công cụ như react-native-monorepo-helper hoặc các cấu hình metro/babel cụ thể có thể giúp giải quyết những vấn đề này.
