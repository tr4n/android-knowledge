# 07. Vuex (Legacy)

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 15
- **Phân bố mức độ:** Junior: 0 | Mid-level: 15 | Senior: 0
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#121** (`Mid-level`) — Store Vuex là gì?
- **#122** (`Mid-level`) — Sự khác biệt chính giữa mutations và actions trong Vuex là gì?
- **#123** (`Mid-level`) — Getters được dùng để làm gì trong một store Vuex?
- **#124** (`Mid-level`) — Làm thế nào để truy cập state Vuex từ một component Vue?
- **#125** (`Mid-level`) — Tại sao dùng actions thay vì mutations cho các lời gọi API trong Vuex?
- **#126** (`Mid-level`) — Module Vuex là gì và tại sao nên dùng nó?
- **#127** (`Mid-level`) — Namespacing được dùng để làm gì trong các module Vuex?
- **#128** (`Mid-level`) — Làm thế nào để sử dụng helper mapActions trong một component Vue?
- **#129** (`Mid-level`) — Cú pháp đúng để commit một mutation từ một action Vuex là gì?
- **#130** (`Mid-level`) — Sự khác biệt giữa rootState và state trong một module Vuex namespaced là gì?
- **#131** (`Mid-level`) — Tại sao Vuex được coi là legacy trong hệ sinh thái Vue 3?
- **#132** (`Mid-level`) — Sự khác biệt chính về kiến trúc giữa Vuex và Pinia là gì?
- **#133** (`Mid-level`) — Làm thế nào để di chuyển một mutation Vuex sang một action Pinia?
- **#134** (`Mid-level`) — Những ưu điểm của Pinia so với Vuex đối với các dự án TypeScript là gì?
- **#135** (`Mid-level`) — Trong trường hợp nào việc tiếp tục sử dụng Vuex thay vì di chuyển sang Pinia có thể được biện minh?

---

## Câu hỏi & Câu trả lời nhanh

### #121. Store Vuex là gì?
**Mức độ:** `Mid-level`

Store Vuex là một container tập trung quản lý state toàn cục của ứng dụng Vue. Nó cho phép chia sẻ dữ liệu giữa nhiều component mà không cần truyền props thủ công qua cây component. Store đảm bảo rằng state chỉ có thể được thay đổi một cách có thể dự đoán thông qua mutations, giúp việc gỡ lỗi và bảo trì các ứng dụng phức tạp dễ dàng hơn.

### #122. Sự khác biệt chính giữa mutations và actions trong Vuex là gì?
**Mức độ:** `Mid-level`

Mutations là đồng bộ và chịu trách nhiệm trực tiếp cho việc thay đổi state, trong khi actions là bất đồng bộ và có thể chứa logic nghiệp vụ phức tạp trước khi commit mutations. Actions lý tưởng cho các lời gọi API, timer hoặc bất kỳ thao tác bất đồng bộ nào, vì chúng có thể chờ kết quả trước khi thay đổi state qua mutations. Sự tách biệt này đảm bảo các thay đổi state vẫn có thể theo dõi được trong Vue DevTools.

### #123. Getters được dùng để làm gì trong một store Vuex?
**Mức độ:** `Mid-level`

Getters trong Vuex hoạt động giống như computed properties cho store. Chúng cho phép tính toán các giá trị dẫn xuất từ state mà không cần lặp lại logic trên nhiều component. Getters được lưu cache và chỉ tính toán lại khi các phụ thuộc của chúng thay đổi, mang lại hiệu năng tốt. Chúng hoàn hảo để lọc, sắp xếp hoặc biến đổi dữ liệu state trước khi hiển thị cho các component.

### #124. Làm thế nào để truy cập state Vuex từ một component Vue?
**Mức độ:** `Mid-level`

Để truy cập state Vuex từ một component, sử dụng this.$store.state.propertyName trong Options API, hoặc helper mapState để đơn giản hóa mã. Với Composition API, sử dụng useStore từ vuex để truy cập store. Nên sử dụng computed properties để tự động phản ứng với các thay đổi của state. Các helper như mapState tránh lặp lại mã và làm cho component dễ đọc hơn.

### #125. Tại sao dùng actions thay vì mutations cho các lời gọi API trong Vuex?
**Mức độ:** `Mid-level`

Nên dùng actions cho các lời gọi API vì chúng hỗ trợ các thao tác bất đồng bộ, không giống mutations vốn phải giữ tính đồng bộ. Actions cho phép chờ phản hồi API, xử lý lỗi, rồi commit một mutation với dữ liệu nhận được. Sự tách biệt này đảm bảo mọi thay đổi state đều đi qua các mutations đồng bộ có thể theo dõi trong Vue DevTools, giúp việc gỡ lỗi và hiểu luồng dữ liệu dễ dàng hơn.

### #126. Module Vuex là gì và tại sao nên dùng nó?
**Mức độ:** `Mid-level`

Một module Vuex cho phép chia một store phức tạp thành các sub-store độc lập, mỗi cái có state, mutations, actions và getters riêng. Cách tiếp cận này cải thiện việc tổ chức mã trong các ứng dụng lớn bằng cách nhóm logic nghiệp vụ theo miền chức năng. Các module có thể được namespaced để tránh xung đột tên và dễ bảo trì. Chúng làm cho mã có tính module hơn, dễ kiểm thử hơn và cho phép lazy loading một số phần của store.

### #127. Namespacing được dùng để làm gì trong các module Vuex?
**Mức độ:** `Mid-level`

Namespacing trong các module Vuex cho phép cô lập các actions, mutations và getters của một module bằng cách tự động thêm tiền tố tên module. Điều này tránh xung đột tên giữa các module và làm cho mã rõ ràng hơn bằng cách chỉ rõ mỗi thao tác thuộc về module nào. Không có namespacing, tất cả các actions và mutations được đăng ký trong không gian toàn cục, có thể gây ra xung đột. Với namespaced: true, các phần tử được truy cập qua moduleName/actionName.

### #128. Làm thế nào để sử dụng helper mapActions trong một component Vue?
**Mức độ:** `Mid-level`

Helper mapActions đơn giản hóa việc gọi các actions Vuex trong component bằng cách ánh xạ chúng trực tiếp vào methods của component. Import mapActions từ vuex, sau đó sử dụng nó với spread operator trong đối tượng methods để tạo các method tự động dispatch các action tương ứng. Có thể ánh xạ actions từ root store hoặc từ các module namespaced bằng cách truyền tên module làm đối số đầu tiên. Điều này tránh phải viết this.$store.dispatch thủ công.

### #129. Cú pháp đúng để commit một mutation từ một action Vuex là gì?
**Mức độ:** `Mid-level`

Để commit một mutation từ một action, sử dụng context.commit('mutationName', payload) trong đó context là tham số đầu tiên của action. Cũng có thể destructure context để chỉ trích xuất commit: async ({ commit }, payload) =>. Payload là tùy chọn và cho phép truyền dữ liệu cho mutation. Cũng có thể commit các mutations từ các module khác bằng cách dùng ký pháp moduleName/mutationName với tùy chọn root: true cho các module namespaced.

### #130. Sự khác biệt giữa rootState và state trong một module Vuex namespaced là gì?
**Mức độ:** `Mid-level`

Trong một module namespaced, state đề cập đến state cục bộ của module, trong khi rootState cung cấp quyền truy cập vào state toàn cục của store, bao gồm tất cả các module khác. Getters và actions nhận rootState làm tham số bổ sung, cho phép truy cập dữ liệu từ các module khác khi cần. Điều này cho phép các module vẫn được cô lập trong khi vẫn có thể đọc dữ liệu chung. State cục bộ được truy cập bằng state.property và state toàn cục bằng rootState.moduleX.property.

### #131. Tại sao Vuex được coi là legacy trong hệ sinh thái Vue 3?
**Mức độ:** `Mid-level`

Vuex được coi là legacy vì Pinia đã trở thành trình quản lý trạng thái chính thức được khuyến nghị cho Vue 3. Pinia cung cấp một API đơn giản hơn và thân thiện với TypeScript hơn, loại bỏ mutations để đơn giản hóa mã, và tích hợp tốt hơn với Composition API. Vuex 4 vẫn tương thích với Vue 3 nhưng sẽ không còn phát triển đáng kể nữa. Việc di chuyển sang Pinia được khuyến khích cho các dự án mới, mặc dù Vuex vẫn hoạt động và được duy trì cho các ứng dụng hiện có.

### #132. Sự khác biệt chính về kiến trúc giữa Vuex và Pinia là gì?
**Mức độ:** `Mid-level`

Sự khác biệt chính là Pinia loại bỏ mutations và cho phép thay đổi state trực tiếp trong các actions hoặc thông qua $patch. Vuex áp đặt sự tách biệt nghiêm ngặt giữa mutations đồng bộ và actions bất đồng bộ, làm tăng tính dài dòng. Pinia áp dụng cách tiếp cận đơn giản hơn, trong đó actions có thể đồng bộ hoặc bất đồng bộ và trực tiếp thay đổi state. Hơn nữa, Pinia không cần các module namespaced vì mỗi store đều độc lập theo mặc định.

### #133. Làm thế nào để di chuyển một mutation Vuex sang một action Pinia?
**Mức độ:** `Mid-level`

Để di chuyển một mutation Vuex sang Pinia, biến đổi mutation thành một action trong store Pinia và thay thế việc thay đổi state bằng cách gán trực tiếp với this.property = value. Trong Pinia, các actions có thể thay đổi state trực tiếp mà không cần thông qua mutations. Thay thế các lời gọi commit('mutationName') bằng lời gọi action trực tiếp trong component. Nếu cần thay đổi nhiều thuộc tính, hãy dùng this.$patch để tối ưu hóa hiệu năng bằng cách nhóm các thay đổi.

### #134. Những ưu điểm của Pinia so với Vuex đối với các dự án TypeScript là gì?
**Mức độ:** `Mid-level`

Pinia cung cấp suy luận kiểu tự động mà không cần cấu hình thủ công, không giống Vuex vốn yêu cầu khai báo kiểu phức tạp. Các store Pinia được hưởng lợi từ việc định kiểu đầy đủ cho state, getters và actions mà không cần viết các interface tường minh. Tự động hoàn thành hoạt động hoàn hảo trong các trình soạn thảo như VSCode. Pinia cũng loại bỏ các string literal cho tên mutation/action, một nguồn lỗi TypeScript thường gặp. Mã an toàn về kiểu hơn và dễ bảo trì hơn.

### #135. Trong trường hợp nào việc tiếp tục sử dụng Vuex thay vì di chuyển sang Pinia có thể được biện minh?
**Mức độ:** `Mid-level`

Việc tiếp tục dùng Vuex có thể được biện minh trong một ứng dụng hiện có lớn và ổn định, nơi việc di chuyển sẽ tạo ra rủi ro đáng kể và chi phí cao mà không có lợi ích kinh doanh tức thời. Nếu nhóm thành thạo Vuex hoàn toàn, ứng dụng hoạt động tốt trong production, và không có tính năng mới quan trọng nào được lên kế hoạch, thì việc duy trì Vuex là hợp lý. Vuex 4 vẫn được duy trì và tương thích với Vue 3. Việc di chuyển nên được lên kế hoạch dần dần trong các đợt refactoring tương lai thay vì ép buộc ngay lập tức.
