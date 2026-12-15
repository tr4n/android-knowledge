# 11. Nền tảng Next.js

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#202** (`Mid-level`) — App Router trong Next.js là gì?
- **#203** (`Mid-level`) — Làm thế nào để tạo route /about trong App Router?
- **#204** (`Mid-level`) — Ở lần tải trang đầu tiên, Client Component được render ở đâu?
- **#205** (`Mid-level`) — Làm thế nào để tạo route động khớp với /posts/42 và /posts/hello trong App Router?
- **#206** (`Mid-level`) — File layout.tsx trong App Router có mục đích gì?
- **#207** (`Mid-level`) — Sự khác biệt giữa page.tsx và route.ts trong App Router là gì?
- **#208** (`Mid-level`) — File loading.tsx trong App Router có mục đích gì?
- **#209** (`Mid-level`) — Route group trong Next.js là gì?
- **#210** (`Mid-level`) — Server Component trong Next.js là gì?
- **#211** (`Mid-level`) — Làm thế nào để chuyển đổi một component thành Client Component trong App Router?
- **#212** (`Mid-level`) — Những tính năng React nào KHÔNG thể dùng trong Server Component?
- **#213** (`Mid-level`) — Server Component có thể import Client Component không?
- **#214** (`Mid-level`) — Client Component có thể import Server Component không?
- **#215** (`Mid-level`) — Lợi ích chính của Server Components là gì?
- **#216** (`Mid-level`) — Làm thế nào để thực hiện data fetching trong Server Component?
- **#217** (`Mid-level`) — Điều gì xảy ra nếu dùng 'use client' trong layout.tsx?
- **#218** (`Mid-level`) — Prop nào mà Server Component KHÔNG thể truyền trực tiếp cho Client Component?
- **#219** (`Mid-level`) — Thực hành tốt nhất để tổ chức Server và Client Components là gì?
- **#220** (`Mid-level`) — Sự khác biệt giữa app/layout.tsx và app/page.tsx là gì?
- **#221** (`Mid-level`) — Làm thế nào để tạo nested layouts trong App Router?
- **#222** (`Mid-level`) — File error.tsx trong App Router có mục đích gì?
- **#223** (`Mid-level`) — Sự khác biệt giữa app/blog/[...slug] và app/blog/[[...slug]] là gì?
- **#224** (`Mid-level`) — Làm thế nào để đảm bảo một module dùng secret của database không bao giờ bị import vào Client Component?
- **#225** (`Mid-level`) — Một trang cần giá trị của ?sort= từ URL. File nào nhận nó dưới dạng prop?
- **#226** (`Mid-level`) — Sự khác biệt giữa layout.tsx và template.tsx trong App Router là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #202. App Router trong Next.js là gì?
**Mức độ:** `Mid-level`

App Router là hệ thống định tuyến mới hơn của Next.js, xây dựng trên thư mục app/ và được giới thiệu trong Next.js 13. Các component là Server Components theo mặc định, và các quy ước file như page.tsx, layout.tsx và loading.tsx định nghĩa từng segment. Pages Router ban đầu vẫn được hỗ trợ và tiếp tục được cải tiến.

### #203. Làm thế nào để tạo route /about trong App Router?
**Mức độ:** `Mid-level`

Trong App Router, mỗi thư mục đại diện cho một segment route. Để tạo /about, tạo app/about/page.tsx. File page.tsx cần thiết để làm cho route có thể truy cập công khai. Không có file này, thư mục chỉ là một segment đường dẫn không có trang hiển thị.

### #204. Ở lần tải trang đầu tiên, Client Component được render ở đâu?
**Mức độ:** `Mid-level`

'use client' không có nghĩa là chỉ chạy trong trình duyệt. Ở lần tải đầu tiên, Next.js render Client Components trên server để gửi HTML nhanh chóng, sau đó React hydrate chúng trong trình duyệt để gắn event handler và state. Ở các lần điều hướng sau, chúng được render hoàn toàn phía client.

### #205. Làm thế nào để tạo route động khớp với /posts/42 và /posts/hello trong App Router?
**Mức độ:** `Mid-level`

Tên thư mục trong dấu ngoặc vuông tạo ra một segment động, nên app/posts/[id]/page.tsx khớp với /posts/42. Từ Next.js 15, params là một Promise: viết const { id } = await params trong Server Component, hoặc use(params) trong Client Component. Truy cập đồng bộ đã bị loại bỏ trong Next.js 16.

### #206. File layout.tsx trong App Router có mục đích gì?
**Mức độ:** `Mid-level`

layout.tsx định nghĩa UI dùng chung cho mọi trang của một segment, như header hoặc sidebar. Nó nhận trang đang hoạt động dưới dạng children và vẫn được mount trong khi người dùng điều hướng giữa các trang đó, nên state của nó được giữ lại. Trạng thái tải và trạng thái lỗi có các file riêng dành cho chúng.

### #207. Sự khác biệt giữa page.tsx và route.ts trong App Router là gì?
**Mức độ:** `Mid-level`

page.tsx export một React component đại diện cho một trang UI có thể truy cập qua URL. route.ts (hoặc route.js) định nghĩa một Route Handler (API endpoint) xử lý các yêu cầu HTTP (GET, POST, v.v.) và trả về dữ liệu JSON. Cả hai không thể cùng tồn tại trong cùng một thư mục.

### #208. File loading.tsx trong App Router có mục đích gì?
**Mức độ:** `Mid-level`

loading.tsx bọc trang trong một ranh giới React Suspense và hiển thị fallback của nó ngay lập tức trong khi nội dung bất đồng bộ của trang đang tải. Chính ranh giới đó cho phép segment stream: các layout dùng chung vẫn tương tác được, và trang thay thế fallback khi dữ liệu của nó sẵn sàng. Bản thân nó không fetch dữ liệu nào.

### #209. Route group trong Next.js là gì?
**Mức độ:** `Mid-level`

Route group sử dụng dấu ngoặc đơn (folder) để tổ chức các route mà không ảnh hưởng đến URL. Ví dụ, app/(marketing)/about tạo ra /about (không phải /marketing/about). Điều này cho phép nhóm các route theo logic, áp dụng các layout cụ thể, hoặc phân tách các phần của app (auth, dashboard, public) mà không làm ô nhiễm URL.

### #210. Server Component trong Next.js là gì?
**Mức độ:** `Mid-level`

Server Component chỉ chạy trên server. Đầu ra của nó là RSC payload, một mô tả gọn nhẹ của cây đã render mà Next.js dùng để tạo HTML ban đầu và cập nhật trang khi điều hướng phía client. Code của nó không bao giờ được hydrate trong trình duyệt, đó là lý do nó có thể đọc trực tiếp database hoặc secret.

### #211. Làm thế nào để chuyển đổi một component thành Client Component trong App Router?
**Mức độ:** `Mid-level`

Directive 'use client' phải nằm ở ngay đầu file, trước mọi import. Nó đánh dấu một ranh giới trong đồ thị module: file này và các module nó import sẽ vào bundle phía client và được hydrate trong trình duyệt. Tên thư mục và phần mở rộng file không đóng vai trò gì ở đây.

### #212. Những tính năng React nào KHÔNG thể dùng trong Server Component?
**Mức độ:** `Mid-level`

Server Components không thể dùng React hooks (useState, useEffect, useContext, v.v.) hay các sự kiện trình duyệt (onClick, onChange). Cũng không thể dùng các thư viện chỉ cho trình duyệt hoặc truy cập API trình duyệt (window, localStorage). Trong những trường hợp này, phải dùng Client Component với 'use client'.

### #213. Server Component có thể import Client Component không?
**Mức độ:** `Mid-level`

Có. Server Component có thể import và render một Client Component, và đây là pattern thông thường: phần server fetch dữ liệu và truyền nó dưới dạng props cho phần client, phần này xử lý tương tác trong trình duyệt.

### #214. Client Component có thể import Server Component không?
**Mức độ:** `Mid-level`

Không, Client Component không thể trực tiếp import Server Component. Tuy nhiên, nó có thể nhận Server Component qua props (pattern children hoặc slot props). Hạn chế này duy trì sự phân tách giữa code server và client, và tối ưu hóa bundle JavaScript gửi đến client.

### #215. Lợi ích chính của Server Components là gì?
**Mức độ:** `Mid-level`

Server Components không được hydrate, nên code của chúng và các dependency của chúng, như markdown parser hay thư viện xử lý ngày tháng, ở lại trên server và không bao giờ vào bundle phía client. Ít JavaScript phải tải, phân tích và thực thi hơn đồng nghĩa với tương tác nhanh hơn, đặc biệt trên thiết bị tầm thấp.

### #216. Làm thế nào để thực hiện data fetching trong Server Component?
**Mức độ:** `Mid-level`

Trong Server Component, sử dụng trực tiếp await fetch() hoặc truy vấn database trong thân component async. Không cần useEffect, useState hoặc các thư viện như React Query. Component trở thành hàm async và Next.js tự động chờ dữ liệu được tải trước khi render HTML.

### #217. Điều gì xảy ra nếu dùng 'use client' trong layout.tsx?
**Mức độ:** `Mid-level`

'use client' đánh dấu một ranh giới trong đồ thị module: layout và mọi thứ nó import sẽ vào bundle phía client. Các trang không được layout import mà được truyền vào dưới dạng children, nên chúng vẫn được render như Server Components. Chỉ code riêng của layout và các import của nó được gửi xuống trình duyệt.

### #218. Prop nào mà Server Component KHÔNG thể truyền trực tiếp cho Client Component?
**Mức độ:** `Mid-level`

Props đi từ server sang client phải được React serialize được. Điều này vượt ra ngoài JSON: Date, Map, Set, BigInt, promise và phần tử JSX đều được hỗ trợ. Một hàm thông thường định nghĩa trên server không thể serialize, trừ khi nó là Server Function được đánh dấu bằng 'use server', nên các event handler phải nằm trong Client Component.

### #219. Thực hành tốt nhất để tổ chức Server và Client Components là gì?
**Mức độ:** `Mid-level`

Giữ các component là Server Components theo mặc định và thêm 'use client' ở vị trí thấp nhất có thể trong cây. Một trang sản phẩm có thể ở lại trên server, chỉ có nút Thêm vào giỏ hàng trở thành Client Component. Ít code phải gửi và hydrate hơn, và việc truy cập dữ liệu vẫn ở trên server, gần nguồn dữ liệu.

### #220. Sự khác biệt giữa app/layout.tsx và app/page.tsx là gì?
**Mức độ:** `Mid-level`

app/layout.tsx là Root Layout bao bọc TOÀN BỘ ứng dụng (bắt buộc, phải chứa <html> và <body>). app/page.tsx là trang chủ tương ứng với route /. Layout tồn tại qua các lần điều hướng trong khi page.tsx tải lại. Một layout nhận children (các trang) như một prop và bao bọc chúng bằng các phần tử chung.

### #221. Làm thế nào để tạo nested layouts trong App Router?
**Mức độ:** `Mid-level`

Tạo file layout.tsx trong mỗi segment route cần một layout cụ thể. Ví dụ, app/dashboard/layout.tsx chỉ bao bọc các trang /dashboard/*. Layouts tự động lồng vào nhau: app/layout.tsx bao bọc app/dashboard/layout.tsx, cái này bao bọc app/dashboard/page.tsx. Mỗi layout nhận children (layout/trang con) như một prop.

### #222. File error.tsx trong App Router có mục đích gì?
**Mức độ:** `Mid-level`

error.tsx bọc route segment trong một React error boundary và hiển thị UI của nó khi render thất bại. Bắt buộc phải là Client Component. Trong Next.js 16, nó nhận error, có kiểu unknown, cùng với retry, hàm fetch lại dữ liệu và render lại, và reset, hàm xóa trạng thái lỗi và render lại mà không fetch lại dữ liệu.

### #223. Sự khác biệt giữa app/blog/[...slug] và app/blog/[[...slug]] là gì?
**Mức độ:** `Mid-level`

Cả hai dạng catch-all đều gom các segment còn lại vào params.slug dưới dạng mảng, nên /blog/2024/post cho ra ['2024', 'post']. Chỉ dạng tùy chọn với dấu ngoặc vuông đôi mới khớp thêm route cha: với [...slug], request đến /blog không được trang đó xử lý.

### #224. Làm thế nào để đảm bảo một module dùng secret của database không bao giờ bị import vào Client Component?
**Mức độ:** `Mid-level`

Import server-only gây ra lỗi lúc build ngay khi một Client Component import module đó. 'use server' làm việc khác: nó expose các hàm async thành Server Functions có thể gọi từ client. NEXT_PUBLIC_ làm điều ngược lại với việc che giấu: chỉ các biến có tiền tố này mới được đưa vào bundle phía client.

### #225. Một trang cần giá trị của ?sort= từ URL. File nào nhận nó dưới dạng prop?
**Mức độ:** `Mid-level`

Chỉ page.tsx nhận searchParams, dưới dạng Promise từ Next.js 15. Layout không nhận được nó vì layout không được render lại khi chỉ query string thay đổi trong lúc điều hướng, nên có thể hiển thị một giá trị cũ. Một Client Component nằm sâu hơn trong cây có thể đọc query bằng useSearchParams.

### #226. Sự khác biệt giữa layout.tsx và template.tsx trong App Router là gì?
**Mức độ:** `Mid-level`

layout.tsx tồn tại qua các lần điều hướng và duy trì trạng thái của nó (không remount). template.tsx tạo một instance mới trên mỗi lần điều hướng, reset state và effects. Dùng template.tsx khi muốn chạy lại useEffect hoặc reset form mỗi khi thay đổi trang. Dùng layout.tsx mặc định để bảo toàn state (vd: vị trí scroll trong sidebar).
