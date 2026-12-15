# 14. Server Actions trong Next.js

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#271** (`Mid-level`) — Server Action trong Next.js là gì?
- **#272** (`Mid-level`) — Cách khai báo Server Action trong một file riêng?
- **#273** (`Mid-level`) — Sự khác biệt giữa Server Action và API route là gì?
- **#274** (`Mid-level`) — Cách sử dụng Server Action trong form HTML?
- **#275** (`Mid-level`) — Server Action nhận loại dữ liệu gì từ form?
- **#276** (`Mid-level`) — Progressive enhancement với Server Actions là gì?
- **#277** (`Mid-level`) — Hook React 19 nào thay thế useFormState cho Server Actions?
- **#278** (`Mid-level`) — Hook useFormStatus dùng để làm gì trong form có Server Action?
- **#279** (`Mid-level`) — Cách trả về lỗi xác thực từ Server Action?
- **#280** (`Mid-level`) — Cách tái xác thực cache sau mutation với Server Action?
- **#281** (`Mid-level`) — Có thể gọi Server Action từ sự kiện onClick không?
- **#282** (`Mid-level`) — Cách xử lý trạng thái pending khi onClick với Server Action?
- **#283** (`Mid-level`) — Cách truyền các đối số bổ sung cho Server Action trong form?
- **#284** (`Mid-level`) — Chữ ký của Server Action dùng với useActionState là gì?
- **#285** (`Mid-level`) — Cách chuyển hướng người dùng sau mutation thành công trong Server Action?
- **#286** (`Mid-level`) — Server Actions có thể dùng trong Server Component không?
- **#287** (`Mid-level`) — Cách xử lý upload file trong Server Action?
- **#288** (`Mid-level`) — Thực hành tốt nhất để xác thực dữ liệu trong Server Action là gì?
- **#289** (`Mid-level`) — Cách tối ưu hiệu suất của Server Action với nhiều mutations?
- **#290** (`Mid-level`) — Một trang kiểm tra session trước khi render form. Server Action của nó vẫn phải làm gì?

---

## Câu hỏi & Câu trả lời nhanh

### #271. Server Action trong Next.js là gì?
**Mức độ:** `Mid-level`

Server Action là một hàm bất đồng bộ chỉ chạy trên server và có thể được gọi từ các component Server hoặc Client. Next.js luôn gọi nó thông qua một request POST, đó là lý do nó dành cho các mutations như tạo, cập nhật hoặc xóa dữ liệu, chứ không phải để đọc dữ liệu.

### #272. Cách khai báo Server Action trong một file riêng?
**Mức độ:** `Mid-level`

Để tạo Server Action trong file riêng, thêm directive 'use server' ở đầu file và export các hàm async. Cách này được khuyến nghị để tái sử dụng và phân tách trách nhiệm. Các hàm sau đó có thể được import vào bất kỳ component Client hoặc Server nào.

### #273. Sự khác biệt giữa Server Action và API route là gì?
**Mức độ:** `Mid-level`

Server Actions có thể gọi trực tiếp từ các component mà không cần tạo REST endpoint rõ ràng, trong khi API routes yêu cầu một lời gọi HTTP (fetch). Server Actions đơn giản hóa code bằng cách tránh trùng lặp route + lời gọi client. Chúng tối ưu cho các mutations đơn giản, nhưng API routes vẫn hữu ích cho public endpoints hoặc webhooks.

### #274. Cách sử dụng Server Action trong form HTML?
**Mức độ:** `Mid-level`

Truyền Server Action trực tiếp vào thuộc tính action của form. Next.js tự động chặn submit và gửi FormData đến hàm server. Cách này hỗ trợ progressive enhancement: form hoạt động ngay cả khi không có JavaScript phía client.

### #275. Server Action nhận loại dữ liệu gì từ form?
**Mức độ:** `Mid-level`

Server Action nhận một đối tượng FormData chứa các giá trị của các field trong form. Dùng formData.get('fieldName') để trích xuất giá trị. FormData là API Web tiêu chuẩn cho phép lấy file được tải lên, khác với JSON thông thường.

### #276. Progressive enhancement với Server Actions là gì?
**Mức độ:** `Mid-level`

Progressive enhancement có nghĩa là form dùng được trước khi có hoặc khi không có JavaScript phía client. Trong Server Component, một form có action là Server Action sẽ submit như một POST HTML thông thường, nên vẫn hoạt động khi JS bị vô hiệu hóa. Sau hydration, React submit form mà không tải lại toàn bộ trang và có thể hiển thị trạng thái pending.

### #277. Hook React 19 nào thay thế useFormState cho Server Actions?
**Mức độ:** `Mid-level`

Trong React 19, useFormState từ react-dom được đổi tên thành useActionState và chuyển sang package react; tên cũ đã deprecated. Hook này nhận một action và một state ban đầu, rồi trả về state hiện tại, một action được bao bọc để truyền vào form và cờ isPending, nhờ đó mỗi lần submit đều nhận được state trước đó.

### #278. Hook useFormStatus dùng để làm gì trong form có Server Action?
**Mức độ:** `Mid-level`

useFormStatus trả về trạng thái submit của form cha, đặc biệt là thuộc tính pending (true trong khi Server Action đang chạy). Dùng hook này trong component con của form để hiển thị spinner hoặc vô hiệu hóa nút submit trong quá trình gửi. Phải được gọi trong component con của form, không phải cùng cấp.

### #279. Cách trả về lỗi xác thực từ Server Action?
**Mức độ:** `Mid-level`

Trả về một đối tượng chứa các lỗi từ Server Action. Với useActionState, đối tượng này trở nên khả dụng trong state được trả về. Thông thường, trả về một đối tượng với thuộc tính errors chứa các thông báo xác thực theo field. Tránh throw lỗi cho xác thực nghiệp vụ, dành exceptions cho các lỗi kỹ thuật không mong đợi.

### #280. Cách tái xác thực cache sau mutation với Server Action?
**Mức độ:** `Mid-level`

Trong Next.js 16, updateTag (chỉ dùng trong Server Actions) làm hết hạn một tag để lần đọc tiếp theo của người dùng chờ dữ liệu mới. revalidateTag giờ nhận một profile cacheLife như 'max' và làm mới ở chế độ nền, trong lúc đó vẫn trả về dữ liệu cũ. revalidatePath làm mất hiệu lực một route. no-store chỉ bỏ qua cache, và các hàm này không thể chạy trên client.

### #281. Có thể gọi Server Action từ sự kiện onClick không?
**Mức độ:** `Mid-level`

Có, gọi trực tiếp Server Action trong onClick hoặc bất kỳ event handler nào khác. Dùng useTransition để quản lý thủ công trạng thái pending nếu cần. Cách này phù hợp với các hành động không gắn với form, như nút delete hoặc favorite. Component phải là Client Component ('use client').

### #282. Cách xử lý trạng thái pending khi onClick với Server Action?
**Mức độ:** `Mid-level`

Dùng hook useTransition của React. Gọi startTransition truyền Server Action, sau đó lấy isPending để hiển thị trạng thái loading. useTransition đánh dấu action là không chặn và cho phép hiển thị trạng thái loading trong khi thực thi. Thay thế: useState + async/await thủ công.

### #283. Cách truyền các đối số bổ sung cho Server Action trong form?
**Mức độ:** `Mid-level`

bind tạo một bản sao của Server Action với các đối số đầu được điền trước: action.bind(null, userId) nhận userId trước, rồi FormData sau. Cách này hoạt động trong cả Server và Client Components và giữ được progressive enhancement. Field hidden là một lựa chọn thay thế, nhưng giá trị sẽ nằm trong HTML mà không được mã hóa.

### #284. Chữ ký của Server Action dùng với useActionState là gì?
**Mức độ:** `Mid-level`

Một Server Action cho useActionState phải chấp nhận hai tham số: state trước đó (previousState) và dữ liệu form (formData). Nó trả về state mới. Chữ ký này cho phép useActionState quản lý state nhất quán giữa các lần submit liên tiếp, hữu ích để hiển thị lỗi hoặc thành công.

### #285. Cách chuyển hướng người dùng sau mutation thành công trong Server Action?
**Mức độ:** `Mid-level`

Dùng redirect từ next/navigation trong Server Action. Ví dụ: redirect('/dashboard') chuyển hướng sau khi chèn vào cơ sở dữ liệu. redirect ném một ngoại lệ Next.js làm gián đoạn thực thi và thực hiện chuyển hướng phía server. Đừng dùng router.push chỉ hoạt động phía client.

### #286. Server Actions có thể dùng trong Server Component không?
**Mức độ:** `Mid-level`

Có, định nghĩa Server Action inline với 'use server' ở đầu hàm trong Server Component. Cách này hữu ích cho các hành động đơn giản gắn với một component duy nhất. Để tái sử dụng hàm, hãy dùng file riêng với 'use server' ở trên cùng. Server Actions hoạt động trong cả Server và Client Components.

### #287. Cách xử lý upload file trong Server Action?
**Mức độ:** `Mid-level`

Lấy file từ FormData bằng formData.get('file'). File có kiểu là File (Web API tiêu chuẩn). Sau đó dùng các phương thức File (arrayBuffer, text, stream) để xử lý file, hoặc lưu bằng fs nếu trên Node.js runtime. Kiểm tra kiểu MIME và kích thước để bảo mật.

### #288. Thực hành tốt nhất để xác thực dữ liệu trong Server Action là gì?
**Mức độ:** `Mid-level`

Dùng thư viện xác thực như Zod để phân tích và xác thực dữ liệu FormData trên server. Điều này đảm bảo bảo mật (không bao giờ tin tưởng client) và cung cấp các thông báo lỗi có kiểu. Luôn xác thực phía server dù có xác thực phía client, vì các yêu cầu có thể bị can thiệp.

### #289. Cách tối ưu hiệu suất của Server Action với nhiều mutations?
**Mức độ:** `Mid-level`

Thực thi các mutations độc lập song song với Promise.all thay vì tuần tự với các await liên tiếp. Ví dụ, tạo người dùng và gửi email có thể được thực hiện đồng thời. Chú ý các mutations phụ thuộc phải giữ nguyên thứ tự (ví dụ: tạo user rồi thêm quyền cần ID user).

### #290. Một trang kiểm tra session trước khi render form. Server Action của nó vẫn phải làm gì?
**Mức độ:** `Mid-level`

Server Action là một điểm vào riêng biệt, có thể truy cập bằng một request POST trực tiếp, nên việc kiểm tra khi render trang không bảo vệ được nó. Các action IDs được mã hóa giúp giảm mức độ phơi bày nhưng không phải là ranh giới bảo mật. Hãy xác minh session và quyền của người dùng đối với tài nguyên cụ thể bên trong mọi action.
