# 27. Cơ sở dữ liệu NoSQL

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#531** (`Senior`) — Định lý CAP là gì và ba tính chất của nó là gì?
- **#532** (`Senior`) — Sự khác biệt chính giữa cơ sở dữ liệu Document (MongoDB) và cơ sở dữ liệu Wide Column (Cassandra) là gì?
- **#533** (`Senior`) — Trong trường hợp sử dụng nào nên ưu tiên Neo4j hơn MongoDB hoặc Cassandra?
- **#534** (`Senior`) — Partition key trong Cassandra là gì và tại sao nó quan trọng đối với hiệu năng?
- **#535** (`Senior`) — Cú pháp Cypher để tìm tất cả bạn bè của bạn bè của một người dùng trong Neo4j là gì?
- **#536** (`Senior`) — Sự khác biệt giữa MongoDB và Firestore về mô hình dữ liệu và trường hợp sử dụng là gì?
- **#537** (`Senior`) — Clustering column trong Cassandra là gì và nó ảnh hưởng đến việc lưu trữ dữ liệu như thế nào?
- **#538** (`Senior`) — Aggregation pipeline trong MongoDB hoạt động như thế nào và khi nào nên sử dụng?
- **#539** (`Senior`) — Google Cloud Bigtable là gì và nó được thiết kế cho những trường hợp sử dụng nào?
- **#540** (`Senior`) — Neo4j xử lý các mối quan hệ như thế nào và tại sao nó hiệu quả hơn SQL join cho đồ thị?
- **#541** (`Senior`) — Cassandra sử dụng chiến lược nhất quán nào theo mặc định và làm thế nào để cấu hình?
- **#542** (`Senior`) — Sharding trong MongoDB là gì và chunk balancing hoạt động như thế nào?
- **#543** (`Senior`) — Vai trò của chỉ mục trong MongoDB là gì và có những loại nào?
- **#544** (`Senior`) — Cú pháp Cypher để tạo một node với các thuộc tính và một mối quan hệ trong Neo4j là gì?
- **#545** (`Senior`) — Cassandra xử lý xung đột ghi như thế nào và chiến lược Last Write Wins là gì?
- **#546** (`Senior`) — Security rules trong Firestore là gì và chúng bảo mật quyền truy cập dữ liệu như thế nào?
- **#547** (`Senior`) — Làm thế nào để chọn giữa Cassandra và Bigtable cho trường hợp sử dụng chuỗi thời gian IoT?
- **#548** (`Senior`) — Cơ sở dữ liệu AP và CP là gì trong bối cảnh định lý CAP?
- **#549** (`Senior`) — Làm thế nào để mô hình hóa mối quan hệ many-to-many trong MongoDB và đánh đổi là gì?
- **#550** (`Senior`) — Thuật toán duyệt đồ thị nào nên được sử dụng trong Neo4j để tìm đường đi ngắn nhất giữa hai node?

---

## Câu hỏi & Câu trả lời nhanh

### #531. Định lý CAP là gì và ba tính chất của nó là gì?
**Mức độ:** `Senior`

Định lý CAP nói rằng một hệ thống phân tán chỉ có thể đảm bảo hai trong ba tính chất đồng thời: Consistency (tất cả các node thấy cùng dữ liệu), Availability (hệ thống luôn phản hồi), và Partition tolerance (hệ thống tiếp tục hoạt động bất chấp phân vùng mạng). Định lý này là nền tảng để hiểu các đánh đổi kiến trúc trong cơ sở dữ liệu NoSQL.

### #532. Sự khác biệt chính giữa cơ sở dữ liệu Document (MongoDB) và cơ sở dữ liệu Wide Column (Cassandra) là gì?
**Mức độ:** `Senior`

Cơ sở dữ liệu Document như MongoDB lưu trữ tài liệu JSON/BSON với schema linh hoạt và cho phép truy vấn phức tạp trên bất kỳ trường nào. Cơ sở dữ liệu Wide Column như Cassandra tổ chức dữ liệu thành các column family với partition key, được tối ưu hóa cho việc ghi lớn và đọc dựa trên key. MongoDB xuất sắc cho dữ liệu phân cấp, Cassandra cho dữ liệu chuỗi thời gian tốc độ cao.

### #533. Trong trường hợp sử dụng nào nên ưu tiên Neo4j hơn MongoDB hoặc Cassandra?
**Mức độ:** `Senior`

Neo4j là cơ sở dữ liệu đồ thị được tối ưu hóa cho các mối quan hệ phức tạp đa cấp giữa các thực thể. Nó vượt trội cho mạng xã hội, hệ thống đề xuất, phát hiện gian lận và phân tích phụ thuộc. Ngôn ngữ Cypher cho phép duyệt qua hàng triệu mối quan hệ trong vài mili giây, trong khi join SQL hoặc lookup NoSQL sẽ quá chậm về hiệu năng.

### #534. Partition key trong Cassandra là gì và tại sao nó quan trọng đối với hiệu năng?
**Mức độ:** `Senior`

Partition key trong Cassandra xác định node cluster nào lưu trữ dữ liệu thông qua hashing. Một partition key tốt phân phối dữ liệu đồng đều và cho phép đọc hiệu quả vì tất cả dữ liệu trong một phân vùng được đặt cùng vị trí. Một partition key kém có thể tạo ra hot spot (node quá tải) hoặc yêu cầu quét đa phân vùng tốn kém trên toàn cluster.

### #535. Cú pháp Cypher để tìm tất cả bạn bè của bạn bè của một người dùng trong Neo4j là gì?
**Mức độ:** `Senior`

Trong Cypher, pattern matching cho phép duyệt mối quan hệ một cách khai báo. Cú pháp MATCH (u:User)-[:FRIEND]->(f)-[:FRIEND]->(fof) WHERE u.name = 'Alice' RETURN fof tìm tất cả bạn bè của bạn bè trong hai bước nhảy. Truy vấn này cực kỳ hiệu quả trong Neo4j vì việc duyệt đồ thị được tối ưu hóa gốc, không giống như các join nhiều trong cơ sở dữ liệu SQL.

### #536. Sự khác biệt giữa MongoDB và Firestore về mô hình dữ liệu và trường hợp sử dụng là gì?
**Mức độ:** `Senior`

MongoDB là cơ sở dữ liệu document đa năng với toàn quyền kiểm soát hạ tầng, lý tưởng cho các ứng dụng backend phức tạp. Firestore là dịch vụ serverless của Google Cloud được tối ưu hóa cho ứng dụng di động và web với đồng bộ thời gian thực gốc, security rules tích hợp và khả năng offline-first. Firestore cấu trúc dữ liệu thành các collection/document với subcollection, trong khi MongoDB cho phép các tài liệu lồng nhau sâu hơn.

### #537. Clustering column trong Cassandra là gì và nó ảnh hưởng đến việc lưu trữ dữ liệu như thế nào?
**Mức độ:** `Senior`

Clustering column trong Cassandra xác định thứ tự sắp xếp của các hàng trong một phân vùng. Dữ liệu được lưu trữ vật lý theo thứ tự bởi các cột này, cho phép range query hiệu quả. Ví dụ, đối với dữ liệu cảm biến IoT với partition key trên device_id và clustering column trên timestamp, tất cả các phép đo từ một thiết bị được lưu trữ theo thứ tự thời gian và có thể đọc được trong một lần đọc tuần tự.

### #538. Aggregation pipeline trong MongoDB hoạt động như thế nào và khi nào nên sử dụng?
**Mức độ:** `Senior`

Aggregation pipeline của MongoDB xử lý tài liệu thông qua một loạt các giai đoạn: match để lọc, group để tổng hợp, project để chuyển đổi, sort để sắp xếp, lookup để nối các collection. Mỗi giai đoạn chuyển đổi tài liệu cho giai đoạn tiếp theo. Lý tưởng cho báo cáo, phân tích và các phép chuyển đổi phức tạp khi các truy vấn find đơn giản không đủ, đồng thời vẫn duy trì hiệu năng nhờ các chỉ mục có thể sử dụng trong các giai đoạn đầu.

### #539. Google Cloud Bigtable là gì và nó được thiết kế cho những trường hợp sử dụng nào?
**Mức độ:** `Senior`

Bigtable là dịch vụ cơ sở dữ liệu NoSQL wide-column có khả năng mở rộng lớn của Google Cloud, được thiết kế cho khối lượng công việc vượt quá một petabyte với hàng triệu lần đọc/ghi mỗi giây. Nó được tối ưu hóa cho chuỗi thời gian IoT, dữ liệu tài chính, log và phân tích thời gian thực. Tương thích với API HBase, nó cung cấp độ trễ dưới 10ms và tích hợp gốc với Dataflow, BigQuery và hệ sinh thái GCP.

### #540. Neo4j xử lý các mối quan hệ như thế nào và tại sao nó hiệu quả hơn SQL join cho đồ thị?
**Mức độ:** `Senior`

Neo4j lưu trữ các mối quan hệ như các thành viên hạng nhất với các thuộc tính riêng, được liên kết trực tiếp với các node thông qua các con trỏ vật lý. Kiến trúc index-free adjacency này cho phép duyệt qua hàng triệu mối quan hệ trong thời gian không đổi O(1) trên mỗi mối quan hệ, bất kể kích thước của đồ thị. Trong SQL, mỗi join yêu cầu quét chỉ mục có chi phí tăng theo khối lượng dữ liệu.

### #541. Cassandra sử dụng chiến lược nhất quán nào theo mặc định và làm thế nào để cấu hình?
**Mức độ:** `Senior`

Cassandra sử dụng nhất quán có thể điều chỉnh cho phép bạn chọn mức nhất quán cho mỗi truy vấn. Các mức phổ biến là ONE (replica đầu tiên phản hồi), QUORUM (đa số replica), ALL (tất cả replica). Sự đánh đổi giữa độ trễ và tính nhất quán: ONE nhanh nhưng có nguy cơ đọc stale, QUORUM cung cấp cân bằng tốt, ALL đảm bảo nhất quán nhưng có độ trễ cao hơn.

### #542. Sharding trong MongoDB là gì và chunk balancing hoạt động như thế nào?
**Mức độ:** `Senior`

Sharding MongoDB phân phối dữ liệu trên nhiều máy chủ (shards) dựa trên shard key. Dữ liệu được chia thành các chunk khoảng 64 MB. Balancer mongos tự động phân phối lại chunks giữa các shards để duy trì phân phối đồng đều. Một shard key tốt có độ phân biệt cao và tránh hot spot để đảm bảo ghi phân tán và truy vấn có thể song song hóa.

### #543. Vai trò của chỉ mục trong MongoDB là gì và có những loại nào?
**Mức độ:** `Senior`

Chỉ mục MongoDB tăng tốc truy vấn bằng cách tránh collection scan. Các loại có sẵn bao gồm: single field (một trường), compound (nhiều trường), multikey (mảng), text (tìm kiếm full-text), geospatial (2d, 2dsphere), hashed (cho sharding). Chỉ mục compound tuân theo thứ tự trường được khai báo (leftmost prefix rule). Chỉ mục tiêu tốn không gian và làm chậm ghi, vì vậy sử dụng cẩn thận.

### #544. Cú pháp Cypher để tạo một node với các thuộc tính và một mối quan hệ trong Neo4j là gì?
**Mức độ:** `Senior`

Trong Cypher, CREATE cho phép tạo các node và mối quan hệ. Cú pháp CREATE (p:Person {name: 'Alice', age: 30})-[:WORKS_AT {since: 2020}]->(c:Company {name: 'Acme'}) tạo một node Person, một node Company và một mối quan hệ WORKS_AT với các thuộc tính. Các nhãn (Person, Company) phân loại các node, các loại mối quan hệ (WORKS_AT) xác định ngữ nghĩa của liên kết.

### #545. Cassandra xử lý xung đột ghi như thế nào và chiến lược Last Write Wins là gì?
**Mức độ:** `Senior`

Cassandra sử dụng chiến lược Last Write Wins (LWW) dựa trên timestamp để giải quyết xung đột. Mỗi lần ghi mang một timestamp và trong khi đọc, Cassandra trả về giá trị với timestamp gần nhất. Cách tiếp cận này cho phép ghi mà không cần phối hợp nhưng yêu cầu đồng bộ hóa đồng hồ (NTP). Đối với xung đột phức tạp hơn, Cassandra cũng hỗ trợ các loại CRDT thông qua counter collection và một số cấu trúc nhất định.

### #546. Security rules trong Firestore là gì và chúng bảo mật quyền truy cập dữ liệu như thế nào?
**Mức độ:** `Senior`

Security rules của Firestore là các quy tắc khai báo được đánh giá phía máy chủ kiểm soát quyền truy cập đọc/ghi vào tài liệu. Chúng cho phép kiểm tra xác thực (request.auth), xác thực dữ liệu (request.resource.data) và truy cập các tài liệu hiện có (resource.data, get(), exists()). Các quy tắc này áp dụng tự động cho các SDK khách hàng, loại bỏ nhu cầu về một backend cho các thao tác CRUD cơ bản được bảo mật.

### #547. Làm thế nào để chọn giữa Cassandra và Bigtable cho trường hợp sử dụng chuỗi thời gian IoT?
**Mức độ:** `Senior`

Cassandra là mã nguồn mở, đa đám mây, với nhất quán có thể điều chỉnh và toàn quyền kiểm soát hạ tầng. Bigtable là dịch vụ được quản lý của GCP với tích hợp Dataflow/BigQuery gốc, autoscaling tự động và độ trễ dưới 10ms được đảm bảo. Đối với khối lượng công việc GCP-native yêu cầu khả năng mở rộng lớn mà không cần quản lý hạ tầng, Bigtable được ưu tiên. Đối với multi-cloud hoặc kiểm soát nhất quán chi tiết, Cassandra phù hợp hơn.

### #548. Cơ sở dữ liệu AP và CP là gì trong bối cảnh định lý CAP?
**Mức độ:** `Senior`

Một cơ sở dữ liệu AP (Availability + Partition tolerance) như Cassandra hoặc DynamoDB vẫn có sẵn trong khi phân vùng mạng nhưng có thể trả về dữ liệu không nhất quán. Một cơ sở dữ liệu CP (Consistency + Partition tolerance) như MongoDB hoặc HBase đảm bảo tính nhất quán nhưng có thể trở nên không khả dụng trong khi phân vùng. Lựa chọn phụ thuộc vào trường hợp sử dụng: AP cho các hệ thống mà khả dụng là quan trọng, CP nơi nhất quán không thể thương lượng.

### #549. Làm thế nào để mô hình hóa mối quan hệ many-to-many trong MongoDB và đánh đổi là gì?
**Mức độ:** `Senior`

Trong MongoDB, có ba cách tiếp cận cho many-to-many: embedding (lồng dữ liệu, tốt cho đọc, không tốt nếu dữ liệu trùng lặp thay đổi thường xuyên), referencing (lưu ID, yêu cầu lookup nhưng tránh trùng lặp), hoặc hybrid (embedding một phần của dữ liệu được đọc thường xuyên). Lựa chọn phụ thuộc vào tỷ lệ đọc/ghi, kích thước dữ liệu lồng nhau và tần suất cập nhật. Giới hạn 16 MB mỗi tài liệu hạn chế embedding.

### #550. Thuật toán duyệt đồ thị nào nên được sử dụng trong Neo4j để tìm đường đi ngắn nhất giữa hai node?
**Mức độ:** `Senior`

Neo4j cung cấp một số thuật toán đường đi ngắn nhất thông qua thư viện Graph Data Science. shortestPath() tìm đường đi ngắn nhất không có trọng số (BFS), allShortestPaths() trả về tất cả các đường đi có cùng độ dài tối thiểu. Đối với đồ thị có trọng số, Dijkstra tính toán đường đi chi phí tối thiểu. A* nhanh hơn Dijkstra khi có sẵn heuristic khoảng cách. Các thuật toán này là gốc và được tối ưu hóa cho hàng triệu node.
