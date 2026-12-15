# 22. Nền tảng NgRx

- **Công nghệ:** Angular (Frontend)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Angular](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#440** (`Senior`) — NgRx Store trong ứng dụng Angular là gì?
- **#441** (`Senior`) — Vai trò chính của một Action trong NgRx là gì?
- **#442** (`Senior`) — Làm thế nào để tạo một NgRx Action với hàm createAction?
- **#443** (`Senior`) — Reducer trong NgRx là gì?
- **#444** (`Senior`) — Tại sao tính bất biến của state là thiết yếu trong NgRx?
- **#445** (`Senior`) — Làm thế nào để đảm bảo tính bất biến khi cập nhật một object trong Reducer?
- **#446** (`Senior`) — Vai trò của một Selector trong NgRx là gì?
- **#447** (`Senior`) — Memoization trong NgRx Selector là gì?
- **#448** (`Senior`) — Làm thế nào để dispatch một Action trong component Angular với NgRx?
- **#449** (`Senior`) — Làm thế nào để đăng ký một phần của state với Selector?
- **#450** (`Senior`) — Effect trong NgRx là gì?
- **#451** (`Senior`) — Làm thế nào để tạo một Effect lắng nghe một action cụ thể?
- **#452** (`Senior`) — Sự khác biệt giữa switchMap, mergeMap và concatMap trong Effects là gì?
- **#453** (`Senior`) — Khi nào sử dụng switchMap trong NgRx Effect?
- **#454** (`Senior`) — Làm thế nào để xử lý lỗi trong NgRx Effect?
- **#455** (`Senior`) — Làm thế nào để tạo một Selector hợp thành phụ thuộc vào các Selector khác?
- **#456** (`Senior`) — Pattern Redux được triển khai bởi NgRx là gì?
- **#457** (`Senior`) — NgRx DevTools là gì và mục đích của chúng?
- **#458** (`Senior`) — Làm thế nào để cấu trúc state NgRx trong một ứng dụng có nhiều feature?
- **#459** (`Senior`) — Meta-Reducer trong NgRx là gì?
- **#460** (`Senior`) — Làm thế nào để unit test một NgRx Reducer?
- **#461** (`Senior`) — Làm thế nào để test một NgRx Effect thực hiện HTTP call?
- **#462** (`Senior`) — Khi nào nên sử dụng NgRx thay vì một Service đơn giản với BehaviorSubject?
- **#463** (`Senior`) — Làm thế nào để tối ưu hiệu suất ứng dụng NgRx với OnPush?

---

## Câu hỏi & Câu trả lời nhanh

### #440. NgRx Store trong ứng dụng Angular là gì?
**Mức độ:** `Senior`

NgRx Store là một triển khai của pattern Redux cho Angular, dựa trên RxJS. Nó cung cấp một container tập trung để quản lý state toàn cục của ứng dụng một cách dự đoán được và bất biến. Store cung cấp một Observable cho phép các component đăng ký các thay đổi state thông qua selectors.

### #441. Vai trò chính của một Action trong NgRx là gì?
**Mức độ:** `Senior`

Một Action trong NgRx là một object đơn giản mô tả một event đã xảy ra trong ứng dụng. Nó phải chứa thuộc tính 'type' (string duy nhất) và tùy chọn 'payload' với dữ liệu. Actions là cách duy nhất để kích hoạt các thay đổi state trong Store thông qua reducers.

### #442. Làm thế nào để tạo một NgRx Action với hàm createAction?
**Mức độ:** `Senior`

Hàm createAction cho phép tạo các Action có kiểu một cách ngắn gọn. Nó nhận một string type duy nhất làm tham số đầu tiên và tùy chọn các thuộc tính qua props<T>(). Cách tiếp cận hiện đại này thay thế các action class và cung cấp khả năng suy luận kiểu tốt hơn với TypeScript.

### #443. Reducer trong NgRx là gì?
**Mức độ:** `Senior`

Một Reducer là một hàm thuần lấy state hiện tại và một action, sau đó trả về state mới. Nó phải mang tính xác định, không có side effect, và tôn trọng tính bất biến. Reducers được tạo bằng createReducer và sử dụng hàm on() để liên kết các action với các phép biến đổi state.

### #444. Tại sao tính bất biến của state là thiết yếu trong NgRx?
**Mức độ:** `Senior`

Tính bất biến đảm bảo state không bao giờ bị sửa đổi trực tiếp mà được thay thế bằng tham chiếu mới. Điều này cho phép Angular phát hiện thay đổi với chiến lược OnPush (so sánh tham chiếu), tạo điều kiện debug với NgRx DevTools (time-travel), và ngăn chặn các bug liên quan đến mutation không mong muốn.

### #445. Làm thế nào để đảm bảo tính bất biến khi cập nhật một object trong Reducer?
**Mức độ:** `Senior`

Sử dụng spread operator (...) hoặc Object.assign để tạo tham chiếu object mới. Ví dụ: return {...state, user: {...state.user, name: newName}}. Tránh mutation trực tiếp như state.user.name = newName vi phạm tính bất biến và phá vỡ change detection OnPush.

### #446. Vai trò của một Selector trong NgRx là gì?
**Mức độ:** `Senior`

Một Selector là một hàm thuần trích xuất và biến đổi một phần cụ thể của state Store. Được tạo bằng createSelector, nó được hưởng lợi từ memoization: tính toán chỉ xảy ra nếu input thay đổi. Điều này tối ưu hóa hiệu suất bằng cách tránh các tính toán lại không cần thiết trên mỗi lần phát của Store.

### #447. Memoization trong NgRx Selector là gì?
**Mức độ:** `Senior`

Memoization là một kỹ thuật tối ưu hóa lưu cache kết quả của selector miễn là input của nó không thay đổi. Được tạo bằng createSelector, các selector so sánh input theo tham chiếu và chỉ tính toán lại khi cần. Điều này tránh các phép tính tốn kém lặp lại và cải thiện hiệu suất, đặc biệt với OnPush.

### #448. Làm thế nào để dispatch một Action trong component Angular với NgRx?
**Mức độ:** `Senior`

Cần inject Store vào component thông qua constructor hoặc inject(), sau đó gọi store.dispatch() với action được tạo. Ví dụ: this.store.dispatch(UserActions.login({email: 'test@test.com'})). Dispatch là đồng bộ và ngay lập tức kích hoạt các reducer và effect liên quan.

### #449. Làm thế nào để đăng ký một phần của state với Selector?
**Mức độ:** `Senior`

Sử dụng store.select(selector) trả về một Observable có kiểu. Trong template, ưu tiên async pipe để tránh memory leak: user$ | async. Trong component, subscribe bằng takeUntilDestroyed() hoặc unsubscribe trong ngOnDestroy. Selector sẽ chỉ phát lại nếu phần state được chọn thay đổi.

### #450. Effect trong NgRx là gì?
**Mức độ:** `Senior`

Một Effect là một Observable lắng nghe các action được dispatch và thực thi các side effect (HTTP call, localStorage, v.v.). Được tạo bằng createEffect, nó thường trả về một action mới (success/failure). Effects tách logic bất đồng bộ ra khỏi component và tuân thủ nguyên tắc hàm thuần của reducer.

### #451. Làm thế nào để tạo một Effect lắng nghe một action cụ thể?
**Mức độ:** `Senior`

Sử dụng createEffect với this.actions$ (luồng tất cả các action), toán tử ofType để lọc action mục tiêu, sau đó là toán tử higher-order (switchMap, mergeMap, concatMap) cho logic bất đồng bộ. Trả về một action success/failure ở cuối. Ví dụ: ofType(loadUsers), switchMap(() => this.http.get()), map(users => loadUsersSuccess({users})).

### #452. Sự khác biệt giữa switchMap, mergeMap và concatMap trong Effects là gì?
**Mức độ:** `Senior`

switchMap hủy các request trước đó (lý tưởng cho search/autocomplete), mergeMap xử lý tất cả request song song (load many items), concatMap tôn trọng thứ tự tuần tự (create/update/delete). Lựa chọn phụ thuộc vào use case: hủy (switch), song song (merge), hoặc thứ tự nghiêm ngặt (concat).

### #453. Khi nào sử dụng switchMap trong NgRx Effect?
**Mức độ:** `Senior`

Sử dụng switchMap khi bạn muốn hủy các request trước đó chưa hoàn thành. Các trường hợp điển hình: search/autocomplete (người dùng gõ nhanh), filtering (thay đổi filter liên tiếp), navigation (route change). Điều này tránh race condition và tối ưu hóa hiệu suất bằng cách tránh các request lỗi thời.

### #454. Làm thế nào để xử lý lỗi trong NgRx Effect?
**Mức độ:** `Senior`

Sử dụng toán tử catchError trong pipe bên trong (sau switchMap/mergeMap) để bắt lỗi và trả về một action failure. Quan trọng: đặt catchError trong pipe bên trong, nếu không Effect sẽ dừng sau lỗi đầu tiên. Trả về of(actionFailure({error})) để duy trì stream hoạt động.

### #455. Làm thế nào để tạo một Selector hợp thành phụ thuộc vào các Selector khác?
**Mức độ:** `Senior`

Sử dụng createSelector với nhiều selector làm input. Ví dụ: createSelector(selectUsers, selectActiveId, (users, id) => users.find(u => u.id === id)). Memoization hoạt động trên tất cả các input: tính toán chỉ xảy ra nếu ít nhất một input thay đổi. Điều này cho phép kết hợp các selector phức tạp một cách hiệu quả.

### #456. Pattern Redux được triển khai bởi NgRx là gì?
**Mức độ:** `Senior`

Redux là một pattern quản lý state dựa trên ba nguyên tắc: nguồn sự thật duy nhất (single store), state chỉ đọc (dispatch actions), và biến đổi qua các hàm thuần (reducers). Pattern này làm cho state có thể dự đoán được, có thể kiểm tra, và tạo điều kiện debug qua time-travel. NgRx điều chỉnh Redux cho Angular với RxJS.

### #457. NgRx DevTools là gì và mục đích của chúng?
**Mức độ:** `Senior`

NgRx DevTools là một extension trình duyệt cho phép kiểm tra state, lịch sử action và time-travel debugging (hoàn tác/phát lại action). Nó hiển thị diff state, xuất/nhập snapshot và giúp debug các vấn đề state management. Yêu cầu @ngrx/store-devtools và extension Redux DevTools.

### #458. Làm thế nào để cấu trúc state NgRx trong một ứng dụng có nhiều feature?
**Mức độ:** `Senior`

Sử dụng pattern Feature State: mỗi feature module đăng ký state slice riêng với StoreModule.forFeature('featureName', reducer). Store toàn cục tự động kết hợp tất cả feature state. Điều này cho phép cô lập, lazy loading state, và tổ chức code tốt hơn theo lĩnh vực kinh doanh.

### #459. Meta-Reducer trong NgRx là gì?
**Mức độ:** `Senior`

Meta-Reducer là một hàm bao bọc reducer để thêm hành vi xuyên suốt. Nó chặn tất cả các action trước các reducer thông thường. Trường hợp sử dụng: logging, persistence (localStorage), hydration, reset state khi logout. Được cấu hình qua metaReducers trong StoreModule.forRoot(). Signature: (reducer) => (state, action) => reducer(newState, action).

### #460. Làm thế nào để unit test một NgRx Reducer?
**Mức độ:** `Senior`

Reducer là các hàm thuần, dễ test. Gọi reducer với một state ban đầu và action, sau đó xác minh state được trả về bằng expect. Test: state ban đầu (undefined, action không xác định), mỗi trường hợp action, tính bất biến (state gốc không bị sửa đổi), và các biến đổi phức tạp. Không cần TestBed hay mock.

### #461. Làm thế nào để test một NgRx Effect thực hiện HTTP call?
**Mức độ:** `Senior`

Sử dụng provideMockActions để cung cấp một Observable của các action, và mock các dependency (HttpClient, Services). Test toàn bộ flow: dispatch action trigger, xác minh rằng Effect phát ra action success/failure mong đợi. Sử dụng hot/cold marble để test timing, hoặc subscribe trực tiếp vào Effect và xác minh bằng expect.

### #462. Khi nào nên sử dụng NgRx thay vì một Service đơn giản với BehaviorSubject?
**Mức độ:** `Senior`

Sử dụng NgRx cho: state chia sẻ phức tạp giữa nhiều feature, nhu cầu time-travel debugging, logic nghiệp vụ phức tạp với nhiều nguồn sự thật, đội lớn cần pattern nghiêm ngặt. Ở lại với Services+BehaviorSubject cho: ứng dụng đơn giản, state cục bộ feature, prototype nhanh, đội nhỏ. NgRx thêm boilerplate nhưng cung cấp tính dự đoán và khả năng mở rộng.

### #463. Làm thế nào để tối ưu hiệu suất ứng dụng NgRx với OnPush?
**Mức độ:** `Senior`

Sử dụng ChangeDetectionStrategy.OnPush trên tất cả các component tiêu thụ Store. Nhờ tính bất biến của NgRx, Angular chỉ phát hiện thay đổi theo tham chiếu. Kết hợp với async pipe trong template để tránh memory leak và subscription thủ công. Các selector được memoize tránh các tính toán lại không cần thiết. Kết quả: thay đổi chỉ được phát hiện nếu state thực sự thay đổi.
