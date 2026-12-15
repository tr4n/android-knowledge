# 20. Hiệu năng Vue

- **Công nghệ:** Vue.js / Nuxt.js (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục Vue.js / Nuxt.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#382** (`Senior`) — Virtual DOM trong Vue là gì?
- **#383** (`Senior`) — Sự khác biệt chính giữa ref() và shallowRef() là gì?
- **#384** (`Senior`) — Vai trò của directive v-once là gì?
- **#385** (`Senior`) — Directive v-memo được giới thiệu trong Vue 3.2+ hoạt động như thế nào?
- **#386** (`Senior`) — markRaw() trong Vue có công dụng gì?
- **#387** (`Senior`) — Làm thế nào để tối ưu các danh sách lớn với v-for trong Vue?
- **#388** (`Senior`) — Lazy loading component trong Vue là gì?
- **#389** (`Senior`) — Sự khác biệt giữa reactive() và shallowReactive() là gì?
- **#390** (`Senior`) — Code splitting hoạt động như thế nào trong một ứng dụng Vue?
- **#391** (`Senior`) — Mục đích của nextTick() đối với hiệu suất là gì?
- **#392** (`Senior`) — Làm thế nào để giảm kích thước bundle của một ứng dụng Vue?
- **#393** (`Senior`) — Tree-shaking là gì và làm thế nào để bật nó trong Vue?
- **#394** (`Senior`) — Sự khác biệt giữa computed và method về mặt hiệu suất là gì?
- **#395** (`Senior`) — Lazy hydration hoạt động như thế nào trong Nuxt?
- **#396** (`Senior`) — Vai trò của KeepAlive đối với hiệu suất là gì?
- **#397** (`Senior`) — Làm thế nào để tối ưu watcher cho hiệu năng?
- **#398** (`Senior`) — Prerendering là gì và làm thế nào để sử dụng nó trong Nuxt?
- **#399** (`Senior`) — Làm thế nào để phân tích hiệu năng của một ứng dụng Vue?
- **#400** (`Senior`) — Sử dụng chiến lược nào để tối ưu hình ảnh trong Nuxt?
- **#401** (`Senior`) — Khi nào nên dùng v-show thay vì v-if để tối ưu hiệu năng?
- **#402** (`Senior`) — Làm thế nào để tối ưu SSR (Server-Side Rendering) trong Nuxt?
- **#403** (`Senior`) — Core Web Vitals tác động như thế nào đến hiệu năng Vue?

---

## Câu hỏi & Câu trả lời nhanh

### #382. Virtual DOM trong Vue là gì?
**Mức độ:** `Senior`

Virtual DOM là một biểu diễn JavaScript nhẹ của cây DOM thực. Vue sử dụng Virtual DOM để giảm thiểu các thao tác DOM trực tiếp, vốn tốn kém về mặt hiệu năng. Khi trạng thái thay đổi, Vue tạo một Virtual DOM mới, so sánh nó với cái cũ (thuật toán diffing), sau đó chỉ áp dụng những thay đổi cần thiết vào DOM thực. Cách tiếp cận này giảm đáng kể số lượng thao tác DOM và cải thiện hiệu năng, đặc biệt đối với các ứng dụng phức tạp với nhiều lần cập nhật.

### #383. Sự khác biệt chính giữa ref() và shallowRef() là gì?
**Mức độ:** `Senior`

ref() tạo ra một reference reactive sâu, trong đó tất cả các thuộc tính lồng nhau cũng đều reactive, trong khi shallowRef() chỉ làm cho chính thuộc tính .value trở nên reactive. Với shallowRef(), các thay đổi sâu bên trong đối tượng không kích hoạt cập nhật. Phải thay thế toàn bộ .value để kích hoạt reactivity. shallowRef() hữu ích để tối ưu hóa hiệu năng với các cấu trúc dữ liệu lớn nơi không cần reactivity sâu, hoặc để tích hợp các hệ thống quản lý state bên ngoài.

### #384. Vai trò của directive v-once là gì?
**Mức độ:** `Senior`

Directive v-once render một phần tử và các phần tử con của nó chỉ một lần trong lần render đầu tiên, sau đó coi chúng là nội dung tĩnh cho tất cả các lần render tiếp theo. Điều này có nghĩa là ngay cả khi dữ liệu thay đổi, phần tử sẽ không bao giờ được cập nhật. Directive này hữu ích để tối ưu hóa hiệu năng cho nội dung tĩnh không bao giờ thay đổi sau lần mount ban đầu, chẳng hạn như hình ảnh banner, logo, hoặc văn bản không cần cập nhật động.

### #385. Directive v-memo được giới thiệu trong Vue 3.2+ hoạt động như thế nào?
**Mức độ:** `Senior`

v-memo ghi nhớ (memoize) một cây con của template bằng cách so sánh một mảng các giá trị phụ thuộc. Nếu tất cả các giá trị trong mảng vẫn giống với lần render trước, các cập nhật cho toàn bộ cây con sẽ bị bỏ qua, bao gồm cả việc tạo VNode của Virtual DOM. Directive này cung cấp các tối ưu hóa vi mô trong những tình huống quan trọng về hiệu năng, đặc biệt với các danh sách v-for lớn. Nó đặc biệt hiệu quả trong việc tránh re-render không cần thiết của các component con phức tạp khi chỉ một số phụ thuộc nhất định thay đổi.

### #386. markRaw() trong Vue có công dụng gì?
**Mức độ:** `Senior`

markRaw() đánh dấu một đối tượng để nó không bao giờ bị chuyển đổi thành reactive proxy bởi hệ thống reactivity của Vue. Điều này hữu ích cho các instance bên thứ ba, các cấu trúc dữ liệu lớn bất biến, hoặc các đối tượng không bao giờ nên reactive, nhằm tối ưu hiệu năng hoặc tránh reactivity không cần thiết. Lưu ý: mặc dù đối tượng gốc được đánh dấu sẽ không trở nên reactive, các đối tượng lồng nhau bên trong nó vẫn có thể trở nên reactive nếu sau đó được đặt vào một ngữ cảnh reactive.

### #387. Làm thế nào để tối ưu các danh sách lớn với v-for trong Vue?
**Mức độ:** `Senior`

Để tối ưu các danh sách lớn, hãy kết hợp v-for với v-memo bằng cách truyền vào một mảng phụ thuộc để ghi nhớ các phần tử có dữ liệu không thay đổi. Luôn sử dụng một :key duy nhất và ổn định để giúp Vue theo dõi các phần tử một cách hiệu quả. Cân nhắc việc ảo hóa với các thư viện như vue-virtual-scroller để chỉ render các phần tử hiển thị trong viewport. Sử dụng shallowRef cho dữ liệu nếu không cần reactivity sâu. Tránh các phép tính tốn kém trong template và chuyển chúng vào các computed property.

### #388. Lazy loading component trong Vue là gì?
**Mức độ:** `Senior`

Lazy loading component là việc import động một component chỉ khi nó cần thiết, thay vì đưa nó vào bundle ban đầu. Điều này giảm kích thước bundle JavaScript ban đầu và cải thiện thời gian tải ban đầu. Trong Vue, sử dụng defineAsyncComponent hoặc import động với () => import('./Component.vue'). Trong Nuxt, thêm tiền tố Lazy cho component (ví dụ: LazyMountainsList) để bật lazy loading tự động. Đặc biệt hữu ích cho các component có điều kiện hoặc hiếm khi được sử dụng.

### #389. Sự khác biệt giữa reactive() và shallowReactive() là gì?
**Mức độ:** `Senior`

reactive() tạo ra một proxy phản ứng sâu, trong đó tất cả các thuộc tính lồng nhau cũng được chuyển đổi thành proxy phản ứng, trong khi shallowReactive() chỉ làm cho các thuộc tính ở cấp gốc trở nên phản ứng. Các đối tượng lồng nhau bên trong shallowReactive() không được chuyển đổi thành proxy phản ứng, vì vậy việc sửa đổi chúng không kích hoạt cập nhật. shallowReactive() hữu ích để tối ưu hóa hiệu suất khi chỉ các thuộc tính gốc thay đổi, hoặc để tích hợp các cấu trúc dữ liệu bên ngoài tự quản lý reactivity của riêng chúng.

### #390. Code splitting hoạt động như thế nào trong một ứng dụng Vue?
**Mức độ:** `Senior`

Code splitting chia bundle JavaScript thành nhiều phần nhỏ hơn có thể được tải theo yêu cầu. Vite (build tool của Vue) phân tích các import động và tự động tạo các chunk riêng biệt cho mỗi route hoặc component được tải lazy. Sử dụng import() với route hoặc defineAsyncComponent để kích hoạt splitting. Cấu hình các tối ưu hóa trong vite.config.js với manualChunks để nhóm các phụ thuộc một cách chiến lược. Code splitting giảm thời gian tải ban đầu và cải thiện Core Web Vitals.

### #391. Mục đích của nextTick() đối với hiệu suất là gì?
**Mức độ:** `Senior`

nextTick() cho phép chờ Vue hoàn tất việc cập nhật DOM sau khi trạng thái phản ứng thay đổi. Vue gộp (batch) các cập nhật DOM một cách bất đồng bộ để tối ưu hóa hiệu suất thay vì cập nhật DOM ngay lập tức sau mỗi lần thay đổi trạng thái. nextTick() rất quan trọng khi cần truy cập DOM đã được cập nhật sau một sửa đổi (ví dụ để đo kích thước hoặc thao tác với các phần tử). Cách tiếp cận batching này giảm reflow và repaint của trình duyệt.

### #392. Làm thế nào để giảm kích thước bundle của một ứng dụng Vue?
**Mức độ:** `Senior`

Sử dụng tree-shaking bằng cách chỉ import những hàm cần thiết từ các thư viện. Bật code splitting với các route và component được tải lazy. Phân tích bundle bằng nuxi analyze hoặc vite-bundle-visualizer để xác định các phụ thuộc lớn. Thay thế các thư viện nặng bằng các lựa chọn nhẹ hơn. Sử dụng named import thay vì default import. Cấu hình external dependencies trong vite.config.js. Minify và nén bằng Gzip hoặc Brotli. Tránh import toàn bộ thư viện khi chỉ cần một vài hàm.

### #393. Tree-shaking là gì và làm thế nào để bật nó trong Vue?
**Mức độ:** `Senior`

Tree-shaking là một quy trình tối ưu hóa loại bỏ mã chết (không sử dụng) khỏi bundle cuối cùng trong quá trình build. Vite tự động bật nó trong môi trường production nhờ các module ES (ESM). Để tối đa hóa tree-shaking, hãy dùng named import (import { ref, computed } from 'vue') thay vì namespace import (import * as Vue). Tránh side effect trong các module. Đảm bảo các thư viện bên thứ ba hỗ trợ ESM. Tree-shaking giảm đáng kể kích thước bundle bằng cách loại bỏ mã không sử dụng từ Vue và các phụ thuộc.

### #394. Sự khác biệt giữa computed và method về mặt hiệu suất là gì?
**Mức độ:** `Senior`

computed được cache dựa trên các phụ thuộc reactive của nó và chỉ tính toán lại nếu một phụ thuộc thay đổi, trong khi method được thực thi mỗi khi nó được gọi trong template, ở mỗi lần re-render. Đối với các phép tính tốn kém được dùng trong template, computed có hiệu suất cao hơn nhiều vì nó tránh các phép tính lại không cần thiết. Method phù hợp cho các trình xử lý sự kiện hoặc khi cần một kết quả mới ở mỗi lần gọi. Luôn ưu tiên computed cho các giá trị dẫn xuất được hiển thị trong template.

### #395. Lazy hydration hoạt động như thế nào trong Nuxt?
**Mức độ:** `Senior`

Lazy hydration trong Nuxt cho phép trì hoãn quá trình hydration của một component cho đến một sự kiện cụ thể, chẳng hạn như khi nó hiển thị trong viewport (hydrate-on-visible) hoặc khi trình duyệt ở trạng thái idle (hydrate-on-idle). Điều này cải thiện hiệu suất ban đầu vì JavaScript chỉ được thực thi khi cần. Component trước tiên được render phía máy chủ (SSR) với HTML tĩnh của nó, sau đó được hydrate một cách trì hoãn. Dùng LazyMyComponent với thuộc tính hydrate-on-visible hoặc defineAsyncComponent với hydrateOnIdle trong Vue 3.5+.

### #396. Vai trò của KeepAlive đối với hiệu suất là gì?
**Mức độ:** `Senior`

KeepAlive là một component tích hợp sẵn giúp cache các instance component động không hoạt động thay vì hủy chúng. Khi một component được kích hoạt lại, Vue tái sử dụng instance đã được cache thay vì tạo một instance mới, điều này giúp bảo toàn trạng thái và tránh các lần re-render tốn kém. Điều này đặc biệt hữu ích cho các tab, view có điều kiện, hoặc các route mà người dùng điều hướng thường xuyên. KeepAlive cải thiện hiệu suất và trải nghiệm người dùng bằng cách bảo toàn trạng thái (scroll position, biểu mẫu đã điền) giữa các lần điều hướng.

### #397. Làm thế nào để tối ưu watcher cho hiệu năng?
**Mức độ:** `Senior`

Để tối ưu watcher, hãy dùng watch với tùy chọn immediate: false nếu không cần callback ban đầu. Chỉ ưu tiên watchEffect khi các phụ thuộc rõ ràng và đơn giản. Dùng tùy chọn deep: true một cách tiết kiệm vì nó gây ra chi phí hiệu năng cho các đối tượng phức tạp. Ưu tiên shallowRef hoặc shallowReactive nếu không cần reactivity sâu. Luôn dọn dẹp watcher bằng hàm stop được trả về. Cân nhắc computed cho các giá trị dẫn xuất thay vì watcher thủ công. Tránh dùng watcher trong các vòng lặp v-for.

### #398. Prerendering là gì và làm thế nào để sử dụng nó trong Nuxt?
**Mức độ:** `Senior`

Prerendering (hay Static Site Generation - SSG) tạo các trang HTML tại thời điểm build thay vì ở mỗi yêu cầu. Trong Nuxt, cấu hình route rules với prerender: true trong nuxt.config.ts hoặc dùng nuxi generate để prerender tất cả các route. Prerendering mang lại hiệu năng tốt nhất vì các trang được phục vụ dưới dạng tệp tĩnh từ một CDN, không cần thực thi phía máy chủ. Lý tưởng cho các trang hiếm khi thay đổi (blog, tài liệu, trang marketing). Kết hợp với ISR (Incremental Static Regeneration) để cập nhật định kỳ.

### #399. Làm thế nào để phân tích hiệu năng của một ứng dụng Vue?
**Mức độ:** `Senior`

Dùng Vue DevTools với tab Performance để kiểm tra các lần re-render và thời gian của component. Phân tích bundle bằng nuxi analyze hoặc vite-bundle-visualizer để xác định các phụ thuộc lớn. Đo Core Web Vitals bằng Lighthouse trong Chrome DevTools (LCP, FID, CLS). Dùng tab Performance của trình duyệt để profile các thao tác tốn kém. Bật app.config.performance = true trong môi trường phát triển để nhận cảnh báo về các component chậm. Theo dõi bộ nhớ bằng Memory Profiler để phát hiện leak. Dùng WebPageTest để kiểm thử hiệu năng thực tế.

### #400. Sử dụng chiến lược nào để tối ưu hình ảnh trong Nuxt?
**Mức độ:** `Senior`

Dùng component NuxtImg từ module @nuxt/image vốn tự động xử lý việc tối ưu, thay đổi kích thước và các định dạng hiện đại (WebP, Avif). Áp dụng loading='eager' và preload cho các hình ảnh quan trọng above-the-fold, và loading='lazy' cho các hình còn lại. Chỉ định kích thước width và height để tránh layout shift (CLS). Dùng format='webp' để giảm kích thước. Cấu hình một provider (Cloudinary, Vercel) để tối ưu phía máy chủ. Dùng sizes và srcset cho thiết kế responsive. Nén hình ảnh trước khi tải lên bằng các công cụ như Sharp hoặc Squoosh.

### #401. Khi nào nên dùng v-show thay vì v-if để tối ưu hiệu năng?
**Mức độ:** `Senior`

v-show hiệu quả hơn cho các phần tử thường xuyên chuyển đổi giữa hiển thị và ẩn vì nó không bao giờ hủy phần tử khỏi DOM, mà chỉ đơn giản dùng display: none. v-if hủy và tạo lại hoàn toàn phần tử cùng các event listener của nó mỗi lần chuyển đổi, điều này tốn kém. Dùng v-show cho modal, accordion, tab nơi người dùng chuyển đổi thường xuyên. Dùng v-if nếu phần tử hiếm khi được hiển thị hoặc nếu cần tránh rendering ban đầu để tối ưu first load. v-if tốt hơn cho lazy rendering có điều kiện.

### #402. Làm thế nào để tối ưu SSR (Server-Side Rendering) trong Nuxt?
**Mức độ:** `Senior`

Để tối ưu SSR trong Nuxt, hãy cấu hình caching bằng route rules để cache các trang tĩnh. Dùng useFetch với các tùy chọn cache phù hợp để tránh fetch cùng một dữ liệu trên mỗi request. Bật nén Gzip hoặc Brotli ở cấp máy chủ Nitro. Dùng hybrid rendering để kết hợp SSR, SSG và CSR tùy theo nhu cầu của từng trang. Giảm thiểu waterfall request bằng cách song song hóa các fetch. Dùng lazy hydration để trì hoãn việc hydration của các component không quan trọng. Profiling bằng nuxi analyze và Vue DevTools SSR.

### #403. Core Web Vitals tác động như thế nào đến hiệu năng Vue?
**Mức độ:** `Senior`

Core Web Vitals (LCP, FID, CLS) đo lường trải nghiệm người dùng thực tế và ảnh hưởng đến SEO. LCP (Largest Contentful Paint) đo thời gian tải nội dung chính: tối ưu bằng preload các hình ảnh quan trọng, SSR/SSG, code splitting. FID (First Input Delay) đo tính tương tác: giảm JavaScript chặn, dùng lazy hydration, trì hoãn các script không quan trọng. CLS (Cumulative Layout Shift) đo độ ổn định trực quan: chỉ định kích thước hình ảnh, tránh chèn nội dung động. Đo lường bằng Lighthouse, WebPageTest. Một ứng dụng Vue được tối ưu tốt có thể đạt điểm số > 90.
