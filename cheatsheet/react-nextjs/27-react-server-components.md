# 27. React Server Components

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 26
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 26
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#537** (`Senior`) — Khi điều hướng phía client trong App Router, server gửi gì cho các Server Components của route mới?
- **#538** (`Senior`) — Cách khai báo một Client Component trong React?
- **#539** (`Senior`) — Ở lần tải đầu tiên của một trang App Router, Client Component được render ở đâu?
- **#540** (`Senior`) — Điều nào sau đây không dùng được bên trong Server Component?
- **#541** (`Senior`) — Cách thực hiện data fetching trong Server Component?
- **#542** (`Senior`) — Tập giá trị nào dưới đây đều có thể truyền dưới dạng props từ Server Component sang Client Component?
- **#543** (`Senior`) — Ưu điểm hiệu năng chính của Server Components là gì?
- **#544** (`Senior`) — Làm sao đảm bảo một module đọc API key bí mật không bao giờ có thể bị import vào Client Component?
- **#545** (`Senior`) — Một Server Component bắt đầu một query chậm mà không await và truyền promise cho một Client Component. Client Component đọc kết quả bằng cách nào?
- **#546** (`Senior`) — Server Component render một Client Component như thế nào?
- **#547** (`Senior`) — Một Server Function xóa người dùng chỉ được gọi từ trang admin. Tại sao nó vẫn phải tự kiểm tra quyền?
- **#548** (`Senior`) — Điều gì xảy ra nếu một hàm được truyền dưới dạng prop từ Server Component sang Client Component?
- **#549** (`Senior`) — Ưu điểm của việc truy cập trực tiếp cơ sở dữ liệu trong Server Component là gì?
- **#550** (`Senior`) — Cách xử lý lỗi trong Server Component bất đồng bộ?
- **#551** (`Senior`) — Bên trong một Client Component, làm sao render một Server Component mà vẫn giữ nó trên server?
- **#552** (`Senior`) — Vai trò của directive 'use server' là gì?
- **#553** (`Senior`) — Cách tối ưu data fetching với nhiều Server Components?
- **#554** (`Senior`) — Từ React 19.3, Server Components có thể làm gì với React Context?
- **#555** (`Senior`) — Cách xử lý sự kiện người dùng trong kiến trúc RSC?
- **#556** (`Senior`) — So với một SPA render phía client, Server Components thay đổi gì cho SEO?
- **#557** (`Senior`) — Làm sao stream các phần chậm của một trang được render bằng Server Components?
- **#558** (`Senior`) — Khác biệt cốt lõi giữa SSR truyền thống và Server Components là gì?
- **#559** (`Senior`) — Cách chia sẻ code giữa Server và Client Components?
- **#560** (`Senior`) — Một hàm database được bọc trong React cache() được gọi với cùng tham số trong hai request khác nhau của người dùng. Điều gì xảy ra?
- **#561** (`Senior`) — Cách xử lý cookies và headers trong Server Component?
- **#562** (`Senior`) — Một ứng dụng React lớn render phía client chuyển sang Next.js App Router. Hướng dẫn migration của Next.js khuyến nghị bước đầu tiên nào?

---

## Câu hỏi & Câu trả lời nhanh

### #537. Khi điều hướng phía client trong App Router, server gửi gì cho các Server Components của route mới?
**Mức độ:** `Senior`

Server Components được render thành RSC payload, một cây serialize gọn nhẹ chứa output của chúng, các placeholder và tham chiếu file cho Client Components, cùng các props truyền vào chúng. Nó được dùng để prerender HTML ở lần tải đầu tiên và, ở các lần điều hướng sau, để cập nhật DOM mà không cần tải lại toàn bộ trang. Mã nguồn của chúng không bao giờ đến trình duyệt.

### #538. Cách khai báo một Client Component trong React?
**Mức độ:** `Senior`

Directive 'use client' đặt ở đầu file cho biết component và tất cả các component con được import là Client Components. Directive này đánh dấu ranh giới giữa code server và client. Không có directive này, các component mặc định là Server Components trong các framework hỗ trợ RSC như Next.js App Router.

### #539. Ở lần tải đầu tiên của một trang App Router, Client Component được render ở đâu?
**Mức độ:** `Senior`

'use client' nghĩa là code của component được gửi đến trình duyệt, chứ không phải nó bỏ qua server. Ở lần tải đầu tiên, Next.js prerender Client Components thành HTML, rồi React hydrate chúng để gắn các event handler. Vì vậy, các APIs chỉ có trên trình duyệt như window phải nằm trong effect hoặc event handler.

### #540. Điều nào sau đây không dùng được bên trong Server Component?
**Mức độ:** `Senior`

useState chỉ có ý nghĩa khi component có thể re-render sau một lần cập nhật, còn Server Component chỉ render một lần cho mỗi request và không có instance nào phía client. Server Components vẫn có thể đọc file bằng fs, render Suspense boundary và gắn form với Server Functions, đó là lý do chúng đảm nhận dữ liệu và layout, còn Client Components giữ state.

### #541. Cách thực hiện data fetching trong Server Component?
**Mức độ:** `Senior`

Server Component có thể là một hàm async và await dữ liệu trực tiếp trong thân của nó, kể cả các lệnh gọi database, mà không cần hook nào. useEffect chỉ chạy trên trình duyệt sau khi component mount, còn getServerSideProps thuộc về Pages Router, không phải Server Components trong App Router.

### #542. Tập giá trị nào dưới đây đều có thể truyền dưới dạng props từ Server Component sang Client Component?
**Mức độ:** `Senior`

React serialize các props này bằng một định dạng phong phú hơn JSON: kiểu nguyên thủy bao gồm bigint, Date, Map, Set, typed array, đối tượng thuần, Promise và phần tử JSX đều có thể đi qua ranh giới. Instance của class tự định nghĩa, đối tượng có prototype null và symbol không được đăng ký bằng Symbol.for sẽ bị từ chối.

### #543. Ưu điểm hiệu năng chính của Server Components là gì?
**Mức độ:** `Senior`

Code của Server Component và các dependency của nó, như thư viện markdown hay xử lý ngày tháng, ở lại trên server: trình duyệt nhận output đã render của chúng trong RSC payload, không phải JavaScript của chúng. Server Components không bao giờ được hydrate, nên phía client phải tải, phân tích và thực thi ít code hơn.

### #544. Làm sao đảm bảo một module đọc API key bí mật không bao giờ có thể bị import vào Client Component?
**Mức độ:** `Senior`

Import server-only khiến Next.js báo lỗi khi build nếu một Client Component import module đó, nên một sai sót không thể làm lộ code server. 'use server' làm việc khác: nó biến các export async của module thành Server Functions mà client có thể gọi. Phần mở rộng file không có ý nghĩa gì ở đây, còn cache() chỉ memoize.

### #545. Một Server Component bắt đầu một query chậm mà không await và truyền promise cho một Client Component. Client Component đọc kết quả bằng cách nào?
**Mức độ:** `Senior`

Promise là props có thể serialize, nên server có thể gửi trang mà không phải chờ và để client chờ thay. use() suspend Client Component cho đến khi giá trị đến, và Suspense boundary gần nhất hiển thị fallback trong lúc đó. Client Components không thể là async, còn cache() memoize hàm chứ không unwrap promise.

### #546. Server Component render một Client Component như thế nào?
**Mức độ:** `Senior`

Server Component import Client Component như mọi module khác và render nó, miễn là props có thể serialize. Suspense là tùy chọn, file 'use server' chỉ được export các Server Functions async chứ không phải component, và Server Components không thể tạo Context để chia sẻ dữ liệu.

### #547. Một Server Function xóa người dùng chỉ được gọi từ trang admin. Tại sao nó vẫn phải tự kiểm tra quyền?
**Mức độ:** `Senior`

Khi một Server Function được dùng từ client, Next.js expose nó qua một endpoint POST, và bất kỳ ai cũng có thể tự tạo request đó bên ngoài UI của bạn. Ẩn nút bấm hay kiểm tra quyền truy cập trong trang không bảo vệ được nó, nên mỗi Server Function phải xác minh session và quyền của người dùng trước khi thực hiện.

### #548. Điều gì xảy ra nếu một hàm được truyền dưới dạng prop từ Server Component sang Client Component?
**Mức độ:** `Senior`

Truyền hàm dưới dạng prop giữa Server và Client Components gây ra lỗi vì hàm không thể serialize để truyền qua mạng. Để truyền logic, phải dùng Server Actions với directive 'use server', hoặc định nghĩa hàm trực tiếp trong Client Component. Giới hạn này duy trì sự phân tách rõ ràng giữa server và client.

### #549. Ưu điểm của việc truy cập trực tiếp cơ sở dữ liệu trong Server Component là gì?
**Mức độ:** `Senior`

Truy cập trực tiếp cơ sở dữ liệu từ Server Component loại bỏ nhu cầu lớp API trung gian, giảm độ trễ và đơn giản hóa kiến trúc. Bí mật kết nối vẫn ở server không có nguy cơ lộ. Cách tiếp cận này cũng cho phép các truy vấn được tối ưu hóa và sử dụng ORM đầy đủ mà không làm tăng bundle client.

### #550. Cách xử lý lỗi trong Server Component bất đồng bộ?
**Mức độ:** `Senior`

Server Components bất đồng bộ có thể dùng try/catch tiêu chuẩn để xử lý lỗi trong quá trình data fetching. Next.js cũng cung cấp error.tsx để tạo Error Boundaries ở cấp route, tự động bắt lỗi của Server Components. Cách tiếp cận này cho phép xử lý lỗi một cách duyên dáng với UI fallback tùy chỉnh.

### #551. Bên trong một Client Component, làm sao render một Server Component mà vẫn giữ nó trên server?
**Mức độ:** `Senior`

Một Server Component được truyền dưới dạng children hoặc một prop khác sẽ được Server Component cha của nó render trên server, và Client Component chỉ nhận output đã render. Lazy loading và Suspense không thay đổi nơi component chạy, còn 'use server' đánh dấu Server Functions, không phải component.

### #552. Vai trò của directive 'use server' là gì?
**Mức độ:** `Senior`

Directive 'use server' đánh dấu các Server Functions: hàm async chạy trên server và có thể được gọi từ Client Components hoặc dùng làm action của form. Nó có thể đặt ở đầu một hàm async riêng lẻ hoặc ở đầu file để đánh dấu tất cả các export của file. Nó không bao giờ biến một component thành Server Component.

### #553. Cách tối ưu data fetching với nhiều Server Components?
**Mức độ:** `Senior`

Next.js memoize các lệnh gọi fetch() GET giống nhau trong cây component, nên nhiều component có thể yêu cầu cùng một URL mà chỉ một request được gửi đi. Với các lệnh gọi database hoặc ORM, bọc hàm trong React cache() cho cùng hiệu quả loại bỏ trùng lặp. Khi đó mỗi component có thể tự lấy dữ liệu nó cần thay vì truyền props qua nhiều tầng.

### #554. Từ React 19.3, Server Components có thể làm gì với React Context?
**Mức độ:** `Senior`

Server Components không thể tạo hoặc đọc Context, vì đây là tính năng phía client. Từ React 19.3, chúng có thể import một Context từ module 'use client' và render nó trực tiếp kèm một value, không cần component Provider bọc ngoài. Các Client Components bên dưới sau đó đọc nó bằng use hoặc useContext.

### #555. Cách xử lý sự kiện người dùng trong kiến trúc RSC?
**Mức độ:** `Senior`

Các sự kiện người dùng như onClick, onChange yêu cầu Client Components vì cần JavaScript phía client. Chiến lược là tạo các Client Components tương tác nhỏ (nút, form) giao tiếp với server qua Server Actions hoặc API routes. Cách tiếp cận này giảm thiểu JavaScript client trong khi vẫn duy trì tính tương tác cần thiết.

### #556. So với một SPA render phía client, Server Components thay đổi gì cho SEO?
**Mức độ:** `Senior`

Một SPA render phía client gửi đi một khung HTML gần như rỗng và dựa vào việc crawler chạy JavaScript để thấy nội dung. Với Server Components, response đầu tiên đã chứa nội dung được render. SSR truyền thống cũng mang lại lợi ích tương tự, nên lợi ích đến từ việc render trên server, không phải chỉ riêng RSC.

### #557. Làm sao stream các phần chậm của một trang được render bằng Server Components?
**Mức độ:** `Senior`

Mỗi Suspense boundary là một đơn vị streaming: server gửi shell kèm fallback ngay lập tức, rồi stream nội dung của boundary khi các component async bên trong resolve. File loading.js làm điều tương tự cho cả một route segment bằng cách bọc page trong Suspense. Client Components và effect không stream dữ liệu server.

### #558. Khác biệt cốt lõi giữa SSR truyền thống và Server Components là gì?
**Mức độ:** `Senior`

SSR truyền thống render HTML trên server, rồi gửi code của mọi component để trình duyệt có thể hydrate toàn bộ cây. Server Components render thành RSC payload và code của chúng không bao giờ đến trình duyệt; chỉ Client Components được hydrate. Hai cách này kết hợp với nhau: Next.js dùng output RSC để prerender HTML đầu tiên.

### #559. Cách chia sẻ code giữa Server và Client Components?
**Mức độ:** `Senior`

Code dùng chung phải được đặt trong các module riêng biệt không có directive 'use client' hoặc 'use server'. Hàm tiện ích thuần túy, kiểu TypeScript và hằng số có thể được import tự do trong cả hai loại component. Tránh bao gồm code dành riêng cho client (DOM API) hoặc server (Node API) trong các module dùng chung này.

### #560. Một hàm database được bọc trong React cache() được gọi với cùng tham số trong hai request khác nhau của người dùng. Điều gì xảy ra?
**Mức độ:** `Senior`

React cache() chỉ memoize trong vòng đời của một request server: các component được render cho request đó dùng chung một kết quả, và memo bị loại bỏ sau đó. Muốn chia sẻ kết quả giữa các request hoặc người dùng thì cần một cache bền vững như directive 'use cache' của Next.js.

### #561. Cách xử lý cookies và headers trong Server Component?
**Mức độ:** `Senior`

Trong App Router, cookies() và headers() từ 'next/headers' đọc request đến trên server, không bao giờ trên trình duyệt. Từ Next.js 15, chúng trả về promise và phải được await, và Next.js 16 đã loại bỏ truy cập đồng bộ. cookies() cũng hoạt động trong Server Functions và Route Handlers, nơi có thể set cookie.

### #562. Một ứng dụng React lớn render phía client chuyển sang Next.js App Router. Hướng dẫn migration của Next.js khuyến nghị bước đầu tiên nào?
**Mức độ:** `Senior`

Các hướng dẫn migration của Next.js trước tiên cho ứng dụng hiện có chạy dưới dạng SPA chỉ phía client, giữ nguyên router hiện tại, để giảm sự cố và merge conflict. Chỉ sau đó các team mới chuyển các route sang App Router, vốn mang lại streaming server rendering và Server Components, mỗi lần một thay đổi.
