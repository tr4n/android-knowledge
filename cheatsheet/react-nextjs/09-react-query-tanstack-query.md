# 09. React Query (TanStack Query)

- **Công nghệ:** React / Next.js (Frontend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục React / Next.js](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#164** (`Mid-level`) — Vai trò chính của useQuery trong React Query là gì?
- **#165** (`Mid-level`) — Nên sử dụng hook nào để thực hiện mutation POST tới API?
- **#166** (`Mid-level`) — Mục đích của query key trong React Query là gì?
- **#167** (`Mid-level`) — staleTime trong cấu hình useQuery đại diện cho điều gì?
- **#168** (`Mid-level`) — Trong TanStack Query v5, flag nào chỉ true khi lần fetch đầu tiên đang chạy và chưa có dữ liệu nào trong cache?
- **#169** (`Mid-level`) — Làm thế nào để xử lý lỗi với useQuery?
- **#170** (`Mid-level`) — Nên sử dụng phương thức nào để buộc refetch một query?
- **#171** (`Mid-level`) — queryClient.invalidateQueries() dùng để làm gì?
- **#172** (`Mid-level`) — Khi nào nên sử dụng tùy chọn enabled trong useQuery?
- **#173** (`Mid-level`) — Sự khác biệt giữa staleTime và gcTime là gì?
- **#174** (`Mid-level`) — Làm thế nào để truy cập dữ liệu mutation sau khi thành công?
- **#175** (`Mid-level`) — Callback nào của useMutation cho phép thực hiện optimistic updates?
- **#176** (`Mid-level`) — Làm thế nào để thực thi mã sau một mutation, dù thành công hay thất bại?
- **#177** (`Mid-level`) — Làm thế nào để tự động refetch một query khi cửa sổ được focus?
- **#178** (`Mid-level`) — Làm thế nào để triển khai polling tự động với useQuery?
- **#179** (`Mid-level`) — Làm thế nào để triển khai phân trang đơn giản với useQuery?
- **#180** (`Mid-level`) — Điều gì xảy ra khi nhiều component sử dụng cùng một query key?
- **#181** (`Mid-level`) — Làm thế nào để cập nhật cache thủ công mà không cần refetch?
- **#182** (`Mid-level`) — Cách tốt nhất để invalidate nhiều query sau một mutation là gì?
- **#183** (`Mid-level`) — Trong optimistic update, tại sao cần gọi queryClient.cancelQueries trước khi ghi dữ liệu mới vào cache?

---

## Câu hỏi & Câu trả lời nhanh

### #164. Vai trò chính của useQuery trong React Query là gì?
**Mức độ:** `Mid-level`

useQuery là hook cơ bản để lấy dữ liệu chỉ đọc từ API hoặc nguồn dữ liệu. Nó tự động quản lý cache, trạng thái loading, lỗi và chiến lược refetch. Khác với useEffect kết hợp fetch, useQuery tối ưu hóa hiệu suất bằng cách tránh các request trùng lặp thông qua hệ thống cache thông minh.

### #165. Nên sử dụng hook nào để thực hiện mutation POST tới API?
**Mức độ:** `Mid-level`

useMutation là hook chuyên dụng cho các thao tác ghi như POST, PUT, PATCH hoặc DELETE. Nó cung cấp các callback onSuccess, onError và onMutate để quản lý vòng đời của mutation. Khác với useQuery dùng để đọc dữ liệu, useMutation không tự động kích hoạt request mà yêu cầu gọi tường minh hàm mutate.

### #166. Mục đích của query key trong React Query là gì?
**Mức độ:** `Mid-level`

query key xác định một truy vấn trong cache, nhờ đó React Query có thể chia sẻ, invalidate và refetch nó. Ở cấp cao nhất, query key phải là một mảng và có thể chứa các tham số động, ví dụ ['todo', id]. Khi một giá trị trong key thay đổi, nó trỏ tới một entry khác trong cache và một lần fetch mới bắt đầu, nhờ vậy các phụ thuộc được quản lý một cách khai báo.

### #167. staleTime trong cấu hình useQuery đại diện cho điều gì?
**Mức độ:** `Mid-level`

staleTime xác định khoảng thời gian mà dữ liệu cache được coi là mới. Trong khoảng thời gian này, React Query sử dụng dữ liệu cache mà không refetch tự động. Khi hết thời gian, dữ liệu trở thành stale và sẽ được refetch vào lần mount hoặc focus tiếp theo. Đặt staleTime thành Infinity ngăn refetch tự động, trong khi giá trị 0 khiến dữ liệu lập tức stale.

### #168. Trong TanStack Query v5, flag nào chỉ true khi lần fetch đầu tiên đang chạy và chưa có dữ liệu nào trong cache?
**Mức độ:** `Mid-level`

Trong v5, isPending nghĩa là chưa có dữ liệu, kể cả khi query bị tắt và không fetch. isLoading bằng isPending && isFetching, nên nó chỉ true khi request đầu tiên đó đang chạy. isFetching true với mọi request, kể cả request chạy nền, còn isRefetching chỉ true với các lần refetch nền.

### #169. Làm thế nào để xử lý lỗi với useQuery?
**Mức độ:** `Mid-level`

useQuery cung cấp isError, trở thành true khi queryFn throw hoặc reject sau các lần thử lại, và error, chứa giá trị đã được throw. Hiển thị trạng thái lỗi dựa trên các giá trị này. Từ v5, useQuery không còn nhận onError, onSuccess hay onSettled; việc xử lý lỗi toàn cục được thực hiện qua các callback của QueryCache.

### #170. Nên sử dụng phương thức nào để buộc refetch một query?
**Mức độ:** `Mid-level`

Hàm refetch được trả về bởi useQuery cho phép kích hoạt thủ công một lần fetch mới cho query, thường là sau hành động của người dùng như nhấn nút. Nó tuân thủ các tùy chọn query ban đầu và trả về một Promise chứa dữ liệu mới. Khác với invalidateQueries vốn đánh dấu dữ liệu là stale và kích hoạt refetch tự động nếu query đang hoạt động.

### #171. queryClient.invalidateQueries() dùng để làm gì?
**Mức độ:** `Mid-level`

invalidateQueries đánh dấu một hoặc nhiều query là stale, từ đó kích hoạt refetch tự động nếu chúng đang hoạt động trong component đã mount. Phương thức này rất cần thiết sau một mutation thành công để đồng bộ cache với trạng thái server. Nó nhận một query key hoặc bộ lọc để nhắm chính xác các query cần vô hiệu hóa. Đây là phương thức được khuyến nghị để duy trì tính nhất quán dữ liệu sau các thao tác ghi.

### #172. Khi nào nên sử dụng tùy chọn enabled trong useQuery?
**Mức độ:** `Mid-level`

Tùy chọn enabled cho phép kiểm soát có điều kiện việc thực thi query. Nó hữu ích cho các query phụ thuộc cần dữ liệu từ query khác, hoặc để tạm thời vô hiệu hóa query dựa trên trạng thái ứng dụng. Ví dụ, chờ cho userId có sẵn trước khi fetch thông tin chi tiết người dùng. Khi enabled là false, query giữ ở trạng thái idle và không được thực thi.

### #173. Sự khác biệt giữa staleTime và gcTime là gì?
**Mức độ:** `Mid-level`

staleTime quyết định khoảng thời gian dữ liệu được coi là mới, nên mount, focus hay reconnect sẽ không kích hoạt refetch. gcTime, trước v5 gọi là cacheTime, quyết định thời gian một query không còn observer nào được giữ trong bộ nhớ trước khi bị garbage collection. Mặc định, staleTime là 0 và gcTime là 5 phút, nên dữ liệu stale vẫn có thể được hiển thị từ cache.

### #174. Làm thế nào để truy cập dữ liệu mutation sau khi thành công?
**Mức độ:** `Mid-level`

useMutation trả về thuộc tính data chứa phản hồi của mutation sau khi thành công. Bạn cũng có thể sử dụng callback onSuccess nhận phản hồi làm tham số đầu tiên, cho phép thực thi các side-effects như chuyển hướng hoặc vô hiệu hóa query. Thuộc tính data được giữ lại cho đến mutation tiếp theo, cho phép sử dụng nó để hiển thị xác nhận hoặc cập nhật UI.

### #175. Callback nào của useMutation cho phép thực hiện optimistic updates?
**Mức độ:** `Mid-level`

Callback onMutate được thực thi trước request mạng và lý tưởng cho optimistic updates. Nó cho phép cập nhật cache ngay lập tức với dữ liệu dự kiến, mang lại UX tức thì. onMutate có thể trả về một context được sử dụng trong onError để rollback khi thất bại. Nên lưu trạng thái cache cũ thông qua queryClient.getQueryData() trước khi sửa đổi, cho phép khôi phục sạch nếu mutation thất bại.

### #176. Làm thế nào để thực thi mã sau một mutation, dù thành công hay thất bại?
**Mức độ:** `Mid-level`

onSettled chạy khi mutation đã kết thúc, sau onSuccess hoặc onError, và nhận cả data lẫn error, trong đó một giá trị sẽ rỗng. mutate() không trả về gì và không throw, nên try-finally bọc quanh nó sẽ chạy trước khi request kết thúc, còn đoạn mã sau await trong mutationFn sẽ bị bỏ qua khi request thất bại.

### #177. Làm thế nào để tự động refetch một query khi cửa sổ được focus?
**Mức độ:** `Mid-level`

React Query kích hoạt refetchOnWindowFocus theo mặc định, kích hoạt refetch các query stale khi người dùng quay lại tab. Hành vi này có thể tắt toàn cục qua QueryClient hoặc cục bộ cho từng query với tùy chọn refetchOnWindowFocus: false. Đây là tính năng quan trọng để giữ dữ liệu đồng bộ mà không cần can thiệp thủ công, đặc biệt hữu ích cho dashboard và dữ liệu thời gian thực. Bộ phát hiện focus có thể tùy chỉnh.

### #178. Làm thế nào để triển khai polling tự động với useQuery?
**Mức độ:** `Mid-level`

Tùy chọn refetchInterval cho phép xác định khoảng thời gian tính bằng mili giây để tự động refetch dữ liệu. Ví dụ, refetchInterval: 5000 refetch mỗi 5 giây. Có thể kết hợp tùy chọn này với refetchIntervalInBackground: true để tiếp tục polling ngay cả khi tab không hoạt động. Để polling thông minh dừng dựa trên điều kiện, sử dụng hàm trả về khoảng thời gian hoặc false.

### #179. Làm thế nào để triển khai phân trang đơn giản với useQuery?
**Mức độ:** `Mid-level`

Khi đưa page vào key, ví dụ ['users', page], mỗi trang là một query được cache riêng. Một key mới bắt đầu khi chưa có dữ liệu, nên danh sách sẽ chớp hiện loader. placeholderData: keepPreviousData hiển thị trang trước trong khi trang tiếp theo đang tải, và isPlaceholderData đánh dấu trường hợp này. Bản thân tùy chọn keepPreviousData đã bị loại bỏ trong v5.

### #180. Điều gì xảy ra khi nhiều component sử dụng cùng một query key?
**Mức độ:** `Mid-level`

React Query tự động loại bỏ trùng lặp các truy vấn có cùng query key. Chỉ một yêu cầu mạng được thực hiện và tất cả component đều nhận cùng dữ liệu từ cache chung. Điều này tối ưu hóa hiệu suất đáng kể bằng cách tránh các yêu cầu dư thừa. Khi một component invalidate hoặc refetch query key này, tất cả component khác sử dụng cùng key sẽ được cập nhật tự động. Đây là cơ chế then chốt để đồng bộ giữa các component.

### #181. Làm thế nào để cập nhật cache thủ công mà không cần refetch?
**Mức độ:** `Mid-level`

queryClient.setQueryData() cho phép cập nhật trực tiếp dữ liệu cache mà không cần thực hiện yêu cầu mạng. Phương thức này nhận một query key và dữ liệu mới hoặc hàm updater. Nó hữu ích sau một mutation để cập nhật cache ngay lập tức với dữ liệu mới mà không cần đợi refetch. Ví dụ, sau khi tạo một mục, thêm trực tiếp vào danh sách đã cache. Kết hợp với invalidateQueries để đồng bộ hóa cuối cùng.

### #182. Cách tốt nhất để invalidate nhiều query sau một mutation là gì?
**Mức độ:** `Mid-level`

invalidateQueries so khớp key theo tiền tố, nên queryClient.invalidateQueries({ queryKey: ['users'] }) đánh dấu ['users'], ['users', 1] và ['users', 'list'] là stale chỉ trong một lần gọi. Từ v5, chỉ dạng object này được chấp nhận. Gọi nó trong onSuccess hoặc onSettled và trả về promise của nó sẽ giữ mutation ở trạng thái pending cho đến khi các refetch hoàn tất.

### #183. Trong optimistic update, tại sao cần gọi queryClient.cancelQueries trước khi ghi dữ liệu mới vào cache?
**Mức độ:** `Mid-level`

Một refetch đang chạy cho cùng key có thể resolve sau lần ghi optimistic và thay thế nó bằng dữ liệu cũ hơn từ server. Hủy refetch đó trước sẽ bảo vệ bản cập nhật. Snapshot để rollback được đọc riêng từ cache, và cancelQueries không động đến request của mutation cũng như không làm rỗng cache.
