# 18. Testing React Native

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#350** (`Mid-level`) — Vai trò chính của Jest trong một dự án React Native là gì?
- **#351** (`Mid-level`) — Chức năng chính của React Native Testing Library (RNTL) là gì?
- **#352** (`Mid-level`) — Nên ưu tiên phương thức truy vấn RNTL nào để chọn một button có text 'Submit'?
- **#353** (`Mid-level`) — Sự khác biệt giữa getBy và queryBy trong RNTL là gì?
- **#354** (`Mid-level`) — Làm thế nào để cấu hình Jest bỏ qua việc transform một số node_modules trong React Native?
- **#355** (`Mid-level`) — Làm thế nào để mô phỏng sự kiện nhấn trên một button với React Native Testing Library?
- **#356** (`Mid-level`) — Nên áp dụng cách tiếp cận nào để test một component dùng useEffect với một lệnh gọi API bất đồng bộ?
- **#357** (`Mid-level`) — Làm thế nào để mock một native module của React Native như AsyncStorage trong test Jest?
- **#358** (`Mid-level`) — Làm thế nào để test một custom React hook một cách độc lập mà không cần component wrapper?
- **#359** (`Mid-level`) — Lợi ích chính của snapshot test trong một dự án React Native là gì?
- **#360** (`Mid-level`) — Làm thế nào để test một component dùng React Navigation để truy cập các tham số route?
- **#361** (`Mid-level`) — Sự khác biệt giữa findBy và getBy trong React Native Testing Library là gì?
- **#362** (`Mid-level`) — Làm thế nào để mock một hàm fetch để test một component thực hiện các lệnh gọi API?
- **#363** (`Mid-level`) — Vai trò của Detox trong hệ sinh thái testing React Native là gì?
- **#364** (`Mid-level`) — Làm thế nào để dùng act() đúng cách khi test các cập nhật state trong React Native?
- **#365** (`Mid-level`) — Làm thế nào để cấu hình Detox để test một ứng dụng React Native trên iOS?
- **#366** (`Mid-level`) — Đâu là cách thực hành tốt nhất để tổ chức các test trong một dự án React Native?
- **#367** (`Mid-level`) — Làm thế nào để test một component sử dụng React context (Context API)?
- **#368** (`Mid-level`) — Làm thế nào để xử lý các timer (setTimeout, setInterval) trong các test Jest cho React Native?
- **#369** (`Mid-level`) — Nên dùng thuộc tính nào để nhắm đến một phần tử cụ thể trong một test Detox?

---

## Câu hỏi & Câu trả lời nhanh

### #350. Vai trò chính của Jest trong một dự án React Native là gì?
**Mức độ:** `Mid-level`

Jest là framework testing JavaScript mặc định đi kèm với React Native. Nó xử lý việc chạy test, assertion, mocking và độ phủ code. Khác với các công cụ khác chỉ chuyên về một khía cạnh cụ thể, Jest cung cấp một giải pháp hoàn chỉnh được tích hợp sẵn trong React Native.

### #351. Chức năng chính của React Native Testing Library (RNTL) là gì?
**Mức độ:** `Mid-level`

React Native Testing Library khuyến khích các test tập trung vào hành vi người dùng thay vì chi tiết triển khai. Nó cung cấp các tiện ích để truy vấn component theo cách người dùng làm (theo text, vai trò accessible, placeholder), giúp test bền vững hơn trước việc refactor nội bộ.

### #352. Nên ưu tiên phương thức truy vấn RNTL nào để chọn một button có text 'Submit'?
**Mức độ:** `Mid-level`

getByText là phương thức được khuyến nghị vì nó chọn các phần tử theo cách người dùng làm, bằng cách tìm text hiển thị. Cách tiếp cận này khiến test trực quan và bền vững hơn. getByTestId yêu cầu thêm thuộc tính testID và không phản ánh hành vi thực tế của người dùng.

### #353. Sự khác biệt giữa getBy và queryBy trong RNTL là gì?
**Mức độ:** `Mid-level`

getBy ném lỗi ngay lập tức nếu không tìm thấy phần tử, hữu ích để kiểm tra sự hiện diện bắt buộc của một phần tử. queryBy trả về null nếu phần tử không tồn tại, cho phép kiểm tra sự vắng mặt của phần tử mà không gây ra exception trong test.

### #354. Làm thế nào để cấu hình Jest bỏ qua việc transform một số node_modules trong React Native?
**Mức độ:** `Mid-level`

Tùy chọn transformIgnorePatterns trong jest.config.js cho phép chỉ định module nào cần được transform. Mặc định, Jest bỏ qua node_modules, nhưng trong React Native một số package cần được transform. Người ta dùng một regex phủ định để loại các package này khỏi việc bị bỏ qua.

### #355. Làm thế nào để mô phỏng sự kiện nhấn trên một button với React Native Testing Library?
**Mức độ:** `Mid-level`

Hàm fireEvent.press của RNTL cho phép mô phỏng sự kiện nhấn trên một component. Phương thức này kích hoạt handler onPress của component được nhắm tới. Nó đồng bộ và tức thì, khác với userEvent vốn mô phỏng các tương tác thực tế hơn với độ trễ.

### #356. Nên áp dụng cách tiếp cận nào để test một component dùng useEffect với một lệnh gọi API bất đồng bộ?
**Mức độ:** `Mid-level`

Hàm waitFor của RNTL cho phép chờ một điều kiện được thỏa mãn sau một thao tác bất đồng bộ. Nó chạy lại các assertion cho đến khi chúng đạt hoặc hết timeout. Kết hợp với findBy (vốn dùng waitFor bên trong), nó xử lý đúng các cập nhật state bất đồng bộ.

### #357. Làm thế nào để mock một native module của React Native như AsyncStorage trong test Jest?
**Mức độ:** `Mid-level`

Jest.mock cho phép thay thế một module bằng một triển khai mô phỏng. Với các native module, người ta thường tạo một file mock trong __mocks__ hoặc dùng jest.mock với một factory function. Các package như async-storage thường cung cấp sẵn các mock dùng ngay.

### #358. Làm thế nào để test một custom React hook một cách độc lập mà không cần component wrapper?
**Mức độ:** `Mid-level`

Hàm renderHook từ @testing-library/react-hooks (hoặc RNTL kể từ v12) cho phép test một hook mà không cần tự tạo component wrapper. Nó trả về một đối tượng result chứa giá trị hiện tại của hook và các phương thức để kích hoạt re-render.

### #359. Lợi ích chính của snapshot test trong một dự án React Native là gì?
**Mức độ:** `Mid-level`

Snapshot test ghi lại cấu trúc render của một component và so sánh nó với các lần render trước. Chúng tự động phát hiện những thay đổi UI ngoài ý muốn. Tuy nhiên, chúng không thay thế các test hành vi vì chỉ kiểm tra cấu trúc, không kiểm tra tương tác.

### #360. Làm thế nào để test một component dùng React Navigation để truy cập các tham số route?
**Mức độ:** `Mid-level`

Để test một component phụ thuộc vào React Navigation, hãy bọc component bằng NavigationContainer và cung cấp các prop route/navigation đã mock. Bạn cũng có thể tạo một NavigationContainer với state ban đầu để mô phỏng việc điều hướng đến một màn hình cụ thể kèm tham số.

### #361. Sự khác biệt giữa findBy và getBy trong React Native Testing Library là gì?
**Mức độ:** `Mid-level`

findBy trả về một Promise và chờ phần tử xuất hiện trong DOM, lý tưởng cho các phần tử được render sau một thao tác bất đồng bộ. getBy là đồng bộ và thất bại ngay lập tức nếu phần tử không hiện diện. findBy kết hợp getBy với waitFor bên trong.

### #362. Làm thế nào để mock một hàm fetch để test một component thực hiện các lệnh gọi API?
**Mức độ:** `Mid-level`

Jest cho phép mock hàm fetch toàn cục bằng jest.fn() hoặc dùng các thư viện như msw (Mock Service Worker) để chặn các yêu cầu mạng. Có thể định nghĩa các phản hồi mock khác nhau cho từng test nhằm bao quát cả trường hợp thành công và lỗi.

### #363. Vai trò của Detox trong hệ sinh thái testing React Native là gì?
**Mức độ:** `Mid-level`

Detox là một framework testing end-to-end (E2E) được thiết kế riêng cho React Native. Nó chạy test trên simulator hoặc thiết bị thật, tự động đồng bộ với các animation và thao tác mạng, và cho phép test toàn bộ luồng người dùng từ đầu đến cuối.

### #364. Làm thế nào để dùng act() đúng cách khi test các cập nhật state trong React Native?
**Mức độ:** `Mid-level`

act() đảm bảo tất cả cập nhật state và effect được xử lý trước các assertion. Các hành động kích hoạt cập nhật state (như fireEvent) nên được bọc trong act(). RNTL tự động làm điều này cho hầu hết các thao tác, nhưng nó cần thiết cho các cập nhật thủ công hoặc timer.

### #365. Làm thế nào để cấu hình Detox để test một ứng dụng React Native trên iOS?
**Mức độ:** `Mid-level`

Detox cần một cấu hình trong .detoxrc.js định nghĩa loại ứng dụng (ios.app), đường dẫn build và simulator mục tiêu. Ứng dụng cũng phải được biên dịch ở chế độ debug với các cấu hình Detox. Các lệnh detox build và detox test cho phép build và chạy test.

### #366. Đâu là cách thực hành tốt nhất để tổ chức các test trong một dự án React Native?
**Mức độ:** `Mid-level`

Quy ước được khuyến nghị là đặt các test cạnh các file nguồn trong các file .test.js hoặc .spec.js, hoặc trong một thư mục __tests__ liền kề. Việc đặt cùng vị trí này giúp việc bảo trì và tìm kiếm test dễ dàng hơn. Các test E2E thường nằm trong một thư mục e2e riêng ở thư mục gốc.

### #367. Làm thế nào để test một component sử dụng React context (Context API)?
**Mức độ:** `Mid-level`

Component được test phải được bọc bằng Provider của context và cung cấp một giá trị được kiểm soát. RNTL cho phép truyền một wrapper tùy chỉnh vào render() để bọc component với các provider cần thiết. Nhờ đó có thể test các trạng thái context khác nhau.

### #368. Làm thế nào để xử lý các timer (setTimeout, setInterval) trong các test Jest cho React Native?
**Mức độ:** `Mid-level`

Jest cung cấp jest.useFakeTimers() để kiểm soát thời gian trong các test. Với tùy chọn này, các timer không tự động chạy. Sau đó dùng jest.advanceTimersByTime() hoặc jest.runAllTimers() để tua thời gian thủ công và kích hoạt các callback đang chờ.

### #369. Nên dùng thuộc tính nào để nhắm đến một phần tử cụ thể trong một test Detox?
**Mức độ:** `Mid-level`

Detox dùng testID để nhắm đến các phần tử trong test E2E. Thuộc tính này được ánh xạ tới accessibilityIdentifier trên iOS và tag/contentDescription trên Android. Nên dành testID cho test E2E và dùng các phương thức RNTL dựa trên text cho unit test.
