# 08. Composition API

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 24 | Senior: 0
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#136** (`Mid-level`) — Composition API trong Vue 3 là gì?
- **#137** (`Mid-level`) — Hàm chính được sử dụng trong Composition API để định nghĩa logic của một component là gì?
- **#138** (`Mid-level`) — Sự khác biệt chính giữa ref() và reactive() là gì?
- **#139** (`Mid-level`) — Làm thế nào để truy cập giá trị của một ref trong hàm setup()?
- **#140** (`Mid-level`) — Làm thế nào để tạo một computed property trong Composition API?
- **#141** (`Mid-level`) — Tương đương của mounted() trong Composition API là gì?
- **#142** (`Mid-level`) — Làm thế nào để theo dõi (watch) các thay đổi của một ref trong Composition API?
- **#143** (`Mid-level`) — Sự khác biệt giữa watch() và watchEffect() là gì?
- **#144** (`Mid-level`) — Composable trong Vue 3 là gì?
- **#145** (`Mid-level`) — Cú pháp <script setup> là gì?
- **#146** (`Mid-level`) — Làm thế nào để định nghĩa props trong một component sử dụng <script setup>?
- **#147** (`Mid-level`) — Làm thế nào để emit một sự kiện trong một component với <script setup>?
- **#148** (`Mid-level`) — Hàm setup() trả về gì trong Options API cổ điển?
- **#149** (`Mid-level`) — Hai tham số của hàm setup() là gì?
- **#150** (`Mid-level`) — Tại sao không nên destructure props trực tiếp trong setup()?
- **#151** (`Mid-level`) — Sự khác biệt giữa toRef() và toRefs() là gì?
- **#152** (`Mid-level`) — Làm thế nào để truy cập instance của component (tương đương với 'this') trong setup()?
- **#153** (`Mid-level`) — Khi nào nên dùng ref() thay vì reactive()?
- **#154** (`Mid-level`) — Làm thế nào để tạo một tham chiếu đến một phần tử DOM trong Composition API?
- **#155** (`Mid-level`) — Lợi thế chính của Composition API so với Options API là gì?
- **#156** (`Mid-level`) — Làm thế nào để theo dõi các thay đổi trong một đối tượng reactive() lồng sâu?
- **#157** (`Mid-level`) — Làm thế nào để dừng một watcher được tạo bằng watch() hoặc watchEffect()?
- **#158** (`Mid-level`) — Có thể sử dụng Composition API và Options API trong cùng một component không?
- **#159** (`Mid-level`) — Hành vi của computed properties trong Composition API là gì khi xảy ra lỗi trong getter?

---

## Câu hỏi & Câu trả lời nhanh

### #136. Composition API trong Vue 3 là gì?
**Mức độ:** `Mid-level`

Composition API là một cách mới để tổ chức logic của component Vue bằng cách dùng các composition function thay cho các options (data, methods, computed). Nó cho phép nhóm logic theo tính năng thay vì theo loại option, giúp tái sử dụng code dễ dàng hơn thông qua composable. Nó cũng hỗ trợ TypeScript tốt hơn và giúp tổ chức các component phức tạp hiệu quả hơn.

### #137. Hàm chính được sử dụng trong Composition API để định nghĩa logic của một component là gì?
**Mức độ:** `Mid-level`

Hàm setup() là điểm khởi đầu của Composition API. Nó được thực thi trước khi component được tạo, thậm chí trước cả created(). Nó nhận props và context làm tham số và phải trả về một object chứa dữ liệu cùng các hàm được phơi bày ra template. Chính trong setup() mà ta sử dụng ref, reactive, computed, watch và các lifecycle hooks của Composition API.

### #138. Sự khác biệt chính giữa ref() và reactive() là gì?
**Mức độ:** `Mid-level`

ref() tạo một tham chiếu reactive cho một giá trị primitive hoặc một object, được truy cập qua .value trong script (nhưng được tự động unwrap trong template). reactive() chỉ tạo một proxy reactive cho object và array, không cần .value nhưng sẽ mất tính reactive nếu bị destructure. ref() linh hoạt hơn cho các giá trị primitive, còn reactive() tự nhiên hơn cho các object phức tạp nhưng cần toRef/toRefs khi destructure.

### #139. Làm thế nào để truy cập giá trị của một ref trong hàm setup()?
**Mức độ:** `Mid-level`

Trong hàm setup() và trong script, bạn phải dùng .value để truy cập hoặc thay đổi giá trị của một ref (ví dụ count.value++). Tuy nhiên, trong template Vue, các ref được tự động unwrap và có thể được truy cập trực tiếp mà không cần .value. Sự phân biệt này rất quan trọng để tránh các lỗi phổ biến khi sử dụng Composition API.

### #140. Làm thế nào để tạo một computed property trong Composition API?
**Mức độ:** `Mid-level`

Cần sử dụng hàm computed() được import từ Vue, hàm này nhận một hàm getter làm tham số và trả về một ref chỉ đọc. Ví dụ: const fullName = computed(() => firstName.value + ' ' + lastName.value). computed tự động tính toán lại khi các dependency của nó thay đổi. Đối với computed có setter, hãy truyền vào một object với get và set.

### #141. Tương đương của mounted() trong Composition API là gì?
**Mức độ:** `Mid-level`

Trong Composition API, cần sử dụng onMounted(() => {...}) được import từ vue. Các lifecycle hook của Composition API có tiền tố 'on' (onBeforeMount, onMounted, onBeforeUpdate, onUpdated, onBeforeUnmount, onUnmounted). Chúng được sử dụng bên trong setup() và có thể được gọi nhiều lần để đăng ký nhiều callback. Không có tương đương chính xác cho beforeCreate và created vì setup() chạy giữa hai hook này.

### #142. Làm thế nào để theo dõi (watch) các thay đổi của một ref trong Composition API?
**Mức độ:** `Mid-level`

Cần sử dụng watch() được import từ vue. Đối với một ref, cú pháp là: watch(source, (newValue, oldValue) => {...}). Đối với nhiều nguồn: watch([ref1, ref2], ([new1, new2], [old1, old2]) => {...}). Còn có watchEffect() chạy ngay lập tức và tự động theo dõi các dependency reactive được sử dụng. watch() rõ ràng hơn, watchEffect() ngắn gọn hơn cho các trường hợp đơn giản.

### #143. Sự khác biệt giữa watch() và watchEffect() là gì?
**Mức độ:** `Mid-level`

watch() yêu cầu chỉ định rõ ràng các nguồn cần theo dõi và chỉ chạy khi chúng thay đổi. watchEffect() chạy ngay hàm của nó và tự động theo dõi tất cả các dependency reactive được sử dụng bên trong, sau đó chạy lại khi một trong số đó thay đổi. watch() cung cấp quyền truy cập vào giá trị cũ và mới, watchEffect() thì không. watch() phù hợp hơn cho các trường hợp cụ thể, watchEffect() cho các side effect đơn giản.

### #144. Composable trong Vue 3 là gì?
**Mức độ:** `Mid-level`

Composable là một hàm đóng gói logic reactive có thể tái sử dụng bằng cách sử dụng Composition API. Theo quy ước, tên bắt đầu bằng 'use' (như useMouse, useFetch). Chúng cho phép trích xuất và chia sẻ logic giữa các component, thường trả về refs/reactive và có thể sử dụng lifecycle hooks. Đây là phiên bản hiện đại tương đương với mixins nhưng không có nhược điểm của chúng (xung đột tên, nguồn giá trị mơ hồ).

### #145. Cú pháp <script setup> là gì?
**Mức độ:** `Mid-level`

Cú pháp script setup là cú pháp đường (syntactic sugar) cho Composition API giúp mã ngắn gọn hơn. Các import, biến và hàm được khai báo trong script setup tự động được hiển thị cho template mà không cần return. Props và emit được định nghĩa bằng defineProps() và defineEmits(). Mã được thực thi như thể nó nằm trong setup(). Đây là cú pháp được khuyến nghị cho các dự án Vue 3 mới với Composition API.

### #146. Làm thế nào để định nghĩa props trong một component sử dụng <script setup>?
**Mức độ:** `Mid-level`

Cần sử dụng macro của trình biên dịch defineProps() vốn không yêu cầu import. Ví dụ: const props = defineProps({ message: String, count: Number }). Cũng có thể dùng TypeScript: defineProps<{ message: string, count?: number }>(). Props tự động có sẵn trong template và trong script thông qua hằng số được trả về. defineProps() là một macro được biên dịch và không tồn tại tại runtime.

### #147. Làm thế nào để emit một sự kiện trong một component với <script setup>?
**Mức độ:** `Mid-level`

Cần sử dụng defineEmits() để khai báo các sự kiện, sau đó gọi hàm được trả về để emit. Ví dụ: const emit = defineEmits(['update', 'delete']), rồi emit('update', payload). Với TypeScript, bạn có thể định kiểu: defineEmits<{ update: [id: number], delete: [] }>(). Cách tiếp cận này mang lại khả năng kiểm tra và tự động hoàn thành tốt hơn Options API trong khi vẫn ngắn gọn.

### #148. Hàm setup() trả về gì trong Options API cổ điển?
**Mức độ:** `Mid-level`

Hàm setup() phải trả về một đối tượng chứa tất cả các thuộc tính reactive, computed, phương thức và các giá trị khác mà ta muốn hiển thị cho template. Các thuộc tính này trở nên có thể truy cập trong template và trong các tùy chọn khác của component (như mounted, methods). Nếu setup() không trả về gì, không có giá trị nào được hiển thị cho template. Với script setup, return này là ngầm định và tự động.

### #149. Hai tham số của hàm setup() là gì?
**Mức độ:** `Mid-level`

Hàm setup nhận hai tham số: props (các thuộc tính được truyền vào component) và context (một đối tượng chứa attrs, slots và emit). Props có tính reactive và không nên được destructure trực tiếp (dùng toRefs cho việc đó). Context không reactive nhưng các thuộc tính của nó (attrs, slots) thì có. emit cho phép emit sự kiện từ setup. Lưu ý: với script setup, các tham số này không cần thiết (dùng defineProps và defineEmits thay thế).

### #150. Tại sao không nên destructure props trực tiếp trong setup()?
**Mức độ:** `Mid-level`

Destructure props (const { title } = props) làm mất tính reactivity vì nó tạo ra các biến cục bộ không reactive. Để destructure mà vẫn giữ được reactivity, hãy dùng toRefs(props) để chuyển từng thuộc tính thành ref: const { title } = toRefs(props). Với một prop duy nhất, toRef(props, 'title') hiệu quả hơn về hiệu năng. Đây là điểm khác biệt quan trọng so với JavaScript truyền thống và là nguồn lỗi thường gặp đối với người mới bắt đầu.

### #151. Sự khác biệt giữa toRef() và toRefs() là gì?
**Mức độ:** `Mid-level`

toRef(props, 'key') tạo một ref cho một thuộc tính duy nhất của một đối tượng reactive, hữu ích để trích xuất một prop cụ thể. toRefs(props) chuyển đổi tất cả các thuộc tính của một đối tượng reactive thành refs, tiện lợi để destructure toàn bộ đối tượng. toRef hiệu quả hơn về hiệu năng nếu bạn chỉ cần một thuộc tính. Cả hai đều duy trì reactivity với đối tượng nguồn. Ví dụ: const title = toRef(props, 'title') so với const { title, author } = toRefs(props).

### #152. Làm thế nào để truy cập instance của component (tương đương với 'this') trong setup()?
**Mức độ:** `Mid-level`

Trong setup() không có quyền truy cập 'this' vì nó chạy trước khi instance được tạo. Để truy cập instance, hãy dùng getCurrentInstance() trả về instance nội bộ. Tuy nhiên, đây là một API nội bộ và không được khuyến nghị trừ những trường hợp đặc biệt. Triết lý của Composition API là tránh 'this' và truyền mọi thứ một cách rõ ràng qua props, refs và context. Đối với template ref, hãy dùng ref() và trả về ref đó.

### #153. Khi nào nên dùng ref() thay vì reactive()?
**Mức độ:** `Mid-level`

ref() được khuyến nghị cho các giá trị nguyên thủy (string, number, boolean), các giá trị có thể thay đổi kiểu, hoặc khi muốn gán lại hoàn toàn (count.value = newValue). reactive() phù hợp hơn cho các đối tượng phức tạp sẽ không bị gán lại toàn bộ. ref() cần .value nhưng hoạt động ở mọi nơi (có thể chứa bất cứ thứ gì). reactive() tự nhiên hơn với các đối tượng nhưng không thể gán lại và mất reactivity nếu bị destructure.

### #154. Làm thế nào để tạo một tham chiếu đến một phần tử DOM trong Composition API?
**Mức độ:** `Mid-level`

Tạo một ref bằng ref(null), trả về nó từ setup(), rồi gán nó cho một phần tử qua thuộc tính ref trong template: ref='inputRef'. Ref sẽ được điền giá trị sau khi component được mount (có thể truy cập trong onMounted). Ví dụ: const inputRef = ref(null), sau đó <input ref='inputRef'> trong template. Khi đó bạn có thể truy cập phần tử qua inputRef.value, nơi chứa phần tử DOM gốc.

### #155. Lợi thế chính của Composition API so với Options API là gì?
**Mức độ:** `Mid-level`

Lợi thế chính là tổ chức logic theo tính năng thay vì theo loại option. Trong Options API, logic của một tính năng bị phân tán giữa data, methods, computed, watch. Với Composition API, toàn bộ logic của một tính năng có thể được nhóm lại với nhau và dễ dàng trích xuất thành các composable có thể tái sử dụng. Điều này cải thiện khả năng đọc của các component phức tạp, tạo điều kiện tái sử dụng mã và mang lại hỗ trợ TypeScript tốt hơn.

### #156. Làm thế nào để theo dõi các thay đổi trong một đối tượng reactive() lồng sâu?
**Mức độ:** `Mid-level`

Theo mặc định, watch() trên một đối tượng reactive chỉ theo dõi các thay đổi của thuộc tính cấp một. Để theo dõi sâu, hãy dùng tùy chọn deep: true trong watch: watch(state, callback, { deep: true }). watchEffect() tự động theo dõi các phụ thuộc nhưng chỉ những phụ thuộc được truy cập trong hàm. Đối với reactive(), watch kích hoạt trên bất kỳ thay đổi nội bộ nào mà không cần deep, nhưng để theo dõi các thuộc tính cụ thể, hãy dùng getter: watch(() => state.nested.value, callback).

### #157. Làm thế nào để dừng một watcher được tạo bằng watch() hoặc watchEffect()?
**Mức độ:** `Mid-level`

watch() và watchEffect() trả về một hàm stop có thể được gọi để dừng theo dõi: const stop = watch(source, callback); stop(). Các watcher được tạo trong setup() sẽ tự động dừng khi component bị unmount. Nếu một watcher được tạo bất đồng bộ (setTimeout, sau await), nó sẽ không tự động dừng và phải được quản lý thủ công. Điều này quan trọng để tránh rò rỉ bộ nhớ trong các composable có thể tái sử dụng.

### #158. Có thể sử dụng Composition API và Options API trong cùng một component không?
**Mức độ:** `Mid-level`

Có, điều này khả thi và đôi khi hữu ích trong quá trình di chuyển dần dần. Bạn có thể dùng setup() cùng với data(), methods(), computed(), v.v. Các giá trị trả về từ setup() có thể truy cập trong các option khác qua 'this'. Tuy nhiên, điều ngược lại không đúng: trong setup() không có quyền truy cập vào 'this' hay các thuộc tính Options API. Đây là cách tiếp cận chuyển tiếp; nên chọn một phong cách nhất quán cho các component mới.

### #159. Hành vi của computed properties trong Composition API là gì khi xảy ra lỗi trong getter?
**Mức độ:** `Mid-level`

Nếu xảy ra lỗi trong getter của một computed, lỗi sẽ được lan truyền và computed trả về giá trị hợp lệ cuối cùng đã tính. Computed không tính lại cho đến khi các phụ thuộc của nó thay đổi, kể cả sau khi xảy ra lỗi. Để xử lý lỗi, hãy dùng try-catch trong getter hoặc trong mã truy cập computed. Computed mặc định là lazy: chúng chỉ thực thi khi truy cập .value hoặc trong template/watchEffect.
