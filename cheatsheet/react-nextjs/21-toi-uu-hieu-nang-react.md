# 21. Tối ưu hiệu năng React

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#411** (`Senior`) — Một ô tìm kiếm lọc một danh sách có re-render chậm, và việc gõ phím bị giật lag. Cách nào giữ cho ô input phản hồi nhanh mà không cần debounce?
- **#412** (`Senior`) — Sự khác biệt chính giữa useMemo và useCallback là gì?
- **#413** (`Senior`) — Trong trường hợp nào việc sử dụng React.memo có thể phản tác dụng?
- **#414** (`Senior`) — Tại sao nên sử dụng useCallback cho hàm được truyền dưới dạng prop cho component đã được memoize bằng React.memo?
- **#415** (`Senior`) — Lợi thế chính của code splitting với React.lazy là gì?
- **#416** (`Senior`) — Cú pháp đúng để sử dụng React.lazy với Suspense là gì?
- **#417** (`Senior`) — Một component cha giữ state thay đổi thường xuyên và render một cây con tốn kém không dùng đến state đó. Không dùng API memoization nào, làm thế nào để ngăn cây con đó re-render?
- **#418** (`Senior`) — Khi nào nên sử dụng useMemo để tối ưu một phép tính?
- **#419** (`Senior`) — Chiến lược code splitting nào được khuyến nghị cho các route trong ứng dụng React?
- **#420** (`Senior`) — React.memo so sánh props theo mặc định như thế nào?
- **#421** (`Senior`) — Phương pháp tốt nhất để tối ưu component danh sách với hàng trăm phần tử là gì?
- **#422** (`Senior`) — Một developer gọi lazy() bên trong thân component để chỉ tải biểu đồ khi cần. Điều gì xảy ra ở mỗi lần component đó re-render?
- **#423** (`Senior`) — Tác động của dependencies đối với useCallback và useMemo là gì?
- **#424** (`Senior`) — Trong một SPA React render phía client, một JavaScript bundle lớn khiến main thread bận rộn rất lâu sau lần paint đầu tiên. Core Web Vital hiện hành nào phản ánh rõ nhất việc phản hồi chậm với các cú click và thao tác gõ phím?
- **#425** (`Senior`) — Với React DevTools Profiler, làm thế nào để kiểm tra một component có render quá thường xuyên trong một tương tác hay không?
- **#426** (`Senior`) — Tại sao nên tránh rút ra kết luận về hiệu suất từ các số đo thời gian lấy trong chế độ development của React?
- **#427** (`Senior`) — Pattern nào tối ưu Context API để tránh các re-render không cần thiết?
- **#428** (`Senior`) — Làm thế nào để tối ưu animation và transition nhằm tránh re-render tốn kém?
- **#429** (`Senior`) — Ảnh hưởng của kích thước hình ảnh chưa được tối ưu đối với hiệu suất SPA React là gì?
- **#430** (`Senior`) — Automatic batching của React 18 cải thiện hiệu suất như thế nào?
- **#431** (`Senior`) — Chiến lược prefetching nào cải thiện hiệu suất điều hướng trong ứng dụng React?
- **#432** (`Senior`) — React Compiler 1.0 thay đổi điều gì về memoization thủ công trong một dự án React mới?

---

## Câu hỏi & Câu trả lời nhanh

### #411. Một ô tìm kiếm lọc một danh sách có re-render chậm, và việc gõ phím bị giật lag. Cách nào giữ cho ô input phản hồi nhanh mà không cần debounce?
**Mức độ:** `Senior`

startTransition đánh dấu cập nhật danh sách là không khẩn cấp. Khi có một lần gõ phím mới trong lúc render đó, React xử lý input trước rồi bắt đầu lại việc render danh sách, nhờ vậy việc gõ phím vẫn mượt. useDeferredValue cho kết quả tương tự từ một giá trị. flushSync buộc render đồng bộ, còn Suspense hay một effect không khiến việc render chậm trở nên có thể ngắt được.

### #412. Sự khác biệt chính giữa useMemo và useCallback là gì?
**Mức độ:** `Senior`

useMemo gọi hàm trong lúc render và cache giá trị trả về cho đến khi một dependency thay đổi. useCallback cache chính hàm đó mà không gọi nó, nên useCallback(fn, deps) hoạt động giống useMemo(() => fn, deps). Cả hai hook đều dùng được trong mọi component hoặc custom hook, bất kể hàm được dùng vào việc gì.

### #413. Trong trường hợp nào việc sử dụng React.memo có thể phản tác dụng?
**Mức độ:** `Senior`

React.memo có thể phản tác dụng trên các component nhận props khác nhau ở mỗi lần render, vì chi phí so sánh nông props được thêm vào mà không có lợi ích (component sẽ re-render dù sao). Tốt hơn nên dành React.memo cho các component thường xuyên nhận cùng props và có quá trình render tốn kém.

### #414. Tại sao nên sử dụng useCallback cho hàm được truyền dưới dạng prop cho component đã được memoize bằng React.memo?
**Mức độ:** `Senior`

Nếu không có useCallback, một instance hàm mới được tạo mỗi khi parent render, khiến component con đã memoize bị re-render vì tham chiếu prop thay đổi. useCallback ổn định tham chiếu hàm bằng cách memoize nó, cho phép React.memo hoạt động đúng cách và tránh re-render không cần thiết.

### #415. Lợi thế chính của code splitting với React.lazy là gì?
**Mức độ:** `Senior`

React.lazy cho phép chia bundle JavaScript thành nhiều chunk được tải theo yêu cầu. Bundle ban đầu nhỏ hơn, giảm thời gian tải ban đầu của ứng dụng. Các component lazy chỉ được tải khi cần thiết, cải thiện hiệu năng cảm nhận và thực tế, đặc biệt trên kết nối chậm.

### #416. Cú pháp đúng để sử dụng React.lazy với Suspense là gì?
**Mức độ:** `Senior`

React.lazy yêu cầu một hàm trả về import() động, và phải được bọc trong component Suspense với prop fallback để hiển thị nội dung đang tải. Fallback được hiển thị trong khi component lazy đang được tải xuống và đánh giá, mang lại trải nghiệm người dùng tốt hơn.

### #417. Một component cha giữ state thay đổi thường xuyên và render một cây con tốn kém không dùng đến state đó. Không dùng API memoization nào, làm thế nào để ngăn cây con đó re-render?
**Mức độ:** `Senior`

Khi state nằm trong một component nhỏ nhận cây con tốn kém dưới dạng children, một thay đổi state chỉ re-render component đó. Các phần tử children được tạo bởi component cha, vốn không re-render, nên React tái sử dụng chúng. Key, fragment và portal không giúp bỏ qua việc render: con nằm trong portal vẫn re-render cùng với cha của nó.

### #418. Khi nào nên sử dụng useMemo để tối ưu một phép tính?
**Mức độ:** `Senior`

useMemo hữu ích để ghi nhớ các phép tính tốn kém chạy ở mỗi lần render. Nó chỉ nên được sử dụng khi phép tính thực sự tốn kém về mặt hiệu suất, vì bản thân useMemo cũng có chi phí (so sánh dependency và lưu trữ bộ nhớ). Với các phép tính đơn giản, chi phí của useMemo có thể vượt quá lợi ích.

### #419. Chiến lược code splitting nào được khuyến nghị cho các route trong ứng dụng React?
**Mức độ:** `Senior`

Code splitting dựa trên route là một chiến lược hiệu quả vì mỗi trang chỉ được tải khi cần thiết. Kết hợp React.lazy với React Router cho phép tải từng route một cách bất đồng bộ, giảm đáng kể kích thước bundle ban đầu. Người dùng chỉ tải mã nguồn của các trang họ thực sự truy cập.

### #420. React.memo so sánh props theo mặc định như thế nào?
**Mức độ:** `Senior`

React.memo thực hiện so sánh nông (shallow comparison) các props theo mặc định. Nó so sánh tham chiếu đối tượng và giá trị nguyên thủy, nhưng không so sánh sâu các đối tượng lồng nhau. Để so sánh tùy chỉnh, có thể cung cấp một hàm so sánh làm tham số thứ hai của React.memo.

### #421. Phương pháp tốt nhất để tối ưu component danh sách với hàng trăm phần tử là gì?
**Mức độ:** `Senior`

Ảo hóa (windowing) với các thư viện như react-window hoặc react-virtualized là phương pháp tốt nhất cho danh sách dài. Chỉ các phần tử hiển thị trên màn hình được render trong DOM, giảm đáng kể số lượng node DOM và cải thiện hiệu suất render cũng như cuộn trang, ngay cả với hàng nghìn phần tử.

### #422. Một developer gọi lazy() bên trong thân component để chỉ tải biểu đồ khi cần. Điều gì xảy ra ở mỗi lần component đó re-render?
**Mức độ:** `Senior`

lazy trả về một kiểu component mới mỗi khi được gọi. Nếu gọi trong lúc render, nó đưa cho React một kiểu khác ở mỗi lần render, nên React unmount cây con cũ và mount một cây con mới, làm mất state của nó. Bản thân module đã được cache, nên không có gì bị tải xuống lại. Hãy khai báo các component lazy ở top level của module.

### #423. Tác động của dependencies đối với useCallback và useMemo là gì?
**Mức độ:** `Senior`

Dependencies kiểm soát thời điểm giá trị đã memoize hoặc hàm được tính toán lại. Nếu một dependency thay đổi, useCallback và useMemo sẽ tính toán lại kết quả. Dependencies thay đổi quá thường xuyên sẽ triệt tiêu lợi ích của memoization, trong khi dependencies bị thiếu có thể gây ra bug với các giá trị cũ (stale closures).

### #424. Trong một SPA React render phía client, một JavaScript bundle lớn khiến main thread bận rộn rất lâu sau lần paint đầu tiên. Core Web Vital hiện hành nào phản ánh rõ nhất việc phản hồi chậm với các cú click và thao tác gõ phím?
**Mức độ:** `Senior`

INP đã thay thế FID làm Core Web Vital đo khả năng phản hồi từ năm 2024. Nó đo độ trễ của các cú click, chạm và nhấn phím trong suốt lượt truy cập, nên các tác vụ parse và thực thi dài từ một bundle lớn làm tăng chỉ số này. LCP liên quan đến việc tải nội dung chính, CLS liên quan đến dịch chuyển bố cục, còn FID đã bị loại bỏ. Code splitting giúp rút ngắn các tác vụ đó.

### #425. Với React DevTools Profiler, làm thế nào để kiểm tra một component có render quá thường xuyên trong một tương tác hay không?
**Mức độ:** `Senior`

Ghi lại tương tác sẽ lưu lại mọi commit. Chọn một component sẽ hiển thị các commit mà nó đã render và thời gian của mỗi lần, còn việc so sánh props và state của nó giữa các commit gợi ý lý do. Trong flamegraph, thanh màu xám đánh dấu các component không render, còn ranked chart sắp xếp một commit theo thời gian render.

### #426. Tại sao nên tránh rút ra kết luận về hiệu suất từ các số đo thời gian lấy trong chế độ development của React?
**Mức độ:** `Senior`

Bản build development bao gồm thêm các bước kiểm tra, warning chi tiết và công cụ hỗ trợ debugging mà bản build production loại bỏ, nên chạy chậm hơn đáng kể. Memoization hoạt động như nhau ở cả hai chế độ. Hãy profile một bản build production, hoặc bản build profiling của React, trước khi quyết định cần tối ưu gì.

### #427. Pattern nào tối ưu Context API để tránh các re-render không cần thiết?
**Mức độ:** `Senior`

Chia Context thành nhiều Context nhỏ hơn và cụ thể hơn sẽ hạn chế re-render. Ví dụ, tách state và các action (dispatch) thành hai Context khác nhau giúp ngăn các component chỉ sử dụng action bị re-render khi state thay đổi. Kết hợp với useMemo cho giá trị Context cũng giúp ổn định các tham chiếu.

### #428. Làm thế nào để tối ưu animation và transition nhằm tránh re-render tốn kém?
**Mức độ:** `Senior`

CSS transitions và animations chỉ dùng transform và opacity sẽ nằm ở giai đoạn compositing và không bao giờ kích hoạt render React. Motion (trước đây là Framer Motion) cập nhật DOM thông qua motion values mà không cần re-render React. Gọi setState ở mỗi frame sẽ re-render cây component mỗi lần, còn animate top hoặc left khiến trình duyệt phải tính lại layout.

### #429. Ảnh hưởng của kích thước hình ảnh chưa được tối ưu đối với hiệu suất SPA React là gì?
**Mức độ:** `Senior`

Phần tử img là một ứng viên LCP, nên khi phần tử lớn nhất trong viewport là một hình ảnh, một file quá lớn sẽ trực tiếp làm chậm LCP và làm tăng trọng lượng trang. Các định dạng hiện đại như WebP hoặc AVIF, kích thước responsive với srcset và lazy loading cho hình ảnh nằm ngoài màn hình giúp giảm số byte phải tải xuống.

### #430. Automatic batching của React 18 cải thiện hiệu suất như thế nào?
**Mức độ:** `Senior`

Từ React 18 với createRoot, các cập nhật được gom nhóm ở bất kỳ đâu chúng xảy ra: event handler, timeout, promise hay listener gốc. Trước đó, chỉ các cập nhật bên trong event handler của React mới được batching. Ít lần render hơn đồng nghĩa với ít công việc hơn, và flushSync vẫn là giải pháp cuối cùng, hiếm khi cần đến, để buộc một cập nhật đồng bộ.

### #431. Chiến lược prefetching nào cải thiện hiệu suất điều hướng trong ứng dụng React?
**Mức độ:** `Senior`

Prefetch code và dữ liệu của các route có khả năng được truy cập tiếp theo khi người dùng hover hoặc focus vào link, hoặc khi trình duyệt rảnh (idle time) với requestIdleCallback, giúp đưa việc tải xuống lên trước cú click. Các router như React Router và Next.js đều hỗ trợ prefetch link, nhờ đó việc điều hướng có cảm giác tức thì mà không phải tải trước mọi route.

### #432. React Compiler 1.0 thay đổi điều gì về memoization thủ công trong một dự án React mới?
**Mức độ:** `Senior`

React Compiler, ổn định từ phiên bản 1.0 vào tháng 10 năm 2025, phân tích component và hook lúc build và tự động chèn memoization. Nó hoạt động với React 17 trở lên. Với code mới, tài liệu khuyến nghị dựa vào nó và giữ useMemo, useCallback cho các trường hợp cần kiểm soát chính xác, chẳng hạn một dependency ổn định cho effect.
