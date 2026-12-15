# 08. FastAPI - API dữ liệu

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#151** (`Mid-level`) — FastAPI là gì?
- **#152** (`Mid-level`) — Decorator nào nên được sử dụng để định nghĩa một route GET trong FastAPI?
- **#153** (`Mid-level`) — Vai trò của Pydantic trong FastAPI là gì?
- **#154** (`Mid-level`) — Làm thế nào để định nghĩa một path parameter trong route FastAPI?
- **#155** (`Mid-level`) — FastAPI phân biệt query parameter và path parameter như thế nào?
- **#156** (`Mid-level`) — Làm thế nào để tạo một Pydantic model để xác thực body của một yêu cầu POST?
- **#157** (`Mid-level`) — Hệ thống Dependency Injection trong FastAPI là gì?
- **#158** (`Mid-level`) — Làm thế nào để tạo một dependency có thể tái sử dụng để lấy người dùng hiện tại đã xác thực?
- **#159** (`Mid-level`) — Làm thế nào để định nghĩa một endpoint bất đồng bộ trong FastAPI?
- **#160** (`Mid-level`) — Sự khác biệt giữa async def và def cho một endpoint FastAPI là gì?
- **#161** (`Mid-level`) — Làm thế nào để raise một lỗi HTTP tùy chỉnh trong FastAPI?
- **#162** (`Mid-level`) — Tài liệu tương tác tự động được tạo bởi FastAPI nằm ở đâu?
- **#163** (`Mid-level`) — Làm thế nào để thêm middleware vào một ứng dụng FastAPI?
- **#164** (`Mid-level`) — Làm thế nào để cấu hình CORS trong FastAPI?
- **#165** (`Mid-level`) — Server ASGI nào được khuyến nghị để chạy FastAPI trong môi trường production?
- **#166** (`Mid-level`) — Làm thế nào để tổ chức một ứng dụng FastAPI lớn với nhiều routers?
- **#167** (`Mid-level`) — Làm thế nào để định nghĩa một Pydantic model với các trường tùy chọn và giá trị mặc định?
- **#168** (`Mid-level`) — Làm thế nào để xử lý các sự kiện startup và shutdown trong FastAPI?
- **#169** (`Mid-level`) — Làm thế nào để trả về một mã trạng thái HTTP khác 200 cho một phản hồi thành công?
- **#170** (`Mid-level`) — Làm thế nào để định nghĩa một response model để tài liệu hóa và xác thực dữ liệu đầu ra từ một endpoint?

---

## Câu hỏi & Câu trả lời nhanh

### #151. FastAPI là gì?
**Mức độ:** `Mid-level`

FastAPI là một web framework Python hiện đại, hiệu năng cao để xây dựng API. Nó sử dụng type hints Python tiêu chuẩn để tự động xác thực dữ liệu và tạo tài liệu. FastAPI được xây dựng trên Starlette cho chức năng web và Pydantic cho việc xác thực dữ liệu, mang lại hiệu năng tương đương với Node.js và Go.

### #152. Decorator nào nên được sử dụng để định nghĩa một route GET trong FastAPI?
**Mức độ:** `Mid-level`

FastAPI sử dụng các decorator phương thức HTTP trực tiếp trên instance của ứng dụng. Decorator @app.get("/path") định nghĩa một route GET. Mỗi phương thức HTTP có decorator tương ứng: @app.post(), @app.put(), @app.delete(), v.v. Cú pháp này được lấy cảm hứng từ Flask nhưng có thêm xác thực tự động.

### #153. Vai trò của Pydantic trong FastAPI là gì?
**Mức độ:** `Mid-level`

Pydantic là thư viện xác thực dữ liệu được FastAPI sử dụng. Nó cho phép định nghĩa các models dữ liệu với các kiểu Python và tự động xác thực dữ liệu đầu vào. Pydantic cũng tạo ra JSON schema cho tài liệu OpenAPI và cung cấp các thông báo lỗi chi tiết khi dữ liệu không hợp lệ.

### #154. Làm thế nào để định nghĩa một path parameter trong route FastAPI?
**Mức độ:** `Mid-level`

Path parameters được định nghĩa bằng cách sử dụng dấu ngoặc nhọn trong đường dẫn route, sau đó được khai báo làm đối số của hàm. FastAPI tự động trích xuất giá trị path và xác thực nó theo type hint của đối số. Ví dụ, @app.get("/items/{item_id}") với def read_item(item_id: int) sẽ xác thực rằng item_id thực sự là một số nguyên.

### #155. FastAPI phân biệt query parameter và path parameter như thế nào?
**Mức độ:** `Mid-level`

FastAPI tự động phân biệt các loại tham số dựa trên sự hiện diện của chúng trong path. Nếu một tham số hàm xuất hiện trong dấu ngoặc nhọn trong path, nó là path parameter. Nếu không, nó được tự động hiểu là query parameter. Query parameters có thể có giá trị mặc định để trở thành tùy chọn.

### #156. Làm thế nào để tạo một Pydantic model để xác thực body của một yêu cầu POST?
**Mức độ:** `Mid-level`

Để xác thực body của yêu cầu, chỉ cần tạo một class kế thừa từ BaseModel với các trường được kiểu hóa mong đợi. Bằng cách khai báo model này làm tham số của hàm endpoint, FastAPI tự động xác thực JSON nhận được. Các trường không có giá trị mặc định là bắt buộc, những trường có giá trị mặc định là tùy chọn.

### #157. Hệ thống Dependency Injection trong FastAPI là gì?
**Mức độ:** `Mid-level`

Hệ thống Dependency Injection của FastAPI cho phép tiêm các dependencies vào các endpoint thông qua tham số Depends(). Một dependency là một hàm có thể được tự động gọi bởi FastAPI trước khi thực thi endpoint. Điều này cho phép tách các đoạn code chung như xác thực, kết nối DB hoặc xác thực dữ liệu.

### #158. Làm thế nào để tạo một dependency có thể tái sử dụng để lấy người dùng hiện tại đã xác thực?
**Mức độ:** `Mid-level`

Để tạo một dependency xác thực, định nghĩa một hàm async để trích xuất và xác thực token (ví dụ: từ header). Hàm này có thể raise HTTPException nếu chưa xác thực. Sau đó sử dụng Depends(get_current_user) trong các endpoint được bảo vệ. FastAPI thực thi dependency trước endpoint và tiêm kết quả vào.

### #159. Làm thế nào để định nghĩa một endpoint bất đồng bộ trong FastAPI?
**Mức độ:** `Mid-level`

Để định nghĩa một endpoint bất đồng bộ, sử dụng async def thay vì def. FastAPI tự động phát hiện nếu hàm là async và xử lý nó chính xác với asyncio. Các endpoint async cho phép sử dụng await cho các thao tác I/O không chặn như các cuộc gọi DB hoặc HTTP. Đối với code bị chặn, hãy ưa thích def thông thường.

### #160. Sự khác biệt giữa async def và def cho một endpoint FastAPI là gì?
**Mức độ:** `Mid-level`

Các endpoint async def chạy trực tiếp trong event loop asyncio và có thể sử dụng await. Các endpoint def được thực thi trong một thread pool bên ngoài để không chặn event loop. Sử dụng async def cho code async native (aiohttp, asyncpg) và def cho code blocking (requests, psycopg2) để tối ưu hóa hiệu năng.

### #161. Làm thế nào để raise một lỗi HTTP tùy chỉnh trong FastAPI?
**Mức độ:** `Mid-level`

FastAPI cung cấp HTTPException để raise các lỗi HTTP với mã trạng thái và thông báo. Chỉ cần import HTTPException từ fastapi và raise nó với raise HTTPException(status_code=404, detail="Item not found"). Tham số detail trở thành body của phản hồi lỗi JSON được trả về cho client.

### #162. Tài liệu tương tác tự động được tạo bởi FastAPI nằm ở đâu?
**Mức độ:** `Mid-level`

FastAPI tự động tạo hai giao diện tài liệu. Swagger UI có sẵn tại /docs và cung cấp một giao diện tương tác để kiểm thử các endpoint. ReDoc có sẵn tại /redoc với cách trình bày dễ đọc hơn. Các tài liệu này được tạo từ type hints, Pydantic models và docstrings của code.

### #163. Làm thế nào để thêm middleware vào một ứng dụng FastAPI?
**Mức độ:** `Mid-level`

FastAPI hỗ trợ ASGI middlewares. Để thêm một middleware tùy chỉnh, sử dụng decorator @app.middleware("http") trên một hàm async nhận request và call_next. Hàm này phải gọi response = await call_next(request) để chuyển sang handler tiếp theo, sau đó có thể chỉnh sửa phản hồi trước khi trả về.

### #164. Làm thế nào để cấu hình CORS trong FastAPI?
**Mức độ:** `Mid-level`

FastAPI bao gồm CORSMiddleware từ starlette.middleware.cors. Nó được thêm vào với app.add_middleware() bằng cách cấu hình các origins, methods, headers và credentials được phép. Điều này là cần thiết để cho phép các ứng dụng frontend ở các domain khác gọi API. Trong quá trình phát triển, allow_origins=["*"] có thể được sử dụng tạm thời.

### #165. Server ASGI nào được khuyến nghị để chạy FastAPI trong môi trường production?
**Mức độ:** `Mid-level`

Uvicorn là server ASGI được khuyến nghị cho FastAPI trong môi trường production, thường đứng sau Gunicorn làm process manager với các Uvicorn workers. Lệnh điển hình là gunicorn main:app -w 4 -k uvicorn.workers.UvicornWorker. Điều này cho phép có nhiều workers để xử lý tải trong khi vẫn hưởng lợi từ hiệu năng async của Uvicorn.

### #166. Làm thế nào để tổ chức một ứng dụng FastAPI lớn với nhiều routers?
**Mức độ:** `Mid-level`

FastAPI sử dụng APIRouter để mô-đun hóa các ứng dụng. Mỗi module có thể định nghĩa router riêng với các routes của nó, sau đó router chính bao gồm nó qua app.include_router(). Bạn có thể chỉ định prefix ("/users"), tags cho tài liệu và các dependencies chung cho tất cả các routes trong router.

### #167. Làm thế nào để định nghĩa một Pydantic model với các trường tùy chọn và giá trị mặc định?
**Mức độ:** `Mid-level`

Trong Pydantic, một trường là tùy chọn nếu có giá trị mặc định (bao gồm None). Đối với một trường tùy chọn nullable, sử dụng Optional[type] = None hoặc type | None = None. Đối với một trường có giá trị mặc định khác None, chỉ cần gán giá trị. Các trường không có giá trị mặc định là bắt buộc và sự vắng mặt của chúng sẽ raise ValidationError.

### #168. Làm thế nào để xử lý các sự kiện startup và shutdown trong FastAPI?
**Mức độ:** `Mid-level`

FastAPI hiện đại sử dụng các sự kiện lifespan thông qua một async context manager. Định nghĩa một hàm async với @asynccontextmanager yield giữa code khởi động và tắt máy. Hàm này được truyền vào tham số lifespan của FastAPI(). Các decorator @app.on_event cũ đã bị deprecated nhưng vẫn còn hoạt động.

### #169. Làm thế nào để trả về một mã trạng thái HTTP khác 200 cho một phản hồi thành công?
**Mức độ:** `Mid-level`

FastAPI cho phép chỉ định status_code trong decorator route. Ví dụ, @app.post("/items", status_code=201) trả về 201 Created. Bạn cũng có thể sử dụng các hằng số từ starlette.status như status.HTTP_201_CREATED để dễ đọc hơn. status_code của decorator cũng được sử dụng trong tài liệu OpenAPI.

### #170. Làm thế nào để định nghĩa một response model để tài liệu hóa và xác thực dữ liệu đầu ra từ một endpoint?
**Mức độ:** `Mid-level`

FastAPI cho phép chỉ định response_model trong decorator route để tài liệu hóa và lọc các phản hồi. Pydantic model định nghĩa các trường được trả về và kiểu của chúng. FastAPI tự động lọc các trường không được định nghĩa trong model, điều này hữu ích để loại trừ dữ liệu nhạy cảm như mật khẩu đã hash.
