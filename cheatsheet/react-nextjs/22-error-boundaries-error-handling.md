# 22. Error Boundaries & Error Handling

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 18
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#433** (`Senior`) — Error Boundary trong React là gì?
- **#434** (`Senior`) — Tại sao sử dụng Error Boundaries thay vì try/catch truyền thống trong React?
- **#435** (`Senior`) — Điều gì xảy ra khi một lỗi ném ra trong quá trình rendering không được Error Boundary nào bắt?
- **#436** (`Senior`) — Vai trò của getDerivedStateFromError() trong Error Boundary là gì?
- **#437** (`Senior`) — Trong React 19, làm thế nào để báo cáo mọi lỗi mà Error Boundaries bắt được từ một nơi duy nhất?
- **#438** (`Senior`) — Trong file error.js của Next.js 16, tại sao tài liệu ưu tiên retry() hơn reset()?
- **#439** (`Senior`) — Những loại lỗi nào mà Error Boundaries KHÔNG bắt được?
- **#440** (`Senior`) — Cách hiển thị fallback UI sau khi bắt được lỗi?
- **#441** (`Senior`) — Nên đặt Error Boundaries ở đâu trong cây component?
- **#442** (`Senior`) — Làm thế nào để sử dụng Error Boundary với Suspense để xử lý các promise bị từ chối?
- **#443** (`Senior`) — Tại sao không được gọi use() bên trong khối try/catch?
- **#444** (`Senior`) — Một hàm được truyền vào prop action của form ném lỗi trong quá trình gửi form. Cái gì hiển thị lỗi?
- **#445** (`Senior`) — Error Boundary nên báo cáo lỗi đã bắt được tới dịch vụ giám sát như thế nào?
- **#446** (`Senior`) — Trong Next.js App Router, file nào xử lý lỗi được ném ra trong root layout?
- **#447** (`Senior`) — Làm thế nào để cho phép người dùng phục hồi từ lỗi (error recovery)?
- **#448** (`Senior`) — info.componentStack khác captureOwnerStack() như thế nào?
- **#449** (`Senior`) — Làm thế nào để hiển thị fallback khác nhau tùy theo loại lỗi bắt được?
- **#450** (`Senior`) — Điều gì xảy ra khi một Error Boundary ném lỗi trong lúc render fallback của chính nó?

---

## Câu hỏi & Câu trả lời nhanh

### #433. Error Boundary trong React là gì?
**Mức độ:** `Senior`

Error Boundary là một class component trong React giúp bắt các lỗi JavaScript xảy ra trong cây component con của nó, hiển thị giao diện dự phòng (fallback UI) và ngăn toàn bộ ứng dụng bị crash. Nó sử dụng các phương thức componentDidCatch() và getDerivedStateFromError() để chặn và xử lý lỗi rendering.

### #434. Tại sao sử dụng Error Boundaries thay vì try/catch truyền thống trong React?
**Mức độ:** `Senior`

Khối try/catch bao quanh JSX chỉ bao phủ việc tạo các đối tượng element. React gọi component sau đó, trong lượt render của chính nó, nên lỗi ném ra bên trong một component con không bao giờ tới được khối catch đó. Error Boundary nằm ngay trong cây component, nên React có thể chuyển tới nó các lỗi từ quá trình rendering, các phương thức lifecycle và constructor của các component con cháu.

### #435. Điều gì xảy ra khi một lỗi ném ra trong quá trình rendering không được Error Boundary nào bắt?
**Mức độ:** `Senior`

Khi không có boundary nào, React gỡ toàn bộ UI được render dưới root đó khỏi màn hình. React không giữ lại lần render thành công gần nhất, và cũng không chỉ gỡ riêng component bị lỗi. Error Boundaries tồn tại chính là để giới hạn việc gỡ bỏ này trong phần cây bị lỗi, bằng cách hiển thị fallback vào vị trí đó.

### #436. Vai trò của getDerivedStateFromError() trong Error Boundary là gì?
**Mức độ:** `Senior`

getDerivedStateFromError() là một phương thức tĩnh được gọi trong giai đoạn render sau khi lỗi được ném ra. Nó trả về một đối tượng để cập nhật state và kích hoạt render fallback UI. Khác với componentDidCatch() được gọi trong giai đoạn commit và cho phép side-effect, getDerivedStateFromError() phải giữ tính thuần khiết và không thể thực hiện side-effect.

### #437. Trong React 19, làm thế nào để báo cáo mọi lỗi mà Error Boundaries bắt được từ một nơi duy nhất?
**Mức độ:** `Senior`

createRoot() và hydrateRoot() nhận onCaughtError, được gọi với error và một đối tượng errorInfo chứa componentStack mỗi khi một boundary bắt được lỗi. onUncaughtError chỉ nhận các lỗi không boundary nào bắt, onRecoverableError xử lý các lỗi mà React tự phục hồi được, còn sự kiện error của window chỉ thấy các lỗi đã bị bắt trong môi trường development.

### #438. Trong file error.js của Next.js 16, tại sao tài liệu ưu tiên retry() hơn reset()?
**Mức độ:** `Senior`

error.js phải là Client Component, nên cả hai hàm đều chạy trên trình duyệt. reset() xóa trạng thái lỗi và render lại cùng các children mà không tải lại gì, nên lỗi do dữ liệu gây ra thường quay lại ngay. retry() tải lại nội dung của segment trước khi render lại, giúp một sự cố tạm thời phía server có cơ hội thứ hai thực sự.

### #439. Những loại lỗi nào mà Error Boundaries KHÔNG bắt được?
**Mức độ:** `Senior`

Error Boundaries chỉ bắt các lỗi được ném ra khi React render các component con của chúng: trong render, các phương thức lifecycle và constructor. Event handler và các callback như setTimeout chạy bên ngoài lượt render đó, vì vậy hãy xử lý lỗi của chúng bằng try/catch. Server-side rendering cũng không được bao phủ. Ngoại lệ là các lỗi ném ra bên trong hàm startTransition: chúng vẫn tới được boundary.

### #440. Cách hiển thị fallback UI sau khi bắt được lỗi?
**Mức độ:** `Senior`

Sau khi bắt lỗi với getDerivedStateFromError() để cập nhật state (ví dụ hasError: true), phương thức render() kiểm tra state này và trả về this.props.fallback (được truyền qua prop) hoặc một fallback UI tùy chỉnh. Error Boundary sau đó có thể hiển thị thông báo lỗi thân thiện với người dùng thay vì để ứng dụng sập hoàn toàn.

### #441. Nên đặt Error Boundaries ở đâu trong cây component?
**Mức độ:** `Senior`

Có hai chiến lược chính: đặt một Error Boundary toàn cục ở gốc để bắt tất cả lỗi nghiêm trọng với fallback toàn cục, hoặc đặt các Error Boundaries chi tiết xung quanh các phần cụ thể (sidebar, nội dung chính, modal) để cô lập lỗi và cho phép các phần khác tiếp tục hoạt động. Cách tiếp cận kết hợp thường là tốt nhất: Error Boundary toàn cục + Error Boundaries có mục tiêu cho các component quan trọng.

### #442. Làm thế nào để sử dụng Error Boundary với Suspense để xử lý các promise bị từ chối?
**Mức độ:** `Senior`

Suspense hiển thị fallback của nó khi promise đang chờ. Khi promise bị từ chối, lỗi lan truyền tới Error Boundary gần nhất phía trên component gọi use(), và boundary này hiển thị fallback của nó. Một boundary do chính component đó render lại nằm bên dưới nó, nên không thể bắt được lỗi. Suspense không có fallback lỗi riêng.

### #443. Tại sao không được gọi use() bên trong khối try/catch?
**Mức độ:** `Senior`

use() ném nội bộ để tích hợp với Suspense, và tín hiệu đó phải tới được React. Một khối catch bao quanh use() sẽ chặn mất tín hiệu này, đó là lý do React khi đó báo lỗi Suspense Exception. Thay vì try/catch, hãy bọc component gọi use() bằng một Error Boundary để xử lý các promise bị từ chối.

### #444. Một hàm được truyền vào prop action của form ném lỗi trong quá trình gửi form. Cái gì hiển thị lỗi?
**Mức độ:** `Senior`

Khi hàm được truyền cho action của form ném lỗi, React render fallback của Error Boundary gần nhất phía trên form, giống như với một lỗi rendering. useFormStatus không cung cấp lỗi nào, và useActionState không bắt exception. Với các lỗi có thể lường trước như validation, hãy trả về thông báo từ action và đọc nó bằng useActionState.

### #445. Error Boundary nên báo cáo lỗi đã bắt được tới dịch vụ giám sát như thế nào?
**Mức độ:** `Senior`

componentDidCatch chạy trong giai đoạn commit, nên các side effect như lời gọi mạng thuộc về đây. info.componentStack cho thấy những component nào dẫn tới lỗi, điều mà riêng error.message không làm được. Trong production, tên component bị minify nhưng có thể giải mã bằng source map. Ném lại lỗi sẽ thoát ra khỏi boundary, còn render phải giữ tính thuần khiết.

### #446. Trong Next.js App Router, file nào xử lý lỗi được ném ra trong root layout?
**Mức độ:** `Senior`

error.js bọc page và các layout lồng nhau của segment chứa nó, nhưng không bọc layout.js của chính segment đó, nên app/error.js không thể bắt lỗi của root layout. global-error.js thay thế root layout khi được kích hoạt, đó là lý do nó phải tự định nghĩa thẻ html và body. template.js không phải là error boundary, còn not-found.js xử lý các route không tồn tại, không phải lỗi được ném ra.

### #447. Làm thế nào để cho phép người dùng phục hồi từ lỗi (error recovery)?
**Mức độ:** `Senior`

Triển khai nút 'Thử lại' trong fallback UI để đặt lại state hasError về false. Điều này buộc các component con render lại và cho phép thử lại. Để phục hồi nâng cao, lưu một reset key thay đổi mỗi khi có lỗi nhằm buộc unmount và remount hoàn toàn cây con bị lỗi. Mẫu: this.setState({ hasError: false, resetKey: Date.now() }) rồi key={this.state.resetKey} trên component con.

### #448. info.componentStack khác captureOwnerStack() như thế nào?
**Mức độ:** `Senior`

componentStack theo dõi cây component tại thời điểm xảy ra lỗi (cha, con, v.v.) và có sẵn trong cả môi trường production và development. captureOwnerStack (React.captureOwnerStack()) theo dõi call stack của các trình tạo component, hữu ích để xác định nơi component bị lỗi được tạo ra (file nào, dòng nào), nhưng chỉ có sẵn trong development. Kết hợp cả hai cung cấp ngữ cảnh debugging tối đa.

### #449. Làm thế nào để hiển thị fallback khác nhau tùy theo loại lỗi bắt được?
**Mức độ:** `Senior`

getDerivedStateFromError nhận giá trị được ném ra và có thể lưu nó vào state, nhờ đó render có thể chọn fallback bằng cách kiểm tra instanceof trên các lớp lỗi tùy chỉnh. getDerivedStateFromProps không bao giờ nhận lỗi, một boundary bắt mọi lỗi từ cây con của nó bất kể lớp lỗi là gì, và try/catch trong render bỏ sót các lỗi do component con ném ra.

### #450. Điều gì xảy ra khi một Error Boundary ném lỗi trong lúc render fallback của chính nó?
**Mức độ:** `Senior`

Một boundary chỉ bắt lỗi từ các component con, không bắt lỗi của chính nó. Nếu fallback của nó ném lỗi, lỗi sẽ lan truyền tới boundary gần nhất phía trên, như mọi lỗi mà boundary này không bắt được. Hãy giữ fallback đơn giản, và lồng các boundary để khi fallback của một khu vực bị lỗi, lỗi vẫn rơi vào một boundary rộng hơn.
