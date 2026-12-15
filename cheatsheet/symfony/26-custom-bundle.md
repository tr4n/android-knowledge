# 26. Custom Bundle

- **Công nghệ:** Symfony (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Symfony](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#523** (`Senior`) — Trong Symfony, class chính của bundle phải kế thừa class nào?
- **#524** (`Senior`) — Vai trò của class Extension trong một bundle Symfony là gì?
- **#525** (`Senior`) — Quy ước đặt tên cho class chính của một bundle có tên AcmePaymentBundle là gì?
- **#526** (`Senior`) — Compiler Pass trong Symfony là gì và khi nào nên sử dụng nó?
- **#527** (`Senior`) — Làm thế nào để định nghĩa cấu hình ngữ nghĩa cho một bundle với việc xác thực tham số?
- **#528** (`Senior`) — Làm thế nào để đăng ký một Compiler Pass trong một bundle Symfony?
- **#529** (`Senior`) — Làm thế nào để sử dụng các service được gắn tag trong một Compiler Pass để triển khai một pattern mở rộng?
- **#530** (`Senior`) — Sự khác biệt giữa prepend() và load() trong một Extension của bundle là gì?
- **#531** (`Senior`) — Làm thế nào để hiển thị các tham số cấu hình của một bundle cho các ứng dụng sử dụng nó?
- **#532** (`Senior`) — Cấu trúc thư mục nào được khuyến nghị cho một bundle Symfony có thể tái sử dụng?
- **#533** (`Senior`) — Làm thế nào để định nghĩa alias của bundle được dùng trong cấu hình YAML (ví dụ: acme_payment)?
- **#534** (`Senior`) — Làm thế nào để tự động tải các service của bundle với autowiring được bật?
- **#535** (`Senior`) — Làm thế nào để làm cho một service của bundle có thể cấu hình được thông qua cấu hình ngữ nghĩa?
- **#536** (`Senior`) — Thứ tự thực thi các giai đoạn khác nhau trong quá trình biên dịch container trong Symfony là gì?
- **#537** (`Senior`) — Làm thế nào để cho phép một bundle cung cấp các giá trị mặc định cho một bundle khác?
- **#538** (`Senior`) — Làm thế nào để viết unit test cho một Compiler Pass của bundle Symfony?
- **#539** (`Senior`) — Làm thế nào để khai báo một bundle Symfony tương thích với Symfony Flex thông qua composer.json?
- **#540** (`Senior`) — Làm thế nào để định nghĩa các node cấu hình có điều kiện dựa trên môi trường trong TreeBuilder?
- **#541** (`Senior`) — Làm thế nào để làm cho một service của bundle trở thành tùy chọn dựa trên sự hiện diện của một phụ thuộc?
- **#542** (`Senior`) — Sự khác biệt giữa AbstractBundle và Bundle khi tạo một bundle Symfony hiện đại là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #523. Trong Symfony, class chính của bundle phải kế thừa class nào?
**Mức độ:** `Senior`

Class chính của bundle Symfony phải kế thừa AbstractBundle (Symfony 6.1+) hoặc Bundle. AbstractBundle được khuyến nghị vì nó đơn giản hóa việc cấu hình và cho phép định nghĩa cấu hình trực tiếp trong class bundle thông qua method configure(). Bundle vẫn khả dụng để tương thích ngược nhưng AbstractBundle cung cấp API hiện đại hơn.

### #524. Vai trò của class Extension trong một bundle Symfony là gì?
**Mức độ:** `Senior`

Class Extension (kế thừa ConfigurableExtension hoặc Extension) chịu trách nhiệm tải cấu hình của bundle và đăng ký các service vào container. Nó đọc các file cấu hình của bundle, xử lý các tham số của ứng dụng và cấu hình các service thông qua ContainerBuilder. Nó triển khai method load() được gọi trong quá trình biên dịch container.

### #525. Quy ước đặt tên cho class chính của một bundle có tên AcmePaymentBundle là gì?
**Mức độ:** `Senior`

Theo quy ước của Symfony, class chính của bundle phải có cùng tên với bundle. Đối với AcmePaymentBundle, class chính sẽ là AcmePaymentBundle và phải nằm trong namespace tương ứng, thường là Acme\PaymentBundle. Do đó, file sẽ là AcmePaymentBundle.php trong thư mục src/ của bundle.

### #526. Compiler Pass trong Symfony là gì và khi nào nên sử dụng nó?
**Mức độ:** `Senior`

Compiler Pass cho phép thao tác với service container trong quá trình biên dịch, sau khi tất cả cấu hình đã được tải. Nó được dùng để thay đổi định nghĩa service một cách động, thu thập các service được gắn tag, hoặc thực hiện kiểm tra. Method process() nhận ContainerBuilder và cho phép thêm, sửa đổi hoặc xóa service trước khi biên dịch cuối cùng.

### #527. Làm thế nào để định nghĩa cấu hình ngữ nghĩa cho một bundle với việc xác thực tham số?
**Mức độ:** `Senior`

Cấu hình ngữ nghĩa được định nghĩa thông qua một class Configuration triển khai ConfigurationInterface. Method getConfigTreeBuilder() trả về một TreeBuilder định nghĩa cây cấu hình với các node, kiểu và ràng buộc của nó. Điều này cho phép xác thực các tham số như acme_payment.gateway, acme_payment.api_key với kiểu nghiêm ngặt và giá trị mặc định.

### #528. Làm thế nào để đăng ký một Compiler Pass trong một bundle Symfony?
**Mức độ:** `Senior`

Một Compiler Pass được đăng ký trong method build() của class chính của bundle. Bạn gọi addCompilerPass() trên ContainerBuilder và truyền instance của Compiler Pass. Có thể chỉ định mức ưu tiên và loại pass (PassConfig::TYPE_BEFORE_OPTIMIZATION, v.v.) để kiểm soát thứ tự thực thi.

### #529. Làm thế nào để sử dụng các service được gắn tag trong một Compiler Pass để triển khai một pattern mở rộng?
**Mức độ:** `Senior`

Pattern này bao gồm việc gắn tag tùy chỉnh cho các service, sau đó trong Compiler Pass sử dụng findTaggedServiceIds() để thu thập chúng. Sau đó, chúng có thể được inject vào một service chính qua addMethodCall() hoặc setArgument(). Pattern này được Symfony dùng cho voter, event listener, form type, v.v.

### #530. Sự khác biệt giữa prepend() và load() trong một Extension của bundle là gì?
**Mức độ:** `Senior`

Method prepend() được gọi trước load() và cho phép sửa đổi cấu hình của các bundle khác thông qua PrependExtensionInterface. Nó hữu ích để định nghĩa các giá trị mặc định có thể bị ghi đè. Method load() tải cấu hình riêng của bundle và đăng ký các service của nó. prepend() sửa đổi cấu hình của bundle khác, load() quản lý cấu hình của chính nó.

### #531. Làm thế nào để hiển thị các tham số cấu hình của một bundle cho các ứng dụng sử dụng nó?
**Mức độ:** `Senior`

Các tham số cấu hình được hiển thị thông qua class Configuration của bundle. Trong Extension, sau khi xử lý cấu hình, bạn dùng setParameter() trên ContainerBuilder để làm cho các giá trị có thể truy cập được. Các tham số thường tuân theo quy ước bundle_alias.parameter_name như acme_payment.api_key.

### #532. Cấu trúc thư mục nào được khuyến nghị cho một bundle Symfony có thể tái sử dụng?
**Mức độ:** `Senior`

Cấu trúc được khuyến nghị cho Symfony 6+ đặt mã nguồn trong src/ với class bundle ở thư mục gốc. Thư mục config/ chứa các file cấu hình service. Template được đặt trong templates/, bản dịch trong translations/. Cấu trúc này thúc đẩy autoloading PSR-4 và việc tách bạch các mối quan tâm.

### #533. Làm thế nào để định nghĩa alias của bundle được dùng trong cấu hình YAML (ví dụ: acme_payment)?
**Mức độ:** `Senior`

Alias của bundle được Symfony tự động xác định bằng cách biến đổi tên bundle. AcmePaymentBundle trở thành acme_payment theo quy ước. Để tùy chỉnh alias, cần ghi đè method getAlias() trong class Extension của bundle. Alias này được dùng làm khóa gốc trong các file cấu hình.

### #534. Làm thế nào để tự động tải các service của bundle với autowiring được bật?
**Mức độ:** `Senior`

Trong method load() của Extension, sử dụng một FileLoader (YamlFileLoader, PhpFileLoader) để tải file services.yaml. File này định nghĩa các service với autowire: true và autoconfigure: true. Hoặc, với AbstractBundle từ Symfony 6.1+, method loadExtension() đơn giản hóa quá trình này bằng cách dùng ContainerConfigurator.

### #535. Làm thế nào để làm cho một service của bundle có thể cấu hình được thông qua cấu hình ngữ nghĩa?
**Mức độ:** `Senior`

Trong Configuration, định nghĩa tham số bằng TreeBuilder. Trong Extension, sau khi xử lý cấu hình bằng processConfiguration(), dùng các giá trị để cấu hình service. Hoặc qua setArgument() trên Definition của service, hoặc bằng cách truyền các giá trị làm tham số cho file cấu hình sử dụng các tham số %bundle.param%.

### #536. Thứ tự thực thi các giai đoạn khác nhau trong quá trình biên dịch container trong Symfony là gì?
**Mức độ:** `Senior`

Thứ tự là: 1) prepend() của các Extension để sửa đổi cấu hình của các bundle khác, 2) load() của các Extension để tải các service, 3) các Compiler Pass theo thứ tự BEFORE_OPTIMIZATION, OPTIMIZATION, BEFORE_REMOVING_PASSES, REMOVE, AFTER_REMOVING. Việc hiểu thứ tự này là rất quan trọng để đặt Compiler Pass đúng chỗ.

### #537. Làm thế nào để cho phép một bundle cung cấp các giá trị mặc định cho một bundle khác?
**Mức độ:** `Senior`

Triển khai PrependExtensionInterface trong Extension và sử dụng method prepend(). Thông qua ContainerBuilder, gọi prependExtensionConfig() và truyền alias của bundle đích cùng một mảng cấu hình. Các giá trị này sẽ được dùng làm mặc định và có thể bị ứng dụng ghi đè.

### #538. Làm thế nào để viết unit test cho một Compiler Pass của bundle Symfony?
**Mức độ:** `Senior`

Tạo một ContainerBuilder trong test, đăng ký các service cần thiết (definition) vào đó, rồi gọi method process() của Compiler Pass với container này. Sau đó, dùng các assertion để xác minh rằng các thay đổi mong đợi đã được áp dụng qua hasDefinition(), getDefinition(), getArgument(), v.v.

### #539. Làm thế nào để khai báo một bundle Symfony tương thích với Symfony Flex thông qua composer.json?
**Mức độ:** `Senior`

Trong composer.json, thêm phần extra.symfony với class chỉ định class của bundle. Bạn cũng có thể thêm một recipe trong repository symfony/recipes-contrib để cung cấp cấu hình mặc định. type phải là symfony-bundle. Flex sẽ tự động đăng ký bundle trong bundles.php khi cài đặt.

### #540. Làm thế nào để định nghĩa các node cấu hình có điều kiện dựa trên môi trường trong TreeBuilder?
**Mức độ:** `Senior`

TreeBuilder không xử lý môi trường một cách trực tiếp, nhưng bạn có thể dùng các node có điều kiện qua ifTrue(), then() và validate(). Trong Extension, bạn có thể kiểm tra môi trường qua tham số kernel.environment và tải các cấu hình khác nhau. Đối với các giá trị mặc định có điều kiện, việc dùng defaultValue() với một closure không được hỗ trợ, điều này phải được xử lý trong load().

### #541. Làm thế nào để làm cho một service của bundle trở thành tùy chọn dựa trên sự hiện diện của một phụ thuộc?
**Mức độ:** `Senior`

Sử dụng registerForAutoconfiguration() hoặc kiểm tra sự tồn tại của class/interface trong Extension qua class_exists() hoặc interface_exists(). Hoặc, trong services.yaml, dùng cú pháp when@condition hoặc định nghĩa service với autoconfigure có điều kiện. Bạn cũng có thể tạo một Compiler Pass kiểm tra sự hiện diện của service và xóa nó nếu cần.

### #542. Sự khác biệt giữa AbstractBundle và Bundle khi tạo một bundle Symfony hiện đại là gì?
**Mức độ:** `Senior`

AbstractBundle (Symfony 6.1+) đơn giản hóa việc tạo bundle bằng cách cho phép định nghĩa cấu hình và service trực tiếp trong class bundle qua configure() và loadExtension(). Không cần tạo riêng các class Configuration và Extension nữa. Bundle là cách tiếp cận cũ yêu cầu các class DependencyInjection/Configuration và Extension riêng biệt.
