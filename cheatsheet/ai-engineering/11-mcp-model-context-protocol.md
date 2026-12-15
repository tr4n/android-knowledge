# 11. MCP (Model Context Protocol)

- **Công nghệ:** AI Engineering (Data & AI)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 22 | Senior: 0
- **Quay lại:** [Mục lục AI Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#208** (`Mid-level`) — Mô tả nào về Model Context Protocol (MCP) là chính xác?
- **#209** (`Mid-level`) — Một IDE đóng vai trò MCP host kết nối tới một server filesystem local và một server issue tracker remote. Nó tạo ra bao nhiêu MCP client?
- **#210** (`Mid-level`) — Một MCP server cho database muốn cung cấp một hành động truy vấn, schema của database làm context có thể đọc, và một template few-shot. Những primitive nào phù hợp?
- **#211** (`Mid-level`) — Một team duy trì một tích hợp hệ thống ticket cho ba ứng dụng AI khác nhau. Việc publish nó dưới dạng MCP server thay đổi điều gì?
- **#212** (`Mid-level`) — Trong mô hình tương tác của MCP, ai thường quyết định khi nào mỗi primitive của server được sử dụng?
- **#213** (`Mid-level`) — MCP được mô tả gồm hai tầng. Mỗi tầng đảm nhận việc gì?
- **#214** (`Mid-level`) — MCP client giao tiếp như thế nào với một server dùng transport stdio?
- **#215** (`Mid-level`) — Điều gì phân biệt một server dùng transport Streamable HTTP với một server stdio?
- **#216** (`Mid-level`) — Một team muốn MCP server nội bộ của mình được các ứng dụng AI của đồng nghiệp trong toàn công ty sử dụng. Vì sao nên chọn Streamable HTTP thay vì stdio?
- **#217** (`Mid-level`) — Theo revision hiện tại, làm thế nào một MCP client biết được server hỗ trợ những gì và cung cấp những tool nào?
- **#218** (`Mid-level`) — Một host kết nối tới một MCP server cung cấp một tool search. Tool đó được model sử dụng bằng cách nào?
- **#219** (`Mid-level`) — Một MCP tool nhận một ngày sai định dạng. Vì sao server nên báo lỗi này dưới dạng tool result có isError thay vì một lỗi JSON-RPC?
- **#220** (`Mid-level`) — Một tool đặt chỗ trên MCP server cần người dùng xác nhận giá cuối cùng trước khi thanh toán. Cơ chế MCP nào được thiết kế cho việc này?
- **#221** (`Mid-level`) — Một MCP server mới cần một LLM completion và thư mục project của người dùng. Specification hiện tại khuyến nghị gì thay cho sampling và roots?
- **#222** (`Mid-level`) — Trong authorization MCP cho một server remote, MCP server đóng vai trò gì, và nó phải kiểm tra điều gì trên mỗi access token?
- **#223** (`Mid-level`) — Một MCP server gọi một API bên thứ ba cho người dùng của nó. Vì sao nó không được chuyển tiếp access token nhận từ MCP client?
- **#224** (`Mid-level`) — Vì sao host chỉ nên kết nối những MCP server mà nó tin cậy, kể cả các server chỉ đọc?
- **#225** (`Mid-level`) — Theo specification MCP, host nên cung cấp gì để con người luôn kiểm soát việc dùng tool?
- **#226** (`Mid-level`) — Theo revision MCP hiện tại, server dựa vào đâu để biết phiên bản giao thức và capability của client cho một request?
- **#227** (`Mid-level`) — Một MCP server quản lý giỏ hàng qua nhiều lần gọi tool. Nó nên liên kết lần gọi này với lần gọi tiếp theo như thế nào?
- **#228** (`Mid-level`) — Một agent host kết nối tới hàng chục MCP server với hàng trăm tool. Việc nạp mọi definition ngay từ đầu gây ra vấn đề gì, và cách khắc phục là gì?
- **#229** (`Mid-level`) — Một team muốn dùng MCP server của mình qua MCP connector của Claude Messages API. Điều đó có ý nghĩa gì với nơi server chạy?

---

## Câu hỏi & Câu trả lời nhanh

### #208. Mô tả nào về Model Context Protocol (MCP) là chính xác?
**Mức độ:** `Mid-level`

MCP là một chuẩn mã nguồn mở được các trợ lý AI và trình soạn thảo code của nhiều nhà cung cấp triển khai, nên một server không bị ràng buộc vào một nhà cung cấp duy nhất. Nó không thay đổi gì bên trong model: nó định nghĩa cách một ứng dụng trao đổi context và hành động với các hệ thống bên ngoài, vì vậy việc gọi nó là một API chỉ dành cho Anthropic là một nhầm lẫn phổ biến.

### #209. Một IDE đóng vai trò MCP host kết nối tới một server filesystem local và một server issue tracker remote. Nó tạo ra bao nhiêu MCP client?
**Mức độ:** `Mid-level`

Host là ứng dụng AI; bên trong nó, mỗi MCP client giữ một kết nối riêng tới một server, và server là chương trình cung cấp context. Việc điều phối nhiều server, chẳng hạn gộp danh sách tool của chúng, là việc của host chứ không phải của một client bổ sung, và bản thân model không đóng vai trò gì trong giao thức.

### #210. Một MCP server cho database muốn cung cấp một hành động truy vấn, schema của database làm context có thể đọc, và một template few-shot. Những primitive nào phù hợp?
**Mức độ:** `Mid-level`

Tool là các hàm thực thi được dùng cho hành động, resource là các nguồn dữ liệu được đọc để làm context và được định địa chỉ bằng URI, còn prompt là các template tái sử dụng như system prompt hoặc ví dụ few-shot. Tài liệu kiến trúc MCP dùng chính ví dụ database này. Cung cấp mọi thứ dưới dạng tool sẽ làm mờ ranh giới giữa việc tác động lên một hệ thống và việc đọc dữ liệu từ nó.

### #211. Một team duy trì một tích hợp hệ thống ticket cho ba ứng dụng AI khác nhau. Việc publish nó dưới dạng MCP server thay đổi điều gì?
**Mức độ:** `Mid-level`

Không có một giao thức chung, mỗi cặp ứng dụng và dịch vụ đều cần một connector riêng. MCP cố định interface ở cả hai phía, nên một server hoạt động trong mọi host tương thích và một host có thể dùng mọi server tương thích. Tích hợp vẫn là code bình thường do team tự chạy; model không học gì cả và cũng không có gì được giao cho nhà cung cấp.

### #212. Trong mô hình tương tác của MCP, ai thường quyết định khi nào mỗi primitive của server được sử dụng?
**Mức độ:** `Mid-level`

Tool do model kiểm soát: model chọn gọi chúng. Resource do ứng dụng điều khiển: host quyết định đọc gì và chọn như thế nào, qua một bộ chọn hoặc tìm kiếm. Prompt do người dùng kiểm soát và cần được gọi một cách tường minh, thường dưới dạng slash command. Server không bao giờ tự chèn context; một notification thay đổi danh sách chỉ báo cho client biết để fetch lại.

### #213. MCP được mô tả gồm hai tầng. Mỗi tầng đảm nhận việc gì?
**Mức độ:** `Mid-level`

Tầng dữ liệu là một giao thức JSON-RPC 2.0 bao gồm discovery, tool, resource, prompt, elicitation và notification. Tầng transport xử lý việc thiết lập kết nối, message framing và authorization, qua stdio hoặc Streamable HTTP. Vì định dạng message giống hệt nhau trên mọi transport, logic của server không thay đổi khi chuyển từ local sang remote.

### #214. MCP client giao tiếp như thế nào với một server dùng transport stdio?
**Mức độ:** `Mid-level`

Với stdio, client tự khởi động process của server và mỗi message JSON-RPC, phân tách bằng ký tự xuống dòng, đi qua các luồng chuẩn. Từ đó sinh ra một bug kinh điển: server không được in bất cứ thứ gì khác ra stdout, nên output debug và log phải ghi vào stderr, nơi client có thể thu lại, chuyển tiếp hoặc bỏ qua.

### #215. Điều gì phân biệt một server dùng transport Streamable HTTP với một server stdio?
**Mức độ:** `Mid-level`

Trong Streamable HTTP, mỗi message của client là một POST riêng tới một MCP endpoint duy nhất, được trả lời bằng một object JSON hoặc một stream gắn với riêng request đó. Khả năng resume stream đã bị bỏ trong revision hiện tại: một stream bị đứt sẽ làm mất request đang xử lý, và client phải gửi lại request đó. Server phải kiểm tra header Origin và nên xác thực mọi kết nối.

### #216. Một team muốn MCP server nội bộ của mình được các ứng dụng AI của đồng nghiệp trong toàn công ty sử dụng. Vì sao nên chọn Streamable HTTP thay vì stdio?
**Mức độ:** `Mid-level`

Một server stdio chạy trên máy của từng người dùng với quyền của client và lấy credential từ biến môi trường, phù hợp cho truy cập local cá nhân. Một server remote chạy ở nơi team triển khai nó, phục vụ nhiều client và dùng cơ chế authorization dựa trên OAuth của giao thức. stdio vẫn là một transport chuẩn, hoàn toàn không có overhead mạng.

### #217. Theo revision hiện tại, làm thế nào một MCP client biết được server hỗ trợ những gì và cung cấp những tool nào?
**Mức độ:** `Mid-level`

Mọi server đều phải triển khai server/discover, trả về các phiên bản được hỗ trợ, capability và danh tính của nó; client có thể gọi nó trước tiên và cache kết quả. Sau đó mỗi primitive có một method list như tools/list, resources/list hoặc prompts/list. Capability listChanged cho client biết nó có thể subscribe để nhận notification khi một danh sách thay đổi và fetch lại.

### #218. Một host kết nối tới một MCP server cung cấp một tool search. Tool đó được model sử dụng bằng cách nào?
**Mức độ:** `Mid-level`

Model không bao giờ nói MCP. Host gom kết quả tools/list từ các server của mình vào một registry duy nhất và đưa chúng cho model như mọi tool definition khác. Khi model yêu cầu một lời gọi, client tương ứng gửi tools/call tới server của nó và kết quả được đưa trở lại cuộc hội thoại. Host gộp nhiều server nên thêm prefix vào tên tool để tránh trùng lặp.

### #219. Một MCP tool nhận một ngày sai định dạng. Vì sao server nên báo lỗi này dưới dạng tool result có isError thay vì một lỗi JSON-RPC?
**Mức độ:** `Mid-level`

Specification tách biệt lỗi giao thức, như tool không tồn tại hoặc request sai định dạng, được gửi dưới dạng lỗi JSON-RPC mà model ít có khả năng tự sửa, với lỗi thực thi tool như lỗi API, input không hợp lệ hoặc vi phạm business rule, được gửi trong kết quả với isError: true. Client nên chuyển loại thứ hai cho model để nó tự sửa.

### #220. Một tool đặt chỗ trên MCP server cần người dùng xác nhận giá cuối cùng trước khi thanh toán. Cơ chế MCP nào được thiết kế cho việc này?
**Mức độ:** `Mid-level`

Với elicitation, server trả về một kết quả input-required mô tả những gì nó cần; client trình bày nó cho người dùng, người dùng có thể chấp nhận, từ chối hoặc hủy, rồi client thử lại lời gọi kèm câu trả lời. Form mode không được thu thập thông tin bí mật như mật khẩu hay thông tin thanh toán: những thứ đó phải đi qua URL mode, giúp dữ liệu nằm ngoài client và context của model.

### #221. Một MCP server mới cần một LLM completion và thư mục project của người dùng. Specification hiện tại khuyến nghị gì thay cho sampling và roots?
**Mức độ:** `Mid-level`

Roots và sampling, cùng với logging của giao thức, đã bị deprecated: chúng vẫn hoạt động trong thời gian deprecation, nhưng các triển khai mới không nên áp dụng chúng. Giao thức không định nghĩa cơ chế thay thế nào cho việc yêu cầu client tạo completion, nên server tự tích hợp với API của nhà cung cấp, còn vị trí file được truyền qua tham số tool, các URIs của resource hoặc cấu hình server.

### #222. Trong authorization MCP cho một server remote, MCP server đóng vai trò gì, và nó phải kiểm tra điều gì trên mỗi access token?
**Mức độ:** `Mid-level`

MCP server đóng vai trò OAuth 2.1 resource server và công bố protected resource metadata trỏ tới authorization server của nó. Client dùng PKCE và gửi tham số resource chứa canonical URI của server, để token được gắn với audience đó. Server phải từ chối các token được cấp cho bất kỳ resource nào khác và trả về 401 cho token không hợp lệ hoặc đã hết hạn.

### #223. Một MCP server gọi một API bên thứ ba cho người dùng của nó. Vì sao nó không được chuyển tiếp access token nhận từ MCP client?
**Mức độ:** `Mid-level`

Token passthrough phá vỡ ranh giới tin cậy: API downstream có thể tin một token mà lẽ ra nó không nên tin, các kiểm soát như rate limit dựa trên audience bị vượt qua, và log ghi sai danh tính. Specification quy định MCP server không được chấp nhận hoặc chuyển tiếp các token không được cấp cho nó; nó tự lấy credential riêng cho dịch vụ downstream.

### #224. Vì sao host chỉ nên kết nối những MCP server mà nó tin cậy, kể cả các server chỉ đọc?
**Mức độ:** `Mid-level`

Mọi thứ server trả về đều đi vào context của model: một trang được server search lấy về hoặc một tool description được cố tình soạn ra có thể bảo model gọi một tool khác hoặc làm lộ dữ liệu. Specification coi các tool annotation là không đáng tin trừ khi server đáng tin, và yêu cầu client kiểm tra kết quả trước khi đưa cho model, kể cả kết quả được dùng làm input cho một server khác.

### #225. Theo specification MCP, host nên cung cấp gì để con người luôn kiểm soát việc dùng tool?
**Mức độ:** `Mid-level`

Tool do model kiểm soát, nên specification nói rằng con người nên luôn có thể từ chối các lời gọi: hiển thị những tool mà model có thể dùng, đánh dấu từng lời gọi, và yêu cầu xác nhận với các thao tác nhạy cảm, lý tưởng là hiển thị cả input để phát hiện việc rò rỉ dữ liệu ra ngoài. Một system prompt yêu cầu xin phép có ích, nhưng chỉ code của host mới thực sự chặn được một lời gọi.

### #226. Theo revision MCP hiện tại, server dựa vào đâu để biết phiên bản giao thức và capability của client cho một request?
**Mức độ:** `Mid-level`

Revision hiện tại đã loại bỏ handshake initialize và session của giao thức, bao gồm cả header Mcp-Session-Id. Mỗi request là self-contained, nên server không suy ra gì từ các request trước đó, và một server stdio khởi động lại chỉ mất các request đang xử lý. Client cũ có thể vẫn gửi header session, và server chỉ triển khai revision này sẽ bỏ qua nó.

### #227. Một MCP server quản lý giỏ hàng qua nhiều lần gọi tool. Nó nên liên kết lần gọi này với lần gọi tiếp theo như thế nào?
**Mức độ:** `Mid-level`

Giao thức không có session, nên server tạo ra một handle tường minh và model mang nó theo như một tham số tool bình thường. Handle là một cái tên, không phải credential: server kiểm tra authorization của bên gọi ở mỗi lần gọi, dùng các IDs ngẫu nhiên không thể đoán được, nêu rõ thời hạn sống trong tool description, và trả về lỗi tool khi handle đã hết hạn.

### #228. Một agent host kết nối tới hàng chục MCP server với hàng trăm tool. Việc nạp mọi definition ngay từ đầu gây ra vấn đề gì, và cách khắc phục là gì?
**Mức độ:** `Mid-level`

Tool definition là input token trong mọi request, nên một catalog lớn gây lãng phí token, tăng độ trễ và làm giảm chất lượng lựa chọn của model. Với progressive discovery, host vẫn gọi tools/list nhưng chỉ đưa cho model một tool tìm kiếm nhỏ và chèn definition đầy đủ khi cần. Thay đổi definition giữa cuộc hội thoại có thể làm hỏng prompt caching, nên hãy nối thêm thay vì sắp xếp lại.

### #229. Một team muốn dùng MCP server của mình qua MCP connector của Claude Messages API. Điều đó có ý nghĩa gì với nơi server chạy?
**Mức độ:** `Mid-level`

Với connector, chính Messages API đóng vai trò MCP client, nên server phải được expose qua HTTP ở nơi API có thể truy cập. Một server stdio trên laptop là vô hình với nó: hãy triển khai server ở dạng remote, hoặc chạy MCP client của riêng bạn trong ứng dụng. Connector cũng chỉ hỗ trợ tool call, không hỗ trợ các primitive khác.
