# 12. Django REST Framework

- **Công nghệ:** Django (Backend)
- **Số lượng câu hỏi:** 30
- **Phân bố mức độ:** Junior: 0 | Mid-level: 30 | Senior: 0
- **Quay lại:** [Mục lục Django](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#233** (`Mid-level`) — Django REST Framework (DRF) là gì?
- **#234** (`Mid-level`) — Vai trò chính của một Serializer trong DRF là gì?
- **#235** (`Mid-level`) — Sự khác biệt giữa Serializer và ModelSerializer là gì?
- **#236** (`Mid-level`) — Làm thế nào để xác định những trường nào sẽ được đưa vào một ModelSerializer?
- **#237** (`Mid-level`) — Làm thế nào để thêm xác thực tùy chỉnh cho một field cụ thể trong một Serializer?
- **#238** (`Mid-level`) — ViewSet trong Django REST Framework là gì?
- **#239** (`Mid-level`) — Sự khác biệt giữa ViewSet và ModelViewSet là gì?
- **#240** (`Mid-level`) — Làm thế nào để thêm một action tùy chỉnh vào một ViewSet?
- **#241** (`Mid-level`) — Vai trò của một Router trong DRF là gì?
- **#242** (`Mid-level`) — Sự khác biệt giữa DefaultRouter và SimpleRouter là gì?
- **#243** (`Mid-level`) — Làm thế nào để cấu hình xác thực mặc định trong DRF?
- **#244** (`Mid-level`) — Sử dụng lớp xác thực nào cho các API dựa trên token trong DRF?
- **#245** (`Mid-level`) — Làm thế nào để định nghĩa các quyền tùy chỉnh trong DRF?
- **#246** (`Mid-level`) — Sự khác biệt giữa IsAuthenticated và IsAuthenticatedOrReadOnly là gì?
- **#247** (`Mid-level`) — Làm thế nào để cấu hình phân trang mặc định trong DRF?
- **#248** (`Mid-level`) — Ưu điểm chính của CursorPagination so với PageNumberPagination là gì?
- **#249** (`Mid-level`) — Làm thế nào để thêm lọc trên một ViewSet với django-filter?
- **#250** (`Mid-level`) — Throttling trong DRF là gì và nó được dùng để làm gì?
- **#251** (`Mid-level`) — Làm thế nào để cấu hình các tốc độ throttling khác nhau cho người dùng ẩn danh và đã xác thực?
- **#252** (`Mid-level`) — Làm thế nào để triển khai versioning API trong DRF?
- **#253** (`Mid-level`) — Làm thế nào để xử lý các quan hệ lồng nhau trong một Serializer?
- **#254** (`Mid-level`) — Làm thế nào để tùy chỉnh phản hồi lỗi xác thực trong DRF?
- **#255** (`Mid-level`) — Vai trò của SerializerMethodField là gì?
- **#256** (`Mid-level`) — Làm thế nào để triển khai tìm kiếm văn bản trên một ViewSet?
- **#257** (`Mid-level`) — Làm thế nào để bật sắp xếp kết quả trên một endpoint DRF?
- **#258** (`Mid-level`) — Làm thế nào để ghi đè phương thức create() trong ModelSerializer cho logic tùy chỉnh?
- **#259** (`Mid-level`) — Sự khác biệt giữa perform_create() của ViewSet và create() của Serializer là gì?
- **#260** (`Mid-level`) — Làm thế nào để kiểm thử một API DRF với APITestCase?
- **#261** (`Mid-level`) — Làm thế nào để sử dụng Generic Views của DRF để đơn giản hóa code?
- **#262** (`Mid-level`) — Làm thế nào để tự động tạo tài liệu OpenAPI/Swagger với DRF?

---

## Câu hỏi & Câu trả lời nhanh

### #233. Django REST Framework (DRF) là gì?
**Mức độ:** `Mid-level`

Django REST Framework là một toolkit mạnh mẽ và linh hoạt để xây dựng Web API với Django. Nó cung cấp các tính năng như serialization, xác thực, phân quyền, phân trang và tài liệu tự động. Nhờ giao diện có thể duyệt và các thành phần có thể tái sử dụng, DRF đã trở thành tiêu chuẩn thực tế để xây dựng API RESTful trong Python với Django.

### #234. Vai trò chính của một Serializer trong DRF là gì?
**Mức độ:** `Mid-level`

Một Serializer trong DRF chuyển đổi các đối tượng phức tạp như instance của model Django thành các kiểu dữ liệu Python gốc, sau đó có thể dễ dàng được render sang JSON hoặc XML. Nó cũng xử lý việc xác thực dữ liệu đầu vào và deserialization để chuyển đổi dữ liệu JSON thành các đối tượng Python. Serializer là cốt lõi của DRF và cho phép định nghĩa cách biểu diễn dữ liệu của API.

### #235. Sự khác biệt giữa Serializer và ModelSerializer là gì?
**Mức độ:** `Mid-level`

ModelSerializer là một lớp con của Serializer, tự động tạo các trường dựa trên model Django được liên kết. Nó tự động tạo các validator, triển khai các phương thức create() và update() mặc định, và giảm đáng kể mã boilerplate. Serializer yêu cầu định nghĩa thủ công từng trường cùng các phương thức tạo/cập nhật, mang lại nhiều quyền kiểm soát hơn nhưng đòi hỏi nhiều mã hơn.

### #236. Làm thế nào để xác định những trường nào sẽ được đưa vào một ModelSerializer?
**Mức độ:** `Mid-level`

Trong một ModelSerializer, các trường được định nghĩa trong lớp Meta nội bộ thông qua thuộc tính fields. Bạn có thể dùng fields = '__all__' để bao gồm tất cả các trường của model, hoặc một danh sách rõ ràng như fields = ['id', 'name', 'email']. Thuộc tính exclude cho phép loại trừ một số trường. Vì lý do bảo mật, nên liệt kê các trường một cách rõ ràng thay vì dùng '__all__'.

### #237. Làm thế nào để thêm xác thực tùy chỉnh cho một field cụ thể trong một Serializer?
**Mức độ:** `Mid-level`

Để thêm xác thực tùy chỉnh cho một field cụ thể, hãy định nghĩa một method validate_<fieldname> nhận giá trị của field làm đối số. Ví dụ, validate_email(self, value) để xác thực field email. Method phải ném ra serializers.ValidationError nếu xác thực thất bại, hoặc trả về giá trị (có thể đã được sửa đổi) nếu thành công. Đối với xác thực liên quan đến nhiều field, hãy dùng method validate().

### #238. ViewSet trong Django REST Framework là gì?
**Mức độ:** `Mid-level`

ViewSet là một lớp kết hợp logic của nhiều view liên quan vào một lớp duy nhất. Thay vì định nghĩa riêng các view cho list, create, retrieve, update và delete, một ViewSet gom tất cả các action này lại với nhau. Khi kết hợp với một Router, nó tự động tạo ra các URL. ModelViewSet cung cấp các triển khai CRUD đầy đủ theo mặc định, trong khi ViewSet cơ bản không cung cấp action nào và cho phép định nghĩa mọi thứ thủ công.

### #239. Sự khác biệt giữa ViewSet và ModelViewSet là gì?
**Mức độ:** `Mid-level`

ViewSet là lớp cơ sở không cung cấp action mặc định nào - mỗi method (list, create, v.v.) phải được định nghĩa thủ công. ModelViewSet kế thừa từ GenericViewSet và tự động bao gồm các mixin cho các thao tác CRUD đầy đủ: CreateModelMixin, RetrieveModelMixin, UpdateModelMixin, DestroyModelMixin và ListModelMixin. Với ModelViewSet, bạn chỉ cần định nghĩa queryset và serializer_class để có một API CRUD hoạt động.

### #240. Làm thế nào để thêm một action tùy chỉnh vào một ViewSet?
**Mức độ:** `Mid-level`

Để thêm một action tùy chỉnh vào một ViewSet, hãy dùng decorator @action. Decorator này cho phép định nghĩa các endpoint bổ sung ngoài các action CRUD tiêu chuẩn. Chỉ định detail=True cho action trên một đối tượng cụ thể (với pk trong URL) hoặc detail=False cho action trên tập hợp (collection). Các tham số methods và url_path dùng để cấu hình các method HTTP được chấp nhận và đường dẫn URL.

### #241. Vai trò của một Router trong DRF là gì?
**Mức độ:** `Mid-level`

Một Router trong DRF tự động tạo các pattern URL cho các ViewSet đã được đăng ký. Thay vì định nghĩa thủ công từng URL, Router tạo ra các route RESTful tiêu chuẩn (list, create, retrieve, update, delete) cũng như các route cho các action tùy chỉnh. DefaultRouter còn thêm một view gốc của API. SimpleRouter cung cấp các route cơ bản mà không có view gốc. Điều này đơn giản hóa đáng kể việc cấu hình URL.

### #242. Sự khác biệt giữa DefaultRouter và SimpleRouter là gì?
**Mức độ:** `Mid-level`

DefaultRouter mở rộng SimpleRouter bằng cách thêm một view gốc API (api-root) liệt kê tất cả các endpoint khả dụng. View gốc này có thể truy cập tại gốc URL và tạo điều kiện khám phá API. DefaultRouter cũng tự động thêm hậu tố .json vào tất cả các endpoint. SimpleRouter chỉ tạo các route cơ bản cho các hành động CRUD mà không có view gốc hoặc hậu tố định dạng.

### #243. Làm thế nào để cấu hình xác thực mặc định trong DRF?
**Mức độ:** `Mid-level`

Xác thực mặc định trong DRF được cấu hình trong settings.py thông qua khóa REST_FRAMEWORK. Thuộc tính DEFAULT_AUTHENTICATION_CLASSES xác định một danh sách các lớp xác thực sẽ được áp dụng toàn cục cho tất cả các view. DRF cung cấp nhiều lớp như SessionAuthentication, BasicAuthentication, TokenAuthentication và hỗ trợ JWT thông qua các gói bên thứ ba. Thứ tự của các lớp rất quan trọng vì DRF kiểm tra từng phương thức theo tuần tự.

### #244. Sử dụng lớp xác thực nào cho các API dựa trên token trong DRF?
**Mức độ:** `Mid-level`

TokenAuthentication là lớp được DRF cung cấp để xác thực bằng token. Nó yêu cầu thêm rest_framework.authtoken vào INSTALLED_APPS và chạy migration để tạo bảng Token. Mỗi người dùng có thể có một token duy nhất được gửi trong header Authorization với định dạng 'Token <token>'. Đối với các nhu cầu nâng cao hơn như token JWT có thời hạn, hãy dùng các gói bên thứ ba như djangorestframework-simplejwt.

### #245. Làm thế nào để định nghĩa các quyền tùy chỉnh trong DRF?
**Mức độ:** `Mid-level`

Để tạo các quyền tùy chỉnh, cần kế thừa từ permissions.BasePermission và triển khai các phương thức has_permission() và/hoặc has_object_permission(). Phương thức has_permission() được gọi cho tất cả các request và kiểm soát quyền truy cập vào view. Phương thức has_object_permission() chỉ được gọi cho các view thao tác trên một đối tượng cụ thể và cho phép kiểm soát chi tiết hơn. Cả hai phương thức đều phải trả về True hoặc False.

### #246. Sự khác biệt giữa IsAuthenticated và IsAuthenticatedOrReadOnly là gì?
**Mức độ:** `Mid-level`

IsAuthenticated yêu cầu người dùng phải được xác thực cho tất cả các request, bất kể phương thức HTTP nào. Người dùng ẩn danh không được phép truy cập. IsAuthenticatedOrReadOnly cho phép người dùng chưa xác thực thực hiện các request chỉ đọc (GET, HEAD, OPTIONS) nhưng yêu cầu xác thực cho các phương thức làm thay đổi dữ liệu (POST, PUT, PATCH, DELETE). Điều này hữu ích cho các API công khai có giới hạn chỉnh sửa.

### #247. Làm thế nào để cấu hình phân trang mặc định trong DRF?
**Mức độ:** `Mid-level`

Phân trang mặc định được cấu hình trong settings.py thông qua DEFAULT_PAGINATION_CLASS và PAGE_SIZE trong cấu hình REST_FRAMEWORK. DRF cung cấp nhiều lớp phân trang: PageNumberPagination cho phân trang theo số trang, LimitOffsetPagination cho limit/offset, và CursorPagination cho phân trang dựa trên con trỏ. Kích thước trang có thể được tùy chỉnh toàn cục hoặc theo từng view bằng cách đặt pagination_class trên view.

### #248. Ưu điểm chính của CursorPagination so với PageNumberPagination là gì?
**Mức độ:** `Mid-level`

CursorPagination hiệu quả hơn đối với các tập dữ liệu lớn vì nó không cần đếm tổng số mục. Nó sử dụng một con trỏ mờ (opaque cursor) trỏ đến một vị trí trong kết quả, tránh các vấn đề về offset khi dữ liệu được thêm hoặc xóa giữa các yêu cầu. Nó lý tưởng cho các feed thời gian thực. PageNumberPagination yêu cầu một COUNT, điều này có thể tốn kém trên các bảng lớn.

### #249. Làm thế nào để thêm lọc trên một ViewSet với django-filter?
**Mức độ:** `Mid-level`

Để sử dụng django-filter với DRF, hãy thêm django_filters vào INSTALLED_APPS và DjangoFilterBackend vào DEFAULT_FILTER_BACKENDS hoặc filter_backends trên view. Sau đó định nghĩa filterset_fields với danh sách các trường có thể lọc, hoặc tạo một FilterSet tùy chỉnh với filterset_class để kiểm soát chi tiết hơn. Khi đó các bộ lọc có thể truy cập qua các tham số truy vấn URL như ?status=active&category=tech.

### #250. Throttling trong DRF là gì và nó được dùng để làm gì?
**Mức độ:** `Mid-level`

Throttling trong DRF là một cơ chế giới hạn tốc độ kiểm soát số lượng yêu cầu mà một client có thể thực hiện trong một khoảng thời gian nhất định. Nó bảo vệ API khỏi việc lạm dụng và các cuộc tấn công từ chối dịch vụ. DRF cung cấp AnonRateThrottle cho người dùng ẩn danh và UserRateThrottle cho người dùng đã xác thực. Các tốc độ được định nghĩa trong settings.py với các định dạng như '100/day' hoặc '1000/hour'.

### #251. Làm thế nào để cấu hình các tốc độ throttling khác nhau cho người dùng ẩn danh và đã xác thực?
**Mức độ:** `Mid-level`

Trong settings.py, cấu hình DEFAULT_THROTTLE_CLASSES với AnonRateThrottle và UserRateThrottle, sau đó định nghĩa các tốc độ trong DEFAULT_THROTTLE_RATES với các khóa 'anon' và 'user'. Ví dụ: 'anon': '100/day' giới hạn người dùng ẩn danh ở mức 100 yêu cầu mỗi ngày, trong khi 'user': '1000/day' cấp 1000 yêu cầu cho người dùng đã xác thực. Các throttle tùy chỉnh có thể được tạo bằng cách kế thừa từ SimpleRateThrottle.

### #252. Làm thế nào để triển khai versioning API trong DRF?
**Mức độ:** `Mid-level`

DRF hỗ trợ nhiều chiến lược versioning thông qua DEFAULT_VERSIONING_CLASS: URLPathVersioning (phiên bản trong URL như /v1/users/), NamespaceVersioning (namespace URL), AcceptHeaderVersioning (header Accept), QueryParameterVersioning (tham số query). Phiên bản có thể truy cập trong view qua request.version. Mỗi chiến lược có ưu điểm riêng: URLPath rõ ràng, AcceptHeader tuân theo các tiêu chuẩn REST.

### #253. Làm thế nào để xử lý các quan hệ lồng nhau trong một Serializer?
**Mức độ:** `Mid-level`

Các quan hệ lồng nhau được xử lý theo nhiều cách trong DRF. PrimaryKeyRelatedField trả về ID của các đối tượng liên quan. StringRelatedField trả về biểu diễn chuỗi (__str__). Để có biểu diễn đầy đủ, sử dụng Serializer lồng nhau bằng cách khai báo trường với Serializer của đối tượng liên quan. Thuộc tính many=True cần thiết cho các quan hệ ManyToMany hoặc reverse ForeignKey. depth trong Meta cho phép lồng tự động nhưng cung cấp ít quyền kiểm soát hơn.

### #254. Làm thế nào để tùy chỉnh phản hồi lỗi xác thực trong DRF?
**Mức độ:** `Mid-level`

Để tùy chỉnh phản hồi lỗi xác thực, hãy tạo một exception handler tùy chỉnh bằng cách định nghĩa một hàm nhận (exc, context) và trả về một Response. Đăng ký hàm này thông qua EXCEPTION_HANDLER trong cấu hình REST_FRAMEWORK. Hàm này có thể chuyển đổi ValidationError thành định dạng tùy chỉnh trong khi gọi handler mặc định cho các exception khác. Cũng có thể raise các exception tùy chỉnh với thông báo được định dạng.

### #255. Vai trò của SerializerMethodField là gì?
**Mức độ:** `Mid-level`

SerializerMethodField là một trường chỉ đọc lấy giá trị của nó bằng cách gọi một phương thức trên Serializer. Phương thức liên quan tuân theo quy ước get_<field_name>(self, obj) trong đó obj là instance đang được tuần tự hóa. Nó hữu ích để thêm các trường được tính toán, dữ liệu tổng hợp hoặc các biểu diễn tùy chỉnh không tương ứng trực tiếp với một trường của model. Phương thức có thể truy cập context qua self.context.

### #256. Làm thế nào để triển khai tìm kiếm văn bản trên một ViewSet?
**Mức độ:** `Mid-level`

Để triển khai tìm kiếm văn bản, thêm SearchFilter vào filter_backends và định nghĩa search_fields với các trường cần tìm kiếm. Các tiền tố tùy chỉnh việc tìm kiếm: ^ cho startswith, = cho exact match, @ cho full-text search, $ cho regex. Tìm kiếm được kích hoạt qua tham số query ?search=thuật ngữ. SearchFilter có thể kết hợp với DjangoFilterBackend để lọc và tìm kiếm đồng thời.

### #257. Làm thế nào để bật sắp xếp kết quả trên một endpoint DRF?
**Mức độ:** `Mid-level`

Để bật sắp xếp, hãy thêm OrderingFilter vào filter_backends và định nghĩa ordering_fields với các trường được phép sắp xếp. Thuộc tính ordering xác định sắp xếp mặc định. Client có thể sắp xếp qua tham số truy vấn ?ordering=field (tăng dần) hoặc ?ordering=-field (giảm dần). Có thể kết hợp nhiều trường: ?ordering=category,-created_at. Nên giới hạn ordering_fields vì lý do hiệu năng.

### #258. Làm thế nào để ghi đè phương thức create() trong ModelSerializer cho logic tùy chỉnh?
**Mức độ:** `Mid-level`

Để thêm logic tùy chỉnh khi tạo, hãy ghi đè phương thức create(self, validated_data) trong Serializer. Dữ liệu đã xác thực được truyền làm đối số và có thể được sửa đổi trước khi tạo instance. Bạn có thể thêm trường bổ sung, xử lý quan hệ lồng nhau thủ công hoặc gọi dịch vụ bên ngoài. Phương thức phải trả về instance đã tạo. Đối với quan hệ many-to-many, hãy xử lý sau khi tạo instance.

### #259. Sự khác biệt giữa perform_create() của ViewSet và create() của Serializer là gì?
**Mức độ:** `Mid-level`

perform_create() là một phương thức của ViewSet được gọi sau khi xác thực dữ liệu nhưng trước serializer.save(). Nó cho phép thêm dữ liệu bổ sung như người dùng hiện tại (serializer.save(user=self.request.user)). create() của Serializer xử lý logic tạo instance. perform_create() lý tưởng để chèn dữ liệu ngữ cảnh, trong khi create() xử lý logic nghiệp vụ của việc tạo.

### #260. Làm thế nào để kiểm thử một API DRF với APITestCase?
**Mức độ:** `Mid-level`

APITestCase của DRF kế thừa TestCase của Django và cung cấp một client API (self.client) phù hợp cho việc kiểm thử REST. Nó hỗ trợ xác thực qua force_authenticate() hoặc credentials(), và cung cấp các phương thức như get(), post(), put(), patch(), delete(). Phản hồi có thuộc tính data đã được phân tích sẵn. APIRequestFactory cho phép tạo các request để kiểm thử view trực tiếp. status chứa các mã HTTP như status.HTTP_200_OK.

### #261. Làm thế nào để sử dụng Generic Views của DRF để đơn giản hóa code?
**Mức độ:** `Mid-level`

DRF cung cấp các Generic Views kết hợp GenericAPIView với các mixin cho những trường hợp sử dụng phổ biến. ListCreateAPIView xử lý list và create, RetrieveUpdateDestroyAPIView xử lý retrieve, update và destroy. Chúng chỉ cần queryset và serializer_class. Generic Views giảm code lặp lại trong khi vẫn cho phép tùy chỉnh thông qua các phương thức hook như get_queryset() hoặc perform_create(). Chúng lý tưởng cho các API CRUD tiêu chuẩn.

### #262. Làm thế nào để tự động tạo tài liệu OpenAPI/Swagger với DRF?
**Mức độ:** `Mid-level`

DRF cung cấp hỗ trợ tích hợp để tạo schema OpenAPI thông qua get_schema_view() hoặc lệnh generateschema. Đối với giao diện Swagger UI tương tác, hãy dùng drf-spectacular, công cụ tạo schema OpenAPI 3.0 với hỗ trợ kiểu dữ liệu, ví dụ và mô tả. drf-yasg là một lựa chọn thay thế phổ biến cho Swagger 2.0. Docstring của view và serializer được tự động đưa vào tài liệu được tạo ra.
