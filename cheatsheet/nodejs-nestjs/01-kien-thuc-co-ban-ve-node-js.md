# 01. Kiến thức cơ bản về Node.js

- **Công nghệ:** Node.js / NestJS (Backend)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 20 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Node.js / NestJS](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#1** (`Junior`) — Event loop trong Node.js là gì?
- **#2** (`Junior`) — Đặc điểm chính của mô hình I/O của Node.js là gì?
- **#3** (`Junior`) — Sự khác biệt chính giữa require() và import là gì?
- **#4** (`Junior`) — Tệp package.json dùng để làm gì?
- **#5** (`Junior`) — Vai trò của thư mục node_modules là gì?
- **#6** (`Junior`) — Tại sao Node.js đặc biệt phù hợp với các ứng dụng nhiều thao tác I/O?
- **#7** (`Junior`) — Sự khác biệt giữa dependencies và devDependencies trong package.json là gì?
- **#8** (`Junior`) — Làm thế nào để export một hàm trong mô-đun CommonJS?
- **#9** (`Junior`) — Lệnh nào cài đặt tất cả các phụ thuộc của dự án?
- **#10** (`Junior`) — Tệp package-lock.json dùng để làm gì?
- **#11** (`Junior`) — Cú pháp để import một mô-đun bằng ES6 modules là gì?
- **#12** (`Junior`) — Lệnh nào thêm một phụ thuộc mới vào dự án?
- **#13** (`Junior`) — Lợi ích của semantic versioning (semver) trong các phụ thuộc là gì?
- **#14** (`Junior`) — Làm thế nào để tạo một script tùy chỉnh trong package.json?
- **#15** (`Junior`) — Sự khác biệt giữa npm install và npm ci là gì?
- **#16** (`Junior`) — Làm thế nào để bật ES6 modules trong một dự án Node.js?
- **#17** (`Junior`) — Chức năng của tệp .npmrc là gì?
- **#18** (`Junior`) — Làm thế nào để quản lý một monorepo với nhiều package Node.js?
- **#19** (`Junior`) — Vai trò của process.env.NODE_ENV là gì?
- **#20** (`Junior`) — Làm thế nào để giải quyết xung đột phiên bản giữa các phụ thuộc (peer dependencies)?

---

## Câu hỏi & Câu trả lời nhanh

### #1. Event loop trong Node.js là gì?
**Mức độ:** `Junior`

Event loop là cơ chế trung tâm trong Node.js cho phép thực thi bất đồng bộ. Nó giám sát call stack và callback queue, thực thi các callback khi call stack rỗng. Cơ chế này cho phép Node.js xử lý hàng nghìn kết nối đồng thời mà không cần tạo thêm thread, khiến mô hình này rất hiệu quả cho các thao tác I/O.

### #2. Đặc điểm chính của mô hình I/O của Node.js là gì?
**Mức độ:** `Junior`

Node.js sử dụng mô hình I/O bất đồng bộ và không chặn. Khi một thao tác I/O được khởi tạo (đọc file, yêu cầu mạng), Node.js không chờ nó hoàn tất mà tiếp tục thực thi các tác vụ khác. Khi thao tác hoàn tất, một callback được thêm vào queue. Mô hình này mang lại hiệu năng tuyệt vời cho các ứng dụng có nhiều thao tác I/O đồng thời.

### #3. Sự khác biệt chính giữa require() và import là gì?
**Mức độ:** `Junior`

require() là cú pháp CommonJS, được tải đồng bộ tại thời điểm chạy. import là cú pháp ES6 modules, được phân tích tĩnh trước khi thực thi. ES6 modules cho phép tree-shaking (loại bỏ mã không dùng) và mang lại khả năng tối ưu hóa tốt hơn. CommonJS vẫn được dùng rộng rãi vì khả năng tương thích, trong khi ES6 modules đang trở thành tiêu chuẩn hiện đại.

### #4. Tệp package.json dùng để làm gì?
**Mức độ:** `Junior`

Tệp package.json là manifest của một dự án Node.js. Nó chứa metadata của dự án (tên, phiên bản, mô tả), các phụ thuộc (dependencies và devDependencies), các script npm, điểm vào (main) và thông tin xuất bản. Đây là tệp trung tâm để quản lý dự án và cho phép tái tạo môi trường trên các máy khác nhau.

### #5. Vai trò của thư mục node_modules là gì?
**Mức độ:** `Junior`

Thư mục node_modules chứa tất cả các phụ thuộc đã cài đặt của dự án và các phụ thuộc bắc cầu của chúng. Mỗi package được cài qua npm hoặc yarn được lưu trong thư mục này. Nó có thể trở nên rất lớn vì bao gồm toàn bộ cây phụ thuộc. Thư mục này không bao giờ nên được đưa vào quản lý phiên bản (thêm vào .gitignore) vì có thể được tạo lại bằng npm install.

### #6. Tại sao Node.js đặc biệt phù hợp với các ứng dụng nhiều thao tác I/O?
**Mức độ:** `Junior`

Node.js vượt trội với các ứng dụng nhiều I/O nhờ kiến trúc không chặn và event loop. Trong khi một thao tác I/O đang chạy (cơ sở dữ liệu, API bên ngoài), Node.js có thể xử lý các request khác mà không phải chờ. Một thread duy nhất có thể xử lý hàng nghìn kết nối đồng thời. Tuy nhiên, với các tính toán nặng về CPU, Node.js kém hiệu năng hơn vì thread đơn của nó có thể bị chặn.

### #7. Sự khác biệt giữa dependencies và devDependencies trong package.json là gì?
**Mức độ:** `Junior`

dependencies chứa các package cần thiết để ứng dụng chạy ở môi trường production (express, prisma, v.v.). devDependencies chỉ chứa các công cụ phát triển (jest, typescript, eslint, v.v.). Khi cài đặt production bằng npm install --production, chỉ dependencies được cài, giúp giảm kích thước và cải thiện bảo mật.

### #8. Làm thế nào để export một hàm trong mô-đun CommonJS?
**Mức độ:** `Junior`

Trong CommonJS, có hai cách chính để export: module.exports để export một đối tượng hoàn chỉnh hoặc một giá trị duy nhất, và exports để thêm thuộc tính vào đối tượng được export. Để export một hàm duy nhất, dùng module.exports = myFunction. Để export nhiều hàm, dùng module.exports = { function1, function2 } hoặc exports.function1 = function1.

### #9. Lệnh nào cài đặt tất cả các phụ thuộc của dự án?
**Mức độ:** `Junior`

Lệnh npm install (hoặc npm i) đọc tệp package.json và cài đặt tất cả các phụ thuộc được liệt kê trong dependencies và devDependencies. Nó tạo hoặc cập nhật tệp package-lock.json để khóa các phiên bản chính xác. Để cài đặt có thể tái lập trong CI/CD, npm ci được ưu tiên vì nó xóa node_modules và cài đúng các phiên bản từ package-lock.json.

### #10. Tệp package-lock.json dùng để làm gì?
**Mức độ:** `Junior`

Tệp package-lock.json khóa các phiên bản chính xác của tất cả các phụ thuộc và phụ thuộc con đã cài đặt. Nó đảm bảo tất cả các nhà phát triển và môi trường (dev, staging, prod) sử dụng đúng cùng các phiên bản. Điều này ngăn lỗi do khác biệt phiên bản và đảm bảo khả năng tái lập. Khác với node_modules, tệp này nên được đưa vào quản lý phiên bản trong Git.

### #11. Cú pháp để import một mô-đun bằng ES6 modules là gì?
**Mức độ:** `Junior`

Cú pháp ES6 modules dùng import để nhập các mô-đun. Đối với default export: import myModule from './myModule'. Đối với named export: import { function1, function2 } from './utils'. Để nhập tất cả: import * as utils from './utils'. Cú pháp này cần phần mở rộng .mjs hoặc type: module trong package.json để hoạt động trong Node.js.

### #12. Lệnh nào thêm một phụ thuộc mới vào dự án?
**Mức độ:** `Junior`

Lệnh npm install package-name (hoặc npm i package-name) cài đặt một package và tự động thêm nó vào dependencies trong package.json. Để thêm vào devDependencies, dùng npm install package-name --save-dev (hoặc -D). Để cài đặt toàn cục truy cập được ở mọi nơi, dùng npm install -g package-name. Lệnh này cũng tự động cập nhật package-lock.json.

### #13. Lợi ích của semantic versioning (semver) trong các phụ thuộc là gì?
**Mức độ:** `Junior`

Semantic versioning tuân theo định dạng MAJOR.MINOR.PATCH (ví dụ: 2.5.3). PATCH cho các bản sửa lỗi tương thích ngược, MINOR cho các tính năng mới tương thích ngược, MAJOR cho các thay đổi phá vỡ tương thích. Các ký hiệu ^ và ~ trong package.json cho phép cập nhật tự động có kiểm soát: ^1.2.3 chấp nhận 1.x.x (trừ 2.0.0), ~1.2.3 chấp nhận 1.2.x. Điều này giúp việc bảo trì dễ dàng hơn trong khi vẫn hạn chế rủi ro.

### #14. Làm thế nào để tạo một script tùy chỉnh trong package.json?
**Mức độ:** `Junior`

Các script npm được định nghĩa trong phần scripts của package.json. Ví dụ: scripts: { dev: node index.js, test: jest }. Để thực thi: npm run dev hoặc npm test. Một số script có alias (start, test, install) dùng được mà không cần run. Các script có thể nối nhiều lệnh với && và truy cập các tệp nhị phân trong node_modules/.bin một cách tự động mà không cần đường dẫn đầy đủ.

### #15. Sự khác biệt giữa npm install và npm ci là gì?
**Mức độ:** `Junior`

npm install cập nhật package-lock.json nếu cần và cài đặt các phụ thuộc theo các phạm vi (range) trong package.json. npm ci (clean install) xóa node_modules, cài đúng các phiên bản từ package-lock.json mà không sửa đổi nó, và thất bại nếu package.json và package-lock.json không đồng bộ. npm ci nhanh hơn và mang tính xác định, lý tưởng cho CI/CD và môi trường production.

### #16. Làm thế nào để bật ES6 modules trong một dự án Node.js?
**Mức độ:** `Junior`

Để dùng ES6 modules (import/export) trong Node.js, có hai cách chính: thêm type: module vào package.json cho toàn bộ dự án, hoặc dùng phần mở rộng .mjs cho từng tệp riêng lẻ. Với type: module, mọi tệp .js được coi là ES modules. Để dùng CommonJS trong trường hợp này, đổi tên thành .cjs. Node.js 14+ hỗ trợ ES modules một cách ổn định.

### #17. Chức năng của tệp .npmrc là gì?
**Mức độ:** `Junior`

Tệp .npmrc cấu hình npm ở cấp dự án, người dùng hoặc toàn cục. Nó cho phép định nghĩa registry npm (hữu ích cho registry riêng tư), token xác thực, proxy, các tùy chọn cài đặt (save-exact, v.v.) và các thiết lập npm khác. Một .npmrc cấp dự án hữu ích để áp đặt một số cấu hình cho cả nhóm, như registry của công ty hoặc các thiết lập bảo mật.

### #18. Làm thế nào để quản lý một monorepo với nhiều package Node.js?
**Mức độ:** `Junior`

Để quản lý một monorepo (nhiều package trong một repository duy nhất), hãy dùng npm workspaces (npm 7+), yarn workspaces hoặc pnpm workspaces. Workspaces cho phép chia sẻ node_modules giữa các package, quản lý các phụ thuộc giữa các package và chạy lệnh trên tất cả các package. Cấu hình trong package.json: workspaces: [packages/*]. Điều này tối ưu hóa việc cài đặt và giúp phát triển các thư viện gồm nhiều package phụ thuộc lẫn nhau dễ dàng hơn.

### #19. Vai trò của process.env.NODE_ENV là gì?
**Mức độ:** `Junior`

process.env.NODE_ENV là một biến môi trường theo quy ước cho biết chế độ chạy (development, production, test). Nhiều package dùng nó để bật/tắt các tính năng: log chi tiết trong dev, tối ưu hóa trong prod, mock trong test. Đặt NODE_ENV=production sẽ kích hoạt các tối ưu hóa (nén, cache, v.v.) và tắt các cảnh báo phát triển. Được đặt qua các script npm hoặc tệp .env.

### #20. Làm thế nào để giải quyết xung đột phiên bản giữa các phụ thuộc (peer dependencies)?
**Mức độ:** `Junior`

Peer dependencies là các phụ thuộc mà package mong đợi nhưng không tự cung cấp (ví dụ: react cho một thư viện React). Khi xảy ra xung đột, có nhiều giải pháp: 1) Cập nhật các package lên phiên bản tương thích, 2) Dùng npm install --legacy-peer-deps để bỏ qua xung đột (tạm thời), 3) Dùng overrides (npm) hoặc resolutions (yarn) trong package.json để ép một phiên bản cụ thể, 4) Refactor để loại bỏ phụ thuộc gây xung đột.
