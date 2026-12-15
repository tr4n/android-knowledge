# 13. Thực thể JPA & Quan hệ

- **Công nghệ:** Spring Boot (Backend)
- **Số lượng câu hỏi:** 30
- **Phân bố mức độ:** Junior: 0 | Mid-level: 30 | Senior: 0
- **Quay lại:** [Mục lục Spring Boot](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#247** (`Mid-level`) — Annotation nào đánh dấu một class là thực thể JPA?
- **#248** (`Mid-level`) — Annotation nào định nghĩa khóa chính của một thực thể JPA?
- **#249** (`Mid-level`) — Trong một thực thể JPA, annotation nào đặt tên cột cơ sở dữ liệu cho một trường cơ bản?
- **#250** (`Mid-level`) — Làm thế nào để chỉ định tên bảng khác với tên class?
- **#251** (`Mid-level`) — Với @SequenceGenerator(allocationSize = 50), Hibernate gán định danh như thế nào?
- **#252** (`Mid-level`) — Chiến lược tạo ID nào được khuyến nghị cho MySQL?
- **#253** (`Mid-level`) — Làm thế nào để một entity con trong @OneToOne dùng lại khóa chính của entity cha làm khóa chính của chính nó?
- **#254** (`Mid-level`) — Annotation nào đánh dấu phía con của mối quan hệ một-nhiều?
- **#255** (`Mid-level`) — Tại sao việc dựa equals và hashCode trên một @Id được sinh tự động lại rủi ro với các entity lưu trong một mối quan hệ kiểu Set?
- **#256** (`Mid-level`) — Thuộc tính nào của @OneToMany biến nó thành phía nghịch đảo và chỉ ra trường sở hữu?
- **#257** (`Mid-level`) — Làm thế nào để tùy chỉnh tên cột khóa ngoại?
- **#258** (`Mid-level`) — Annotation nào cấu hình bảng nối tùy chỉnh cho @ManyToMany?
- **#259** (`Mid-level`) — Sự khác biệt giữa FetchType.LAZY và EAGER là gì?
- **#260** (`Mid-level`) — FetchType mặc định cho @ManyToOne là gì?
- **#261** (`Mid-level`) — FetchType mặc định cho @OneToMany là gì?
- **#262** (`Mid-level`) — CascadeType.PERSIST làm gì trên một mối quan hệ?
- **#263** (`Mid-level`) — CascadeType.REMOVE làm gì trên một mối quan hệ?
- **#264** (`Mid-level`) — CascadeType.ALL làm gì trên một mối quan hệ?
- **#265** (`Mid-level`) — Sự khác biệt giữa CascadeType.REMOVE và orphanRemoval là gì?
- **#266** (`Mid-level`) — orphanRemoval có thể được sử dụng trên mối quan hệ nào?
- **#267** (`Mid-level`) — JPA ánh xạ gì cho một @OneToMany một chiều không có cả mappedBy lẫn @JoinColumn?
- **#268** (`Mid-level`) — FetchType.EAGER gây ra vấn đề gì khi dùng trên nhiều quan hệ @OneToMany?
- **#269** (`Mid-level`) — Vấn đề N+1 trong các quan hệ JPA là gì?
- **#270** (`Mid-level`) — Làm thế nào để giải quyết vấn đề N+1 bằng một truy vấn JPQL?
- **#271** (`Mid-level`) — Khi nào nên dùng một entity nối tường minh thay vì @ManyToMany?
- **#272** (`Mid-level`) — Tại sao phải duy trì tính nhất quán hai chiều theo cách thủ công trong các mối quan hệ?
- **#273** (`Mid-level`) — Nên tạo phương thức trợ giúp nào để duy trì mối quan hệ @OneToMany hai chiều?
- **#274** (`Mid-level`) — Điều gì thường gây ra LazyInitializationException trong một ứng dụng JPA dùng Hibernate?
- **#275** (`Mid-level`) — Việc thiếu @JoinColumn có tác động gì đến mối quan hệ @ManyToOne?
- **#276** (`Mid-level`) — Hibernate làm gì khi một truy vấn JPQL dùng JOIN FETCH trên hai collection List của cùng một entity?

---

## Câu hỏi & Câu trả lời nhanh

### #247. Annotation nào đánh dấu một class là thực thể JPA?
**Mức độ:** `Mid-level`

@Entity là annotation bắt buộc để khai báo một class là thực thể JPA sẽ được ánh xạ tới một bảng cơ sở dữ liệu. Nếu không có annotation này, EntityManager không thể quản lý vòng đời của đối tượng. Mỗi thực thể cũng phải có một định danh duy nhất được chú thích bằng @Id để hợp lệ.

### #248. Annotation nào định nghĩa khóa chính của một thực thể JPA?
**Mức độ:** `Mid-level`

@Id đánh dấu thuộc tính được ánh xạ tới khóa chính, và mỗi thực thể đều cần một định danh, hoặc là một @Id đơn giản, hoặc là một khóa tổng hợp thông qua @EmbeddedId hay @IdClass. @GeneratedValue chỉ cho biết giá trị được sinh ra như thế nào, @NaturalId khai báo một khóa nghiệp vụ bên cạnh định danh thực sự, còn một cột unique thì không phải là định danh.

### #249. Trong một thực thể JPA, annotation nào đặt tên cột cơ sở dữ liệu cho một trường cơ bản?
**Mức độ:** `Mid-level`

@Column ánh xạ một thuộc tính cơ bản tới cột của nó, và thuộc tính name của nó ghi đè giá trị mặc định được suy ra từ tên trường. @JoinColumn đặt tên cho cột khóa ngoại của một mối quan hệ, @Table đặt tên cho bảng của thực thể, còn @Field thuộc về các Spring Data store như MongoDB, nên JPA bỏ qua nó.

### #250. Làm thế nào để chỉ định tên bảng khác với tên class?
**Mức độ:** `Mid-level`

@Table cho phép định nghĩa tên bảng cơ sở dữ liệu thông qua thuộc tính name, cũng như schema hoặc catalog nếu cần. Nếu không có annotation này, JPA sử dụng tên class làm tên bảng mặc định. Annotation này đặc biệt hữu ích để tuân thủ các quy ước đặt tên của cơ sở dữ liệu hiện có.

### #251. Với @SequenceGenerator(allocationSize = 50), Hibernate gán định danh như thế nào?
**Mức độ:** `Mid-level`

allocationSize cho phép Hibernate gọi sequence một lần rồi cấp phát 50 định danh tiếp theo từ bộ nhớ. Điều này giảm số lượt round trip tới cơ sở dữ liệu và vẫn cho phép gom lô JDBC cho các lệnh insert, vì mỗi ID đã được biết trước khi thực hiện INSERT. Hibernate kỳ vọng sequence của cơ sở dữ liệu tăng theo cùng bước với allocationSize.

### #252. Chiến lược tạo ID nào được khuyến nghị cho MySQL?
**Mức độ:** `Mid-level`

GenerationType.IDENTITY là chiến lược tối ưu cho MySQL vì nó tận dụng chức năng AUTO_INCREMENT gốc của cơ sở dữ liệu. Chiến lược này ủy thác việc tạo định danh cho DBMS trong quá trình chèn. Lưu ý rằng nó ngăn việc gộp batch các thao tác chèn vì ID chỉ được biết sau khi INSERT được thực thi.

### #253. Làm thế nào để một entity con trong @OneToOne dùng lại khóa chính của entity cha làm khóa chính của chính nó?
**Mức độ:** `Mid-level`

@MapsId cho provider biết định danh của con được lấy từ entity cha liên kết với nó, nên một cột duy nhất vừa là khóa chính vừa là khóa ngoại và không có ID riêng nào được sinh ra. Một @JoinColumn unique vẫn giữ một khóa chính riêng biệt, còn mappedBy chỉ biến một phía thành phía nghịch đảo mà không thay đổi khóa nào.

### #254. Annotation nào đánh dấu phía con của mối quan hệ một-nhiều?
**Mức độ:** `Mid-level`

@ManyToOne được đặt ở phía con (many) của mối quan hệ một-nhiều. Annotation này tạo một cột khóa ngoại trong bảng con tham chiếu đến bảng cha. Đây là phía sở hữu của mối quan hệ, kiểm soát việc ánh xạ trong cơ sở dữ liệu, trong khi @OneToMany ở phía cha sử dụng mappedBy để tham chiếu đến trường này.

### #255. Tại sao việc dựa equals và hashCode trên một @Id được sinh tự động lại rủi ro với các entity lưu trong một mối quan hệ kiểu Set?
**Mức độ:** `Mid-level`

Một định danh được sinh tự động chỉ được gán khi entity được persist hoặc flush. Do đó, một entity được thêm vào HashSet khi còn ở trạng thái transient sẽ thay đổi hash code sau đó, và set không thể tìm thấy hay xóa nó nữa. Một cách khắc phục phổ biến là so sánh dựa trên khóa nghiệp vụ, hoặc dựa trên ID với một hashCode cố định.

### #256. Thuộc tính nào của @OneToMany biến nó thành phía nghịch đảo và chỉ ra trường sở hữu?
**Mức độ:** `Mid-level`

mappedBy chỉ ra tên trường của entity kia sở hữu mối quan hệ, khiến @OneToMany trở thành phía nghịch đảo: khóa ngoại được ghi từ trường @ManyToOne. targetEntity chỉ đặt kiểu phần tử, còn cascade hoặc orphanRemoval điều khiển các thao tác vòng đời, chứ không quyết định phía nào ánh xạ cột.

### #257. Làm thế nào để tùy chỉnh tên cột khóa ngoại?
**Mức độ:** `Mid-level`

@JoinColumn ở phía sở hữu, thường là @ManyToOne, đặt tên cột khóa ngoại và các tùy chọn như nullable. @ForeignKey chỉ đặt tên cho ràng buộc và được dùng bên trong @JoinColumn, @Column ánh xạ các thuộc tính cơ bản chứ không phải các mối quan hệ, còn @JoinTable sẽ ánh xạ liên kết thông qua một bảng riêng.

### #258. Annotation nào cấu hình bảng nối tùy chỉnh cho @ManyToMany?
**Mức độ:** `Mid-level`

@JoinTable cho phép tùy chỉnh bảng nối của mối quan hệ @ManyToMany bằng cách chỉ định tên của nó, tên các cột khóa ngoại thông qua joinColumns và inverseJoinColumns, cũng như schema. Annotation này được đặt ở phía sở hữu của mối quan hệ. Nếu không có nó, JPA tạo một bảng với tên mặc định kết hợp tên của cả hai entity.

### #259. Sự khác biệt giữa FetchType.LAZY và EAGER là gì?
**Mức độ:** `Mid-level`

LAZY tải entity liên kết chỉ khi truy cập trường lần đầu, thông qua một proxy, trong khi EAGER tải nó ngay lập tức cùng với entity chính trong cùng một truy vấn. LAZY được khuyến nghị theo mặc định để tránh tải dữ liệu không cần thiết và cải thiện hiệu suất. EAGER có thể gây ra vấn đề N+1 nếu sử dụng trong các collection như @OneToMany.

### #260. FetchType mặc định cho @ManyToOne là gì?
**Mức độ:** `Mid-level`

JPA đặt @ManyToOne và @OneToOne là EAGER theo mặc định, nên entity cha được tải cùng entity con ngay cả khi không cần, bất kể thiết lập optional hay chiều của quan hệ. Khai báo fetch = FetchType.LAZY trên mối quan hệ và chỉ tải entity cha một cách tường minh ở nơi trường hợp sử dụng cần đến giúp kiểm soát được các truy vấn.

### #261. FetchType mặc định cho @OneToMany là gì?
**Mức độ:** `Mid-level`

JPA đặt @OneToMany là LAZY theo mặc định, bất kể kiểu collection hay việc dùng mappedBy, vì một collection có thể rất lớn. Các entity con chỉ được tải khi collection được truy cập lần đầu, thay vì mỗi lần tải entity cha.

### #262. CascadeType.PERSIST làm gì trên một mối quan hệ?
**Mức độ:** `Mid-level`

CascadeType.PERSIST lan truyền thao tác persist từ entity cha sang các entity con liên quan. Khi entity cha được lưu trữ thông qua entityManager.persist, tất cả các con trong mối quan hệ cũng tự động được lưu trữ. Điều này tránh phải lưu trữ thủ công từng con. Hữu ích để quản lý các đồ thị đối tượng phức tạp trong một thao tác duy nhất.

### #263. CascadeType.REMOVE làm gì trên một mối quan hệ?
**Mức độ:** `Mid-level`

CascadeType.REMOVE lan truyền thao tác remove từ cha sang con. Khi entity cha bị xóa thông qua entityManager.remove, tất cả các entity con của mối quan hệ cũng tự động bị xóa. Hãy cẩn thận không sử dụng nó trên các mối quan hệ @ManyToOne hoặc @ManyToMany nơi các con có thể được chia sẻ giữa nhiều cha.

### #264. CascadeType.ALL làm gì trên một mối quan hệ?
**Mức độ:** `Mid-level`

CascadeType.ALL kết hợp tất cả các loại cascade có sẵn: PERSIST, MERGE, REMOVE, REFRESH và DETACH. Bất kỳ thao tác nào trên cha đều được lan truyền đến các con. Nó tiện lợi cho các mối quan hệ cha-con mạnh, nơi vòng đời của các con phụ thuộc hoàn toàn vào cha, như một đơn hàng và các dòng đơn hàng của nó. Sử dụng thận trọng vì nó rất mạnh mẽ.

### #265. Sự khác biệt giữa CascadeType.REMOVE và orphanRemoval là gì?
**Mức độ:** `Mid-level`

CascadeType.REMOVE chỉ xóa các con khi chính cha bị xóa. orphanRemoval = true còn xóa một con ngay khi nó bị đưa ra khỏi collection của cha hoặc tham chiếu tới nó bị gán null, dù cha vẫn còn tồn tại, vì con được coi là thuộc sở hữu của cha đó.

### #266. orphanRemoval có thể được sử dụng trên mối quan hệ nào?
**Mức độ:** `Mid-level`

orphanRemoval là thuộc tính chỉ có ở @OneToOne và @OneToMany, vì nó giả định cha sở hữu độc quyền con. Với @ManyToOne hoặc @ManyToMany, đối tượng đích có thể được nhiều entity dùng chung, nên việc xóa nó khi một liên kết biến mất là sai, và các annotation này thậm chí không cung cấp thuộc tính đó.

### #267. JPA ánh xạ gì cho một @OneToMany một chiều không có cả mappedBy lẫn @JoinColumn?
**Mức độ:** `Mid-level`

Không có mappedBy thì không có trường @ManyToOne nào sở hữu khóa ngoại, nên mặc định của JPA cho một @OneToMany một chiều là một bảng nối với một cột cho mỗi phía. Đặt @JoinColumn trên @OneToMany sẽ ánh xạ nó thành một khóa ngoại trong bảng con, giúp tránh bảng thừa.

### #268. FetchType.EAGER gây ra vấn đề gì khi dùng trên nhiều quan hệ @OneToMany?
**Mức độ:** `Mid-level`

Việc tải nhiều collection EAGER trong một câu lệnh SQL sẽ join tất cả chúng lại, nên tập kết quả chứa tích các kích thước của chúng: hai collection 10 phần tử cho ra 100 hàng thay vì 20. Hãy để các collection ở chế độ LAZY và chỉ tải chúng trong những truy vấn mà trường hợp sử dụng thực sự cần.

### #269. Vấn đề N+1 trong các quan hệ JPA là gì?
**Mức độ:** `Mid-level`

Vấn đề N+1 xuất hiện khi một truy vấn tải N entity, rồi việc truy cập một quan hệ lazy trên từng entity lại kích hoạt thêm một truy vấn cho mỗi entity. Tải 100 đơn hàng rồi đọc khách hàng của từng đơn hàng có thể kích hoạt tới 101 truy vấn, điều mà log SQL sẽ cho thấy rất nhanh.

### #270. Làm thế nào để giải quyết vấn đề N+1 bằng một truy vấn JPQL?
**Mức độ:** `Mid-level`

Sử dụng JOIN FETCH trong một truy vấn JPQL buộc tải ngay lập tức quan hệ trong một truy vấn duy nhất với một phép nối SQL, loại bỏ các truy vấn bổ sung. Ví dụ: SELECT o FROM Order o JOIN FETCH o.customer. Cách tiếp cận này có hiệu năng tốt hơn so với tải LAZY mặc định nhưng tải toàn bộ dữ liệu vào bộ nhớ. Kết hợp với phân trang cho khối lượng lớn.

### #271. Khi nào nên dùng một entity nối tường minh thay vì @ManyToMany?
**Mức độ:** `Mid-level`

@ManyToMany tạo ra một bảng nối đơn giản chỉ với hai khóa ngoại. Nếu bảng này cần các thuộc tính bổ sung như ngày tạo, trạng thái hoặc metadata, bạn phải tạo một entity nối tường minh với hai quan hệ @ManyToOne đến các entity được liên kết. Điều này mang lại nhiều quyền kiểm soát hơn và cho phép thêm logic nghiệp vụ vào chính quan hệ đó.

### #272. Tại sao phải duy trì tính nhất quán hai chiều theo cách thủ công trong các mối quan hệ?
**Mức độ:** `Mid-level`

JPA không đồng bộ hóa hai phía của một mối quan hệ hai chiều trong bộ nhớ: chỉ phía sở hữu, tức phía giữ khóa ngoại, mới được đọc khi flush. Nếu chỉ cập nhật collection ở phía nghịch đảo thì không có gì được ghi xuống, còn nếu chỉ thiết lập phía sở hữu thì collection vẫn lỗi thời cho đến khi entity được tải lại.

### #273. Nên tạo phương thức trợ giúp nào để duy trì mối quan hệ @OneToMany hai chiều?
**Mức độ:** `Mid-level`

Tạo một phương thức addChild trong phần tử cha để thêm con vào collection VÀ thiết lập tham chiếu cha trong con sẽ đảm bảo tính nhất quán hai chiều. Ví dụ: public void addItem(OrderItem item) { items.add(item); item.setOrder(this); }. Tương tự, tạo removeChild để xóa con khỏi cả hai phía. Các phương thức này đóng gói logic đồng bộ hóa và ngăn ngừa lỗi.

### #274. Điều gì thường gây ra LazyInitializationException trong một ứng dụng JPA dùng Hibernate?
**Mức độ:** `Mid-level`

Đằng sau một quan hệ lazy là một proxy hoặc một persistent collection, cần persistence context còn mở để chạy truy vấn của nó. Chạm vào nó khi session đã đóng, chẳng hạn trong đoạn code chạy sau khi giao dịch đã kết thúc, sẽ ném ra exception này. Hãy fetch những gì trường hợp sử dụng cần ngay trong truy vấn hoặc ánh xạ kết quả sang một DTO.

### #275. Việc thiếu @JoinColumn có tác động gì đến mối quan hệ @ManyToOne?
**Mức độ:** `Mid-level`

Không có @JoinColumn trên @ManyToOne, JPA tự động tạo tên cột khóa ngoại bằng cách ghép tên trường và ID của entity được tham chiếu, ví dụ customer_id cho một trường customer. Hành vi mặc định này hoạt động nhưng có thể tạo ra tên cột không nhất quán với quy ước của cơ sở dữ liệu. @JoinColumn cho phép kiểm soát rõ ràng tên và thuộc tính của cột.

### #276. Hibernate làm gì khi một truy vấn JPQL dùng JOIN FETCH trên hai collection List của cùng một entity?
**Mức độ:** `Mid-level`

Một List không có cột chỉ mục là một bag, và việc join hai bag trong một câu lệnh SQL sinh ra tích Descartes mà Hibernate không thể phân biệt các bản trùng lặp, nên nó ném ra MultipleBagFetchException. Hãy dùng Set cho các collection, hoặc fetch từng collection trong một truy vấn riêng trong cùng một persistence context.
