# 13. Animation trong React Native

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#252** (`Mid-level`) — Nên dùng đối tượng nào để tạo một giá trị có thể animation với Animated API của React Native?
- **#253** (`Mid-level`) — Phương thức animation nào cho phép tạo một chuyển tiếp mượt mà với duration và easing có thể cấu hình?
- **#254** (`Mid-level`) — Phương thức nào cho phép chạy nhiều animation cùng lúc với Animated API?
- **#255** (`Mid-level`) — Phương thức nào cho phép nối các animation lần lượt theo thứ tự tuần tự?
- **#256** (`Mid-level`) — Phương thức animation nào tạo hiệu ứng nảy dựa trên vật lý chân thực mà không có duration cố định?
- **#257** (`Mid-level`) — Phương thức nào cho phép biến đổi một giá trị animation thành một giá trị khác thông qua hàm ánh xạ?
- **#258** (`Mid-level`) — Nên dùng prop nào trên một component để liên kết một Animated.Value với style của nó?
- **#259** (`Mid-level`) — Ưu điểm chính của react-native-reanimated so với Animated API gốc là gì?
- **#260** (`Mid-level`) — Hook nào của Reanimated tạo một giá trị được chia sẻ giữa JS và UI thread?
- **#261** (`Mid-level`) — Hook nào của Reanimated cho phép tạo ra một animated style từ các shared value?
- **#262** (`Mid-level`) — Hàm nào của Reanimated tạo animation cho một shared value với timing tùy chỉnh?
- **#263** (`Mid-level`) — Thư viện nào xử lý cử chỉ chạm một cách hiệu năng cao với Reanimated?
- **#264** (`Mid-level`) — Component nào của Gesture Handler phát hiện chuyển động kéo (pan)?
- **#265** (`Mid-level`) — Chỉ thị nào đánh dấu một hàm là worklet trong Reanimated?
- **#266** (`Mid-level`) — Tùy chọn nào trong Animated API gốc chạy animation trên native thread?
- **#267** (`Mid-level`) — Hook nào của Reanimated tính toán một giá trị được dẫn xuất từ các shared value khác?
- **#268** (`Mid-level`) — Làm thế nào để tạo layout animation tự động khi một component xuất hiện hoặc biến mất với Reanimated?
- **#269** (`Mid-level`) — Hàm nào của Reanimated tạo một animation với hiệu ứng nảy dựa trên vật lý?
- **#270** (`Mid-level`) — Làm thế nào để tạo animation cho các thay đổi layout của phần tử con trong React Native?
- **#271** (`Mid-level`) — Sự khác biệt chính giữa animation trên JS thread và UI thread là gì?
- **#272** (`Mid-level`) — Làm thế nào để tạo một component tùy chỉnh có thể animation với Animated API của React Native?
- **#273** (`Mid-level`) — Hàm nào của Reanimated cho phép thực thi mã JavaScript từ một worklet trên UI thread?

---

## Câu hỏi & Câu trả lời nhanh

### #252. Nên dùng đối tượng nào để tạo một giá trị có thể animation với Animated API của React Native?
**Mức độ:** `Mid-level`

Animated.Value là đối tượng cơ bản để tạo các giá trị có thể animation trong React Native. Nó đóng gói một giá trị số có thể thay đổi mượt mà theo thời gian. Giá trị này sau đó có thể được liên kết với các thuộc tính style như opacity, transform hoặc width để tạo animation trực quan.

### #253. Phương thức animation nào cho phép tạo một chuyển tiếp mượt mà với duration và easing có thể cấu hình?
**Mức độ:** `Mid-level`

Animated.timing là phương thức phổ biến nhất để tạo animation dựa trên thời gian. Nó cho phép định nghĩa một duration, một hàm easing (tăng tốc/giảm tốc) và tùy chọn một delay. Phương thức này cung cấp khả năng kiểm soát chính xác tiến trình animation từ đầu đến cuối.

### #254. Phương thức nào cho phép chạy nhiều animation cùng lúc với Animated API?
**Mức độ:** `Mid-level`

Animated.parallel chạy một mảng animation song song, khởi động tất cả cùng một lúc. Phương thức này lý tưởng để đồng bộ nhiều thuộc tính animation, như di chuyển và làm hiện một phần tử cùng lúc. Theo mặc định, nó dừng nếu bất kỳ animation nào thất bại, hành vi có thể cấu hình qua stopTogether.

### #255. Phương thức nào cho phép nối các animation lần lượt theo thứ tự tuần tự?
**Mức độ:** `Mid-level`

Animated.sequence nhận một mảng animation và chạy chúng theo thứ tự, mỗi animation chỉ bắt đầu sau khi animation trước hoàn tất. Phương thức này rất cần thiết để tạo animation nhiều bước, như một phần tử di chuyển rồi mờ dần biến mất.

### #256. Phương thức animation nào tạo hiệu ứng nảy dựa trên vật lý chân thực mà không có duration cố định?
**Mức độ:** `Mid-level`

Animated.spring mô phỏng một lò xo vật lý để tạo animation nảy tự nhiên. Khác với timing, nó không có duration cố định mà dùng các tham số vật lý như tension, friction và mass. Điều này tạo ra chuyển động tự nhiên và dễ chịu hơn cho người dùng.

### #257. Phương thức nào cho phép biến đổi một giá trị animation thành một giá trị khác thông qua hàm ánh xạ?
**Mức độ:** `Mid-level`

Animated.interpolate cho phép chuyển đổi một dải giá trị đầu vào thành một dải giá trị đầu ra. Ví dụ, biến đổi một tiến trình từ 0 đến 1 thành opacity từ 0 đến 1 và đồng thời một phép xoay từ 0deg đến 360deg. Phương thức này rất cần thiết để tạo animation phức tạp từ một giá trị animation duy nhất.

### #258. Nên dùng prop nào trên một component để liên kết một Animated.Value với style của nó?
**Mức độ:** `Mid-level`

Để animation một component, bạn cần dùng các component wrapper của Animated như Animated.View, Animated.Text hoặc Animated.Image, sau đó truyền các giá trị animation trực tiếp vào style. Các component đặc biệt này biết cách diễn giải Animated.Value và cập nhật chúng hiệu quả mà không cần React re-render.

### #259. Ưu điểm chính của react-native-reanimated so với Animated API gốc là gì?
**Mức độ:** `Mid-level`

Reanimated chạy animation hoàn toàn trên UI thread gốc, không đi qua bridge JavaScript. Điều này cho phép animation 60 FPS ngay cả khi JS thread đang bận. Animated API gốc cũng có thể dùng useNativeDriver, nhưng Reanimated cung cấp sự linh hoạt và tính năng nâng cao hơn.

### #260. Hook nào của Reanimated tạo một giá trị được chia sẻ giữa JS và UI thread?
**Mức độ:** `Mid-level`

useSharedValue tạo một giá trị có thể đọc và sửa đổi đồng bộ trên UI thread. Khác với useState, việc sửa đổi giá trị này không kích hoạt React re-render. Đây là nền tảng của mọi animation Reanimated, cho phép giao tiếp hiệu quả giữa các thread.

### #261. Hook nào của Reanimated cho phép tạo ra một animated style từ các shared value?
**Mức độ:** `Mid-level`

useAnimatedStyle trả về một đối tượng style sẽ tự động cập nhật khi các shared value thay đổi. Callback truyền vào hook này chạy trên UI thread thông qua một worklet, đảm bảo hiệu năng tối ưu. Style trả về phải được truyền vào prop style của một component Animated.

### #262. Hàm nào của Reanimated tạo animation cho một shared value với timing tùy chỉnh?
**Mức độ:** `Mid-level`

withTiming tạo animation cho một shared value đến giá trị mục tiêu với duration và easing có thể cấu hình. Nó trả về ngay lập tức và animation chạy trên UI thread. Có thể chỉ định một callback sẽ được gọi khi animation kết thúc, hữu ích để nối các animation.

### #263. Thư viện nào xử lý cử chỉ chạm một cách hiệu năng cao với Reanimated?
**Mức độ:** `Mid-level`

react-native-gesture-handler cung cấp các trình xử lý cử chỉ gốc tích hợp liền mạch với Reanimated. Nó thay thế hệ thống cử chỉ JavaScript của React Native bằng các triển khai gốc hiệu năng cao hơn. Cử chỉ được xử lý trên UI thread, cho phép tương tác 60 FPS.

### #264. Component nào của Gesture Handler phát hiện chuyển động kéo (pan)?
**Mức độ:** `Mid-level`

PanGestureHandler phát hiện chuyển động kéo và cung cấp thông tin như vị trí, vận tốc và trạng thái cử chỉ. Nó thường được kết hợp với useAnimatedGestureHandler của Reanimated để tạo các tương tác mượt mà như kéo-thả hoặc thẻ vuốt được.

### #265. Chỉ thị nào đánh dấu một hàm là worklet trong Reanimated?
**Mức độ:** `Mid-level`

Chỉ thị 'worklet' đặt ở dòng đầu tiên của một hàm sẽ báo cho plugin Babel của Reanimated biến đổi nó để có thể chạy trên UI thread. Nếu không có chỉ thị này, mã vẫn ở trên JS thread và không thể truy cập trực tiếp các shared value một cách đồng bộ.

### #266. Tùy chọn nào trong Animated API gốc chạy animation trên native thread?
**Mức độ:** `Mid-level`

useNativeDriver: true trong cấu hình animation cho biết nó nên chạy hoàn toàn trên native thread. Điều này cải thiện đáng kể hiệu năng vì animation không còn đi qua bridge JavaScript. Lưu ý: chỉ một số thuộc tính như transform và opacity được hỗ trợ.

### #267. Hook nào của Reanimated tính toán một giá trị được dẫn xuất từ các shared value khác?
**Mức độ:** `Mid-level`

useDerivedValue tạo một shared value mới được tự động tính toán lại khi các phụ thuộc của nó thay đổi. Việc tính toán chạy trên UI thread thông qua một worklet. Cách tiếp cận này tương tự useMemo nhưng dành cho animation, cho phép các biến đổi phức tạp mà không ảnh hưởng đến hiệu năng.

### #268. Làm thế nào để tạo layout animation tự động khi một component xuất hiện hoặc biến mất với Reanimated?
**Mức độ:** `Mid-level`

Các prop entering và exiting của Reanimated cho phép định nghĩa animation tự động khi component được mount và unmount. Có sẵn các animation định nghĩa trước như FadeIn, SlideInLeft hoặc ZoomIn, và có thể tạo animation tùy chỉnh. Component phải là một Animated.View.

### #269. Hàm nào của Reanimated tạo một animation với hiệu ứng nảy dựa trên vật lý?
**Mức độ:** `Mid-level`

withSpring tạo một animation dựa trên vật lý lò xo, tạo ra hiệu ứng nảy tự nhiên. Nó nhận các tham số như damping (giảm chấn), stiffness (độ cứng) và mass để tùy chỉnh hành vi. Khác với withTiming, duration không cố định mà được xác định bởi vật lý.

### #270. Làm thế nào để tạo animation cho các thay đổi layout của phần tử con trong React Native?
**Mức độ:** `Mid-level`

LayoutAnimation của React Native tự động tạo animation cho các thay đổi layout trong chu kỳ render tiếp theo. Gọi LayoutAnimation.configureNext() trước setState sẽ tạo animation cho chuyển tiếp vị trí và kích thước của phần tử. Với Reanimated, prop layout trên Animated.View kích hoạt layout animation tự động.

### #271. Sự khác biệt chính giữa animation trên JS thread và UI thread là gì?
**Mức độ:** `Mid-level`

Animation trên UI thread chạy độc lập với JavaScript, đảm bảo 60 FPS ngay cả khi JS thread bận với các phép tính nặng hoặc render React. Animation JS bị chặn khi thread quá tải, gây ra giật lag. Reanimated và useNativeDriver dùng UI thread.

### #272. Làm thế nào để tạo một component tùy chỉnh có thể animation với Animated API của React Native?
**Mức độ:** `Mid-level`

Animated.createAnimatedComponent() nhận một component React và trả về một phiên bản có thể nhận Animated.Value trong style của nó. Đây là cách Animated.View, Animated.Text và Animated.Image được tạo ra. Hàm này hữu ích để animation các component bên thứ ba hoặc tùy chỉnh.

### #273. Hàm nào của Reanimated cho phép thực thi mã JavaScript từ một worklet trên UI thread?
**Mức độ:** `Mid-level`

runOnJS cho phép gọi một hàm JavaScript thông thường từ một worklet đang chạy trên UI thread. Điều này rất cần thiết để kích hoạt các hành động như điều hướng, gọi API hoặc cập nhật state React từ các callback animation. Việc thực thi là bất đồng bộ vì nó vượt qua bridge.
