# 31. MLOps và Triển khai

- **Công nghệ:** Data Science & ML (Data & AI)
- **Số lượng câu hỏi:** 24
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 24
- **Quay lại:** [Mục lục Data Science & ML](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#652** (`Senior`) — Vai trò chính của MLflow trong workflow MLOps là gì?
- **#653** (`Senior`) — Lệnh nào được dùng để log một tham số trong MLflow?
- **#654** (`Senior`) — Sự khác biệt giữa mlflow.log_metric và mlflow.log_param là gì?
- **#655** (`Senior`) — Lợi thế chính của việc dùng Docker để triển khai mô hình ML là gì?
- **#656** (`Senior`) — Tại sao dùng Dockerfile multi-stage cho ứng dụng ML?
- **#657** (`Senior`) — Làm thế nào để tạo API dự đoán với FastAPI cho mô hình ML?
- **#658** (`Senior`) — Lợi thế của Pydantic trong API ML với FastAPI là gì?
- **#659** (`Senior`) — Mục đích chính của ứng dụng Streamlit trong bối cảnh ML là gì?
- **#660** (`Senior`) — Feature Store là gì và nó giải quyết vấn đề gì?
- **#661** (`Senior`) — 'Train-serve skew' là gì và tại sao nó là vấn đề?
- **#662** (`Senior`) — Vai trò của orchestrator như Prefect hoặc Airflow trong pipeline ML là gì?
- **#663** (`Senior`) — DAG (Directed Acyclic Graph) là gì trong bối cảnh pipeline dữ liệu?
- **#664** (`Senior`) — Data drift là gì và làm sao để phát hiện?
- **#665** (`Senior`) — Sự khác biệt giữa data drift và concept drift là gì?
- **#666** (`Senior`) — Làm thế nào để đo lường tác động kinh doanh của mô hình ML trong production?
- **#667** (`Senior`) — A/B test trong bối cảnh triển khai mô hình ML là gì?
- **#668** (`Senior`) — Sự khác biệt giữa batch inference và real-time inference là gì?
- **#669** (`Senior`) — Dùng dịch vụ GCP nào để triển khai mô hình ML trong production?
- **#670** (`Senior`) — Tương đương AWS của Vertex AI cho MLOps là gì?
- **#671** (`Senior`) — Model Registry trong MLflow là gì và tại sao dùng nó?
- **#672** (`Senior`) — Làm thế nào để tối ưu độ trễ của API dự đoán ML?
- **#673** (`Senior`) — Blue-green deployment cho mô hình ML là gì?
- **#674** (`Senior`) — Chỉ số nào cần giám sát trong production cho mô hình ML?
- **#675** (`Senior`) — CI/CD áp dụng cho Machine Learning là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #652. Vai trò chính của MLflow trong workflow MLOps là gì?
**Mức độ:** `Senior`

MLflow là một nền tảng open-source quản lý toàn bộ vòng đời mô hình ML: theo dõi thí nghiệm (chỉ số, tham số, artifact), đóng gói mô hình, registry tập trung và triển khai. Điều này cho phép tái lập thí nghiệm và quản lý phiên bản mô hình theo cách chuẩn hóa.

### #653. Lệnh nào được dùng để log một tham số trong MLflow?
**Mức độ:** `Senior`

Hàm mlflow.log_param ghi lại một siêu tham số (learning rate, epochs, batch size) liên kết với một run. Các tham số này hiển thị trong MLflow UI và cho phép so sánh các cấu hình huấn luyện khác nhau.

### #654. Sự khác biệt giữa mlflow.log_metric và mlflow.log_param là gì?
**Mức độ:** `Senior`

log_param ghi lại các giá trị cố định được xác định trước khi huấn luyện (siêu tham số như learning_rate, epochs), trong khi log_metric ghi lại các giá trị thay đổi trong hoặc sau quá trình huấn luyện (accuracy, loss). Các chỉ số có thể được log nhiều lần với các step khác nhau để tạo đường cong.

### #655. Lợi thế chính của việc dùng Docker để triển khai mô hình ML là gì?
**Mức độ:** `Senior`

Docker đóng gói mô hình cùng với tất cả các phụ thuộc của nó (Python, thư viện, phiên bản chính xác) trong một container biệt lập và di động. Điều này đảm bảo mô hình chạy giống hệt nhau trong phát triển, thử nghiệm và production, loại bỏ vấn đề 'nó chạy được trên máy tôi'.

### #656. Tại sao dùng Dockerfile multi-stage cho ứng dụng ML?
**Mức độ:** `Senior`

Dockerfile multi-stage tách bước build (cài đặt phụ thuộc, biên dịch) khỏi image production cuối cùng. Image cuối cùng chỉ chứa những gì thật sự cần thiết để thực thi, giảm đáng kể kích thước (đôi khi vài GB) và bề mặt tấn công bảo mật.

### #657. Làm thế nào để tạo API dự đoán với FastAPI cho mô hình ML?
**Mức độ:** `Senior`

FastAPI tạo endpoint REST với xác thực tự động qua Pydantic. Định nghĩa mô hình Pydantic cho dữ liệu đầu vào, tải mô hình ML khi khởi động ứng dụng, và tạo endpoint POST nhận các feature và trả về dự đoán. FastAPI tự động tạo tài liệu OpenAPI.

### #658. Lợi thế của Pydantic trong API ML với FastAPI là gì?
**Mức độ:** `Senior`

Pydantic tự động xác thực dữ liệu đầu vào của API (kiểu, định dạng, ràng buộc) trước khi nó đến mô hình ML. Nếu dữ liệu không hợp lệ, FastAPI tự động trả về lỗi 422 với chi tiết. Điều này ngăn chặn các lỗi âm thầm và bảo vệ mô hình khỏi đầu vào sai định dạng.

### #659. Mục đích chính của ứng dụng Streamlit trong bối cảnh ML là gì?
**Mức độ:** `Senior`

Streamlit cho phép nhanh chóng tạo dashboard và ứng dụng tương tác để trực quan hóa kết quả mô hình ML, khám phá dữ liệu và cho phép người không phải nhà phát triển kiểm tra dự đoán qua giao diện web. Chỉ cần vài dòng Python để tạo widget tương tác và biểu đồ.

### #660. Feature Store là gì và nó giải quyết vấn đề gì?
**Mức độ:** `Senior`

Feature Store là một hệ thống tập trung lưu trữ, quản lý và phục vụ feature cho huấn luyện và inference ML. Nó giải quyết vấn đề trùng lặp pipeline feature, đảm bảo tính nhất quán giữa training và serving (train-serve skew), và cho phép chia sẻ feature giữa các nhóm. Ví dụ: Feast, Tecton, Hopsworks.

### #661. 'Train-serve skew' là gì và tại sao nó là vấn đề?
**Mức độ:** `Senior`

Train-serve skew xảy ra khi các feature dùng trong production khác với các feature dùng khi huấn luyện (tính toán khác, dữ liệu thiếu, preprocessing không nhất quán). Điều này làm giảm hiệu suất mô hình trong production vì nó nhận đầu vào khác với những gì nó được huấn luyện, gây ra các dự đoán sai.

### #662. Vai trò của orchestrator như Prefect hoặc Airflow trong pipeline ML là gì?
**Mức độ:** `Senior`

Orchestrator quản lý việc thực thi tự động và theo lịch các tác vụ của pipeline ML (trích xuất, biến đổi, huấn luyện, đánh giá). Nó định nghĩa các phụ thuộc giữa các tác vụ (DAG), xử lý retry khi thất bại, cho phép song song hóa và cung cấp log và cảnh báo. Prefect hiện đại hơn và Pythonic hơn Airflow.

### #663. DAG (Directed Acyclic Graph) là gì trong bối cảnh pipeline dữ liệu?
**Mức độ:** `Senior`

DAG biểu diễn các tác vụ pipeline và phụ thuộc của chúng dưới dạng đồ thị có hướng không có chu trình. Mỗi nút là một tác vụ, các cạnh chỉ ra các phụ thuộc. Orchestrator thực thi các tác vụ theo thứ tự được xác định bởi DAG, song song hóa các tác vụ độc lập. Phi chu trình nghĩa là một tác vụ không thể phụ thuộc vào chính nó trực tiếp hoặc gián tiếp.

### #664. Data drift là gì và làm sao để phát hiện?
**Mức độ:** `Senior`

Data drift xảy ra khi phân phối thống kê của dữ liệu đầu vào trong production thay đổi so với dữ liệu huấn luyện. Phát hiện bằng cách so sánh phân phối (kiểm định KS, PSI), giám sát thống kê feature (trung bình, độ lệch chuẩn) và sử dụng các công cụ như Evidently AI. Drift đáng kể thường đòi hỏi huấn luyện lại.

### #665. Sự khác biệt giữa data drift và concept drift là gì?
**Mức độ:** `Senior`

Data drift liên quan đến sự thay đổi trong phân phối feature đầu vào (X), trong khi concept drift liên quan đến sự thay đổi trong mối quan hệ giữa feature và target (P(Y|X)). Ví dụ, hành vi khách hàng thay đổi (concept drift) ngay cả khi đặc điểm nhân khẩu học của họ vẫn tương tự (không có data drift).

### #666. Làm thế nào để đo lường tác động kinh doanh của mô hình ML trong production?
**Mức độ:** `Senior`

Tác động kinh doanh được đo qua các KPI kinh doanh liên quan đến mục tiêu công ty: tỷ lệ chuyển đổi, tỷ lệ churn, doanh thu tăng thêm, chi phí mỗi dự đoán, thời gian tiết kiệm. A/B test so sánh mô hình với baseline, và ROI được tính bằng cách so sánh lợi nhuận kinh doanh với chi phí phát triển và bảo trì.

### #667. A/B test trong bối cảnh triển khai mô hình ML là gì?
**Mức độ:** `Senior`

A/B test so sánh hai phiên bản mô hình trong production bằng cách định tuyến ngẫu nhiên một phần lưu lượng đến mỗi phiên bản. Các chỉ số kinh doanh (chuyển đổi, tương tác) được đo trên mỗi nhóm trong khoảng thời gian có ý nghĩa thống kê. Điều này xác nhận rằng mô hình mới mang lại cải tiến thực sự trước khi triển khai đầy đủ.

### #668. Sự khác biệt giữa batch inference và real-time inference là gì?
**Mức độ:** `Senior`

Batch inference xử lý khối lượng dữ liệu lớn trong một lần thực thi theo lịch (ví dụ: dự đoán ban đêm cho gợi ý), tối ưu hóa thông lượng. Real-time inference phản hồi các yêu cầu cá nhân theo thời gian thực với độ trễ thấp (ví dụ: phát hiện gian lận). Lựa chọn phụ thuộc vào use case: độ trễ quan trọng vs khối lượng cần xử lý.

### #669. Dùng dịch vụ GCP nào để triển khai mô hình ML trong production?
**Mức độ:** `Senior`

Vertex AI là dịch vụ GCP dành riêng cho ML trong production. Nó triển khai mô hình trên các endpoint được quản lý với autoscaling, quản lý phiên bản, giám sát tích hợp và dự đoán batch hoặc online. Đối với trường hợp đơn giản, Cloud Functions hoặc Cloud Run có thể đủ để phục vụ một mô hình được container hóa.

### #670. Tương đương AWS của Vertex AI cho MLOps là gì?
**Mức độ:** `Senior`

Amazon SageMaker là nền tảng MLOps đầy đủ của AWS, có thể so sánh với Vertex AI. Nó cung cấp notebook được quản lý, training jobs, hyperparameter tuning, model registry, endpoint inference với autoscaling, pipeline và giám sát. SageMaker hỗ trợ các framework chính (TensorFlow, PyTorch, Scikit-learn) và cung cấp các container được cấu hình sẵn.

### #671. Model Registry trong MLflow là gì và tại sao dùng nó?
**Mức độ:** `Senior`

Model Registry của MLflow là một catalog tập trung để quản lý phiên bản và quản lý mô hình. Nó cho phép gán stage (Staging, Production, Archived), theo dõi lịch sử phiên bản, thêm mô tả và quản lý chuyển đổi giữa các môi trường. Điều này tạo điều kiện cho quản trị và rollback khi có vấn đề.

### #672. Làm thế nào để tối ưu độ trễ của API dự đoán ML?
**Mức độ:** `Senior`

Để giảm độ trễ: tải mô hình một lần khi khởi động (không phải mỗi request), dùng định dạng tối ưu (ONNX, TensorRT), batch các request tương tự, dùng cache cho dự đoán thường xuyên, tối ưu preprocessing và dùng GPU instance cho mô hình Deep Learning. Profiling giúp xác định bottleneck.

### #673. Blue-green deployment cho mô hình ML là gì?
**Mức độ:** `Senior`

Blue-green deployment duy trì hai môi trường giống hệt nhau: 'blue' (production hiện tại) và 'green' (phiên bản mới). Triển khai mô hình mới trên green, kiểm thử, sau đó chuyển traffic từ blue sang green ngay lập tức. Nếu có vấn đề, quay lại blue ngay. Điều này giảm thiểu thời gian downtime và rủi ro.

### #674. Chỉ số nào cần giám sát trong production cho mô hình ML?
**Mức độ:** `Senior`

Giám sát nhiều cấp độ: chỉ số kỹ thuật (độ trễ, throughput, lỗi), chỉ số ML (phân phối dự đoán, điểm tin cậy, data drift), chỉ số kinh doanh (chuyển đổi, doanh thu). Các cảnh báo nên được cấu hình để phát hiện bất thường. Các công cụ như Prometheus, Grafana và Evidently hỗ trợ việc giám sát này.

### #675. CI/CD áp dụng cho Machine Learning là gì?
**Mức độ:** `Senior`

CI/CD cho ML (đôi khi gọi là CT - Continuous Training) tự động hóa vòng đời: kiểm thử đơn vị cho code và dữ liệu, xác thực mô hình trên các chỉ số định sẵn, đóng gói tự động, triển khai dần và giám sát sau triển khai. Nó cũng bao gồm huấn luyện lại tự động được kích hoạt bởi data drift hoặc suy giảm hiệu suất.
