# 09. Tính reactive của Vue

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#160** (`Mid-level`) — Hệ thống reactive của Vue là gì?
- **#161** (`Mid-level`) — Sự khác biệt chính giữa ref() và reactive() là gì?
- **#162** (`Mid-level`) — Làm thế nào để truy cập giá trị của một ref trong template so với trong script?
- **#163** (`Mid-level`) — Điều gì xảy ra nếu bạn destructure một object reactive()?
- **#164** (`Mid-level`) — toRefs() trong Vue dùng để làm gì?
- **#165** (`Mid-level`) — Sự khác biệt giữa toRef() và toRefs() là gì?
- **#166** (`Mid-level`) — Khi nào nên dùng toRef() để tạo một ref liên kết với một property?
- **#167** (`Mid-level`) — Mục đích của unref() trong Vue là gì?
- **#168** (`Mid-level`) — readonly() làm gì trong Vue?
- **#169** (`Mid-level`) — reactive() tự động unwrap các ref lồng nhau như thế nào?
- **#170** (`Mid-level`) — shallowReactive() là gì và khi nào nên dùng nó?
- **#171** (`Mid-level`) — Sự khác biệt giữa shallowRef() và ref() là gì?
- **#172** (`Mid-level`) — Làm thế nào để kiểm tra một object có reactive hay không bằng isReactive()?
- **#173** (`Mid-level`) — Mục đích của isReadonly() trong Vue là gì?
- **#174** (`Mid-level`) — Tại sao nên dùng toRef() với cú pháp getter toRef(() => props.foo) trong Vue 3.3+?
- **#175** (`Mid-level`) — Điều gì xảy ra nếu bạn gán một ref mới cho một thuộc tính của một object reactive()?
- **#176** (`Mid-level`) — Khi nào nên ưu tiên reactive() hơn ref() cho một object?
- **#177** (`Mid-level`) — Làm thế nào để tránh mất tính reactive khi trả về state từ một composable?
- **#178** (`Mid-level`) — Sự khác biệt giữa shallowReadonly() và readonly() là gì?
- **#179** (`Mid-level`) — Làm thế nào để đảm bảo một hàm chấp nhận cả ref và giá trị primitive làm tham số?

---

## Câu hỏi & Câu trả lời nhanh

### #160. Hệ thống reactive của Vue là gì?
**Mức độ:** `Mid-level`

Hệ thống reactive của Vue tự động phát hiện các thay đổi trong dữ liệu và cập nhật DOM tương ứng. Nó dựa trên các Proxy của JavaScript để chặn việc truy cập và sửa đổi thuộc tính. Hệ thống này đảm bảo giao diện người dùng luôn được đồng bộ với trạng thái ứng dụng mà không cần can thiệp thủ công.

### #161. Sự khác biệt chính giữa ref() và reactive() là gì?
**Mức độ:** `Mid-level`

ref() tạo một tham chiếu reactive cho một giá trị primitive hoặc object, được truy cập qua .value, trong khi reactive() tạo một proxy reactive của một object mà không cần .value để truy cập các thuộc tính. ref() có tính phổ quát (primitive + object) và lý tưởng cho các giá trị đơn giản, còn reactive() được tối ưu cho object nhưng không hoạt động với primitive. Trong thực tế, ref() thường được ưa chuộng hơn vì nó hoạt động với mọi kiểu dữ liệu.

### #162. Làm thế nào để truy cập giá trị của một ref trong template so với trong script?
**Mức độ:** `Mid-level`

Trong template, Vue tự động unwrap các ref, cho phép truy cập trực tiếp mà không cần .value (ví dụ: {{ count }}). Trong script, bạn phải dùng .value để đọc hoặc sửa giá trị của ref (ví dụ: count.value++). Hành vi tự động này trong template giúp đơn giản hóa việc viết code trong khi vẫn duy trì sự kiểm soát rõ ràng trong logic JavaScript.

### #163. Điều gì xảy ra nếu bạn destructure một object reactive()?
**Mức độ:** `Mid-level`

Destructure một object reactive() dẫn đến mất tính reactive vì các thuộc tính được trích xuất trở thành các giá trị primitive không reactive. Để giữ tính reactive khi destructure, hãy dùng toRefs() để chuyển mỗi thuộc tính thành một ref. Hoặc, truy cập trực tiếp các thuộc tính qua object reactive gốc sẽ giữ được tính reactive.

### #164. toRefs() trong Vue dùng để làm gì?
**Mức độ:** `Mid-level`

toRefs() chuyển tất cả các thuộc tính của một object reactive thành các ref riêng lẻ, cho phép destructure mà vẫn giữ tính reactive. Mỗi ref vẫn được đồng bộ với thuộc tính gốc của object reactive. Hàm này đặc biệt hữu ích khi trả về state từ một composable để có thể destructure mà không mất tính reactive.

### #165. Sự khác biệt giữa toRef() và toRefs() là gì?
**Mức độ:** `Mid-level`

toRef() tạo một ref cho một thuộc tính cụ thể duy nhất của object reactive, trong khi toRefs() chuyển tất cả các thuộc tính của object thành ref. toRef() hữu ích khi bạn chỉ cần trích xuất một số thuộc tính nhất định, còn toRefs() tiện lợi để destructure toàn bộ object. Cả hai đều duy trì liên kết hai chiều với object gốc.

### #166. Khi nào nên dùng toRef() để tạo một ref liên kết với một property?
**Mức độ:** `Mid-level`

toRef() được dùng để tạo một ref hai chiều liên kết với một property của object reactive, trong đó các thay đổi trên ref sẽ cập nhật object gốc và ngược lại. Trường hợp sử dụng này phổ biến khi cần trích xuất một property cụ thể từ object reactive hoặc truyền một prop của component dưới dạng ref vào một composable. Trong Vue 3.3+, cú pháp getter toRef(() => props.foo) được khuyến nghị.

### #167. Mục đích của unref() trong Vue là gì?
**Mức độ:** `Mid-level`

unref() trả về giá trị bên trong của một ref nếu nhận được ref, ngược lại trả về tham số nguyên trạng. Hàm này là cách viết tắt cho val = isRef(val) ? val.value : val. Nó hữu ích trong các composable chấp nhận cả ref lẫn giá trị primitive, đảm bảo kiểu non-ref cho kết quả và đơn giản hóa việc xử lý tham số đa hình.

### #168. readonly() làm gì trong Vue?
**Mức độ:** `Mid-level`

readonly() tạo một proxy chỉ đọc sâu (deep) của một object reactive hoặc ref, ngăn mọi sửa đổi trực tiếp lên các property của nó. Các nỗ lực mutation sẽ kích hoạt một cảnh báo trong môi trường development. Tuy nhiên, nếu object gốc bị thay đổi, các watcher đang theo dõi bản sao readonly vẫn sẽ được kích hoạt, vì readonly vẫn theo dõi nguồn reactive gốc.

### #169. reactive() tự động unwrap các ref lồng nhau như thế nào?
**Mức độ:** `Mid-level`

Khi một ref được gán làm thuộc tính của một object reactive, Vue tự động unwrap ref đó, cho phép truy cập trực tiếp vào giá trị của nó mà không cần .value. Các thay đổi qua obj.count hoặc count.value cập nhật đồng thời cả hai vì chúng cùng tham chiếu đến một giá trị nền tảng. Hành vi này giúp đơn giản hóa việc thao tác với ref trong các cấu trúc dữ liệu phức tạp.

### #170. shallowReactive() là gì và khi nào nên dùng nó?
**Mức độ:** `Mid-level`

shallowReactive() tạo một object reactive trong đó chỉ các thuộc tính ở cấp cao nhất là reactive, khác với reactive() vốn làm cho toàn bộ cây trở nên reactive sâu. Hàm này hữu ích để tối ưu hiệu năng với các object lớn mà chỉ các thuộc tính gốc thay đổi, hoặc để tích hợp các cấu trúc dữ liệu bên ngoài phức tạp. Nó giảm chi phí của hệ thống reactivity cho các object sâu hiếm khi bị thay đổi.

### #171. Sự khác biệt giữa shallowRef() và ref() là gì?
**Mức độ:** `Mid-level`

shallowRef() chỉ làm cho việc gán .value reactive, mà không làm cho các thuộc tính lồng nhau của object trở nên reactive, khác với ref() vốn tạo ra reactivity sâu. Việc sửa đổi một thuộc tính lồng nhau của shallowRef sẽ không kích hoạt cập nhật, chỉ việc thay thế hoàn toàn .value mới kích hoạt. Điều này hữu ích cho các object lớn mà chỉ có tham chiếu thay đổi, giúp tối ưu hiệu năng.

### #172. Làm thế nào để kiểm tra một object có reactive hay không bằng isReactive()?
**Mức độ:** `Mid-level`

isReactive() trả về true nếu object là một proxy được tạo bởi reactive(), shallowReactive(), hoặc nếu nó là một ref chứa một object reactive. Hàm này hữu ích cho việc debug và để điều kiện hóa logic dựa trên bản chất reactive của object. Nó trả về false cho các object JavaScript thuần, các ref primitive và các object readonly.

### #173. Mục đích của isReadonly() trong Vue là gì?
**Mức độ:** `Mid-level`

isReadonly() kiểm tra xem một object có phải là proxy readonly được tạo bởi readonly() hoặc shallowReadonly(), hay là một computed không có setter hay không. Hàm này trả về true nếu các thuộc tính có thể thay đổi từ bên trong nhưng không thể được gán lại trực tiếp thông qua chính object đó. Nó hữu ích để xác thực quyền sửa đổi và để debug.

### #174. Tại sao nên dùng toRef() với cú pháp getter toRef(() => props.foo) trong Vue 3.3+?
**Mức độ:** `Mid-level`

Cú pháp getter toRef(() => props.foo) tạo một ref readonly gọi getter mỗi khi truy cập .value, đảm bảo giá trị luôn được cập nhật ngay cả khi prop thay đổi. Điều này tránh được các vấn đề đồng bộ hóa và được khuyến nghị trong Vue 3.3+ vì nó xử lý tốt hơn các trường hợp prop có thể thay đổi động. Nó đặc biệt hữu ích khi truyền props vào composable.

### #175. Điều gì xảy ra nếu bạn gán một ref mới cho một thuộc tính của một object reactive()?
**Mức độ:** `Mid-level`

Khi gán một ref mới cho một thuộc tính của một object reactive, Vue tự động thay thế giá trị cũ bằng ref mới đã được unwrap. Nếu giá trị cũ cũng là một ref, liên kết với nó sẽ bị phá vỡ. Ref mới sẽ được tự động unwrap và có thể truy cập mà không cần .value thông qua object reactive. Hành vi này cho phép quản lý các thuộc tính reactive một cách linh hoạt.

### #176. Khi nào nên ưu tiên reactive() hơn ref() cho một object?
**Mức độ:** `Mid-level`

reactive() được ưu tiên khi làm việc với một object ổn định mà bạn thường xuyên truy cập trực tiếp các thuộc tính mà không cần .value, và bạn không có ý định thay thế toàn bộ object. Nó cung cấp cú pháp tự nhiên hơn cho các cấu trúc dữ liệu phức tạp. Tuy nhiên, ref() thường được khuyến nghị nhờ tính nhất quán vì nó hoạt động với mọi kiểu và giúp việc gán lại toàn bộ dễ dàng hơn.

### #177. Làm thế nào để tránh mất tính reactive khi trả về state từ một composable?
**Mức độ:** `Mid-level`

Để tránh mất tính reactive khi trả về state từ một composable, hãy dùng toRefs() để chuyển một object reactive thành các ref riêng lẻ trước khi trả về. Điều này cho phép component sử dụng destructure object mà không mất tính reactive. Ngoài ra, việc trả về trực tiếp các ref riêng lẻ thay vì một object reactive cũng đảm bảo tính reactive sau khi destructure.

### #178. Sự khác biệt giữa shallowReadonly() và readonly() là gì?
**Mức độ:** `Mid-level`

readonly() tạo một proxy chỉ đọc sâu trong đó tất cả các thuộc tính lồng nhau cũng đều readonly, trong khi shallowReadonly() chỉ làm cho các thuộc tính cấp cao nhất trở thành readonly, để các thuộc tính lồng nhau vẫn có thể thay đổi. shallowReadonly() hữu ích cho việc tối ưu hiệu năng khi chỉ cần bảo vệ các thuộc tính gốc khỏi việc thay đổi.

### #179. Làm thế nào để đảm bảo một hàm chấp nhận cả ref và giá trị primitive làm tham số?
**Mức độ:** `Mid-level`

Để tạo một hàm chấp nhận cả ref và giá trị primitive, hãy khai báo tham số với kiểu union T | Ref<T> rồi dùng unref() để chuẩn hóa giá trị. unref() trả về giá trị bên trong của ref nếu nhận vào một ref, ngược lại trả về đối số nguyên trạng. Cách tiếp cận này đảm bảo kiểu non-ref cho kết quả và cho phép một API linh hoạt cho các composable.
