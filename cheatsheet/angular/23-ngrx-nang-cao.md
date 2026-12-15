# 23. NgRx nâng cao

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#464** (`Senior`) — Vai trò chính của createEntityAdapter trong NgRx là gì?
- **#465** (`Senior`) — Entity Adapter sử dụng cấu trúc dữ liệu nào để lưu trữ các thực thể?
- **#466** (`Senior`) — Làm thế nào để chỉ định một comparator sắp xếp tùy chỉnh với Entity Adapter?
- **#467** (`Senior`) — Phương thức Entity Adapter nào được sử dụng để thêm hoặc cập nhật nhiều thực thể trong một thao tác duy nhất?
- **#468** (`Senior`) — Selector Entity Adapter được định nghĩa sẵn nào lấy tất cả các thực thể dưới dạng mảng?
- **#469** (`Senior`) — Entity Adapter xử lý cập nhật một phần của thực thể như thế nào?
- **#470** (`Senior`) — Sự khác biệt giữa root state và feature state trong NgRx là gì?
- **#471** (`Senior`) — Làm thế nào để tạo một selector kết hợp dữ liệu từ nhiều feature state?
- **#472** (`Senior`) — Chiến lược nào để áp dụng để tải feature state chỉ khi người dùng truy cập tính năng?
- **#473** (`Senior`) — Làm thế nào để chia sẻ dữ liệu giữa hai feature state độc lập?
- **#474** (`Senior`) — Phương pháp tốt nhất để đặt tên khóa của một feature state trong forFeature() là gì?
- **#475** (`Senior`) — Meta-reducer trong NgRx là gì?
- **#476** (`Senior`) — Làm thế nào để triển khai một logging meta-reducer hiển thị mỗi action và state kết quả?
- **#477** (`Senior`) — Meta-reducer nào cho phép reset hoàn toàn state ứng dụng trên một action cụ thể (ví dụ: logout)?
- **#478** (`Senior`) — Làm thế nào để triển khai persistence state trong localStorage với một meta-reducer?
- **#479** (`Senior`) — Vai trò của @ngrx/router-store là gì?
- **#480** (`Senior`) — Làm thế nào để truy cập các tham số route (route params) từ một selector với @ngrx/router-store?
- **#481** (`Senior`) — Làm thế nào để cấu hình một serializer tùy chỉnh cho @ngrx/router-store để giảm kích thước router state?
- **#482** (`Senior`) — @ngrx/component-store là gì và nó khác với global store như thế nào?
- **#483** (`Senior`) — Làm thế nào để tạo một effect trong ComponentStore để xử lý các thao tác bất đồng bộ?
- **#484** (`Senior`) — Khi nào nên ưu tiên ComponentStore hơn global NgRx store?
- **#485** (`Senior`) — Pattern effect NgRx nào được sử dụng để tải dữ liệu với xử lý lỗi lạc quan (retry)?
- **#486** (`Senior`) — Làm thế nào để xử lý các lỗi toàn cục trong NgRx effect mà không phá vỡ RxJS stream?
- **#487** (`Senior`) — Làm thế nào để điều phối nhiều lệnh gọi API tuần tự trong một NgRx effect với xử lý lỗi riêng lẻ?

---

## Câu hỏi & Câu trả lời nhanh

### #464. Vai trò chính của createEntityAdapter trong NgRx là gì?
**Mức độ:** `Senior`

Entity Adapter tự động tạo các reducer và selector để quản lý các collection thực thể đã chuẩn hóa. Nó cung cấp các phương thức như addOne, addMany, updateOne, removeOne giúp dễ dàng thao tác với các object được lập chỉ mục theo ID. Điều này tránh việc phải viết thủ công logic quản lý collection và đảm bảo state được chuẩn hóa để có hiệu suất tốt hơn.

### #465. Entity Adapter sử dụng cấu trúc dữ liệu nào để lưu trữ các thực thể?
**Mức độ:** `Senior`

Entity Adapter lưu trữ các thực thể trong một object với hai thuộc tính: ids (mảng các định danh được sắp xếp) và entities (từ điển khóa-giá trị để truy cập O(1)). Cấu trúc đã chuẩn hóa này tránh trùng lặp, giúp cập nhật theo ID dễ dàng và tối ưu hóa hiệu suất tìm kiếm. Mảng ids duy trì thứ tự hiển thị.

### #466. Làm thế nào để chỉ định một comparator sắp xếp tùy chỉnh với Entity Adapter?
**Mức độ:** `Senior`

Comparator sắp xếp được định nghĩa thông qua thuộc tính sortComparer khi tạo adapter. Hàm này so sánh hai thực thể và trả về một số (âm, không hoặc dương) để xác định thứ tự của chúng. Nếu sortComparer được đặt thành false, không có sắp xếp tự động nào được áp dụng và ids duy trì thứ tự chèn hoặc cập nhật.

### #467. Phương thức Entity Adapter nào được sử dụng để thêm hoặc cập nhật nhiều thực thể trong một thao tác duy nhất?
**Mức độ:** `Senior`

Phương thức upsertMany cho phép thêm các thực thể mới nếu chúng không tồn tại hoặc cập nhật các thực thể hiện có trong một thao tác nguyên tử duy nhất. Cách tiếp cận này hiệu quả hơn so với việc gọi upsertOne trong vòng lặp vì nó chỉ kích hoạt một thay đổi state. Rất hữu ích khi nhận dữ liệu API hoặc đồng bộ hóa.

### #468. Selector Entity Adapter được định nghĩa sẵn nào lấy tất cả các thực thể dưới dạng mảng?
**Mức độ:** `Senior`

Selector selectAll trả về một mảng chứa tất cả các thực thể theo thứ tự được xác định bởi sortComparer hoặc thứ tự ids. Nó tự động chuyển đổi cấu trúc đã chuẩn hóa (ids + entities) thành một mảng có thể sử dụng được bởi các template. Đây là selector được sử dụng phổ biến nhất để hiển thị danh sách trong giao diện.

### #469. Entity Adapter xử lý cập nhật một phần của thực thể như thế nào?
**Mức độ:** `Senior`

Các phương thức updateOne và updateMany chấp nhận một object với id và changes (object một phần). Adapter tự động hợp nhất changes với thực thể hiện có bằng cách sử dụng spread operator, giữ lại các thuộc tính không được sửa đổi. Cách tiếp cận này tôn trọng tính bất biến của NgRx mà không yêu cầu sao chép toàn bộ thực thể trong mỗi lần cập nhật.

### #470. Sự khác biệt giữa root state và feature state trong NgRx là gì?
**Mức độ:** `Senior`

Root state chứa state toàn cục được đăng ký qua StoreModule.forRoot(), trong khi feature state là các phần state mô-đun được đăng ký qua StoreModule.forFeature(). Feature state cho phép lazy loading các phần của store với các module Angular của chúng, giảm bundle ban đầu. Chúng được phạm vi hóa theo feature module của chúng và tạo điều kiện thuận lợi cho việc tổ chức ứng dụng lớn.

### #471. Làm thế nào để tạo một selector kết hợp dữ liệu từ nhiều feature state?
**Mức độ:** `Senior`

Sử dụng createSelector bằng cách truyền nhiều selector feature state làm đối số và một hàm chiếu kết hợp kết quả của chúng. NgRx tự động memoize kết quả và chỉ tính toán lại nếu input thay đổi. Cách kết hợp này cho phép tạo các view phái sinh phức tạp đồng thời duy trì hiệu suất thông qua memoization.

### #472. Chiến lược nào để áp dụng để tải feature state chỉ khi người dùng truy cập tính năng?
**Mức độ:** `Senior`

Đăng ký feature state trong một module Angular lazy-loaded thông qua StoreModule.forFeature() trong mảng imports của feature module. Store sẽ được mở rộng tự động khi module được tải qua router. Cách tiếp cận này giảm bundle ban đầu và dấu chân bộ nhớ, chỉ tải state khi cần. Feature state vẫn có sẵn sau lần tải đầu tiên.

### #473. Làm thế nào để chia sẻ dữ liệu giữa hai feature state độc lập?
**Mức độ:** `Senior`

Tạo selector đọc cả hai feature state và sử dụng các selector này trong component hoặc effect. Đối với mutation, dispatch các action được lắng nghe bởi reducer của cả hai feature. Tránh các phụ thuộc trực tiếp giữa các feature reducer. Hoặc, đặt dữ liệu chia sẻ trong root state hoặc sử dụng một shared feature state chuyên dụng cho dữ liệu chung.

### #474. Phương pháp tốt nhất để đặt tên khóa của một feature state trong forFeature() là gì?
**Mức độ:** `Senior`

Sử dụng một hằng số chuỗi được xuất từ một tệp chuyên dụng (ví dụ: feature.state.ts) và sử dụng lại nó trong forFeature() và các selector. Điều này tránh các lỗi đánh máy và tạo điều kiện thuận lợi cho việc tái cấu trúc. Tên phải mô tả miền nghiệp vụ (ví dụ: 'products', 'users') và tuân theo một quy ước nhất quán trong ứng dụng. Tránh các tên chung như 'data' hoặc 'state'.

### #475. Meta-reducer trong NgRx là gì?
**Mức độ:** `Senior`

Meta-reducer là một hàm chặn và biến đổi các reducer trước khi chúng xử lý các action. Nó nhận một reducer làm đầu vào và trả về một reducer mới được mở rộng. Meta-reducer cho phép triển khai các mối quan tâm xuyên suốt như logging, persistence, reset state hoặc time-travel debugging. Chúng áp dụng cho tất cả các reducer được đăng ký trong store.

### #476. Làm thế nào để triển khai một logging meta-reducer hiển thị mỗi action và state kết quả?
**Mức độ:** `Senior`

Tạo một hàm trả về một reducer được bọc: gọi reducer ban đầu với state và action, sau đó log action và state mới trước khi trả về. Đăng ký meta-reducer này trong metaReducers của StoreModule.forRoot(). Sử dụng một production guard để chỉ kích hoạt logging trong môi trường phát triển. Kỹ thuật này cho phép kiểm tra luồng Redux mà không cần sửa đổi reducer.

### #477. Meta-reducer nào cho phép reset hoàn toàn state ứng dụng trên một action cụ thể (ví dụ: logout)?
**Mức độ:** `Senior`

Tạo một meta-reducer phát hiện action logout và trả về undefined làm state, buộc các reducer trả về initialState của chúng. Đăng ký meta-reducer này trước các meta-reducer khác để nó thực thi đầu tiên. Kỹ thuật này gọn gàng hơn việc sao chép logic reset trong mỗi reducer. Nó đảm bảo một state sạch không có phần dư từ phiên trước.

### #478. Làm thế nào để triển khai persistence state trong localStorage với một meta-reducer?
**Mức độ:** `Senior`

Tạo một meta-reducer lưu state vào localStorage sau mỗi reduction, và một hàm khởi tạo tải state đã lưu khi khởi động. Sử dụng JSON.stringify để serialize và JSON.parse để deserialize. Chú ý đến dữ liệu nhạy cảm và giới hạn kích thước localStorage. Các thư viện như ngrx-store-localstorage tự động hóa pattern này với xử lý lỗi và chọn các slice để persist.

### #479. Vai trò của @ngrx/router-store là gì?
**Mức độ:** `Senior`

@ngrx/router-store đồng bộ state của Angular router với NgRx store. Nó dispatch các action trên mỗi điều hướng và lưu trữ thông tin routing (params, queryParams, URL) trong state. Điều này cho phép phản ứng với thay đổi route thông qua effects, tạo selector trên các route params và tạo điều kiện thuận lợi cho time-travel debugging bằng cách bao gồm routing trong Redux history.

### #480. Làm thế nào để truy cập các tham số route (route params) từ một selector với @ngrx/router-store?
**Mức độ:** `Senior`

Sử dụng selector getRouterSelectors cung cấp các selector được định nghĩa sẵn như selectRouteParams, selectQueryParams, selectUrl. Kết hợp các selector này với các selector nghiệp vụ khác để tạo các view phái sinh dựa trên routing. Cách tiếp cận này tránh inject ActivatedRoute trong các service và tập trung logic routing trong store để có khả năng kiểm thử tốt hơn.

### #481. Làm thế nào để cấu hình một serializer tùy chỉnh cho @ngrx/router-store để giảm kích thước router state?
**Mức độ:** `Senior`

Cung cấp một class tùy chỉnh triển khai RouterStateSerializer bằng cách chỉ định tùy chọn routerState: minimal hoặc tạo một serializer hoàn toàn tùy chỉnh. Serializer quyết định các thuộc tính nào của RouterStateSnapshot sẽ được đưa vào store. Giảm state cải thiện hiệu suất serialization, giảm bộ nhớ và tăng tốc DevTools. Chỉ giữ dữ liệu thực sự được sử dụng bởi selector.

### #482. @ngrx/component-store là gì và nó khác với global store như thế nào?
**Mức độ:** `Senior`

@ngrx/component-store là một store cục bộ được giới hạn phạm vi cho một component hoặc service, quản lý state cô lập với vòng đời tự động. Không giống global store (singleton chia sẻ), component store độc lập, không yêu cầu các action toàn cục và tự động dọn dẹp khi component bị hủy. Lý tưởng cho UI state cục bộ, form phức tạp hoặc các feature cô lập không cần chia sẻ giữa các component.

### #483. Làm thế nào để tạo một effect trong ComponentStore để xử lý các thao tác bất đồng bộ?
**Mức độ:** `Senior`

Sử dụng phương thức effect() trả về một hàm có thể được kích hoạt. Effect nhận một observable làm đầu vào và có thể sử dụng các operator RxJS như switchMap, tap, catchError. Nó có thể gọi các updater hoặc selector của ComponentStore. Không giống các effect NgRx cổ điển, các effect ComponentStore không dispatch các action và được phạm vi hóa cục bộ. Lý tưởng cho việc fetch dữ liệu, debouncing hoặc async validation.

### #484. Khi nào nên ưu tiên ComponentStore hơn global NgRx store?
**Mức độ:** `Senior`

Sử dụng ComponentStore cho UI state cục bộ không được chia sẻ, form phức tạp, wizard nhiều bước hoặc các feature cô lập. Nó giảm boilerplate (không có action/reducer toàn cục), tự dọn dẹp và tránh làm ô nhiễm global store. Ưu tiên global store cho state được chia sẻ giữa các feature, dữ liệu phiên, API cache hoặc state cần persistence. Cả hai có thể cùng tồn tại trong cùng một ứng dụng.

### #485. Pattern effect NgRx nào được sử dụng để tải dữ liệu với xử lý lỗi lạc quan (retry)?
**Mức độ:** `Senior`

Sử dụng switchMap với các operator retry (hoặc retryWhen cho backoff theo cấp số nhân) và catchError để xử lý các lỗi sau các lần thử. Trả về một action thành công khi thành công, hoặc action lỗi khi thất bại dứt khoát. Pattern switchMap hủy các request trước đó nếu một action mới được dispatch. Để giữ các request đồng thời, sử dụng mergeMap thay thế.

### #486. Làm thế nào để xử lý các lỗi toàn cục trong NgRx effect mà không phá vỡ RxJS stream?
**Mức độ:** `Senior`

Luôn sử dụng catchError bên trong pipe observable của effect, không bao giờ ở bên ngoài. Nếu catchError được đặt sau ofType, một lỗi không được xử lý sẽ kết thúc stream và effect sẽ không phản ứng với các action tiếp theo. Trả về một action lỗi thông qua of() trong catchError để cho phép các reducer cập nhật state lỗi. Sử dụng concatLatestFrom để truy cập state nếu cần.

### #487. Làm thế nào để điều phối nhiều lệnh gọi API tuần tự trong một NgRx effect với xử lý lỗi riêng lẻ?
**Mức độ:** `Senior`

Sử dụng concatMap hoặc switchMap với các lệnh gọi lồng nhau, mỗi lệnh sử dụng catchError riêng. Hoặc, kết hợp các observable với các operator như forkJoin (song song) hoặc concat (tuần tự). Để kiểm soát chi tiết, tạo một observable tổng hợp với switchMap chuỗi các lệnh gọi và trả về một action thành công hoặc thất bại cuối cùng. Mỗi lệnh gọi có thể có fallback riêng thông qua catchError nội bộ.
