# 06. CI/CD và chất lượng mã

- **Công nghệ:** Data Engineering (Data & AI)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 20 | Senior: 0
- **Quay lại:** [Mục lục Data Engineering](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#111** (`Mid-level`) — Ruff trong hệ sinh thái Python là gì?
- **#112** (`Mid-level`) — Vai trò chính của tệp pyproject.toml với Poetry là gì?
- **#113** (`Mid-level`) — Lệnh Poetry nào cài đặt tất cả các phụ thuộc của một dự án hiện có?
- **#114** (`Mid-level`) — Pre-commit hook trong ngữ cảnh Git là gì?
- **#115** (`Mid-level`) — Cấu trúc cơ bản của một workflow GitHub Actions là gì?
- **#116** (`Mid-level`) — Sự khác biệt giữa CI và CD trong pipeline DevOps là gì?
- **#117** (`Mid-level`) — Làm thế nào để cấu hình Ruff trong tệp pyproject.toml?
- **#118** (`Mid-level`) — Lợi thế chính của Pylint so với Ruff là gì?
- **#119** (`Mid-level`) — Làm thế nào để chạy kiểm thử pytest trong workflow GitHub Actions?
- **#120** (`Mid-level`) — Code coverage là gì và tại sao nó quan trọng?
- **#121** (`Mid-level`) — Làm thế nào để tạo báo cáo coverage với pytest?
- **#122** (`Mid-level`) — Trigger GitHub Actions nào chạy workflow trên pull request đến nhánh main?
- **#123** (`Mid-level`) — Làm thế nào để cài đặt và cấu hình pre-commit trong dự án Python?
- **#124** (`Mid-level`) — Làm thế nào để sử dụng secrets trong workflow GitHub Actions?
- **#125** (`Mid-level`) — Lệnh Ruff nào tự động sửa lỗi linting?
- **#126** (`Mid-level`) — Lợi thế của việc sử dụng poetry.lock trong một dự án là gì?
- **#127** (`Mid-level`) — Làm thế nào để định nghĩa các phụ thuộc development với Poetry?
- **#128** (`Mid-level`) — Vai trò của cache trong workflow GitHub Actions là gì?
- **#129** (`Mid-level`) — Làm thế nào để chạy các jobs song song trong GitHub Actions?
- **#130** (`Mid-level`) — Phương pháp tốt nhất để tổ chức các stage của pipeline CI/CD là gì?

---

## Câu hỏi & Câu trả lời nhanh

### #111. Ruff trong hệ sinh thái Python là gì?
**Mức độ:** `Mid-level`

Ruff là một linter và formatter Python cực kỳ nhanh được viết bằng Rust. Nó thay thế các công cụ như Flake8, isort và Black với hiệu suất nhanh hơn 10 đến 100 lần. Ruff hỗ trợ hơn 700 quy tắc linting và dễ dàng tích hợp vào pipeline CI/CD và pre-commit hooks.

### #112. Vai trò chính của tệp pyproject.toml với Poetry là gì?
**Mức độ:** `Mid-level`

Tệp pyproject.toml là tệp cấu hình trung tâm cho dự án Python với Poetry. Nó định nghĩa metadata dự án (tên, phiên bản, mô tả), các phụ thuộc production và development, scripts và cấu hình công cụ như Ruff hoặc pytest. Tệp chuẩn hóa này thay thế setup.py, requirements.txt và setup.cfg.

### #113. Lệnh Poetry nào cài đặt tất cả các phụ thuộc của một dự án hiện có?
**Mức độ:** `Mid-level`

Lệnh poetry install đọc các tệp pyproject.toml và poetry.lock để cài đặt tất cả các phụ thuộc của dự án trong một virtual environment cô lập. Nếu poetry.lock tồn tại, các phiên bản chính xác được sử dụng để đảm bảo khả năng tái tạo. Nếu không, Poetry sẽ giải quyết các phụ thuộc và tạo tệp lock.

### #114. Pre-commit hook trong ngữ cảnh Git là gì?
**Mức độ:** `Mid-level`

Pre-commit hook là một script chạy tự động trước mỗi commit Git. Nó xác thực mã (linting, formatting, kiểm thử) trước khi được ghi vào lịch sử. Nếu hook thất bại, commit sẽ bị hủy. Công cụ pre-commit đơn giản hóa việc quản lý các hook này thông qua tệp .pre-commit-config.yaml.

### #115. Cấu trúc cơ bản của một workflow GitHub Actions là gì?
**Mức độ:** `Mid-level`

Một workflow GitHub Actions được định nghĩa trong tệp YAML nằm trong .github/workflows/. Cấu trúc của nó bao gồm: một name (tùy chọn), trigger on (push, pull_request, schedule), jobs chứa các steps. Mỗi job chạy trên một runner (ubuntu-latest, windows-latest) và các steps sử dụng các actions có thể tái sử dụng hoặc lệnh shell.

### #116. Sự khác biệt giữa CI và CD trong pipeline DevOps là gì?
**Mức độ:** `Mid-level`

CI (Continuous Integration) tự động hóa việc tích hợp mã: build, kiểm thử, linting trên mỗi commit hoặc pull request. CD có thể có nghĩa là Continuous Delivery (triển khai tự động đến staging, thủ công đến production) hoặc Continuous Deployment (triển khai hoàn toàn tự động đến production). CI xác thực mã, CD phân phối hoặc triển khai nó.

### #117. Làm thế nào để cấu hình Ruff trong tệp pyproject.toml?
**Mức độ:** `Mid-level`

Ruff được cấu hình trong phần [tool.ruff] của pyproject.toml. Các tùy chọn phổ biến bao gồm: line-length cho độ dài dòng tối đa, select để kích hoạt các quy tắc cụ thể (E, F, I cho isort), ignore để vô hiệu hóa một số quy tắc và exclude để bỏ qua các thư mục như .venv hoặc __pycache__.

### #118. Lợi thế chính của Pylint so với Ruff là gì?
**Mức độ:** `Mid-level`

Pylint cung cấp phân tích mã Python sâu hơn thông qua hệ thống plugin có thể mở rộng và kiểm tra ngữ nghĩa nâng cao (phát hiện mã trùng lặp, độ phức tạp cyclomatic, thiếu tài liệu). Mặc dù chậm hơn Ruff, Pylint xuất sắc trong kiểm tra chất lượng mã vượt ra ngoài linting cú pháp đơn giản.

### #119. Làm thế nào để chạy kiểm thử pytest trong workflow GitHub Actions?
**Mức độ:** `Mid-level`

Trong workflow GitHub Actions, pytest thường chạy sau khi cài đặt phụ thuộc. Các steps điển hình là: checkout mã với actions/checkout, thiết lập Python với actions/setup-python, cài đặt phụ thuộc với pip hoặc poetry install, sau đó chạy pytest với các tùy chọn như --cov cho coverage.

### #120. Code coverage là gì và tại sao nó quan trọng?
**Mức độ:** `Mid-level`

Code coverage đo lường tỷ lệ mã nguồn được thực thi trong quá trình kiểm thử. Nó cho biết những dòng, nhánh hoặc hàm nào được kiểm thử. Coverage cao (thường 80%+) cho thấy phạm vi kiểm thử tốt nhưng không đảm bảo chất lượng kiểm thử. Nó giúp xác định mã chưa được kiểm thử và các khu vực rủi ro.

### #121. Làm thế nào để tạo báo cáo coverage với pytest?
**Mức độ:** `Mid-level`

Plugin pytest-cov tạo các báo cáo coverage. Lệnh pytest --cov=src --cov-report=html tạo một báo cáo HTML chi tiết. Các tùy chọn bao gồm --cov-report=xml cho các công cụ CI, --cov-report=term cho hiển thị terminal và --cov-fail-under=80 để thất bại nếu coverage dưới 80%.

### #122. Trigger GitHub Actions nào chạy workflow trên pull request đến nhánh main?
**Mức độ:** `Mid-level`

Trigger on: pull_request với branches: [main] chạy workflow cho mỗi pull request nhắm vào nhánh main. Tinh chỉnh với types: [opened, synchronize, reopened] để kiểm soát các sự kiện cụ thể. Mẫu này rất cần thiết để xác thực mã trước khi merge thông qua các kiểm tra bắt buộc.

### #123. Làm thế nào để cài đặt và cấu hình pre-commit trong dự án Python?
**Mức độ:** `Mid-level`

Cài đặt pre-commit với pip install pre-commit hoặc poetry add --dev pre-commit. Tạo tệp .pre-commit-config.yaml định nghĩa các hooks (repos, rev, hooks với id). Chạy pre-commit install để kích hoạt Git hooks. Các hooks sẽ chạy tự động trên mỗi commit.

### #124. Làm thế nào để sử dụng secrets trong workflow GitHub Actions?
**Mức độ:** `Mid-level`

Secrets GitHub được định nghĩa trong Settings > Secrets and variables > Actions. Trong workflow, chúng được truy cập thông qua cú pháp ${{ secrets.TEN_SECRET }}. Secrets không bao giờ hiển thị trong nhật ký và được tự động che. Sử dụng cho API tokens, credentials triển khai hoặc khóa dịch vụ.

### #125. Lệnh Ruff nào tự động sửa lỗi linting?
**Mức độ:** `Mid-level`

Lệnh ruff check --fix tự động sửa các lỗi linting có sẵn cách sửa tự động (imports không sử dụng, sắp xếp imports, khoảng trắng thừa). Để định dạng, ruff format thay thế Black. Với --unsafe-fixes, Ruff cũng áp dụng các sửa chữa có khả năng nguy hiểm.

### #126. Lợi thế của việc sử dụng poetry.lock trong một dự án là gì?
**Mức độ:** `Mid-level`

Tệp poetry.lock khóa các phiên bản chính xác của tất cả phụ thuộc và phụ thuộc con của chúng. Điều này đảm bảo khả năng tái tạo build: tất cả nhà phát triển và pipeline CI/CD đều cài đặt cùng phiên bản chính xác. Không có tệp lock, các build có thể khác nhau tùy thuộc vào thời điểm cài đặt.

### #127. Làm thế nào để định nghĩa các phụ thuộc development với Poetry?
**Mức độ:** `Mid-level`

Các phụ thuộc development (pytest, ruff, pre-commit) được thêm với poetry add --group dev ten_package. Chúng xuất hiện trong [tool.poetry.group.dev.dependencies] của pyproject.toml. Trong production, chỉ cài đặt các deps chính với poetry install --only main hoặc --without dev.

### #128. Vai trò của cache trong workflow GitHub Actions là gì?
**Mức độ:** `Mid-level`

Action actions/cache lưu cache các phụ thuộc (node_modules, .venv, pip cache) giữa các lần chạy workflow. Điều này giảm đáng kể thời gian build bằng cách tránh tải lại các packages giống nhau. Khóa cache thường bao gồm hash của các tệp lock (poetry.lock, package-lock.json).

### #129. Làm thế nào để chạy các jobs song song trong GitHub Actions?
**Mức độ:** `Mid-level`

Theo mặc định, các jobs GitHub Actions chạy song song. Để tạo các phụ thuộc tuần tự, sử dụng needs: [job_id]. Chiến lược matrix chạy cùng một job với các cấu hình khác nhau (phiên bản Python, OS) song song. Điều này tăng tốc pipeline bằng cách sử dụng nhiều runners đồng thời.

### #130. Phương pháp tốt nhất để tổ chức các stage của pipeline CI/CD là gì?
**Mức độ:** `Mid-level`

Một pipeline CI/CD được cấu trúc tốt thường tuân theo: 1) Lint/Format (Ruff, Black) - nhanh, thất bại sớm, 2) Kiểm thử đơn vị (pytest) - xác thực logic, 3) Kiểm thử tích hợp - xác thực hệ thống, 4) Build (image Docker), 5) Triển khai staging, 6) Kiểm thử e2e, 7) Triển khai production. Các bước nhanh đi trước để có phản hồi nhanh.
