# 37. Platform Engineering

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 22
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 22
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#785** (`Senior`) — Internal Developer Platform (IDP) là gì?
- **#786** (`Senior`) — Định nghĩa của golden path trong bối cảnh Platform Engineering là gì?
- **#787** (`Senior`) — Mục tiêu chính của self-service trong một developer platform là gì?
- **#788** (`Senior`) — Backstage.io là gì?
- **#789** (`Senior`) — Sự khác biệt cơ bản giữa Platform Engineering và DevOps là gì?
- **#790** (`Senior`) — Khái niệm Platform as a Product có nghĩa là gì?
- **#791** (`Senior`) — Vai trò chính của một service catalog trong một IDP là gì?
- **#792** (`Senior`) — Làm thế nào để đo lường hiệu quả việc giảm tải nhận thức mà một IDP mang lại?
- **#793** (`Senior`) — Sự khác biệt giữa developer portal và developer platform là gì?
- **#794** (`Senior`) — Làm thế nào để triển khai guardrail trong một IDP mà không cản trở sự tự chủ của developer?
- **#795** (`Senior`) — Lợi ích chính của các template scaffolding trong một IDP là gì?
- **#796** (`Senior`) — Làm thế nào để khuyến khích các nhóm phát triển tự nguyện áp dụng một IDP?
- **#797** (`Senior`) — Những chỉ số DORA nào phù hợp để đánh giá hiệu quả của một IDP?
- **#798** (`Senior`) — Làm thế nào để cấu trúc một nhóm platform nhằm tối đa hóa hiệu quả của nó?
- **#799** (`Senior`) — Vai trò của plugin trong kiến trúc của Backstage là gì?
- **#800** (`Senior`) — Làm thế nào để quản lý nợ kỹ thuật của chính platform?
- **#801** (`Senior`) — Làm thế nào để thiết kế chiến lược di chuyển sang một IDP mới mà không làm gián đoạn các nhóm hiện có?
- **#802** (`Senior`) — Làm thế nào để triển khai framework SPACE để đo lường Developer Experience trong một IDP?
- **#803** (`Senior`) — Cách tiếp cận được khuyến nghị để xử lý các ngoại lệ đối với golden paths là gì?
- **#804** (`Senior`) — Làm thế nào để thiết kế kiến trúc multi-tenant cho một IDP phục vụ nhiều business unit?
- **#805** (`Senior`) — Làm thế nào để tích hợp bảo mật vào golden paths mà không tạo ra ma sát quá mức?
- **#806** (`Senior`) — Nên áp dụng chiến lược nào để phát triển một IDP dựa trên phản hồi của người dùng?

---

## Câu hỏi & Câu trả lời nhanh

### #785. Internal Developer Platform (IDP) là gì?
**Mức độ:** `Senior`

Internal Developer Platform là một lớp trừu tượng được xây dựng trên cơ sở hạ tầng hiện có, cung cấp cho developer các công cụ self-service, workflow chuẩn hóa và golden paths. Mục tiêu chính là giảm tải nhận thức cho developer bằng cách ẩn đi sự phức tạp của cơ sở hạ tầng bên dưới, đồng thời cho phép họ triển khai và quản lý ứng dụng của mình một cách tự chủ. Một IDP được thiết kế tốt sẽ tăng tốc đáng kể time-to-market và cải thiện developer experience.

### #786. Định nghĩa của golden path trong bối cảnh Platform Engineering là gì?
**Mức độ:** `Senior`

Một golden path đại diện cho một con đường được định nghĩa trước và tối ưu hóa mà developer có thể theo để hoàn thành các tác vụ phổ biến như tạo một service mới, triển khai một ứng dụng hoặc cấu hình một cơ sở dữ liệu. Các con đường này đóng gói các best practice của tổ chức và giảm ma sát bằng cách loại bỏ các quyết định lặp đi lặp lại. Golden paths không bắt buộc nhưng đủ hấp dẫn để được áp dụng một cách tự nhiên vì chúng đơn giản hóa đáng kể công việc hàng ngày của developer.

### #787. Mục tiêu chính của self-service trong một developer platform là gì?
**Mức độ:** `Senior`

Self-service trong một developer platform nhằm cho phép các nhóm phát triển provision và quản lý tài nguyên của họ một cách tự chủ, mà không phụ thuộc vào các nhóm vận hành cho mỗi yêu cầu. Sự tự chủ này giảm thời gian chờ đợi, loại bỏ các ticket hỗ trợ lặp đi lặp lại và giải phóng các nhóm platform để tập trung vào việc cải thiện nền tảng. Self-service được triển khai tốt duy trì quản trị và tuân thủ thông qua guardrails tự động thay vì các quy trình phê duyệt thủ công.

### #788. Backstage.io là gì?
**Mức độ:** `Senior`

Backstage là một framework open source được Spotify tạo ra để xây dựng developer portal. Nó cung cấp một service catalog hợp nhất, template tạo dự án, tài liệu kỹ thuật tập trung và một hệ thống plugin có thể mở rộng. Backstage cho phép các tổ chức tạo ra Internal Developer Platform của riêng họ bằng cách tích hợp các công cụ hiện có vào một giao diện duy nhất. Nó đã trở thành một dự án của CNCF và là một chuẩn mực trong hệ sinh thái Platform Engineering.

### #789. Sự khác biệt cơ bản giữa Platform Engineering và DevOps là gì?
**Mức độ:** `Senior`

DevOps là một văn hóa và tập hợp các thực hành nhằm hợp nhất phát triển và vận hành, trong khi Platform Engineering là một lĩnh vực tập trung vào việc xây dựng và duy trì các nền tảng nội bộ. Platform Engineering cung cấp các công cụ và lớp trừu tượng cho phép các nhóm áp dụng các thực hành DevOps theo cách có thể mở rộng. Nói cách khác, Platform Engineering là một enabler của DevOps ở quy mô lớn, biến các khả năng DevOps thành những sản phẩm có thể tái sử dụng cho toàn bộ tổ chức.

### #790. Khái niệm Platform as a Product có nghĩa là gì?
**Mức độ:** `Senior`

Platform as a Product nghĩa là coi nền tảng nội bộ như một sản phẩm hoàn chỉnh, với các developer là khách hàng. Cách tiếp cận này bao gồm việc áp dụng các thực hành product management: hiểu nhu cầu người dùng, đo lường mức độ hài lòng, lặp lại trên các tính năng và truyền đạt một roadmap. Đội ngũ nền tảng phải giành được sự chấp nhận thông qua giá trị mang lại thay vì bằng mệnh lệnh. Tư duy sản phẩm này đảm bảo nền tảng luôn phù hợp và tiếp tục phát triển theo nhu cầu thực tế của các đội.

### #791. Vai trò chính của một service catalog trong một IDP là gì?
**Mức độ:** `Senior`

Một service catalog cung cấp một góc nhìn tập trung về tất cả các dịch vụ, thành phần và tài nguyên trong tổ chức cùng với metadata liên quan: chủ sở hữu, phụ thuộc, tài liệu, trạng thái hoạt động và endpoint. Nó cho phép các developer khám phá các dịch vụ hiện có, hiểu mối quan hệ giữa các thành phần và xác định đúng người cần liên hệ. Catalog cũng tạo điều kiện cho việc quản trị bằng cách duy trì một danh mục cập nhật của toàn bộ bối cảnh kỹ thuật và xác định các orphan service hoặc nợ kỹ thuật.

### #792. Làm thế nào để đo lường hiệu quả việc giảm tải nhận thức mà một IDP mang lại?
**Mức độ:** `Senior`

Việc giảm tải nhận thức chủ yếu được đo lường thông qua sự kết hợp các chỉ số định tính và định lượng. Các khảo sát developer đánh giá mức độ phức tạp được cảm nhận và sự hài lòng. Thời gian cần thiết để onboarding một developer mới hoặc tạo một dịch vụ mới cung cấp các thước đo cụ thể. Số lượng context switch cần thiết để hoàn thành một nhiệm vụ và việc giảm các ticket hỗ trợ gửi đến các đội platform cũng rất có ý nghĩa. Framework SPACE cung cấp một cách tiếp cận có cấu trúc cho các phép đo này.

### #793. Sự khác biệt giữa developer portal và developer platform là gì?
**Mức độ:** `Senior`

Một developer portal là giao diện người dùng cho phép các developer tương tác với nền tảng. Đó là phần hữu hình, điểm truy cập duy nhất đến các tính năng của nền tảng. developer platform là toàn bộ tập hợp đầy đủ bao gồm portal nhưng cũng có API, các tích hợp, hạ tầng nền tảng bên dưới, pipeline CI/CD và tất cả các dịch vụ backend. Do đó portal là một thành phần của nền tảng, giống như một facade phơi bày các khả năng của nền tảng theo cách dễ tiếp cận và thống nhất.

### #794. Làm thế nào để triển khai guardrail trong một IDP mà không cản trở sự tự chủ của developer?
**Mức độ:** `Senior`

Các guardrail hiệu quả sử dụng cách tiếp cận shift-left với các xác thực tự động được tích hợp vào golden path thay vì các gate chặn ở cuối quy trình. Policy-as-code với các công cụ như OPA cho phép mã hóa các quy tắc một cách minh bạch. Các developer nhận được phản hồi ngay lập tức và có thể sửa trước khi gửi. Các ngoại lệ được quản lý thông qua các workflow tự động kèm theo lý do thay vì các quy trình thủ công kéo dài. Cách tiếp cận này duy trì tốc độ trong khi vẫn đảm bảo tuân thủ.

### #795. Lợi ích chính của các template scaffolding trong một IDP là gì?
**Mức độ:** `Senior`

Các template scaffolding cho phép lập trình viên tạo các dự án, dịch vụ hoặc thành phần mới trong vài phút với tất cả cấu hình được định nghĩa trước theo tiêu chuẩn của tổ chức. Điều này bao gồm cấu trúc dự án, pipeline CI/CD, cấu hình monitoring, file deployment và tài liệu cơ bản. Template loại bỏ công việc thiết lập ban đầu lặp đi lặp lại và đảm bảo tính nhất quán về kiến trúc. Chúng hiện thực hóa golden paths bằng cách biến lựa chọn đúng thành lựa chọn dễ dàng nhất.

### #796. Làm thế nào để khuyến khích các nhóm phát triển tự nguyện áp dụng một IDP?
**Mức độ:** `Senior`

Việc áp dụng tự nguyện dựa trên việc chứng minh giá trị rõ ràng cho lập trình viên. Cần xác định những pain point gây bức bối nhất và ưu tiên giải quyết. Những early adopter nhiệt tình trở thành đại sứ nội bộ. Nền tảng phải mang lại time-to-value tốt hơn các giải pháp thay thế và ghi lại rõ ràng các câu chuyện thành công. Hỗ trợ kịp thời và tích hợp phản hồi người dùng vào roadmap xây dựng niềm tin. Cách tiếp cận theo hướng sản phẩm có nghĩa là việc áp dụng phải được giành lấy, không phải áp đặt.

### #797. Những chỉ số DORA nào phù hợp để đánh giá hiệu quả của một IDP?
**Mức độ:** `Senior`

Cả bốn chỉ số DORA đều phù hợp để đánh giá một IDP: Deployment Frequency đo lường nhịp độ phát hành, Lead Time for Changes đánh giá thời gian từ commit đến production, Change Failure Rate cho biết độ ổn định của deployment, và Mean Time to Recovery đo lường khả năng phục hồi. Một IDP hiệu quả nên cải thiện cả bốn chỉ số bằng cách giảm ma sát trong quy trình phát hành, chuẩn hóa các thực hành và tự động hóa các tác vụ lặp đi lặp lại.

### #798. Làm thế nào để cấu trúc một nhóm platform nhằm tối đa hóa hiệu quả của nó?
**Mức độ:** `Senior`

Một nhóm platform hiệu quả kết hợp các kỹ năng kỹ thuật đa dạng (hạ tầng, phát triển, bảo mật) với các kỹ năng sản phẩm (product management, UX). Tỷ lệ được khuyến nghị thường là một nhóm platform cho 10 đến 15 nhóm sản phẩm. Nhóm phải đủ nhỏ để giữ được sự linh hoạt nhưng đủ lớn để duy trì và phát triển nền tảng. Các embedded engineer tạm thời đến từ các nhóm sản phẩm mang lại góc nhìn của người dùng và thúc đẩy việc áp dụng.

### #799. Vai trò của plugin trong kiến trúc của Backstage là gì?
**Mức độ:** `Senior`

Plugin là cơ chế mở rộng chính của Backstage, cho phép tích hợp các công cụ bên thứ ba và thêm các tính năng tùy chỉnh. Mỗi plugin được cô lập và có thể cung cấp các trang frontend, API backend, hoặc cả hai. Hệ sinh thái Backstage cung cấp plugin cho Kubernetes, CI/CD, monitoring, bảo mật và nhiều lĩnh vực khác. Các tổ chức có thể phát triển plugin riêng cho nhu cầu cụ thể trong khi vẫn hưởng lợi từ kiến trúc chung và trải nghiệm người dùng thống nhất.

### #800. Làm thế nào để quản lý nợ kỹ thuật của chính platform?
**Mức độ:** `Senior`

Nợ kỹ thuật của platform phải được xử lý như bất kỳ sản phẩm quan trọng nào. Cần phân bổ một tỷ lệ thường xuyên trong năng lực của nhóm cho việc giảm nợ, thường là 20-30%. Các chỉ số sức khỏe kỹ thuật phải được giám sát: thời gian build các thành phần, độ phủ test, các sự cố liên quan đến platform. Các quyết định kiến trúc nên được ghi lại qua ADR để tạo điều kiện cho các tiến hóa trong tương lai. Platform phải thực hành những gì nó rao giảng về mặt chất lượng.

### #801. Làm thế nào để thiết kế chiến lược di chuyển sang một IDP mới mà không làm gián đoạn các nhóm hiện có?
**Mức độ:** `Senior`

Một cuộc di chuyển thành công sử dụng phương pháp strangler fig tiến triển thay vì big bang. Các dự án mới áp dụng platform mới trong khi các dự án hiện có di chuyển dần dần theo một lịch trình thực tế. Các abstraction cho phép cả hai hệ thống cùng tồn tại tạm thời. Các nhóm thí điểm xác nhận phương pháp trước khi triển khai chung. Hỗ trợ chuyên dụng đồng hành cùng mỗi nhóm trong quá trình di chuyển. Các chỉ số thành công được xác định và theo dõi cho mỗi đợt di chuyển.

### #802. Làm thế nào để triển khai framework SPACE để đo lường Developer Experience trong một IDP?
**Mức độ:** `Senior`

SPACE bao gồm năm chiều: Satisfaction and well-being thông qua surveys định kỳ, Performance thông qua các chỉ số chất lượng code và sự cố, Activity thông qua các chỉ số commit và review, Communication and collaboration thông qua thời gian phản hồi và tương tác, và Efficiency thông qua thời gian dành cho các nhiệm vụ khác nhau. Việc triển khai đòi hỏi sự kết hợp dữ liệu định lượng từ các công cụ platform và dữ liệu định tính từ surveys. Việc đo lường nhiều chiều cùng nhau là rất quan trọng vì không có chỉ số đơn lẻ nào nắm bắt được DevEx hoàn chỉnh.

### #803. Cách tiếp cận được khuyến nghị để xử lý các ngoại lệ đối với golden paths là gì?
**Mức độ:** `Senior`

Các ngoại lệ phải được dự đoán trước và quản lý theo cách có cấu trúc. Một quy trình exception request rõ ràng cho phép các nhóm biện minh cho nhu cầu cụ thể của họ. Các ngoại lệ được phê duyệt được ghi lại và theo dõi để xác định các mẫu lặp lại có thể trở thành golden paths mới. Mục tiêu là bao phủ 80% trường hợp sử dụng bằng golden paths trong khi cho phép linh hoạt cho 20% còn lại. Các ngoại lệ quá thường xuyên báo hiệu một lỗ hổng trong dịch vụ của platform.

### #804. Làm thế nào để thiết kế kiến trúc multi-tenant cho một IDP phục vụ nhiều business unit?
**Mức độ:** `Senior`

Một kiến trúc multi-tenant hiệu quả tách biệt dữ liệu và cấu hình theo từng tenant trong khi dùng chung hạ tầng và mã của platform. Mỗi business unit có thể có golden paths và policies riêng trong khi vẫn hưởng lợi từ nền tảng chung. Việc cô lập secrets, quyền truy cập và quota là thiết yếu. Mô hình quản trị xác định những gì được chuẩn hóa toàn cục so với những gì có thể tùy chỉnh theo từng tenant. Chi phí có thể được phân bổ qua mô hình showback hoặc chargeback dựa trên mức sử dụng.

### #805. Làm thế nào để tích hợp bảo mật vào golden paths mà không tạo ra ma sát quá mức?
**Mức độ:** `Senior`

Bảo mật phải được tích hợp một cách tự nhiên vào golden paths thông qua phương pháp security by default. Các template bao gồm cấu hình an toàn theo mặc định, việc quét lỗ hổng được tự động hóa trong pipeline, và secrets được quản lý tập trung. Đội bảo mật tham gia vào việc thiết kế golden paths thay vì can thiệp ở cuối chu trình. Các guardrails bảo mật chỉ chặn các vi phạm nghiêm trọng, còn lại tạo ra các warnings mang tính thông tin kèm hướng dẫn khắc phục.

### #806. Nên áp dụng chiến lược nào để phát triển một IDP dựa trên phản hồi của người dùng?
**Mức độ:** `Senior`

Sự phát triển của một IDP đòi hỏi các vòng phản hồi có cấu trúc ở nhiều cấp độ. Các metric sử dụng giúp xác định những tính năng ít được dùng hoặc các pain point. Các survey định kỳ nắm bắt mức độ hài lòng và các nhu cầu mới phát sinh. Office hours và các kênh hỗ trợ trực tiếp cho phép thu thập phản hồi định tính tức thì. Một advisory board gồm đại diện của các đội người dùng sẽ ưu tiên hóa roadmap. Sự minh bạch về backlog và các quyết định củng cố niềm tin và sự gắn kết.
