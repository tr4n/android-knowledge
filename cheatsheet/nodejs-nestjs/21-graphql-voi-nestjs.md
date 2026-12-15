# 21. GraphQL với NestJS

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 25
- **Phân bố mức độ:** Junior: 0 | Mid-level: 25 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#424** (`Mid-level`) — GraphQL là gì?
- **#425** (`Mid-level`) — Vai trò chính của một schema GraphQL là gì?
- **#426** (`Mid-level`) — Sự khác biệt giữa Query và Mutation là gì?
- **#427** (`Mid-level`) — Resolver trong GraphQL là gì?
- **#428** (`Mid-level`) — Decorator NestJS nào định nghĩa một Query GraphQL?
- **#429** (`Mid-level`) — Làm thế nào để định nghĩa một kiểu Object trong schema GraphQL với NestJS?
- **#430** (`Mid-level`) — Vai trò của decorator @Resolver() trong NestJS là gì?
- **#431** (`Mid-level`) — Làm thế nào để nhận đối số trong một Query GraphQL với NestJS?
- **#432** (`Mid-level`) — Lợi thế chính của Apollo Server với NestJS là gì?
- **#433** (`Mid-level`) — Làm thế nào để cấu hình module GraphQL trong NestJS?
- **#434** (`Mid-level`) — Sự khác biệt giữa code-first và schema-first trong NestJS GraphQL là gì?
- **#435** (`Mid-level`) — Làm thế nào để định nghĩa một trường nullable trong schema GraphQL với NestJS?
- **#436** (`Mid-level`) — Decorator nào định nghĩa một Mutation trong NestJS GraphQL?
- **#437** (`Mid-level`) — Làm thế nào để truy cập context của request trong một resolver NestJS?
- **#438** (`Mid-level`) — Làm thế nào để định nghĩa một Input Type cho các đối số phức tạp?
- **#439** (`Mid-level`) — Lợi thế của việc dùng @ResolveField() trong NestJS là gì?
- **#440** (`Mid-level`) — Vấn đề N+1 trong GraphQL là gì?
- **#441** (`Mid-level`) — Vai trò chính của DataLoader trong GraphQL là gì?
- **#442** (`Mid-level`) — Làm thế nào để triển khai phân trang trong GraphQL với NestJS?
- **#443** (`Mid-level`) — Làm thế nào để xử lý lỗi tùy chỉnh trong NestJS GraphQL?
- **#444** (`Mid-level`) — Subscription GraphQL là gì và khi nào nên dùng?
- **#445** (`Mid-level`) — Làm thế nào để cấu hình Subscriptions với Apollo Server trong NestJS?
- **#446** (`Mid-level`) — Thực hành tốt nhất để tổ chức các resolver trong một dự án NestJS GraphQL là gì?
- **#447** (`Mid-level`) — Làm thế nào để triển khai xác thực trong GraphQL với NestJS?
- **#448** (`Mid-level`) — Nên áp dụng chiến lược nào để tối ưu hiệu năng của API GraphQL trong môi trường production?

---

## Câu hỏi & Câu trả lời nhanh

### #424. GraphQL là gì?
**Mức độ:** `Mid-level`

GraphQL là một ngôn ngữ truy vấn cho API được Facebook phát triển, cho phép client yêu cầu chính xác dữ liệu mà nó cần. Khác với REST nơi mỗi endpoint trả về một cấu trúc cố định, GraphQL cung cấp một điểm vào duy nhất với schema được định kiểu mạnh. Cách tiếp cận này giảm over-fetching và under-fetching dữ liệu đồng thời cải thiện hiệu năng ứng dụng.

### #425. Vai trò chính của một schema GraphQL là gì?
**Mức độ:** `Mid-level`

Schema GraphQL định nghĩa toàn bộ cấu trúc API bằng cách chỉ định các kiểu dữ liệu khả dụng, queries, mutations và các quan hệ giữa các thực thể. Nó đóng vai trò như một hợp đồng giữa client và server, cho phép xác thực truy vấn tự động và tự động hoàn thành trong các công cụ phát triển. Schema sử dụng Schema Definition Language (SDL) để mô tả các kiểu và trường của chúng một cách khai báo.

### #426. Sự khác biệt giữa Query và Mutation là gì?
**Mức độ:** `Mid-level`

Queries được dùng để đọc dữ liệu mà không làm thay đổi trạng thái server, trong khi Mutations dùng để tạo, cập nhật hoặc xóa dữ liệu. Sự phân biệt ngữ nghĩa này giúp hiểu được ý định của một thao tác và cho phép server áp dụng các tối ưu hóa cụ thể. Theo quy ước, Queries có thể được thực thi song song, trong khi Mutations được thực thi tuần tự để đảm bảo tính nhất quán của dữ liệu.

### #427. Resolver trong GraphQL là gì?
**Mức độ:** `Mid-level`

Resolver là một hàm trả về dữ liệu cho một trường cụ thể trong schema GraphQL. Mỗi trường có thể có resolver riêng định nghĩa cách lấy hoặc tính toán giá trị của trường đó. Resolver nhận bốn đối số tiêu chuẩn: parent (kết quả từ resolver cha), args (đối số truy vấn), context (dữ liệu dùng chung) và info (siêu dữ liệu truy vấn). Kiến trúc này mang lại sự linh hoạt lớn trong việc tổng hợp dữ liệu từ nhiều nguồn.

### #428. Decorator NestJS nào định nghĩa một Query GraphQL?
**Mức độ:** `Mid-level`

Decorator @Query() của NestJS GraphQL định nghĩa một thao tác đọc trong schema. Nó được áp dụng cho một phương thức của lớp resolver và tự động tạo ra kiểu trả về trong schema SDL. Decorator chấp nhận một đối số tùy chọn để chỉ định tên query và các tùy chọn cấu hình như mô tả hoặc deprecation. Cách tiếp cận code-first này đơn giản hóa đáng kể việc tạo API GraphQL.

### #429. Làm thế nào để định nghĩa một kiểu Object trong schema GraphQL với NestJS?
**Mức độ:** `Mid-level`

Decorator @ObjectType() áp dụng cho một lớp TypeScript định nghĩa một kiểu GraphQL trong cách tiếp cận code-first của NestJS. Các thuộc tính của lớp trở thành các trường GraphQL bằng cách dùng @Field() để chỉ định kiểu và tính nullable. Phương pháp này mang lại lợi thế tái sử dụng các lớp TypeScript làm DTO và thực thể Prisma, đồng thời được hưởng lợi từ việc xác thực kiểu tại thời điểm biên dịch.

### #430. Vai trò của decorator @Resolver() trong NestJS là gì?
**Mức độ:** `Mid-level`

Decorator @Resolver() đánh dấu một lớp là resolver GraphQL và có thể nhận kiểu đối tượng liên kết làm tham số. Nó cho phép NestJS tự động đăng ký các queries, mutations và field resolver được định nghĩa trong lớp. Decorator này cũng hỗ trợ dependency injection, cho phép tiêm các service vào constructor để truy cập dữ liệu. Cách tiếp cận hướng đối tượng này giúp việc tổ chức mã và tái sử dụng logic nghiệp vụ dễ dàng hơn.

### #431. Làm thế nào để nhận đối số trong một Query GraphQL với NestJS?
**Mức độ:** `Mid-level`

Decorator @Args() lấy các đối số được truyền vào một query hoặc mutation GraphQL. Nó có thể trích xuất một đối số cụ thể theo tên hoặc lấy tất cả đối số dưới dạng một đối tượng. Đối với các đối số phức tạp, việc tạo một lớp InputType với @InputType() và @Field() định nghĩa một cấu trúc có kiểu có thể tái sử dụng. NestJS tự động xác thực kiểu và có thể tích hợp các validation pipe để kiểm tra các ràng buộc nghiệp vụ.

### #432. Lợi thế chính của Apollo Server với NestJS là gì?
**Mức độ:** `Mid-level`

Apollo Server tích hợp native với NestJS thông qua gói @nestjs/apollo, cung cấp cấu hình đơn giản hóa và các tính năng nâng cao như GraphQL playground, plugin, tracing và xử lý lỗi tinh vi. Sự tích hợp này cho phép tận dụng hệ sinh thái Apollo (client cache, federation, studio) trong khi vẫn duy trì kiến trúc mô-đun của NestJS. Apollo Server cũng xử lý việc thực thi truy vấn, xác thực schema và introspection tự động.

### #433. Làm thế nào để cấu hình module GraphQL trong NestJS?
**Mức độ:** `Mid-level`

Cấu hình module GraphQL được thực hiện qua GraphQLModule.forRoot() trong module chính, chỉ định driver (Apollo hoặc Mercurius), cách tiếp cận (code-first hoặc schema-first) và các tùy chọn như autoSchemaFile để tự động tạo schema. Có thể cấu hình playground, context dùng chung, plugin và bộ định dạng lỗi. Cách tiếp cận code-first với autoSchemaFile tự động tạo file schema.gql từ các decorator TypeScript.

### #434. Sự khác biệt giữa code-first và schema-first trong NestJS GraphQL là gì?
**Mức độ:** `Mid-level`

Cách tiếp cận code-first tự động tạo schema GraphQL từ các decorator TypeScript, cung cấp một nguồn chân lý duy nhất và xác thực kiểu tại thời điểm biên dịch. Cách tiếp cận schema-first bắt đầu từ một file .graphql SDL và tạo ra các kiểu TypeScript, cho phép kiểm soát schema chi tiết hơn nhưng đòi hỏi đồng bộ thủ công. Code-first được khuyến nghị cho các dự án mới vì nó giảm trùng lặp và tạo điều kiện cho việc refactoring nhờ kiểu mạnh.

### #435. Làm thế nào để định nghĩa một trường nullable trong schema GraphQL với NestJS?
**Mức độ:** `Mid-level`

Trong cách tiếp cận code-first, một trường mặc định là nullable trong GraphQL, khác với TypeScript. Để làm cho một trường non-nullable, dùng tùy chọn nullable: false trong decorator @Field(). Điều quan trọng là đồng bộ tính nullable giữa TypeScript (với ?) và GraphQL để tránh sự không nhất quán. Các trường non-nullable đảm bảo với client rằng giá trị sẽ luôn tồn tại, cải thiện độ vững chắc của schema và giảm các kiểm tra phía client.

### #436. Decorator nào định nghĩa một Mutation trong NestJS GraphQL?
**Mức độ:** `Mid-level`

Decorator @Mutation() áp dụng cho một phương thức resolver định nghĩa một thao tác sửa đổi trong schema GraphQL. Nó hoạt động tương tự @Query() nhưng chỉ rõ ý định sửa đổi dữ liệu. Mutation nhận đối số qua @Args() và thường trả về đối tượng đã sửa đổi hoặc một trạng thái thành công. Theo quy ước, việc đặt tên mutation bằng các động từ hành động như createUser hoặc updatePost giúp cải thiện độ rõ ràng của API.

### #437. Làm thế nào để truy cập context của request trong một resolver NestJS?
**Mức độ:** `Mid-level`

Decorator @Context() tiêm context dùng chung của request GraphQL vào resolver. Context có thể được cấu hình trong GraphQLModule.forRoot() qua tùy chọn context, cho phép thêm dữ liệu như người dùng đã xác thực, dataloader hoặc service. Điều này tránh việc truyền các thông tin đó dưới dạng đối số query trong khi vẫn làm cho chúng truy cập được bởi mọi resolver. Context được tạo một lần cho mỗi request và được chia sẻ giữa tất cả các resolver tham gia vào việc thực thi nó.

### #438. Làm thế nào để định nghĩa một Input Type cho các đối số phức tạp?
**Mức độ:** `Mid-level`

Decorator @InputType() tạo một kiểu đầu vào có thể tái sử dụng cho các đối số của mutation hoặc query. Khác với @ObjectType() định nghĩa các kiểu đầu ra, @InputType() định nghĩa cấu trúc dữ liệu được gửi bởi client. Các thuộc tính được chú thích bằng @Field() để chỉ định kiểu và xác thực. Cách tiếp cận này thúc đẩy việc tái sử dụng mã và cho phép áp dụng xác thực với class-validator bằng cách kết hợp @InputType() với các decorator xác thực.

### #439. Lợi thế của việc dùng @ResolveField() trong NestJS là gì?
**Mức độ:** `Mid-level`

Decorator @ResolveField() định nghĩa một resolver cho một trường cụ thể của một kiểu GraphQL, giải quyết các quan hệ và trường được tính toán theo cách lazy. Điều này tối ưu hóa hiệu năng bằng cách chỉ tải dữ liệu khi client yêu cầu rõ ràng. Ví dụ, giải quyết quan hệ posts trên kiểu User chỉ khi client bao gồm trường này trong query của họ. Cách tiếp cận này tránh over-fetching và cho phép các chiến lược batching với DataLoader.

### #440. Vấn đề N+1 trong GraphQL là gì?
**Mức độ:** `Mid-level`

Vấn đề N+1 xảy ra khi một resolver thực hiện một truy vấn cơ sở dữ liệu cho từng phần tử trong một danh sách, dẫn đến 1 truy vấn ban đầu cộng N truy vấn bổ sung. Ví dụ, tải một danh sách 100 user rồi thực hiện một truy vấn riêng cho posts của mỗi user tạo ra 101 truy vấn. Vấn đề này làm suy giảm hiệu năng đáng kể và có thể làm quá tải cơ sở dữ liệu. Giải pháp là dùng DataLoader để batching các truy vấn hoặc triển khai các phép join SQL tối ưu.

### #441. Vai trò chính của DataLoader trong GraphQL là gì?
**Mức độ:** `Mid-level`

DataLoader là một thư viện batching và caching giải quyết vấn đề N+1 bằng cách nhóm nhiều yêu cầu riêng lẻ thành một truy vấn batch duy nhất. Nó thu thập tất cả các khóa được yêu cầu trong một tick của event loop rồi thực thi một truy vấn tối ưu duy nhất. DataLoader cũng cung cấp cache theo từng request để tránh tải cùng một dữ liệu nhiều lần. Trong NestJS, việc tạo DataLoader trong context GraphQL cho phép chia sẻ chúng giữa tất cả các resolver của cùng một request.

### #442. Làm thế nào để triển khai phân trang trong GraphQL với NestJS?
**Mức độ:** `Mid-level`

Phân trang dựa trên cursor được khuyến nghị trong GraphQL vì hiệu năng và tính nhất quán với dữ liệu thay đổi. Triển khai một kiểu trả về với edges (chứa node và cursor) và pageInfo (hasNextPage, hasPreviousPage) theo đặc tả Relay. Các đối số first/after và last/before cho phép điều hướng hai chiều. NestJS hỗ trợ việc triển khai này thông qua các kiểu có thể tái sử dụng và sự tích hợp với Prisma vốn hỗ trợ native phân trang dựa trên cursor.

### #443. Làm thế nào để xử lý lỗi tùy chỉnh trong NestJS GraphQL?
**Mức độ:** `Mid-level`

Ném ra các exception NestJS chuẩn được tự động chuyển đổi thành lỗi GraphQL với mã thích hợp. Đối với lỗi tùy chỉnh, tạo các lớp kế thừa từ ApolloError hoặc dùng các exception có sẵn như UserInputError, AuthenticationError hoặc ForbiddenError. Cấu hình một formatError toàn cục trong GraphQLModule để tùy chỉnh cấu trúc lỗi trả về cho client. Cách tiếp cận này cho phép xử lý lỗi một cách nhất quán đồng thời bảo vệ các chi tiết nhạy cảm trong môi trường production.

### #444. Subscription GraphQL là gì và khi nào nên dùng?
**Mức độ:** `Mid-level`

Subscription cho phép server đẩy dữ liệu đến client theo thời gian thực qua WebSocket, lý tưởng cho thông báo, chat hoặc dữ liệu trực tiếp. Trong NestJS, dùng decorator @Subscription() với một async generator hoặc PubSub để phát các sự kiện. Subscription duy trì một kết nối liên tục, khác với queries/mutations vốn chỉ diễn ra một lần. Chỉ dùng cho các trường hợp thực sự cần thời gian thực vì chúng tiêu tốn nhiều tài nguyên server hơn polling hoặc truy vấn lặp lại.

### #445. Làm thế nào để cấu hình Subscriptions với Apollo Server trong NestJS?
**Mức độ:** `Mid-level`

Cấu hình module GraphQL với subscriptions được bật bằng cách chỉ định transport WebSocket trong tùy chọn installSubscriptionHandlers hoặc subscriptions. Cài đặt các gói graphql-subscriptions và graphql-ws để xử lý giao thức WebSocket. Tạo một PubSub provider có thể tiêm để phát và đăng ký các sự kiện trên toàn ứng dụng. Trong production, dùng một PubSub phân tán như Redis PubSub để hỗ trợ mở rộng theo chiều ngang và chia sẻ sự kiện giữa nhiều instance server.

### #446. Thực hành tốt nhất để tổ chức các resolver trong một dự án NestJS GraphQL là gì?
**Mức độ:** `Mid-level`

Tổ chức các resolver theo miền nghiệp vụ bằng cách tạo một module cho mỗi thực thể với resolver, service và các kiểu liên quan của nó. Mỗi resolver nên chịu trách nhiệm cho một kiểu GraphQL duy nhất và ủy thác logic nghiệp vụ cho các service được tiêm. Đặt các field resolver trong cùng file với resolver chính để duy trì tính gắn kết. Kiến trúc mô-đun này tạo điều kiện cho việc bảo trì, kiểm thử và cho phép tái sử dụng service giữa các resolver hoặc endpoint REST khác nhau nếu cần.

### #447. Làm thế nào để triển khai xác thực trong GraphQL với NestJS?
**Mức độ:** `Mid-level`

Dùng các Guard của NestJS với decorator @UseGuards() trên các resolver hoặc phương thức cụ thể để bảo vệ các thao tác GraphQL. Tạo một AuthGuard trích xuất token JWT từ context GraphQL và xác thực người dùng. Tiêm người dùng đã xác thực vào context qua GraphQLModule.forRoot() để các resolver có thể truy cập thông qua @Context() hoặc một decorator tùy chỉnh @CurrentUser(). Cách tiếp cận này tái sử dụng các cơ chế xác thực chuẩn của NestJS trong khi thích ứng với context GraphQL.

### #448. Nên áp dụng chiến lược nào để tối ưu hiệu năng của API GraphQL trong môi trường production?
**Mức độ:** `Mid-level`

Kết hợp nhiều kỹ thuật: triển khai DataLoader để tránh N+1, bật query complexity analysis để giới hạn các truy vấn tốn kém, cấu hình caching với Apollo Cache Control, dùng phân trang cursor-based, và giám sát hiệu năng với Apollo Studio hoặc các công cụ tracing. Giới hạn độ sâu truy vấn với depthLimit và tắt introspection trong production để bảo mật. Tối ưu các resolver bằng cách chỉ tải các trường được yêu cầu và dùng các chỉ mục cơ sở dữ liệu phù hợp cho các trường thường được lọc.
