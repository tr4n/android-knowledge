# 23. Quản lý bộ nhớ

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#450** (`Senior`) — Memory leak trong ứng dụng React Native là gì?
- **#451** (`Senior`) — Vai trò của hàm trả về (cleanup function) trong useEffect đối với việc quản lý bộ nhớ là gì?
- **#452** (`Senior`) — Tại sao việc dùng clearTimeout và clearInterval trong cleanup function của useEffect lại quan trọng?
- **#453** (`Senior`) — Làm thế nào để ngăn memory leak khi sử dụng event listener trong React Native?
- **#454** (`Senior`) — Closure có tác động gì đến việc quản lý bộ nhớ trong các component React Native?
- **#455** (`Senior`) — Làm thế nào để xử lý đúng các yêu cầu fetch đang diễn ra khi một component bị unmount?
- **#456** (`Senior`) — Nguồn chính gây tiêu thụ bộ nhớ quá mức liên quan đến hình ảnh trong React Native là gì?
- **#457** (`Senior`) — Công cụ native nào cho phép phân tích (profiling) bộ nhớ của một ứng dụng React Native trên iOS?
- **#458** (`Senior`) — JavaScript garbage collector quản lý việc giải phóng bộ nhớ trong React Native như thế nào?
- **#459** (`Senior`) — Đâu là best practice để quản lý các subscription tới các store state management như Redux hay Zustand?
- **#460** (`Senior`) — Tại sao các component FlatList và VirtualizedList lại quan trọng đối với việc quản lý bộ nhớ của các danh sách dài?
- **#461** (`Senior`) — Sự khác biệt giữa bộ nhớ JavaScript và bộ nhớ native trong một ứng dụng React Native là gì?
- **#462** (`Senior`) — Làm thế nào để phát hiện cảnh báo 'Can't perform a React state update on an unmounted component' và khắc phục nó?
- **#463** (`Senior`) — react-native-fast-image có tác động gì đến việc quản lý bộ nhớ của hình ảnh?
- **#464** (`Senior`) — Làm thế nào để sử dụng Hermes debugger để phân tích các vấn đề bộ nhớ JavaScript?
- **#465** (`Senior`) — Nên áp dụng chiến lược nào để quản lý bộ nhớ khi điều hướng giữa các màn hình với React Navigation?
- **#466** (`Senior`) — Làm thế nào để ngăn rò rỉ bộ nhớ với các animation Reanimated?
- **#467** (`Senior`) — Vai trò của prop removeClippedSubviews trong việc tối ưu bộ nhớ của danh sách là gì?
- **#468** (`Senior`) — Android Studio Memory Profiler giúp chẩn đoán các vấn đề về bộ nhớ native trên Android như thế nào?
- **#469** (`Senior`) — Các phương pháp tốt nhất để quản lý WebSocket và kết nối liên tục về mặt bộ nhớ là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #450. Memory leak trong ứng dụng React Native là gì?
**Mức độ:** `Senior`

Memory leak xảy ra khi các đối tượng trong bộ nhớ không còn được ứng dụng sử dụng nhưng không thể được garbage collector giải phóng vì các tham chiếu đến chúng vẫn còn tồn tại. Trong React Native, điều này thường xảy ra với các subscription chưa được dọn dẹp, các timer vẫn hoạt động sau khi unmount, hoặc các closure giữ tham chiếu cũ. Memory leak làm giảm hiệu năng dần dần và có thể gây crash trong các phiên dài.

### #451. Vai trò của hàm trả về (cleanup function) trong useEffect đối với việc quản lý bộ nhớ là gì?
**Mức độ:** `Senior`

Cleanup function được useEffect trả về sẽ chạy trước khi component bị unmount hoặc trước khi effect được chạy lại với các dependency mới. Vai trò chính của nó là dọn dẹp các tài nguyên do effect cấp phát: hủy subscription, clearTimeout/clearInterval, gỡ event listener, hoặc hủy các request đang chờ. Nếu không dọn dẹp, các tài nguyên này vẫn tồn tại trong bộ nhớ và có thể cố gắng cập nhật một component đã bị unmount.

### #452. Tại sao việc dùng clearTimeout và clearInterval trong cleanup function của useEffect lại quan trọng?
**Mức độ:** `Senior`

Các timer được tạo bằng setTimeout và setInterval vẫn tiếp tục chạy ngay cả sau khi component unmount. Nếu callback của timer cố gắng cập nhật state của một component đã unmount, nó sẽ kích hoạt cảnh báo 'Can't perform a React state update on an unmounted component' và tạo ra một memory leak. Timer giữ một tham chiếu đến callback và closure của nó, khiến garbage collector không thể giải phóng các tài nguyên này. Dùng clearTimeout/clearInterval trong cleanup đảm bảo hủy các timer này một cách đúng đắn.

### #453. Làm thế nào để ngăn memory leak khi sử dụng event listener trong React Native?
**Mức độ:** `Senior`

Event listener phải được gỡ trong cleanup function của useEffect bằng removeEventListener hoặc phương thức remove() của subscription object. Nếu một listener không được gỡ, nó vẫn tồn tại trong bộ nhớ và callback của nó có thể tham chiếu đến các đối tượng của component đã unmount. Đối với các listener trên các đối tượng toàn cục như AppState, Dimensions hay Keyboard, việc lưu tham chiếu subscription và gọi remove() trong cleanup là rất quan trọng để tránh tích tụ các listener zombie.

### #454. Closure có tác động gì đến việc quản lý bộ nhớ trong các component React Native?
**Mức độ:** `Senior`

Closure nắm bắt và giữ lại các tham chiếu đến các biến từ scope cha của nó. Trong React Native, điều này có thể gây rò rỉ bộ nhớ nếu một closure tham chiếu đến các đối tượng lớn hoặc state lỗi thời. Ví dụ, một callback được truyền vào timer hoặc event listener sẽ nắm bắt state tại thời điểm nó được tạo. Nếu component được render lại nhiều lần, mỗi closure mới sẽ giữ bản sao tham chiếu riêng, làm tăng lượng bộ nhớ sử dụng. Sử dụng useCallback với các dependency phù hợp giúp kiểm soát hành vi này.

### #455. Làm thế nào để xử lý đúng các yêu cầu fetch đang diễn ra khi một component bị unmount?
**Mức độ:** `Senior`

Để tránh rò rỉ bộ nhớ và cảnh báo 'state update on unmounted component', cần hủy các yêu cầu fetch đang diễn ra khi unmount. Phương pháp được khuyến nghị là dùng AbortController: tạo một controller, truyền signal của nó vào fetch, và gọi controller.abort() trong phần cleanup của useEffect. Một cách khác là dùng cờ isMounted để bỏ qua các phản hồi nhận được sau khi unmount, nhưng cách này không giải phóng tài nguyên mạng như AbortController.

### #456. Nguồn chính gây tiêu thụ bộ nhớ quá mức liên quan đến hình ảnh trong React Native là gì?
**Mức độ:** `Senior`

Hình ảnh không được thay đổi kích thước là nguồn chính gây tiêu thụ bộ nhớ quá mức. Một hình ảnh 4000x3000 pixel chiếm khoảng 48 MB trong bộ nhớ (4000 x 3000 x 4 bytes cho RGBA), ngay cả khi được hiển thị trong một container 200x150 pixel. React Native giải mã toàn bộ hình ảnh trong bộ nhớ trước khi hiển thị. Để tối ưu, nên thay đổi kích thước hình ảnh ở phía server, sử dụng các định dạng nén như WebP, và triển khai các kỹ thuật lazy loading với các thư viện như react-native-fast-image.

### #457. Công cụ native nào cho phép phân tích (profiling) bộ nhớ của một ứng dụng React Native trên iOS?
**Mức độ:** `Senior`

Xcode Instruments là công cụ chính để phân tích bộ nhớ trên iOS. Công cụ 'Allocations' theo dõi tất cả các cấp phát bộ nhớ, xác định các đối tượng đang tăng về số lượng, và phát hiện rò rỉ. Công cụ 'Leaks' chuyên phát hiện các rò rỉ bộ nhớ. Đối với React Native, điều quan trọng là phải phân tích cả bộ nhớ native lẫn bộ nhớ JavaScript thông qua Hermes debugger hoặc Chrome DevTools để có cái nhìn đầy đủ về việc sử dụng bộ nhớ của ứng dụng.

### #458. JavaScript garbage collector quản lý việc giải phóng bộ nhớ trong React Native như thế nào?
**Mức độ:** `Senior`

JavaScript garbage collector sử dụng thuật toán mark-and-sweep: nó duyệt qua tất cả các đối tượng có thể truy cập từ các root (biến toàn cục, stack) và đánh dấu những đối tượng có thể tiếp cận, sau đó giải phóng bộ nhớ của các đối tượng không được đánh dấu. Trong React Native với Hermes, GC hoạt động theo kiểu incremental và generational để giảm thiểu thời gian tạm dừng. Một đối tượng chỉ có thể được thu hồi khi không còn bất kỳ tham chiếu nào đến nó. Memory leak xảy ra khi các tham chiếu không mong muốn ngăn việc thu hồi các đối tượng không còn được sử dụng.

### #459. Đâu là best practice để quản lý các subscription tới các store state management như Redux hay Zustand?
**Mức độ:** `Senior`

Các hook do thư viện state management cung cấp (useSelector cho Redux, useStore cho Zustand) tự động quản lý subscription và việc cleanup khi component bị unmount. Đừng bao giờ dùng store.subscribe() trực tiếp trong một component mà không có cleanup thủ công. Nếu cần subscription thủ công (trường hợp hiếm), nó nên được thực hiện trong useEffect với cleanup gọi hàm unsubscribe được trả về. Các selector được tối ưu cũng ngăn các lần re-render không cần thiết vốn có thể ảnh hưởng đến hiệu năng bộ nhớ.

### #460. Tại sao các component FlatList và VirtualizedList lại quan trọng đối với việc quản lý bộ nhớ của các danh sách dài?
**Mức độ:** `Senior`

FlatList và VirtualizedList sử dụng cơ chế ảo hóa để chỉ render những phần tử đang hiển thị trên màn hình cộng với một buffer nhỏ. Khác với ScrollView vốn mount tất cả các phần tử con vào bộ nhớ cùng lúc, các component này unmount những phần tử ngoài màn hình và tái sử dụng view. Với một danh sách 10,000 phần tử, chỉ khoảng 20-30 phần tử được mount trong bộ nhớ tại một thời điểm bất kỳ. Các props như maxToRenderPerBatch, windowSize và removeClippedSubviews cho phép tinh chỉnh hành vi này theo nhu cầu hiệu năng.

### #461. Sự khác biệt giữa bộ nhớ JavaScript và bộ nhớ native trong một ứng dụng React Native là gì?
**Mức độ:** `Senior`

React Native sử dụng hai loại bộ nhớ riêng biệt. Bộ nhớ JavaScript (JS heap) chứa các đối tượng JavaScript, closure, state của component, và được quản lý bởi garbage collector Hermes hoặc JavaScriptCore. Bộ nhớ native chứa các native UI view, hình ảnh đã được giải mã, system cache, và được quản lý bởi iOS/Android. Rò rỉ có thể xảy ra ở một trong hai. Ví dụ, một hình ảnh chưa được giải phóng tiêu tốn bộ nhớ native, trong khi một closure bị quên tiêu tốn bộ nhớ JS. Việc profiling phải bao quát cả hai.

### #462. Làm thế nào để phát hiện cảnh báo 'Can't perform a React state update on an unmounted component' và khắc phục nó?
**Mức độ:** `Senior`

Cảnh báo này cho biết một thao tác bất đồng bộ (fetch, timer, subscription) đang cố cập nhật state sau khi component đã unmount. Đây là dấu hiệu của một rò rỉ bộ nhớ tiềm ẩn. Để khắc phục: dùng AbortController để hủy các yêu cầu fetch, clearTimeout/clearInterval cho các timer, và gỡ bỏ listener trong phần cleanup của useEffect. Cách tiếp cận cũ với cờ isMounted không được khuyến khích vì nó che giấu vấn đề mà không giải phóng tài nguyên. Cần xử lý nguyên nhân gốc rễ bằng cách hủy đúng cách các thao tác bất đồng bộ.

### #463. react-native-fast-image có tác động gì đến việc quản lý bộ nhớ của hình ảnh?
**Mức độ:** `Senior`

react-native-fast-image cải thiện đáng kể việc quản lý bộ nhớ của hình ảnh thông qua nhiều cơ chế. Nó sử dụng SDWebImage (iOS) và Glide (Android), những thư viện triển khai một bộ nhớ cache thông minh với chính sách LRU (Least Recently Used) để tự động giải phóng các hình ảnh ít được dùng. Nó hỗ trợ prefetching, tự động đổi kích thước ở phía native và tải dần. Khác với component Image tiêu chuẩn, nó tránh việc tải lại và quản lý vòng đời của các hình ảnh được cache tốt hơn.

### #464. Làm thế nào để sử dụng Hermes debugger để phân tích các vấn đề bộ nhớ JavaScript?
**Mức độ:** `Senior`

Hermes debugger, có thể truy cập qua Chrome DevTools hoặc Flipper, cung cấp các công cụ profiling bộ nhớ JavaScript. Tab Memory cho phép chụp heap snapshot để phân tích những đối tượng nào đang chiếm bộ nhớ, so sánh hai snapshot để xác định các đối tượng đang tăng lên, và phát hiện các đối tượng bị giữ lại bởi các tham chiếu ngoài ý muốn. Timeline allocation sampling hiển thị việc cấp phát theo thời gian. Với các rò rỉ, cần so sánh các snapshot trước và sau một hành động lặp lại để xác định các đối tượng đang tích tụ.

### #465. Nên áp dụng chiến lược nào để quản lý bộ nhớ khi điều hướng giữa các màn hình với React Navigation?
**Mức độ:** `Senior`

Theo mặc định, React Navigation giữ các màn hình trước đó được mount trong stack để cho phép điều hướng quay lại mượt mà. Điều này có thể tiêu tốn nhiều bộ nhớ với các màn hình nặng. Có một số chiến lược: dùng hook useFocusEffect để tải/gỡ dữ liệu chỉ khi màn hình hiển thị, cấu hình unmountOnBlur trên các tab để unmount các màn hình không hiển thị, triển khai lazy loading cho dữ liệu lớn, và dọn dẹp các tài nguyên nặng (hình ảnh, video) trong blur listener thay vì trong phần cleanup của useEffect.

### #466. Làm thế nào để ngăn rò rỉ bộ nhớ với các animation Reanimated?
**Mức độ:** `Senior`

Các shared values và worklets của Reanimated có thể gây rò rỉ nếu quản lý không tốt. Các điểm chính là: hủy các animation đang chạy bằng cancelAnimation() trong cleanup của useEffect, tránh bắt giữ các tham chiếu đến component trong worklets, sử dụng useAnimatedReaction một cách thận trọng vì nó tạo ra subscriptions, và dọn dẹp các gesture handler. Các animation thay đổi shared values trong vòng lặp vô hạn mà không có điều kiện dừng cũng có thể duy trì các tham chiếu đang hoạt động. Sử dụng withTiming/withSpring với một callback hoàn thành giúp kiểm soát vòng đời.

### #467. Vai trò của prop removeClippedSubviews trong việc tối ưu bộ nhớ của danh sách là gì?
**Mức độ:** `Senior`

Prop removeClippedSubviews tách các view native nằm ngoài màn hình khỏi cây phân cấp view trong khi vẫn giữ các component React được mount. Điều này giải phóng bộ nhớ GPU và native nhưng không giải phóng bộ nhớ JavaScript. Nó hữu ích cho các danh sách dài với các view phức tạp nhưng có thể gây ra lỗi hiển thị nếu các view cần hiển thị vượt ra ngoài container (overflow). Theo mặc định, FlatList kích hoạt nó trên Android. Hiệu quả của nó phụ thuộc vào độ phức tạp của view và nền tảng. Nó bổ sung nhưng không thay thế cho việc ảo hóa.

### #468. Android Studio Memory Profiler giúp chẩn đoán các vấn đề về bộ nhớ native trên Android như thế nào?
**Mức độ:** `Senior`

Android Studio Memory Profiler cung cấp một cái nhìn đầy đủ về việc sử dụng bộ nhớ native. Nó hiển thị theo thời gian thực heap Java/Kotlin, bộ nhớ native C++ và các cấp phát đồ họa. Tính năng heap dump cho phép chụp lại trạng thái bộ nhớ và xác định các đối tượng tiêu thụ nhiều nhất. Allocation tracking cho biết nơi các cấp phát xảy ra trong code. Đối với React Native, nó rất cần thiết để chẩn đoán rò rỉ trong các native module, hình ảnh đã giải mã (Fresco) và bridge. Nó bổ sung cho việc profiling JavaScript để có một tầm nhìn tổng thể.

### #469. Các phương pháp tốt nhất để quản lý WebSocket và kết nối liên tục về mặt bộ nhớ là gì?
**Mức độ:** `Senior`

WebSocket và các kết nối liên tục có thể gây rò rỉ nếu quản lý không tốt. Các phương pháp tốt nhất bao gồm: đóng kết nối một cách rõ ràng bằng socket.close() trong cleanup của useEffect, gỡ bỏ tất cả các event listener (onmessage, onerror, onclose) trước khi đóng, tránh lưu trữ số lượng tin nhắn không giới hạn trong state, triển khai một circular buffer cho các tin nhắn lịch sử, và xử lý việc kết nối lại bằng exponential backoff mà không tích lũy các instance socket. Một mẫu singleton có thể giúp tập trung hóa việc quản lý kết nối.
