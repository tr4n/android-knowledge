# 06. Nền tảng CI/CD

- **Công nghệ:** DevOps (Backend)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 18 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục DevOps](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#109** (`Junior`) — Continuous Integration (CI) là gì?
- **#110** (`Junior`) — Sự khác biệt chính giữa Continuous Delivery và Continuous Deployment là gì?
- **#111** (`Junior`) — Pipeline CI/CD là gì?
- **#112** (`Junior`) — Ba giai đoạn chính của một pipeline CI/CD tiêu chuẩn là gì?
- **#113** (`Junior`) — Artifact trong một pipeline CI/CD là gì?
- **#114** (`Junior`) — Các artifact được tạo bởi một pipeline thường được lưu trữ ở đâu?
- **#115** (`Junior`) — Lợi ích chính của việc chạy kiểm thử tự động trên mỗi commit là gì?
- **#116** (`Junior`) — Khi nào nên kích hoạt một pipeline CI/CD?
- **#117** (`Junior`) — Chiến lược phân nhánh nào hỗ trợ tốt nhất cho tích hợp liên tục?
- **#118** (`Junior`) — Các môi trường điển hình trong một pipeline CI/CD là gì?
- **#119** (`Junior`) — Chiến lược rollback là gì và tại sao nó quan trọng?
- **#120** (`Junior`) — Nguyên nhân phổ biến nhất gây ra lỗi pipeline CI/CD là gì?
- **#121** (`Junior`) — Làm thế nào để gỡ lỗi hiệu quả một pipeline bị lỗi?
- **#122** (`Junior`) — Một best practice quan trọng cho các pipeline CI/CD là gì?
- **#123** (`Junior`) — Làm thế nào để quản lý phiên bản ứng dụng trong một pipeline CI/CD?
- **#124** (`Junior`) — Làm thế nào để quản lý secrets và credentials trong một pipeline CI/CD?
- **#125** (`Junior`) — Lợi ích của việc caching trong một pipeline CI/CD là gì?
- **#126** (`Junior`) — Chiến lược triển khai blue-green là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #109. Continuous Integration (CI) là gì?
**Mức độ:** `Junior`

Continuous Integration là việc tích hợp các thay đổi mã thường xuyên vào nhánh chính với xác thực tự động. Điều này cho phép phát hiện lỗi nhanh chóng và duy trì một cơ sở mã ổn định. Các bài kiểm thử tự động đảm bảo rằng mỗi commit không phá vỡ chức năng hiện có.

### #110. Sự khác biệt chính giữa Continuous Delivery và Continuous Deployment là gì?
**Mức độ:** `Junior`

Continuous Delivery chuẩn bị mã để triển khai thủ công lên production sau khi xác thực tự động, trong khi Continuous Deployment tự động triển khai lên production mà không cần can thiệp của con người. Cái trước yêu cầu phê duyệt thủ công để phát hành lên production, cái sau tự động hóa hoàn toàn quy trình đến production.

### #111. Pipeline CI/CD là gì?
**Mức độ:** `Junior`

Pipeline CI/CD là một chuỗi các bước tự động chuyển đổi mã nguồn thành ứng dụng có thể triển khai. Nó điều phối các giai đoạn build, test và deployment một cách có thể tái lập. Mỗi bước phải thành công trước khi chuyển sang bước tiếp theo, đảm bảo chất lượng của sản phẩm cuối cùng.

### #112. Ba giai đoạn chính của một pipeline CI/CD tiêu chuẩn là gì?
**Mức độ:** `Junior`

Ba giai đoạn chính là Build (biên dịch và đóng gói mã), Test (xác thực chất lượng tự động) và Deploy (phát hành lên production hoặc môi trường mục tiêu). Cấu trúc này đảm bảo rằng chỉ mã đã được xác thực và hoạt động mới đến được các môi trường production.

### #113. Artifact trong một pipeline CI/CD là gì?
**Mức độ:** `Junior`

Artifact là một tệp được tạo ra trong quá trình build và được sử dụng trong các giai đoạn tiếp theo của pipeline, chẳng hạn như tệp thực thi, kho lưu trữ JAR, image Docker hoặc gói NPM. Artifact cho phép tách biệt các giai đoạn pipeline và tái sử dụng các build đã được xác thực mà không cần biên dịch lại. Chúng thường được lưu trữ trong một registry chuyên dụng.

### #114. Các artifact được tạo bởi một pipeline thường được lưu trữ ở đâu?
**Mức độ:** `Junior`

Các artifact được lưu trữ trong một artifact registry hoặc repository manager như Artifactory, Nexus hoặc một Docker registry. Những công cụ này tập trung hóa việc lưu trữ, quản lý phiên bản và kiểm soát quyền truy cập artifact. Chúng cũng cho phép chia sẻ build giữa các nhóm và triển khai các chính sách lưu giữ.

### #115. Lợi ích chính của việc chạy kiểm thử tự động trên mỗi commit là gì?
**Mức độ:** `Junior`

Chạy kiểm thử trên mỗi commit cho phép phát hiện ngay các hồi quy, khi ngữ cảnh vẫn còn mới mẻ trong tâm trí của nhà phát triển. Điều này giảm đáng kể chi phí sửa lỗi so với việc phát hiện muộn. Phản hồi nhanh cải thiện chất lượng tổng thể và sự tin tưởng vào cơ sở mã.

### #116. Khi nào nên kích hoạt một pipeline CI/CD?
**Mức độ:** `Junior`

Pipeline được kích hoạt bởi các sự kiện Git như push lên một nhánh, pull request hoặc tạo tag. Các trigger tự động đảm bảo mọi thay đổi đều trải qua các bước xác thực. Cũng có thể kích hoạt thủ công cho các lần triển khai cụ thể hoặc kiểm thử ad-hoc.

### #117. Chiến lược phân nhánh nào hỗ trợ tốt nhất cho tích hợp liên tục?
**Mức độ:** `Junior`

Chiến lược trunk-based development với các nhánh ngắn hạn thúc đẩy tích hợp liên tục bằng cách buộc phải merge thường xuyên vào nhánh chính. Các nhánh feature dài hạn tạo ra xung đột tích hợp và làm chậm việc phát hiện vấn đề. Mục tiêu là merge nhiều lần mỗi ngày để duy trì sự nhất quán của mã.

### #118. Các môi trường điển hình trong một pipeline CI/CD là gì?
**Mức độ:** `Junior`

Các môi trường tiêu chuẩn là Development để các nhà phát triển kiểm thử, Staging để xác thực tiền production với dữ liệu thực tế, và Production cho người dùng cuối. Sự phân tách này cho phép xác thực dần dần các thay đổi trước khi phát hành lên production. Một số tổ chức thêm các môi trường bổ sung như QA hoặc Pre-Production.

### #119. Chiến lược rollback là gì và tại sao nó quan trọng?
**Mức độ:** `Junior`

Chiến lược rollback cho phép nhanh chóng quay lại phiên bản trước trong trường hợp có sự cố production. Nó giảm thiểu tác động của lỗi và thời gian ngừng hoạt động. Các phương pháp bao gồm triển khai lại artifact cũ, sử dụng feature flags hoặc chuyển sang môi trường dự phòng.

### #120. Nguyên nhân phổ biến nhất gây ra lỗi pipeline CI/CD là gì?
**Mức độ:** `Junior`

Các bài kiểm thử thất bại là nguyên nhân phổ biến nhất, đó chính xác là hành vi mong muốn của pipeline. Điều này có nghĩa là pipeline phát hiện chính xác các hồi quy trước production. Các nguyên nhân khác bao gồm vấn đề về phụ thuộc, lỗi cấu hình hoặc timeout.

### #121. Làm thế nào để gỡ lỗi hiệu quả một pipeline bị lỗi?
**Mức độ:** `Junior`

Phân tích nhật ký pipeline từng bước cho phép xác định chính xác lỗi xảy ra ở đâu và tại sao. Nhật ký chứa các thông báo lỗi, stack trace và đầu ra lệnh. Việc tái tạo cục bộ môi trường pipeline với cùng các phiên bản phụ thuộc cũng hữu ích.

### #122. Một best practice quan trọng cho các pipeline CI/CD là gì?
**Mức độ:** `Junior`

Giữ cho pipeline nhanh và có thể dự đoán giúp cải thiện năng suất bằng cách cung cấp phản hồi nhanh cho các nhà phát triển. Các build chậm làm nản lòng việc tích hợp thường xuyên và làm chậm chu kỳ phát triển. Việc tối ưu hóa bao gồm song song hóa kiểm thử, sử dụng cache và giảm các phụ thuộc không cần thiết.

### #123. Làm thế nào để quản lý phiên bản ứng dụng trong một pipeline CI/CD?
**Mức độ:** `Junior`

Sử dụng Git tag và phiên bản ngữ nghĩa (semantic versioning) cho phép truy vết chính xác phiên bản mã nào đang được triển khai. Pipeline có thể tự động tạo số phiên bản dựa trên commit hoặc tag. Điều này tạo thuận lợi cho việc rollback, kiểm toán và giao tiếp giữa các nhóm về các phiên bản đã triển khai.

### #124. Làm thế nào để quản lý secrets và credentials trong một pipeline CI/CD?
**Mức độ:** `Junior`

Secrets phải được lưu trữ trong các công cụ chuyên dụng như secret manager và được tiêm vào dưới dạng biến môi trường tại runtime. Không bao giờ commit secrets vào Git hoặc hiển thị chúng dưới dạng văn bản thuần trong nhật ký. Các công cụ hiện đại như HashiCorp Vault, AWS Secrets Manager hoặc secrets gốc của nền tảng CI/CD cung cấp xoay vòng tự động và kiểm toán.

### #125. Lợi ích của việc caching trong một pipeline CI/CD là gì?
**Mức độ:** `Junior`

Việc caching các phụ thuộc và kết quả trung gian giúp tăng tốc đáng kể các build bằng cách tránh tải lại hoặc biên dịch lại các phần tử không thay đổi. Nó đặc biệt hiệu quả với node modules, package Maven hoặc layer Docker. Tuy nhiên, cache được cấu hình kém có thể gây ra các lỗi tinh vi nếu các phụ thuộc không được vô hiệu hóa đúng cách.

### #126. Chiến lược triển khai blue-green là gì?
**Mức độ:** `Junior`

Triển khai blue-green duy trì hai môi trường production giống hệt nhau và chuyển lưu lượng tức thì từ cái cũ sang cái mới. Điều này cho phép rollback ngay lập tức trong trường hợp có sự cố bằng cách chỉ cần chuyển hướng về môi trường trước đó. Cách tiếp cận này giảm thiểu thời gian ngừng hoạt động nhưng yêu cầu gấp đôi tài nguyên hạ tầng.
