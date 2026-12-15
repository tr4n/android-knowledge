# 15. Định tuyến & Điều hướng trong Next.js

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#291** (`Mid-level`) — Cú pháp để tạo route động trong Next.js App Router là gì?
- **#292** (`Mid-level`) — Vai trò chính của component Link trong Next.js là gì?
- **#293** (`Mid-level`) — Cách truy cập tham số route động trong Server Component như thế nào?
- **#294** (`Mid-level`) — Lợi ích chính của route groups trong Next.js là gì?
- **#295** (`Mid-level`) — Sự khác biệt giữa useRouter và usePathname là gì?
- **#296** (`Mid-level`) — Cú pháp [...slug] đại diện cho điều gì trong một route Next.js?
- **#297** (`Mid-level`) — Cách buộc tải lại toàn bộ trang với Next.js như thế nào?
- **#298** (`Mid-level`) — Sự khác biệt giữa router.push và router.replace là gì?
- **#299** (`Mid-level`) — Cách tắt prefetching cho một liên kết cụ thể như thế nào?
- **#300** (`Mid-level`) — Cú pháp để tạo route catch-all tùy chọn là gì?
- **#301** (`Mid-level`) — Một Client Component lồng bên trong page đọc query string hiện tại như thế nào?
- **#302** (`Mid-level`) — Vai trò của file layout.tsx trong một route là gì?
- **#303** (`Mid-level`) — Khi nào nên dùng redirect() thay vì router.push()?
- **#304** (`Mid-level`) — Trong Next.js 16, tại sao mỗi slot của parallel route đều phải có file default.js?
- **#305** (`Mid-level`) — Sự khác biệt giữa layout và template là gì?
- **#306** (`Mid-level`) — Cách xử lý các trang 404 tùy chỉnh trong Next.js App Router như thế nào?
- **#307** (`Mid-level`) — Vai trò của parallel routes trong Next.js là gì?
- **#308** (`Mid-level`) — Intercepting routes hoạt động như thế nào trong Next.js?
- **#309** (`Mid-level`) — Quy ước để chặn một route ở cấp parent là gì?
- **#310** (`Mid-level`) — Cách xử lý điều hướng lập trình với query parameters như thế nào?
- **#311** (`Mid-level`) — Tác động của router.refresh() đối với trang hiện tại là gì?
- **#312** (`Mid-level`) — Làm thế nào để hiển thị một ảnh trong modal khi điều hướng phía client, nhưng khi truy cập trực tiếp URL của ảnh thì render trang đầy đủ?

---

## Câu hỏi & Câu trả lời nhanh

### #291. Cú pháp để tạo route động trong Next.js App Router là gì?
**Mức độ:** `Mid-level`

Các route động trong Next.js App Router sử dụng dấu ngoặc vuông để định nghĩa các đoạn URL biến đổi. Ví dụ, [id] tạo một route bắt bất kỳ giá trị nào ở vị trí đó trong URL. Giá trị này sau đó có thể truy cập qua các tham số của trang. Quy ước này cho phép tạo các trang chung thích ứng với nội dung khác nhau mà không cần tạo file riêng cho mỗi biến thể.

### #292. Vai trò chính của component Link trong Next.js là gì?
**Mức độ:** `Mid-level`

Component Link là phần tử điều hướng được khuyến nghị trong Next.js. Nó tự động prefetch các route hiển thị trong viewport và cho phép điều hướng phía client mà không cần tải lại toàn bộ trang. Khác với thẻ a thông thường, Link duy trì trạng thái ứng dụng và cung cấp các chuyển đổi mượt mà giữa các trang, cải thiện đáng kể trải nghiệm người dùng và hiệu suất.

### #293. Cách truy cập tham số route động trong Server Component như thế nào?
**Mức độ:** `Mid-level`

Từ Next.js 15, page hoặc layout nhận params dưới dạng promise, và Next.js 16 đã loại bỏ hoàn toàn việc truy cập đồng bộ. Trong một Server Component async, bạn viết const { id } = await params. useParams là hook phía client, getServerSideProps thuộc về Pages Router, và window không tồn tại trên server.

### #294. Lợi ích chính của route groups trong Next.js là gì?
**Mức độ:** `Mid-level`

Route groups cho phép tổ chức các route một cách logic mà không ảnh hưởng đến cấu trúc URL. Bằng cách sử dụng dấu ngoặc đơn như (auth) hoặc (dashboard), có thể nhóm các route chia sẻ cùng logic hoặc layout mà không thêm các đoạn URL bổ sung. Điều này cải thiện khả năng bảo trì mã bằng cách phân tách rõ ràng các phần khác nhau của ứng dụng.

### #295. Sự khác biệt giữa useRouter và usePathname là gì?
**Mức độ:** `Mid-level`

useRouter là một hook cung cấp các phương thức điều hướng lập trình như push, replace hoặc refresh. usePathname chỉ trả về đường dẫn URL hiện tại dưới dạng chuỗi. usePathname nhẹ hơn và phù hợp khi chỉ cần đọc đường dẫn hiện tại, trong khi useRouter cần thiết để thực hiện điều hướng hoặc thao tác lịch sử trình duyệt.

### #296. Cú pháp [...slug] đại diện cho điều gì trong một route Next.js?
**Mức độ:** `Mid-level`

Cú pháp [...slug] tạo một route catch-all bắt tất cả các đoạn URL còn lại trong một mảng. Ví dụ, /blog/2024/january/article sẽ khớp với slug là ['2024', 'january', 'article']. Cách tiếp cận này lý tưởng để tạo các cấu trúc URL linh hoạt như hệ thống tài liệu hoặc danh mục lồng nhau nơi số lượng đoạn có thể thay đổi.

### #297. Cách buộc tải lại toàn bộ trang với Next.js như thế nào?
**Mức độ:** `Mid-level`

Để buộc tải lại toàn bộ trang bỏ qua điều hướng phía client của Next.js, sử dụng window.location.href hoặc window.location.assign. Các phương thức trình duyệt gốc này kích hoạt tải lại hoàn toàn, hữu ích trong các trường hợp cụ thể như sau khi thay đổi cấu hình lớn hoặc để thoát khỏi ngữ cảnh SPA. Trong hầu hết các trường hợp, router.push hoặc router.refresh là đủ.

### #298. Sự khác biệt giữa router.push và router.replace là gì?
**Mức độ:** `Mid-level`

router.push thêm một mục mới vào lịch sử điều hướng, cho phép người dùng quay lại bằng nút back. router.replace sửa đổi mục hiện tại mà không thêm mục mới, ngăn quay lại trang trước. router.replace phù hợp để chuyển hướng sau khi gửi form hoặc các trang trung gian mà người dùng không nên truy cập lại.

### #299. Cách tắt prefetching cho một liên kết cụ thể như thế nào?
**Mức độ:** `Mid-level`

Component Link của Next.js tự động prefetch các route theo mặc định. Để tắt hành vi này trên một liên kết cụ thể, chỉ cần truyền prop prefetch là false. Điều này có thể hữu ích cho các route nặng, liên kết bên ngoài hoặc các trang hiếm khi được truy cập nơi prefetching sẽ lãng phí băng thông mà không mang lại lợi ích thực sự cho người dùng.

### #300. Cú pháp để tạo route catch-all tùy chọn là gì?
**Mức độ:** `Mid-level`

Cú pháp [[...slug]] với dấu ngoặc kép tạo một route catch-all tùy chọn cũng khớp với route không có tham số. Ví dụ, /blog/[[...slug]] sẽ khớp cả /blog (slug trống) và /blog/2024/article (slug có giá trị). Cách tiếp cận này lý tưởng cho các trang có thể hoạt động với hoặc không có tham số bổ sung, như trang blog liệt kê tất cả bài viết hoặc lọc theo danh mục.

### #301. Một Client Component lồng bên trong page đọc query string hiện tại như thế nào?
**Mức độ:** `Mid-level`

useSearchParams trả về một URLSearchParams chỉ đọc, được cập nhật khi điều hướng phía client. Chỉ các page component mới nhận prop searchParams, dưới dạng promise, nên một component nằm sâu hơn trong cây không nhận được nó. useRouter từ next/navigation không có trường query, và useParams chỉ trả về các đoạn URL động như [id].

### #302. Vai trò của file layout.tsx trong một route là gì?
**Mức độ:** `Mid-level`

File layout.tsx định nghĩa giao diện người dùng chung cho một route và tất cả các route con của nó. Nó tự động bọc các trang con thông qua prop children và bảo tồn trạng thái của mình trong quá trình điều hướng, tránh các lần re-render không cần thiết. Layouts lý tưởng cho các phần tử cố định như headers, sidebars hoặc contexts cần được chia sẻ giữa nhiều trang trong cùng một phần.

### #303. Khi nào nên dùng redirect() thay vì router.push()?
**Mức độ:** `Mid-level`

redirect() hoạt động khi render Server Components hoặc Client Components, trong Server Functions và trong Route Handlers. Nó ném ra một lỗi để dừng việc render và không được hỗ trợ bên trong event handler, vì vậy trong onClick bạn dùng router.push() từ useRouter. redirect() cũng chấp nhận các URLs tuyệt đối, nên không chỉ giới hạn ở các đường dẫn nội bộ.

### #304. Trong Next.js 16, tại sao mỗi slot của parallel route đều phải có file default.js?
**Mức độ:** `Mid-level`

Khi điều hướng phía client, một slot giữ nguyên trang đang active trước đó dù trang đó không khớp với URL mới. Sau khi refresh, Next.js không thể khôi phục trạng thái đó, nên nó render default.js cho các slot không khớp. Từ Next.js 16, build sẽ thất bại nếu một slot thiếu file này; hãy trả về null hoặc gọi notFound() để giữ hành vi cũ.

### #305. Sự khác biệt giữa layout và template là gì?
**Mức độ:** `Mid-level`

Layouts bảo tồn trạng thái của họ và không re-mount trong quá trình điều hướng giữa các trang con, tối ưu hóa hiệu suất. Templates re-mount trong mỗi lần điều hướng, tạo một phiên bản component mới. Templates phù hợp khi cần đặt lại trạng thái mỗi khi thay đổi trang, chẳng hạn cho các animation nhập, form cần trống hoặc các hiệu ứng phải phát lại có hệ thống.

### #306. Cách xử lý các trang 404 tùy chỉnh trong Next.js App Router như thế nào?
**Mức độ:** `Mid-level`

File not-found.tsx được render khi notFound() được gọi trong segment của nó, và file gốc app/not-found.tsx còn xử lý mọi URL không khớp với route nào. File pages/404 thuộc về Pages Router, còn root layout hay next.config.js đều không định nghĩa UI 404.

### #307. Vai trò của parallel routes trong Next.js là gì?
**Mức độ:** `Mid-level`

Parallel routes cho phép render đồng thời nhiều trang trong cùng một layout sử dụng các slot được đặt tên với cú pháp @folder. Ví dụ, @dashboard và @analytics có thể được render cạnh nhau trong layout cha. Mỗi slot có thể có xử lý lỗi, tải và điều hướng độc lập riêng của mình. Cách tiếp cận này lý tưởng cho các giao diện phức tạp như dashboards với nhiều phần độc lập.

### #308. Intercepting routes hoạt động như thế nào trong Next.js?
**Mức độ:** `Mid-level`

Intercepting routes cho phép chặn điều hướng và hiển thị nội dung khác trong khi giữ URL đích trong thanh địa chỉ. Chúng sử dụng quy ước (.) cho các cấp thư mục. Ví dụ, (.)photo chặn /photo từ cùng cấp độ. Kỹ thuật này hoàn hảo cho các modal hiển thị nội dung mà không rời khỏi ngữ cảnh hiện tại, trong khi cho phép chia sẻ URL và tải lại trực tiếp đến trang đầy đủ.

### #309. Quy ước để chặn một route ở cấp parent là gì?
**Mức độ:** `Mid-level`

Để chặn một route ở cấp thư mục cha, Next.js sử dụng quy ước (..). Ví dụ, nếu cấu trúc là /app/feed/(..)photo, điều này chặn route /photo từ thư mục feed. Các quy ước là (.) cho cùng cấp, (..) cho cha, (...) cho gốc app. Cú pháp này được lấy cảm hứng từ các đường dẫn tương đối của hệ thống file và cho phép các lần chặn linh hoạt ở các cấp độ cây khác nhau.

### #310. Cách xử lý điều hướng lập trình với query parameters như thế nào?
**Mức độ:** `Mid-level`

Để điều hướng với query parameters sử dụng useRouter, cần xây dựng URL đầy đủ bao gồm các tham số trong chuỗi được truyền vào router.push. Ví dụ, router.push('/search?q=nextjs&category=docs'). URLSearchParams cũng có thể được sử dụng để xây dựng query string theo chương trình và nối vào đường dẫn. Cách tiếp cận này đảm bảo mã hóa đúng các ký tự đặc biệt.

### #311. Tác động của router.refresh() đối với trang hiện tại là gì?
**Mức độ:** `Mid-level`

router.refresh() buộc tải lại Server Components trên route hiện tại mà không thay đổi URL hoặc mất trạng thái Client Component hay trình duyệt. Phương thức này kích hoạt một yêu cầu mới đến server để lấy dữ liệu mới và re-render Server Components. Điều này hữu ích sau các thay đổi dữ liệu để hiển thị ngay lập tức các thay đổi mà không cần điều hướng đầy đủ hoặc tải lại trang.

### #312. Làm thế nào để hiển thị một ảnh trong modal khi điều hướng phía client, nhưng khi truy cập trực tiếp URL của ảnh thì render trang đầy đủ?
**Mức độ:** `Mid-level`

Slot @modal được render cạnh children trong layout cha, và intercepting route bên trong nó bắt điều hướng phía client để hiển thị modal trong khi URL thay đổi. Khi refresh hoặc truy cập trực tiếp thì không có việc chặn, nên trang thật được render. Route group chỉ dùng để tổ chức file, còn rewrite trong proxy không thể giữ trang hiện tại ở bên dưới.
