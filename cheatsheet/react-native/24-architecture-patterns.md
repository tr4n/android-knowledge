# 24. Architecture Patterns

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#470** (`Senior`) — Kiến trúc component trong một ứng dụng React Native là gì?
- **#471** (`Senior`) — Trong pattern Atomic Design, năm cấp độ component từ nhỏ nhất đến lớn nhất là gì?
- **#472** (`Senior`) — Lợi thế chính của cấu trúc dự án dựa trên feature so với cấu trúc dựa trên loại tệp là gì?
- **#473** (`Senior`) — Nguyên tắc SOLID 'S' (Single Responsibility Principle) áp dụng cho các component React Native có nghĩa là gì?
- **#474** (`Senior`) — Trong Clean Architecture, layer nào chứa các quy tắc nghiệp vụ của ứng dụng?
- **#475** (`Senior`) — Nguyên tắc 'O' (Open/Closed Principle) của SOLID là gì và áp dụng nó trong React Native như thế nào?
- **#476** (`Senior`) — Sự khác biệt giữa một presentational component và một container component trong React Native là gì?
- **#477** (`Senior`) — Nguyên tắc 'L' (Liskov Substitution Principle) của SOLID áp dụng cho các component React Native như thế nào?
- **#478** (`Senior`) — Pattern Repository trong bối cảnh một ứng dụng React Native là gì?
- **#479** (`Senior`) — Nguyên tắc 'I' (Interface Segregation Principle) của SOLID áp dụng cho props của component React Native là gì?
- **#480** (`Senior`) — Nguyên tắc 'D' (Dependency Inversion Principle) của SOLID áp dụng trong React Native như thế nào?
- **#481** (`Senior`) — Cấu trúc thư mục được khuyến nghị cho kiến trúc feature-based trong React Native là gì?
- **#482** (`Senior`) — Pattern Compound Components là gì và khi nào nên sử dụng nó trong React Native?
- **#483** (`Senior`) — Trong Clean Architecture, quy tắc phụ thuộc giữa các layer là gì?
- **#484** (`Senior`) — Làm thế nào để triển khai pattern Service Layer trong một ứng dụng React Native?
- **#485** (`Senior`) — Lợi thế của pattern Render Props cho việc kết hợp component trong React Native là gì?
- **#486** (`Senior`) — Làm thế nào để tổ chức các custom hooks trong một kiến trúc React Native có khả năng mở rộng?
- **#487** (`Senior`) — Pattern Facade là gì và làm thế nào để sử dụng nó nhằm đơn giản hóa các API phức tạp trong React Native?
- **#488** (`Senior`) — Lợi thế của việc sử dụng pattern Adapter để tích hợp các thư viện bên thứ ba trong React Native là gì?
- **#489** (`Senior`) — Pattern Observer được sử dụng như thế nào trong quản lý state React Native hiện đại?
- **#490** (`Senior`) — Phương pháp tốt nhất để quản lý các phụ thuộc giữa các feature trong một kiến trúc mô-đun là gì?
- **#491** (`Senior`) — Làm thế nào để triển khai một kiến trúc kiểm thử hiệu quả phù hợp với Clean Architecture trong React Native?

---

## Câu hỏi & Câu trả lời nhanh

### #470. Kiến trúc component trong một ứng dụng React Native là gì?
**Mức độ:** `Senior`

Kiến trúc component bao gồm việc cấu trúc ứng dụng thành các phần tử độc lập và có thể tái sử dụng, mỗi phần tử có một trách nhiệm duy nhất. Cách tiếp cận này thúc đẩy việc tái sử dụng code, đơn giản hóa unit testing và cải thiện khả năng bảo trì. Mỗi component đóng gói state, logic và phần hiển thị của riêng nó, cho phép xây dựng các giao diện phức tạp từ những khối đơn giản và có thể kết hợp.

### #471. Trong pattern Atomic Design, năm cấp độ component từ nhỏ nhất đến lớn nhất là gì?
**Mức độ:** `Senior`

Atomic Design, được tạo ra bởi Brad Frost, tổ chức các component thành năm cấp độ: Atoms (các phần tử cơ bản như Button, Text), Molecules (nhóm các atoms như SearchInput), Organisms (các phần hoàn chỉnh như Header), Templates (bố cục trang) và Pages (các thể hiện của templates với dữ liệu thực). Phương pháp này giúp dễ dàng tạo ra các design system nhất quán và có khả năng mở rộng.

### #472. Lợi thế chính của cấu trúc dự án dựa trên feature so với cấu trúc dựa trên loại tệp là gì?
**Mức độ:** `Senior`

Cấu trúc feature-based nhóm tất cả các tệp liên quan đến một chức năng vào cùng một thư mục (component, hooks, services, test). Điều này cải thiện tính gắn kết của code và giúp việc điều hướng dễ dàng hơn vì mọi thứ liên quan đến một feature đều ở cùng một nơi. Khác với cấu trúc dựa trên loại tệp nơi các tệp bị phân tán, cách tiếp cận này giảm việc chuyển đổi ngữ cảnh và đơn giản hóa việc xóa hoặc sửa đổi toàn bộ một feature.

### #473. Nguyên tắc SOLID 'S' (Single Responsibility Principle) áp dụng cho các component React Native có nghĩa là gì?
**Mức độ:** `Senior`

Single Responsibility Principle quy định rằng một component chỉ nên có một lý do để thay đổi, tức là một trách nhiệm duy nhất. Trong React Native, điều này có nghĩa là tách biệt logic nghiệp vụ khỏi phần hiển thị, tạo ra các component tập trung làm tốt một việc. Ví dụ, một UserCard chỉ nên hiển thị dữ liệu người dùng, không xử lý xác thực hay các lệnh gọi API.

### #474. Trong Clean Architecture, layer nào chứa các quy tắc nghiệp vụ của ứng dụng?
**Mức độ:** `Senior`

Trong Clean Architecture của Robert C. Martin, layer Domain (hay Entities) chứa các quy tắc nghiệp vụ cốt lõi của ứng dụng. Layer này hoàn toàn độc lập với các framework, UI và nguồn dữ liệu. Nó định nghĩa các thực thể nghiệp vụ và use case đại diện cho các hành động có thể của hệ thống. Sự tách biệt này cho phép kiểm thử logic nghiệp vụ mà không cần phụ thuộc bên ngoài.

### #475. Nguyên tắc 'O' (Open/Closed Principle) của SOLID là gì và áp dụng nó trong React Native như thế nào?
**Mức độ:** `Senior`

Nguyên tắc Open/Closed quy định rằng các thực thể phần mềm nên mở cho việc mở rộng nhưng đóng cho việc sửa đổi. Trong React Native, điều này thể hiện qua việc sử dụng composition và props để mở rộng hành vi của một component mà không sửa đổi mã nguồn của nó. Các pattern như render props, HOC hay custom hooks cho phép thêm tính năng mà không động đến component gốc.

### #476. Sự khác biệt giữa một presentational component và một container component trong React Native là gì?
**Mức độ:** `Senior`

Một presentational component (hay dumb component) chỉ tập trung vào việc hiển thị và nhận tất cả dữ liệu qua props. Nó không chứa logic nghiệp vụ hay các lệnh gọi API. Một container component (hay smart component) xử lý logic, state và các side effect, rồi truyền dữ liệu cho các presentational component. Sự tách biệt này cải thiện khả năng kiểm thử và tái sử dụng, mặc dù hooks đã làm cho sự phân biệt này bớt nghiêm ngặt hơn.

### #477. Nguyên tắc 'L' (Liskov Substitution Principle) của SOLID áp dụng cho các component React Native như thế nào?
**Mức độ:** `Senior`

Nguyên tắc thay thế Liskov quy định rằng các đối tượng của một lớp con phải có thể thay thế các đối tượng của lớp cha mà không làm thay đổi hành vi của chương trình. Trong React Native, điều này có nghĩa là một component con hoặc một biến thể phải tôn trọng hợp đồng props của component cha. Nếu một Button chấp nhận một số props nhất định, một PrimaryButton dẫn xuất cũng phải chấp nhận chúng và hoạt động một cách nhất quán.

### #478. Pattern Repository trong bối cảnh một ứng dụng React Native là gì?
**Mức độ:** `Senior`

Pattern Repository tạo ra một lớp trừu tượng giữa logic nghiệp vụ và các nguồn dữ liệu (API, cơ sở dữ liệu cục bộ, cache). Nó cung cấp các phương thức như getUsers() hay saveUser() mà không tiết lộ phần triển khai bên dưới. Điều này cho phép thay đổi nguồn dữ liệu (chuyển từ REST sang GraphQL, hoặc từ AsyncStorage sang SQLite) mà không sửa đổi code sử dụng repository, đồng thời tạo thuận lợi cho việc kiểm thử với mock.

### #479. Nguyên tắc 'I' (Interface Segregation Principle) của SOLID áp dụng cho props của component React Native là gì?
**Mức độ:** `Senior`

Nguyên tắc phân tách giao diện quy định rằng một client không nên phụ thuộc vào những giao diện mà nó không sử dụng. Trong React Native, điều này có nghĩa là tránh các component có quá nhiều props tùy chọn. Thay vì một component Card với 20 props cho tất cả các trường hợp sử dụng, tốt hơn nên tạo các component chuyên biệt (ProductCard, UserCard) với các giao diện props nhắm mục tiêu và tối thiểu.

### #480. Nguyên tắc 'D' (Dependency Inversion Principle) của SOLID áp dụng trong React Native như thế nào?
**Mức độ:** `Senior`

Nguyên tắc đảo ngược phụ thuộc quy định rằng các module cấp cao không nên phụ thuộc vào các module cấp thấp, mà phụ thuộc vào các trừu tượng. Trong React Native, điều này thể hiện qua việc tiêm các phụ thuộc thông qua props hoặc Context thay vì import trực tiếp. Một component nhận một service qua props thay vì import trực tiếp axios, cho phép dễ dàng thay thế các phần triển khai khi kiểm thử.

### #481. Cấu trúc thư mục được khuyến nghị cho kiến trúc feature-based trong React Native là gì?
**Mức độ:** `Senior`

Cấu trúc feature-based tổ chức code theo chức năng thay vì theo loại tệp. Mỗi feature có thư mục riêng chứa các component, hooks, services, type và test của nó. Cách tiếp cận này cải thiện tính gắn kết vì mọi thứ liên quan đến một feature đều được nhóm lại. Một thư mục shared hoặc common chứa các phần tử có thể tái sử dụng giữa các feature.

### #482. Pattern Compound Components là gì và khi nào nên sử dụng nó trong React Native?
**Mức độ:** `Senior`

Pattern Compound Components cho phép tạo các component hoạt động cùng nhau và chia sẻ state ngầm định. Ví dụ, một component Tabs với Tabs.List và Tabs.Panel nơi state đang hoạt động được chia sẻ mà không cần props rõ ràng. Pattern này cung cấp một API linh hoạt và khai báo, lý tưởng cho các component phức tạp như menu, accordion hoặc form nhiều bước.

### #483. Trong Clean Architecture, quy tắc phụ thuộc giữa các layer là gì?
**Mức độ:** `Senior`

Quy tắc phụ thuộc của Clean Architecture quy định rằng các phụ thuộc phải hướng vào trong, về phía các layer có mức trừu tượng cao hơn. Layer Domain không phụ thuộc vào gì cả, layer Application phụ thuộc vào Domain, và layer Infrastructure phụ thuộc vào cả hai layer trước. Quy tắc này đảm bảo các quy tắc nghiệp vụ vẫn độc lập với các chi tiết triển khai kỹ thuật.

### #484. Làm thế nào để triển khai pattern Service Layer trong một ứng dụng React Native?
**Mức độ:** `Senior`

Service Layer đóng gói logic nghiệp vụ phức tạp vào các module có thể tái sử dụng và độc lập với các component UI. Một service như AuthService cung cấp các phương thức (login, logout, refreshToken) và có thể được tiêm qua Context hoặc custom hooks. Sự tách biệt này cho phép kiểm thử logic nghiệp vụ một cách độc lập, tái sử dụng nó trên các component khác nhau và giữ cho các component UI tập trung vào phần hiển thị.

### #485. Lợi thế của pattern Render Props cho việc kết hợp component trong React Native là gì?
**Mức độ:** `Senior`

Pattern Render Props cho phép chia sẻ logic giữa các component thông qua một prop là một hàm trả về JSX. Component cha cung cấp logic và dữ liệu, component con quyết định việc render. Điều này mang lại sự linh hoạt tối đa để tùy chỉnh hiển thị trong khi tái sử dụng logic. Pattern này hữu ích cho các component dữ liệu như danh sách ảo hóa hoặc animation.

### #486. Làm thế nào để tổ chức các custom hooks trong một kiến trúc React Native có khả năng mở rộng?
**Mức độ:** `Senior`

Các custom hooks nên được tổ chức theo phạm vi và trách nhiệm của chúng. Các hooks chung và có thể tái sử dụng (useDebounce, useToggle) được đặt trong thư mục hooks dùng chung. Các hooks riêng của một feature (useUserProfile) ở lại trong thư mục của feature đó. Mỗi hook nên có một trách nhiệm duy nhất và đủ trừu tượng để có thể kiểm thử độc lập với các component sử dụng nó.

### #487. Pattern Facade là gì và làm thế nào để sử dụng nó nhằm đơn giản hóa các API phức tạp trong React Native?
**Mức độ:** `Senior`

Pattern Facade cung cấp một giao diện được đơn giản hóa cho một hệ thống phức tạp. Trong React Native, một facade có thể đóng gói nhiều service (analytics, crash reporting, logging) phía sau một API thống nhất. Ví dụ, một module Tracking với phương thức track() gửi các sự kiện đến Firebase, Mixpanel và Sentry cùng lúc, ẩn đi sự phức tạp tích hợp của từng SDK khỏi các component.

### #488. Lợi thế của việc sử dụng pattern Adapter để tích hợp các thư viện bên thứ ba trong React Native là gì?
**Mức độ:** `Senior`

Pattern Adapter tạo ra một lớp trừu tượng giữa code ứng dụng và các thư viện bên ngoài. Ví dụ, một StorageAdapter cung cấp một giao diện chung (get, set, remove) có thể sử dụng AsyncStorage, MMKV hoặc SecureStore bên trong. Điều này cho phép thay đổi thư viện mà không sửa đổi code ứng dụng, tạo thuận lợi cho việc kiểm thử với mock và cô lập các phụ thuộc bên ngoài.

### #489. Pattern Observer được sử dụng như thế nào trong quản lý state React Native hiện đại?
**Mức độ:** `Senior`

Pattern Observer cho phép các đối tượng (observers) đăng ký theo dõi các thay đổi của một subject. Trong React Native, pattern này là trung tâm của các store quản lý state như Zustand, MobX hay Redux. Các component đăng ký theo dõi store và tự động được render lại khi state thay đổi. Các hooks như useSelector hay useStore triển khai pattern này một cách khai báo.

### #490. Phương pháp tốt nhất để quản lý các phụ thuộc giữa các feature trong một kiến trúc mô-đun là gì?
**Mức độ:** `Senior`

Trong một kiến trúc mô-đun, các feature nên độc lập nhất có thể. Khi một feature cần giao tiếp với một feature khác, hãy sử dụng các giao diện dùng chung hoặc một event bus thay vì import trực tiếp. Các phụ thuộc chung (type, utils, UI component) được đặt trong một module shared. Cách tiếp cận này giúp dễ bảo trì, kiểm thử và có thể cho phép tách các feature thành các package riêng biệt.

### #491. Làm thế nào để triển khai một kiến trúc kiểm thử hiệu quả phù hợp với Clean Architecture trong React Native?
**Mức độ:** `Senior`

Một kiến trúc kiểm thử hiệu quả tuân theo kim tự tháp kiểm thử: nhiều unit test nhanh cho layer Domain (use case, thực thể), integration test cho layer Application (hooks, services), và một vài E2E test cho các luồng quan trọng. Kiểm thử của mỗi layer độc lập nhờ vào các trừu tượng: Domain được kiểm thử mà không cần phụ thuộc, services với repository được mock, component với service được mock.
