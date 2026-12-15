# 22. Tối ưu hóa hiệu suất

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#426** (`Senior`) — Vai trò chính của React.memo trong tối ưu hóa hiệu suất React Native là gì?
- **#427** (`Senior`) — Thuộc tính nào của FlatList tối ưu hóa đáng kể việc cuộn bằng cách cung cấp kích thước item trước?
- **#428** (`Senior`) — Sự khác biệt chính giữa useMemo và useCallback xét về mặt tối ưu hóa là gì?
- **#429** (`Senior`) — Hermes là gì và lợi thế chính của nó đối với các ứng dụng React Native là gì?
- **#430** (`Senior`) — Tại sao việc cung cấp một hàm keyExtractor ổn định cho FlatList lại quan trọng?
- **#431** (`Senior`) — removeClippedSubviews có tác động gì đến hiệu suất của FlatList?
- **#432** (`Senior`) — Làm thế nào để xác định các lần re-render không cần thiết trong ứng dụng React Native?
- **#433** (`Senior`) — Đâu là phương pháp tốt nhất để tối ưu hóa hình ảnh trong ứng dụng React Native?
- **#434** (`Senior`) — Tham số nào của FlatList kiểm soát số trang item được giữ trong bộ nhớ xung quanh vùng hiển thị?
- **#435** (`Senior`) — Tại sao các hàm inline trong props lại gây ra các lần re-render không cần thiết với React.memo?
- **#436** (`Senior`) — Làm thế nào để giảm hiệu quả kích thước bundle JavaScript của một ứng dụng React Native?
- **#437** (`Senior`) — Kỹ thuật nào cải thiện hiệu suất điều hướng giữa các màn hình trong React Navigation?
- **#438** (`Senior`) — Công cụ nào cho phép profiling hiệu suất của thread JavaScript và thread UI trong React Native?
- **#439** (`Senior`) — Tại sao việc sử dụng quá mức bridge JavaScript-Native lại là một vấn đề về hiệu suất?
- **#440** (`Senior`) — Đâu là cách tiếp cận tốt nhất để tránh các lần re-render khi dùng Context API?
- **#441** (`Senior`) — Làm thế nào để tối ưu hóa lần render ban đầu của một FlatList với số lượng item lớn?
- **#442** (`Senior`) — Lợi thế của JSI (JavaScript Interface) so với bridge truyền thống về mặt hiệu suất là gì?
- **#443** (`Senior`) — Nên áp dụng chiến lược nào để tối ưu hóa các animation nặng trong React Native?
- **#444** (`Senior`) — Tại sao việc cung cấp một hàm so sánh tùy chỉnh cho đối số thứ hai của React.memo lại có thể hữu ích?
- **#445** (`Senior`) — Làm thế nào để đo frame rate (FPS) của một ứng dụng React Native theo thời gian thực?
- **#446** (`Senior`) — Mẫu kiến trúc nào cho phép tách các phép tính nặng khỏi thread UI trong React Native?
- **#447** (`Senior`) — Thuộc tính nào của FlatList cải thiện hiệu suất khi xóa hoặc thêm item?
- **#448** (`Senior`) — Tại sao việc tránh tạo các đối tượng hoặc mảng inline trong JSX lại tác động tích cực đến hiệu suất?
- **#449** (`Senior`) — Sự khác biệt giữa InteractionManager.runAfterInteractions và requestIdleCallback đối với các tác vụ bị trì hoãn là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #426. Vai trò chính của React.memo trong tối ưu hóa hiệu suất React Native là gì?
**Mức độ:** `Senior`

React.memo là một Higher-Order Component giúp ghi nhớ (memoize) kết quả render của một functional component. Nó ngăn các lần re-render không cần thiết bằng cách so sánh props hiện tại với props trước đó (mặc định là shallow comparison). Nếu props không thay đổi, React sẽ tái sử dụng kết quả đã được ghi nhớ thay vì render lại component, giúp cải thiện đáng kể hiệu suất trong các danh sách hoặc cây component phức tạp.

### #427. Thuộc tính nào của FlatList tối ưu hóa đáng kể việc cuộn bằng cách cung cấp kích thước item trước?
**Mức độ:** `Senior`

getItemLayout là một thuộc tính tùy chọn của FlatList cho phép tính trước chiều cao, chiều rộng và offset của mỗi phần tử. Điều này giúp React Native không phải đo từng item một cách động, cải thiện đáng kể hiệu suất cuộn, đặc biệt khi nhảy đến một index cụ thể bằng scrollToIndex. Tối ưu hóa này đặc biệt hữu ích khi tất cả các item có cùng kích thước.

### #428. Sự khác biệt chính giữa useMemo và useCallback xét về mặt tối ưu hóa là gì?
**Mức độ:** `Senior`

useMemo ghi nhớ kết quả của một phép tính tốn kém và trả về giá trị đã tính đó, trong khi useCallback ghi nhớ chính một hàm và trả về hàm đó. useMemo hữu ích để tránh các phép tính lại nặng nề trên mỗi lần render, còn useCallback rất cần thiết để tránh tạo lại các hàm được truyền dưới dạng props cho các component con đã được ghi nhớ, điều này sẽ phá vỡ tối ưu hóa React.memo của chúng.

### #429. Hermes là gì và lợi thế chính của nó đối với các ứng dụng React Native là gì?
**Mức độ:** `Senior`

Hermes là một engine JavaScript được Meta tối ưu hóa riêng cho React Native. Lợi thế chính của nó là biên dịch AOT (Ahead-Of-Time) JavaScript thành bytecode trong quá trình build, giúp giảm đáng kể thời gian khởi động ứng dụng, giảm mức sử dụng bộ nhớ và cải thiện hiệu suất tổng thể. Hermes được bật mặc định kể từ React Native 0.70 trên cả Android và iOS.

### #430. Tại sao việc cung cấp một hàm keyExtractor ổn định cho FlatList lại quan trọng?
**Mức độ:** `Senior`

keyExtractor tạo ra các key duy nhất và ổn định cho mỗi item của danh sách. Những key này cho phép React theo dõi các phần tử giữa các lần cập nhật, xác định cái nào được thêm, xóa hoặc sắp xếp lại, và áp dụng các cập nhật tối thiểu lên DOM native. Nếu không có key ổn định, React có thể render lại tất cả các item một cách không cần thiết hoặc mất state của component trong quá trình cập nhật dữ liệu.

### #431. removeClippedSubviews có tác động gì đến hiệu suất của FlatList?
**Mức độ:** `Senior`

removeClippedSubviews tách các native view của những item nằm ngoài vùng hiển thị của màn hình. Điều này giảm mức sử dụng bộ nhớ và cải thiện hiệu suất render cho các danh sách rất dài. Tuy nhiên, tối ưu hóa này có thể gây ra các vấn đề về hình ảnh (item trống, nhấp nháy) trong một số trường hợp, đặc biệt với các item có chiều cao thay đổi hoặc các animation phức tạp.

### #432. Làm thế nào để xác định các lần re-render không cần thiết trong ứng dụng React Native?
**Mức độ:** `Senior`

React DevTools Profiler là công cụ chính để xác định các lần re-render không cần thiết. Nó cho phép ghi lại một phiên và trực quan hóa component nào re-render, bao nhiêu lần và tại sao (thay đổi props, state hoặc context). Bạn cũng có thể dùng why-did-you-render, một thư viện tự động ghi log các lần re-render có thể tránh được trực tiếp vào console phát triển.

### #433. Đâu là phương pháp tốt nhất để tối ưu hóa hình ảnh trong ứng dụng React Native?
**Mức độ:** `Senior`

Tối ưu hóa hình ảnh bao gồm nhiều kỹ thuật: dùng các định dạng hiện đại (WebP), thay đổi kích thước hình ảnh ở phía server về đúng kích thước hiển thị, dùng các thư viện như react-native-fast-image với cache HTTP native, lazy-loading các hình ảnh ngoài màn hình, và đặt kích thước rõ ràng để tránh các phép tính layout. Hình ảnh chưa được tối ưu hóa thường là nguyên nhân chính gây ra các vấn đề hiệu suất và tiêu thụ bộ nhớ.

### #434. Tham số nào của FlatList kiểm soát số trang item được giữ trong bộ nhớ xung quanh vùng hiển thị?
**Mức độ:** `Senior`

windowSize định nghĩa số trang (bội số của chiều cao hiển thị) cần render phía trên và phía dưới vùng hiển thị. Giá trị 21 (mặc định) nghĩa là 10 trang phía trên, vùng hiển thị, và 10 trang phía dưới. Giảm giá trị này làm giảm mức sử dụng bộ nhớ nhưng có thể gây ra các vùng trống khi cuộn nhanh. Tăng giá trị này cải thiện độ mượt khi cuộn nhưng tốn bộ nhớ hơn.

### #435. Tại sao các hàm inline trong props lại gây ra các lần re-render không cần thiết với React.memo?
**Mức độ:** `Senior`

Trên mỗi lần render của component cha, một hàm inline tạo ra một tham chiếu bộ nhớ mới, ngay cả khi mã của hàm là giống hệt. React.memo dùng shallow comparison của props, và vì tham chiếu hàm thay đổi trên mỗi lần render, nó cho rằng props đã thay đổi và render lại component con. Dùng useCallback cho phép ghi nhớ tham chiếu hàm giữa các lần render.

### #436. Làm thế nào để giảm hiệu quả kích thước bundle JavaScript của một ứng dụng React Native?
**Mức độ:** `Senior`

Để giảm kích thước bundle: bật Hermes vốn tạo ra bytecode được tối ưu hóa, dùng tree-shaking bằng cách chỉ import các module cần thiết, tránh các thư viện nặng chưa được tối ưu hóa, bật ProGuard trên Android và cấu hình code stripping trên iOS, và phân tích bundle bằng source-map-explorer hoặc react-native-bundle-visualizer để xác định các dependency lớn cần thay thế hoặc loại bỏ.

### #437. Kỹ thuật nào cải thiện hiệu suất điều hướng giữa các màn hình trong React Navigation?
**Mức độ:** `Senior`

Để tối ưu hóa React Navigation: dùng react-native-screens để render màn hình bằng native view thay vì JavaScript view, bật enableScreens khi khởi động ứng dụng, dùng lazy loading màn hình với lazy: true trong các tùy chọn của navigator, và tránh các lần re-render không cần thiết của component màn hình bằng cách dùng React.memo hoặc cấu trúc state toàn cục đúng cách.

### #438. Công cụ nào cho phép profiling hiệu suất của thread JavaScript và thread UI trong React Native?
**Mức độ:** `Senior`

Flipper với plugin React Native Performance cho phép profiling riêng các thread JS và UI, trực quan hóa frame drop, phân tích lưu lượng bridge và xác định các điểm nghẽn. Bạn cũng có thể dùng systrace trên Android và Instruments trên iOS để profiling hiệu suất native ở mức thấp hơn, hoặc Performance Monitor tích hợp sẵn để có cái nhìn tổng quan theo thời gian thực.

### #439. Tại sao việc sử dụng quá mức bridge JavaScript-Native lại là một vấn đề về hiệu suất?
**Mức độ:** `Senior`

Bridge là bất đồng bộ và tuần tự hóa dữ liệu thành JSON để giao tiếp giữa JS và thread native. Mỗi lần đi qua bridge đều thêm độ trễ và chi phí tuần tự hóa/giải tuần tự hóa. Các lần gọi thường xuyên hoặc truyền dữ liệu lớn (hình ảnh lớn, mảng dài) có thể làm bão hòa bridge và gây ra frame drop, lag animation, và độ trễ khi phản hồi các tương tác của người dùng.

### #440. Đâu là cách tiếp cận tốt nhất để tránh các lần re-render khi dùng Context API?
**Mức độ:** `Senior`

Để tối ưu hóa Context API: chia context thành nhiều context nhỏ chuyên biệt thay vì một context toàn cục lớn, ghi nhớ value của Provider bằng useMemo, tách các component tiêu thụ và bọc chúng bằng React.memo, hoặc dùng một thư viện quản lý state như Zustand hoặc Jotai vốn tối ưu hóa re-render bằng cách chỉ thông báo cho các component sử dụng phần state đã thay đổi.

### #441. Làm thế nào để tối ưu hóa lần render ban đầu của một FlatList với số lượng item lớn?
**Mức độ:** `Senior`

Để tối ưu hóa lần render ban đầu của FlatList: dùng initialNumToRender để giới hạn số item được render ở lần hiển thị đầu tiên (thường là số item hiển thị + một vài cái nữa), đặt maxToRenderPerBatch để kiểm soát số item được render mỗi batch, và updateCellsBatchingPeriod để giãn cách các lần cập nhật. Kết hợp với getItemLayout nếu item có kích thước cố định để tránh việc đo đạc.

### #442. Lợi thế của JSI (JavaScript Interface) so với bridge truyền thống về mặt hiệu suất là gì?
**Mức độ:** `Senior`

JSI cho phép giao tiếp đồng bộ và trực tiếp giữa JavaScript và mã native mà không phải đi qua bridge bất đồng bộ hay tuần tự hóa JSON. Các module native có thể phơi bày các đối tượng C++ trực tiếp cho JavaScript, loại bỏ chi phí tuần tự hóa. Điều này cho phép các tương tác nhanh hơn, animation do JS điều khiển mượt hơn, và hiệu suất tổng thể tốt hơn, đặc biệt với các thao tác thường xuyên.

### #443. Nên áp dụng chiến lược nào để tối ưu hóa các animation nặng trong React Native?
**Mức độ:** `Senior`

Để có animation hiệu suất cao: dùng Reanimated 2/3 vốn thực thi animation trên thread UI native thông qua worklet, tránh Animated.Value khi có thể vì nó đi qua bridge, dùng useNativeDriver: true với Animated API tiêu chuẩn (giới hạn ở thuộc tính transform và opacity), và ưu tiên các animation kiểu CSS với LayoutAnimation cho các thay đổi layout đơn giản.

### #444. Tại sao việc cung cấp một hàm so sánh tùy chỉnh cho đối số thứ hai của React.memo lại có thể hữu ích?
**Mức độ:** `Senior`

Theo mặc định, React.memo thực hiện shallow comparison của props. Một hàm so sánh tùy chỉnh cho phép định nghĩa logic so sánh tinh vi hơn: bỏ qua một số props, deep compare các đối tượng cụ thể, hoặc chỉ so sánh các thuộc tính liên quan đến render. Điều này ngăn các lần re-render khi các props không liên quan đến giao diện thay đổi hoặc khi các đối tượng có cùng nội dung nhưng tham chiếu khác nhau.

### #445. Làm thế nào để đo frame rate (FPS) của một ứng dụng React Native theo thời gian thực?
**Mức độ:** `Senior`

Performance Monitor tích hợp sẵn trong React Native (truy cập qua Dev Menu) hiển thị frame rate của thread JS và UI theo thời gian thực. Bạn cũng có thể dùng Flipper với các plugin hiệu suất, hoặc các công cụ native như Instruments trên iOS (Core Animation FPS) và GPU Profiler trên Android Studio. FPS ổn định ở 60 cho thấy ứng dụng mượt mà, dưới 30 FPS người dùng cảm nhận được độ trễ.

### #446. Mẫu kiến trúc nào cho phép tách các phép tính nặng khỏi thread UI trong React Native?
**Mức độ:** `Senior`

Web Worker (thông qua react-native-threads hoặc các thư viện tương tự) cho phép thực thi các phép tính nặng trong một thread riêng, tránh chặn thread JS chính. Đối với các thao tác nặng như phân tích JSON lớn, xử lý hình ảnh, hoặc các phép tính mật mã, chuyển công việc sang một worker giúp UI luôn phản hồi. Worklet của Reanimated là một lựa chọn thay thế cho các phép tính liên quan đến animation.

### #447. Thuộc tính nào của FlatList cải thiện hiệu suất khi xóa hoặc thêm item?
**Mức độ:** `Senior`

extraData cho phép buộc FlatList re-render khi dữ liệu khác với prop data thay đổi. Theo mặc định, FlatList chỉ re-render nếu tham chiếu của data thay đổi. Nếu logic render phụ thuộc vào các biến khác (trạng thái chọn, chế độ chỉnh sửa), việc truyền các biến này trong extraData đảm bảo re-render đúng mà không phải tạo lại mảng data, giúp tối ưu hóa hiệu suất khi sửa đổi thường xuyên.

### #448. Tại sao việc tránh tạo các đối tượng hoặc mảng inline trong JSX lại tác động tích cực đến hiệu suất?
**Mức độ:** `Senior`

Trên mỗi lần render, một đối tượng hoặc mảng inline tạo ra một tham chiếu bộ nhớ mới. Dù nội dung giống hệt nhau, tham chiếu vẫn thay đổi, gây ra các lần re-render của các component con dùng React.memo hoặc PureComponent. Chuyển các định nghĩa này ra ngoài JSX (vào một hằng số, useMemo, hoặc ra ngoài component) giữ nguyên tham chiếu giữa các lần render và tránh các lần re-render dây chuyền không cần thiết.

### #449. Sự khác biệt giữa InteractionManager.runAfterInteractions và requestIdleCallback đối với các tác vụ bị trì hoãn là gì?
**Mức độ:** `Senior`

InteractionManager.runAfterInteractions thực thi một tác vụ sau khi tất cả các animation và tương tác đang diễn ra hoàn tất, đảm bảo UI luôn mượt mà trong các quá trình chuyển cảnh. requestIdleCallback (không phải native trong React Native nhưng có thể polyfill) thực thi mã trong các khoảng thời gian rảnh của main thread. InteractionManager phù hợp hơn cho các tác vụ liên quan đến chuyển màn hình, trong khi một thứ tương đương idle hữu ích cho các tác vụ nền không khẩn cấp.
