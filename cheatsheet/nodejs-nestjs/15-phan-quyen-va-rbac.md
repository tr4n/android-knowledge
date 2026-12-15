# 15. Phân quyền và RBAC

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#294** (`Mid-level`) — RBAC (Role-Based Access Control) là gì?
- **#295** (`Mid-level`) — Sự khác biệt giữa authentication và authorization là gì?
- **#296** (`Mid-level`) — Decorator NestJS nào cho phép tạo một custom guard?
- **#297** (`Mid-level`) — Trong RBAC, một 'permission' (quyền) đại diện cho điều gì?
- **#298** (`Mid-level`) — Làm thế nào để gắn một guard vào một controller trong NestJS?
- **#299** (`Mid-level`) — Lợi ích chính của việc dùng SetMetadata để lưu các vai trò yêu cầu là gì?
- **#300** (`Mid-level`) — Trong một guard RBAC, làm thế nào để lấy người dùng từ request?
- **#301** (`Mid-level`) — Chiến lược nào cho phép kiểm tra xem một người dùng có ÍT NHẤT MỘT trong các vai trò yêu cầu không?
- **#302** (`Mid-level`) — Làm thế nào để triển khai một guard kiểm tra quyền sở hữu tài nguyên (resource ownership)?
- **#303** (`Mid-level`) — Tại sao nên dùng một decorator tùy chỉnh @Roles() thay vì dùng @SetMetadata() trực tiếp?
- **#304** (`Mid-level`) — Trong RBAC, cách tiếp cận nào cho phép quản lý các quyền chi tiết (ví dụ: 'user:read', 'user:write')?
- **#305** (`Mid-level`) — Làm thế nào để cho phép truy cập một route mà không cần xác thực trong một guard toàn cục?
- **#306** (`Mid-level`) — Sự khác biệt giữa @UseGuards(RolesGuard) cục bộ và APP_GUARD toàn cục là gì?
- **#307** (`Mid-level`) — Làm thế nào để triển khai một hệ thống phân quyền với các vai trò phân cấp (ADMIN > MANAGER > USER)?
- **#308** (`Mid-level`) — Trong một guard, điều gì xảy ra nếu canActivate() trả về false?
- **#309** (`Mid-level`) — Làm thế nào để xử lý phân quyền trong ngữ cảnh GraphQL với NestJS?
- **#310** (`Mid-level`) — Mẫu thiết kế nào cho phép kết hợp nhiều điều kiện phân quyền (vai trò + quyền + ownership)?
- **#311** (`Mid-level`) — Làm thế nào để xử lý phân quyền cho các thao tác bulk (ví dụ: xóa nhiều tài nguyên)?
- **#312** (`Mid-level`) — Chiến lược nào cho phép quản lý các quyền động được lưu trong cơ sở dữ liệu?
- **#313** (`Mid-level`) — Làm thế nào để kiểm thử một guard RBAC trong unit test của NestJS?

---

## Câu hỏi & Câu trả lời nhanh

### #294. RBAC (Role-Based Access Control) là gì?
**Mức độ:** `Mid-level`

RBAC là một hệ thống kiểm soát truy cập cấp quyền cho người dùng dựa trên vai trò của họ. Thay vì quản lý quyền riêng lẻ cho từng người dùng, RBAC nhóm các quyền thành các vai trò (ví dụ: ADMIN, USER, MANAGER) và gán các vai trò này cho người dùng. Điều này đơn giản hóa việc quản lý truy cập trong ứng dụng, đặc biệt hữu ích trong NestJS với custom guard và decorator metadata.

### #295. Sự khác biệt giữa authentication và authorization là gì?
**Mức độ:** `Mid-level`

Authentication xác minh danh tính người dùng (bạn là ai?), thường thông qua đăng nhập/mật khẩu hoặc token JWT. Authorization xác minh quyền của người dùng (bạn có thể làm gì?), kiểm soát truy cập vào tài nguyên dựa trên vai trò hoặc quyền. Trong NestJS, authentication thường dùng JwtAuthGuard, trong khi authorization dùng custom guard như RolesGuard để kiểm tra quyền truy cập.

### #296. Decorator NestJS nào cho phép tạo một custom guard?
**Mức độ:** `Mid-level`

Để tạo một custom guard trong NestJS, hãy tạo một lớp được trang trí bằng @Injectable() và triển khai interface CanActivate. Interface này yêu cầu phương thức canActivate(context: ExecutionContext) trả về một boolean hoặc Promise. Guard sau đó có thể được áp dụng cho các route bằng @UseGuards(). Kiến trúc này cho phép tiêm các phụ thuộc (service, repository) vào guard để thực hiện các kiểm tra phức tạp.

### #297. Trong RBAC, một 'permission' (quyền) đại diện cho điều gì?
**Mức độ:** `Mid-level`

Một permission đại diện cho một hành động cụ thể mà người dùng có thể thực hiện trên một tài nguyên (ví dụ: user:read, user:write, post:delete). Các permission thường được nhóm thành các vai trò (ví dụ: ADMIN có các quyền user:read, user:write, user:delete). Trong NestJS, các permission có thể được kiểm tra trong một custom guard bằng cách so sánh các quyền mà route yêu cầu với các quyền của người dùng. Điều này cung cấp khả năng kiểm soát truy cập chi tiết hơn so với chỉ dùng vai trò.

### #298. Làm thế nào để gắn một guard vào một controller trong NestJS?
**Mức độ:** `Mid-level`

Để gắn một guard vào controller hoặc route, hãy dùng decorator @UseGuards() phía trên lớp controller (áp dụng cho tất cả route) hoặc phía trên một phương thức cụ thể (chỉ áp dụng cho một route). Có thể truyền nhiều guard vào @UseGuards() và chúng sẽ được thực thi theo thứ tự. Ngoài ra, một guard có thể được đăng ký toàn cục bằng APP_GUARD trong module để áp dụng cho toàn bộ ứng dụng.

### #299. Lợi ích chính của việc dùng SetMetadata để lưu các vai trò yêu cầu là gì?
**Mức độ:** `Mid-level`

SetMetadata cho phép lưu metadata tùy chỉnh trên các route (ví dụ: vai trò yêu cầu) có thể được đọc động trong một guard thông qua Reflector. Điều này cho phép tạo một hệ thống phân quyền khai báo, trong đó các vai trò được định nghĩa trực tiếp trên route bằng một decorator (ví dụ: @Roles('ADMIN', 'MANAGER')), và một guard duy nhất (RolesGuard) có thể đọc metadata này cho tất cả các endpoint. Cách tiếp cận này tránh trùng lặp logic phân quyền và tập trung hóa việc quản lý quyền.

### #300. Trong một guard RBAC, làm thế nào để lấy người dùng từ request?
**Mức độ:** `Mid-level`

Trong một guard NestJS, người dùng đã xác thực có thể được truy cập qua context.switchToHttp().getRequest().user sau khi một guard xác thực (ví dụ: JwtAuthGuard) đã giải mã token và gắn người dùng vào request. ExecutionContext cho phép truy cập request HTTP bên dưới. Người dùng này thường chứa ID, vai trò và quyền cần thiết cho việc kiểm tra phân quyền. Điều quan trọng là áp dụng guard xác thực trước guard phân quyền.

### #301. Chiến lược nào cho phép kiểm tra xem một người dùng có ÍT NHẤT MỘT trong các vai trò yêu cầu không?
**Mức độ:** `Mid-level`

Để kiểm tra xem một người dùng có ít nhất một trong các vai trò yêu cầu hay không, hãy dùng phương thức Array.some() trả về true nếu có ít nhất một phần tử thỏa mãn điều kiện. Cách triển khai là user.roles.some(role => requiredRoles.includes(role)). Điều này lặp qua các vai trò của người dùng và kiểm tra xem có vai trò nào nằm trong danh sách vai trò yêu cầu không. Ngoài ra, every() kiểm tra xem tất cả các vai trò có hiện diện không (logic AND thay vì OR). Cách tiếp cận linh hoạt này cho phép quản lý các route có thể truy cập bởi nhiều vai trò khác nhau.

### #302. Làm thế nào để triển khai một guard kiểm tra quyền sở hữu tài nguyên (resource ownership)?
**Mức độ:** `Mid-level`

Để xác minh quyền sở hữu tài nguyên, hãy lấy ID tài nguyên từ các tham số route (ví dụ: context.switchToHttp().getRequest().params.id), tải tài nguyên từ cơ sở dữ liệu thông qua một service được tiêm, rồi so sánh resource.userId với user.id của người dùng đã xác thực. Nếu các ID khớp nhau, người dùng là chủ sở hữu và guard trả về true. Cách tiếp cận này hạn chế truy cập vào tài nguyên ngay cả với người dùng đã xác thực, bằng cách xác minh rằng họ thực sự sở hữu tài nguyên được nhắm tới.

### #303. Tại sao nên dùng một decorator tùy chỉnh @Roles() thay vì dùng @SetMetadata() trực tiếp?
**Mức độ:** `Mid-level`

Tạo một decorator tùy chỉnh @Roles() mang lại nhiều lợi ích: mã dễ đọc hơn (ý định rõ ràng), type-safety với TypeScript (tự động hoàn thành và xác thực vai trò), và trừu tượng hóa các chi tiết triển khai (nếu khóa metadata thay đổi, chỉ cần sửa decorator). Ví dụ, @Roles('ADMIN') rõ ràng hơn @SetMetadata('roles', ['ADMIN']). Điều này tuân theo các thông lệ tốt nhất của NestJS và giúp bảo trì mã dễ dàng hơn.

### #304. Trong RBAC, cách tiếp cận nào cho phép quản lý các quyền chi tiết (ví dụ: 'user:read', 'user:write')?
**Mức độ:** `Mid-level`

Permission-Based Access Control (PBAC) cho phép quản lý các quyền chi tiết thay vì các vai trò toàn cục. Thay vì kiểm tra xem user.roles có chứa 'ADMIN' hay không, ta kiểm tra xem user.permissions có chứa 'user:write' hay không. Mỗi vai trò được liên kết với một tập hợp các quyền cụ thể (ví dụ: MANAGER có ['user:read', 'user:update'] nhưng không có 'user:delete'). Cách tiếp cận này cung cấp khả năng kiểm soát chi tiết hơn so với RBAC thuần túy và phù hợp với các ứng dụng phức tạp đòi hỏi phân quyền chi tiết theo từng hành động và tài nguyên.

### #305. Làm thế nào để cho phép truy cập một route mà không cần xác thực trong một guard toàn cục?
**Mức độ:** `Mid-level`

Để tạo các route công khai với một guard toàn cục, hãy dùng @SetMetadata('isPublic', true) trên các route công khai và kiểm tra metadata này trong guard bằng Reflector. Nếu isPublic là true, guard trả về true ngay lập tức mà không kiểm tra xác thực. Cách tiếp cận opt-out này bảo mật toàn bộ ứng dụng theo mặc định trong khi cho phép rõ ràng một số route công khai (ví dụ: login, register, health checks). Cách này an toàn hơn việc phải bảo vệ từng route riêng lẻ.

### #306. Sự khác biệt giữa @UseGuards(RolesGuard) cục bộ và APP_GUARD toàn cục là gì?
**Mức độ:** `Mid-level`

@UseGuards(RolesGuard) áp dụng cục bộ chỉ thực thi trên controller hoặc route cụ thể nơi nó được khai báo. APP_GUARD đăng ký trong module với useClass: RolesGuard tự động áp dụng cho tất cả route của ứng dụng. Guard toàn cục hữu ích cho xác thực (kiểm tra JWT ở mọi nơi), trong khi guard cục bộ phù hợp cho phân quyền cụ thể (kiểm tra vai trò chỉ trên một số route). Guard toàn cục và cục bộ có thể cùng tồn tại và thực thi theo thứ tự (toàn cục rồi cục bộ).

### #307. Làm thế nào để triển khai một hệ thống phân quyền với các vai trò phân cấp (ADMIN > MANAGER > USER)?
**Mức độ:** `Mid-level`

Để triển khai phân cấp vai trò, hãy tạo một map phân cấp xác định các vai trò con (ví dụ: {ADMIN: ['MANAGER', 'USER'], MANAGER: ['USER']}). Trong guard, kiểm tra xem người dùng có vai trò yêu cầu HOẶC một trong các vai trò con của nó không. Ví dụ, nếu route yêu cầu MANAGER, một ADMIN có thể truy cập vì MANAGER nằm trong các vai trò con của họ. Cách tiếp cận này tránh trùng lặp quyền và dễ dàng quản lý các đặc quyền tăng dần (ADMIN tự động kế thừa các quyền MANAGER và USER).

### #308. Trong một guard, điều gì xảy ra nếu canActivate() trả về false?
**Mức độ:** `Mid-level`

Khi canActivate() trả về false, NestJS tự động ném ra một ForbiddenException với mã HTTP 403 (Forbidden) và chặn truy cập vào route. Request bị gián đoạn ngay lập tức và handler của route không bao giờ được thực thi. Nếu guard cần trả về mã 401 (Unauthorized) để báo hiệu thiếu xác thực, nó phải ném ra một UnauthorizedException một cách rõ ràng thay vì trả về false. Các exception được ném trong guard có thể được bắt bởi exception filter để tùy chỉnh phản hồi lỗi.

### #309. Làm thế nào để xử lý phân quyền trong ngữ cảnh GraphQL với NestJS?
**Mức độ:** `Mid-level`

Trong ngữ cảnh GraphQL, guard không thể dùng context.switchToHttp() vì request không đi qua giao thức HTTP tiêu chuẩn. Hãy dùng GqlExecutionContext.create(context).getContext() để truy cập ngữ cảnh GraphQL chứa đối tượng req với người dùng đã xác thực. Phần còn lại của logic phân quyền (kiểm tra vai trò, quyền) vẫn giữ nguyên. Guard của NestJS hoạt động với GraphQL bằng cách điều chỉnh ngữ cảnh này. @UseGuards() có thể được áp dụng trên các resolver @Query() và @Mutation().

### #310. Mẫu thiết kế nào cho phép kết hợp nhiều điều kiện phân quyền (vai trò + quyền + ownership)?
**Mức độ:** `Mid-level`

Một policy-based guard cho phép đánh giá các policy tổng hợp với logic AND/OR để kết hợp nhiều điều kiện phân quyền. Thay vì tạo nhiều guard riêng biệt, một policy định nghĩa các quy tắc phức tạp (ví dụ: 'user:update' yêu cầu (role=ADMIN OR (role=MANAGER AND ownership=true))). Guard đánh giá policy dựa trên ngữ cảnh. Ngoài ra, xếp chồng nhiều guard với @UseGuards(RolesGuard, PermissionsGuard, OwnershipGuard) cũng hoạt động nhưng tạo ra sự ràng buộc chặt và ít linh hoạt hơn cho các điều kiện kết hợp.

### #311. Làm thế nào để xử lý phân quyền cho các thao tác bulk (ví dụ: xóa nhiều tài nguyên)?
**Mức độ:** `Mid-level`

Đối với các thao tác bulk, hãy tải tất cả tài nguyên từ cơ sở dữ liệu, xác minh quyền sở hữu (ownership) cho từng tài nguyên riêng lẻ, và chỉ cho phép các tài nguyên mà người dùng sở hữu. Điều này ngăn người dùng xóa tài nguyên của người dùng khác bằng cách đưa chúng vào một request bulk. Nếu một số tài nguyên không qua được xác minh, hãy trả về lỗi 403 với các ID không được phép hoặc thực hiện xóa một phần dựa trên logic nghiệp vụ. Cách tiếp cận này đảm bảo an toàn ngay cả trong các thao tác hàng loạt.

### #312. Chiến lược nào cho phép quản lý các quyền động được lưu trong cơ sở dữ liệu?
**Mức độ:** `Mid-level`

Để quản lý các quyền động được lưu trong cơ sở dữ liệu, hãy tải các quyền từ DB trong guard thông qua một service được tiêm, và cache kết quả với Redis hoặc cache in-memory có TTL để tránh truy vấn DB trên mỗi request. Cache bị vô hiệu hóa khi các quyền được sửa đổi. Cách tiếp cận này cho phép sửa đổi quyền mà không cần triển khai lại ứng dụng, không giống như các quyền được hardcode trong mã. Tải các quyền vào token JWT là khả thi nhưng làm token lớn và yêu cầu tạo lại token mỗi khi quyền thay đổi.

### #313. Làm thế nào để kiểm thử một guard RBAC trong unit test của NestJS?
**Mức độ:** `Mid-level`

Để kiểm thử một guard trong unit test, hãy mock ExecutionContext bằng cách tạo một đối tượng triển khai getRequest() trả về một đối tượng req với một user giả chứa các vai trò cần thiết. Sau đó, khởi tạo guard (mock các phụ thuộc của nó như Reflector), gọi phương thức canActivate(mockedContext), và khẳng định rằng kết quả là true hoặc false tùy theo kịch bản. Các test e2e với Supertest kiểm thử tích hợp đầy đủ (request HTTP + guard + route), trong khi unit test cô lập logic của guard.
