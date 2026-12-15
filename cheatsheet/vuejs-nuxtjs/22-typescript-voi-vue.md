# 22. TypeScript với Vue

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#428** (`Senior`) — Vai trò chính của defineComponent trong Vue 3 với TypeScript là gì?
- **#429** (`Senior`) — Tại sao nên dùng PropType khi khai báo props phức tạp với runtime declaration?
- **#430** (`Senior`) — Sự khác biệt giữa script setup và script setup với lang='ts' đối với type inference là gì?
- **#431** (`Senior`) — Làm thế nào để gán kiểu đúng cho một ref có thể null ban đầu trong TypeScript?
- **#432** (`Senior`) — Ưu điểm chính của các generic component với script setup generic trong Vue 3.3+ là gì?
- **#433** (`Senior`) — Làm thế nào để định kiểu đúng cho các sự kiện emit bằng TypeScript trong script setup?
- **#434** (`Senior`) — Tại sao nên dùng ComponentExposed thay vì InstanceType để định kiểu cho một template ref trỏ tới một generic component?
- **#435** (`Senior`) — Đâu là cách làm tốt nhất để định kiểu cho một hàm computed trả về một object phức tạp?
- **#436** (`Senior`) — Làm thế nào để định kiểu cho một composable tùy chỉnh trả về nhiều giá trị reactive?
- **#437** (`Senior`) — Việc bật strict mode của TypeScript trong tsconfig.json cho một dự án Vue có tác động gì?
- **#438** (`Senior`) — Làm thế nào để xử lý đúng props với withDefaults và TypeScript trong script setup?
- **#439** (`Senior`) — Làm thế nào để định kiểu đúng cho một Pinia store với TypeScript để đảm bảo tự động hoàn thành các actions và getters?
- **#440** (`Senior`) — Sự khác biệt giữa reactive User và ref User khi gán kiểu cho một object trong TypeScript là gì?
- **#441** (`Senior`) — Làm thế nào để gán kiểu cho các tham số route với TypeScript và Vue Router nhằm đảm bảo an toàn kiểu?
- **#442** (`Senior`) — Làm thế nào để gán kiểu đúng cách cho một Vue plugin với TypeScript nhằm đảm bảo tự động hoàn thành cho các thuộc tính được inject?
- **#443** (`Senior`) — Cách tiếp cận tốt nhất để gán kiểu cho các slot với TypeScript trong script setup là gì?
- **#444** (`Senior`) — Làm thế nào để sử dụng toRef và toRefs đúng cách với TypeScript để giữ nguyên type inference?
- **#445** (`Senior`) — Làm thế nào để định kiểu chính xác cho provide và inject với TypeScript nhằm đảm bảo an toàn kiểu?
- **#446** (`Senior`) — Cách tiếp cận tốt nhất để định kiểu cho các phương thức được expose bằng defineExpose trong script setup là gì?
- **#447** (`Senior`) — Làm thế nào để giải quyết lỗi kiểu khi sử dụng watchEffect với TypeScript?
- **#448** (`Senior`) — Làm thế nào để xử lý suy luận kiểu cho các directive tùy chỉnh với TypeScript?
- **#449** (`Senior`) — Cách tiếp cận được khuyến nghị để di chuyển một dự án Vue 3 JavaScript sang TypeScript một cách dần dần là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #428. Vai trò chính của defineComponent trong Vue 3 với TypeScript là gì?
**Mức độ:** `Senior`

defineComponent kích hoạt type inference của TypeScript cho các options của component. Nếu không có hàm này, ngữ cảnh this sẽ bị coi là any trong Options API. Nó đảm bảo props, data, computed và các method được gán kiểu chính xác một cách tự động.

### #429. Tại sao nên dùng PropType khi khai báo props phức tạp với runtime declaration?
**Mức độ:** `Senior`

PropType là một utility type của Vue cho phép ép kiểu cho prop trong quá trình khai báo runtime. Object as PropType Book đảm bảo book được gán kiểu chính xác là Book thay vì Object chung chung. Điều này cải thiện tự động hoàn thành và an toàn kiểu mà không cần dùng script setup với generic types.

### #430. Sự khác biệt giữa script setup và script setup với lang='ts' đối với type inference là gì?
**Mức độ:** `Senior`

script setup với lang='ts' kích hoạt TypeScript và cho phép type inference tự động mà không cần defineComponent. Props được định nghĩa bằng defineProps sẽ tự động được gán kiểu, refs có inference đầy đủ, và lỗi TypeScript được phát hiện tại thời điểm biên dịch. Nếu không có lang='ts', sẽ không có bất kỳ kiểm tra kiểu nào được thực hiện.

### #431. Làm thế nào để gán kiểu đúng cho một ref có thể null ban đầu trong TypeScript?
**Mức độ:** `Senior`

Dùng ref Foo null null khai báo rõ ràng rằng ref có thể chứa một instance của Foo hoặc null. Điều này đảm bảo an toàn kiểu và buộc phải kiểm tra xem giá trị có phải null hay không trước khi sử dụng với optional chaining hoặc điều kiện. Nếu không gán kiểu này, TypeScript sẽ suy luận thành undefined thay vì Foo null.

### #432. Ưu điểm chính của các generic component với script setup generic trong Vue 3.3+ là gì?
**Mức độ:** `Senior`

Generic component cho phép tạo các component có thể tái sử dụng với kiểu động. script setup generic='T extends string number' chấp nhận props được định kiểu bằng tham số generic T, mang lại sự linh hoạt tối đa trong khi vẫn đảm bảo an toàn kiểu. Điều này tránh việc phải nhân bản component cho các kiểu khác nhau.

### #433. Làm thế nào để định kiểu đúng cho các sự kiện emit bằng TypeScript trong script setup?
**Mức độ:** `Senior`

Sử dụng defineEmits change value string giúp cải thiện autocomplete và an toàn kiểu cho các sự kiện. Tham số đầu tiên là tên sự kiện, tham số thứ hai là kiểu của payload. Khi đó TypeScript sẽ kiểm tra rằng emit change được gọi với một string, ngăn lỗi kiểu tại thời điểm biên dịch.

### #434. Tại sao nên dùng ComponentExposed thay vì InstanceType để định kiểu cho một template ref trỏ tới một generic component?
**Mức độ:** `Senior`

ComponentExposed từ vue-component-type-helpers trích xuất chính xác kiểu được phơi bày bởi defineExpose của một generic component. InstanceType không hoạt động với generic component vì nó không thể suy luận chính xác các kiểu generic. ComponentExposed đảm bảo định kiểu chính xác cho các phương thức được phơi bày như open.

### #435. Đâu là cách làm tốt nhất để định kiểu cho một hàm computed trả về một object phức tạp?
**Mức độ:** `Senior`

Sử dụng computed UserProfile cho phép TypeScript tự động suy luận kiểu trả về là ComputedRef UserProfile. Điều này đảm bảo an toàn kiểu và autocomplete khi truy cập các thuộc tính. Tránh dùng any vì nó vô hiệu hóa việc kiểm tra kiểu và làm giảm lợi ích của TypeScript.

### #436. Làm thế nào để định kiểu cho một composable tùy chỉnh trả về nhiều giá trị reactive?
**Mức độ:** `Senior`

Việc tạo một interface UseCounterReturn định nghĩa tất cả các kiểu trả về đảm bảo tài liệu rõ ràng và tự động hoàn thành chính xác. Trả về các giá trị với kiểu rõ ràng giúp tránh lỗi. TypeScript tự động suy luận kiểu nếu được cấu trúc tốt, nhưng việc định nghĩa interface giúp cải thiện khả năng bảo trì và tính dễ đọc của code.

### #437. Việc bật strict mode của TypeScript trong tsconfig.json cho một dự án Vue có tác động gì?
**Mức độ:** `Senior`

Strict mode bật một số kiểm tra nghiêm ngặt như strictNullChecks, noImplicitAny và strictFunctionTypes. Điều này buộc phải xử lý rõ ràng các trường hợp null và undefined, cải thiện tính an toàn kiểu và phát hiện nhiều lỗi tiềm ẩn hơn tại thời điểm biên dịch. Được khuyến nghị cho các dự án Vue 3 mới với TypeScript để đạt chất lượng code tối đa.

### #438. Làm thế nào để xử lý đúng props với withDefaults và TypeScript trong script setup?
**Mức độ:** `Senior`

withDefaults cho phép định nghĩa các giá trị mặc định cho các props được định kiểu bằng defineProps. Điều này giữ nguyên suy luận kiểu trong khi cung cấp các giá trị mặc định. TypeScript khi đó suy luận rằng message luôn là string thay vì string undefined vì một giá trị mặc định được cung cấp, giúp đơn giản hóa logic của component.

### #439. Làm thế nào để định kiểu đúng cho một Pinia store với TypeScript để đảm bảo tự động hoàn thành các actions và getters?
**Mức độ:** `Senior`

defineStore với setup stores tự động suy luận tất cả các kiểu. Trả về một đối tượng với state, getters và actions được định kiểu đảm bảo tự động hoàn thành đầy đủ. TypeScript tự động phát hiện các kiểu trả về của getters và các tham số của actions. Option stores yêu cầu defineStore với việc định kiểu rõ ràng cho actions và getters.

### #440. Sự khác biệt giữa reactive User và ref User khi gán kiểu cho một object trong TypeScript là gì?
**Mức độ:** `Senior`

reactive User trả về trực tiếp một object User phản ứng (reactive) với quyền truy cập thuộc tính trực tiếp mà không cần .value. ref User trả về Ref User yêu cầu .value để truy cập. reactive mất tính phản ứng khi destructuring, trong khi ref vẫn giữ được. reactive tối ưu cho các object phức tạp không destructuring, còn ref phù hợp cho giá trị nguyên thủy hoặc các object cần destructuring.

### #441. Làm thế nào để gán kiểu cho các tham số route với TypeScript và Vue Router nhằm đảm bảo an toàn kiểu?
**Mức độ:** `Senior`

Mở rộng interface RouteRecordName trong một file khai báo toàn cục cho phép gán kiểu cho tên route. Sử dụng useRoute với việc gán kiểu params rõ ràng đảm bảo an toàn. TypeScript khi đó tự động suy luận rằng route.params.id tồn tại và là string, tránh lỗi khi truy cập các tham số không tồn tại trong quá trình điều hướng.

### #442. Làm thế nào để gán kiểu đúng cách cho một Vue plugin với TypeScript nhằm đảm bảo tự động hoàn thành cho các thuộc tính được inject?
**Mức độ:** `Senior`

Mở rộng ComponentCustomProperties trong một module khai báo cho phép thêm các thuộc tính toàn cục được gán kiểu. Khai báo $api MyApiClient đảm bảo rằng this.$api khả dụng với tính năng tự động hoàn thành trong tất cả các component. Điều này cải thiện khả năng khám phá API và tránh lỗi gán kiểu khi truy cập các thuộc tính được inject bởi plugin.

### #443. Cách tiếp cận tốt nhất để gán kiểu cho các slot với TypeScript trong script setup là gì?
**Mức độ:** `Senior`

Sử dụng defineSlots với một interface slot được gán kiểu cho phép định nghĩa các props được truyền vào mỗi slot. Điều này kích hoạt tính năng tự động hoàn thành và kiểm tra kiểu khi sử dụng v-slot trong các component cha. TypeScript khi đó xác minh rằng các slot nhận đúng props, cải thiện tính an toàn và tài liệu hóa của component.

### #444. Làm thế nào để sử dụng toRef và toRefs đúng cách với TypeScript để giữ nguyên type inference?
**Mức độ:** `Senior`

toRefs chuyển đổi tất cả các thuộc tính của một đối tượng reactive thành các ref riêng lẻ trong khi vẫn giữ nguyên các kiểu ban đầu. Điều này cho phép destructuring mà vẫn bảo toàn tính reactivity. toRef tạo một ref cho một thuộc tính duy nhất. TypeScript tự động suy ra rằng count là Ref number và message là Ref string, đảm bảo an toàn kiểu sau khi destructuring.

### #445. Làm thế nào để định kiểu chính xác cho provide và inject với TypeScript nhằm đảm bảo an toàn kiểu?
**Mức độ:** `Senior`

Sử dụng InjectionKey có kiểu cho phép liên kết provide và inject với một kiểu cụ thể. Tạo const CounterKey InjectionKey number Symbol đảm bảo rằng inject CounterKey trả về number undefined. Điều này tránh được lỗi định kiểu và cải thiện khả năng khám phá các dependency được inject xuyên suốt cây component.

### #446. Cách tiếp cận tốt nhất để định kiểu cho các phương thức được expose bằng defineExpose trong script setup là gì?
**Mức độ:** `Senior`

Tạo một interface định nghĩa tất cả các phương thức và thuộc tính được expose đảm bảo tài liệu rõ ràng. defineExpose focus reset theo interface đảm bảo rằng component cha có thể truy cập các phương thức với autocompletion và kiểm tra kiểu. Điều này cải thiện khả năng bảo trì và tránh lỗi khi truy cập qua refs từ component cha.

### #447. Làm thế nào để giải quyết lỗi kiểu khi sử dụng watchEffect với TypeScript?
**Mức độ:** `Senior`

watchEffect tự động suy luận kiểu của các phụ thuộc phản ứng được sử dụng trong callback. Nếu xảy ra lỗi, hãy kiểm tra rằng các refs được truy cập bằng .value và các thuộc tính tồn tại. TypeScript có thể báo lỗi nếu các giá trị nullable không được kiểm tra. Sử dụng optional chaining hoặc điều kiện để xử lý các trường hợp null undefined.

### #448. Làm thế nào để xử lý suy luận kiểu cho các directive tùy chỉnh với TypeScript?
**Mức độ:** `Senior`

Việc mở rộng DirectiveBindings trong một declaration module cho phép định kiểu cho các giá trị của directive tùy chỉnh. Tạo một interface cho mỗi directive với các giá trị có thể của nó đảm bảo tự động hoàn thành và kiểm tra kiểu khi sử dụng v-directive. Sau đó TypeScript xác minh rằng các giá trị được truyền vào khớp với kiểu mong đợi, cải thiện độ an toàn.

### #449. Cách tiếp cận được khuyến nghị để di chuyển một dự án Vue 3 JavaScript sang TypeScript một cách dần dần là gì?
**Mức độ:** `Senior`

Đổi tên các tệp .js thành .ts một cách dần dần, bật allowJs trong tsconfig.json, và bắt đầu với các leaf component không có phụ thuộc. Thêm các kiểu dần dần, bắt đầu từ props và các interface công khai. Bật strict dần dần sau khi chuyển đổi phần lớn mã. Cách tiếp cận này giảm thiểu gián đoạn và cho phép xác thực từng bước trước khi tiếp tục.
