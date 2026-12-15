# 28. CI/CD React Native

- **Công nghệ:** React Native (Mobile)
- **Số lượng câu hỏi:** 20
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 20
- **Quay lại:** [Mục lục React Native](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#556** (`Senior`) — Fastlane là gì trong bối cảnh phát triển mobile React Native?
- **#557** (`Senior`) — Trong Fastlane, lane là gì?
- **#558** (`Senior`) — Action nào của Fastlane tự động quản lý chứng chỉ và provisioning profile của iOS?
- **#559** (`Senior`) — Làm thế nào để cấu hình GitHub Actions nhằm build một ứng dụng React Native iOS?
- **#560** (`Senior`) — CodePush là gì trong hệ sinh thái React Native?
- **#561** (`Senior`) — Hạn chế chính của các bản cập nhật OTA với CodePush hoặc EAS Update là gì?
- **#562** (`Senior`) — Bitrise là gì và nó khác với các giải pháp CI/CD khác như thế nào?
- **#563** (`Senior`) — Làm thế nào để lưu trữ secret (API key, chứng chỉ) một cách an toàn trong pipeline GitHub Actions?
- **#564** (`Senior`) — Sự khác biệt giữa EAS Build và EAS Update trong hệ sinh thái Expo là gì?
- **#565** (`Senior`) — Làm thế nào để tự động hóa việc tăng số phiên bản trong pipeline CI/CD React Native?
- **#566** (`Senior`) — Nên áp dụng chiến lược nào để quản lý các môi trường (dev, staging, prod) trong CI/CD React Native?
- **#567** (`Senior`) — Làm thế nào để tích hợp kiểm thử tự động vào pipeline CI/CD React Native?
- **#568** (`Senior`) — Khái niệm deployment tracks (kênh triển khai) trong bối cảnh cập nhật OTA là gì?
- **#569** (`Senior`) — Làm thế nào để cấu hình code signing iOS tự động trong môi trường CI headless?
- **#570** (`Senior`) — Action nào của Fastlane cho phép triển khai tự động lên TestFlight?
- **#571** (`Senior`) — Làm thế nào để tối ưu thời gian build trong pipeline CI React Native?
- **#572** (`Senior`) — Sự khác biệt giữa rollback và rollforward trong bối cảnh cập nhật OTA là gì?
- **#573** (`Senior`) — Làm thế nào để cấu hình triển khai tự động lên Google Play với Fastlane?
- **#574** (`Senior`) — Chiến lược phân nhánh git nào được khuyến nghị cho một dự án React Native có CI/CD?
- **#575** (`Senior`) — Làm thế nào để triển khai một hệ thống rollout tăng dần cho các bản cập nhật OTA?

---

## Câu hỏi & Câu trả lời nhanh

### #556. Fastlane là gì trong bối cảnh phát triển mobile React Native?
**Mức độ:** `Senior`

Fastlane là một công cụ tự động hóa mã nguồn mở cho phát triển iOS và Android. Nó tự động hóa các tác vụ lặp đi lặp lại như tạo build, ký mã (code signing), triển khai lên store và quản lý chứng chỉ. Trong một dự án React Native, Fastlane đơn giản hóa đáng kể quy trình release bằng cách cho phép định nghĩa các lane (workflow) có thể tái lập và scriptable.

### #557. Trong Fastlane, lane là gì?
**Mức độ:** `Senior`

Một lane trong Fastlane là một workflow hoặc một chuỗi các action được định nghĩa trong Fastfile. Mỗi lane gom nhiều action (như build, test, deploy) thực thi tuần tự. Ví dụ, một lane beta có thể biên dịch ứng dụng, ký nó, rồi triển khai lên TestFlight. Các lane cho phép đóng gói các quy trình phức tạp vào một lệnh đơn giản duy nhất.

### #558. Action nào của Fastlane tự động quản lý chứng chỉ và provisioning profile của iOS?
**Mức độ:** `Senior`

Match là action của Fastlane đồng bộ chứng chỉ và provisioning profile của iOS giữa các thành viên trong nhóm thông qua một repository git riêng tư. Nó giải quyết vấn đề code signing bằng cách tập trung tất cả các file cần thiết và chia sẻ chúng một cách an toàn. Match tự động tạo hoặc lấy các chứng chỉ/profile cần thiết, loại bỏ các xung đột ký mã phổ biến trong nhóm.

### #559. Làm thế nào để cấu hình GitHub Actions nhằm build một ứng dụng React Native iOS?
**Mức độ:** `Senior`

Để build một app React Native iOS với GitHub Actions, bạn phải sử dụng một runner macOS (runs-on: macos-latest) vì Xcode chỉ có trên macOS. Workflow điển hình bao gồm checkout mã, cài đặt Node.js, cài đặt các phụ thuộc npm, cài đặt các pod CocoaPods, rồi build bằng xcodebuild hoặc Fastlane. Các secret như chứng chỉ phải được lưu trữ an toàn trong GitHub secrets.

### #560. CodePush là gì trong hệ sinh thái React Native?
**Mức độ:** `Senior`

CodePush là một dịch vụ cloud của Microsoft (nay là một phần của App Center) cho phép triển khai các bản cập nhật JavaScript over-the-air (OTA) trực tiếp đến thiết bị người dùng mà không cần qua app store. Điều này cho phép sửa lỗi hoặc thêm các tính năng nhỏ ngay lập tức. CodePush không thể thay đổi mã native, chỉ có thể cập nhật bundle JavaScript và asset.

### #561. Hạn chế chính của các bản cập nhật OTA với CodePush hoặc EAS Update là gì?
**Mức độ:** `Senior`

Hạn chế chính của các bản cập nhật OTA là chúng chỉ có thể thay đổi bundle JavaScript và asset (hình ảnh, font). Bất kỳ thay đổi nào ở mã native (phụ thuộc native mới, sửa đổi file iOS/Android, thay đổi quyền) đều cần một phiên bản mới phát hành qua app store. Ràng buộc này đến từ các hướng dẫn của Apple và Google cấm thay đổi mã thực thi native thông qua các bản cập nhật ngầm.

### #562. Bitrise là gì và nó khác với các giải pháp CI/CD khác như thế nào?
**Mức độ:** `Senior`

Bitrise là một nền tảng CI/CD trên cloud chuyên cho phát triển mobile (iOS, Android, React Native, Flutter). Điểm đặc biệt của nó là cung cấp các máy ảo macOS đã cấu hình sẵn Xcode, các workflow trực quan với các step định nghĩa sẵn, và tích hợp native với các app store. Khác với các CI tổng quát như Jenkins, Bitrise được tối ưu cho các build mobile với các cache chuyên biệt và các tích hợp riêng.

### #563. Làm thế nào để lưu trữ secret (API key, chứng chỉ) một cách an toàn trong pipeline GitHub Actions?
**Mức độ:** `Senior`

GitHub Actions cung cấp một hệ thống secret tích hợp sẵn, có thể truy cập qua Settings > Secrets and variables > Actions. Các secret được mã hóa và được tiêm vào workflow dưới dạng biến môi trường. Trong file YAML, chúng được tham chiếu bằng cú pháp ${{ secrets.TEN_SECRET }}. Đối với các chứng chỉ iOS được mã hóa base64, người ta thường giải mã chúng trong một bước của workflow rồi nhập vào keychain của macOS.

### #564. Sự khác biệt giữa EAS Build và EAS Update trong hệ sinh thái Expo là gì?
**Mức độ:** `Senior`

EAS Build là một dịch vụ cloud biên dịch các ứng dụng React Native/Expo thành các binary native (.ipa/.apk/.aab) trên máy chủ của Expo, cần thiết cho các thay đổi mã native. EAS Update là một dịch vụ cập nhật OTA cho phép triển khai các thay đổi JavaScript ngay lập tức mà không cần biên dịch lại. EAS Build tạo một phiên bản app mới, còn EAS Update cập nhật bundle JS của một phiên bản hiện có.

### #565. Làm thế nào để tự động hóa việc tăng số phiên bản trong pipeline CI/CD React Native?
**Mức độ:** `Senior`

Việc tăng phiên bản tự động có thể được xử lý theo nhiều cách. Với Fastlane, action increment_build_number cập nhật build number của iOS và increment_version_code cho Android. Các công cụ như semantic-release hoặc standard-version có thể tự động xác định phiên bản dựa trên conventional commits. Cũng có thể dùng số build của CI (run_number của GitHub Actions) làm build number.

### #566. Nên áp dụng chiến lược nào để quản lý các môi trường (dev, staging, prod) trong CI/CD React Native?
**Mức độ:** `Senior`

Việc quản lý môi trường trong React Native thường được thực hiện bằng các file cấu hình theo từng môi trường (.env.development, .env.staging, .env.production) kết hợp với react-native-config. Trong CI, các biến hoặc secret riêng cho từng môi trường xác định file nào sẽ được dùng. EAS cũng cho phép định nghĩa các build profile khác nhau cho mỗi môi trường với các cấu hình riêng biệt.

### #567. Làm thế nào để tích hợp kiểm thử tự động vào pipeline CI/CD React Native?
**Mức độ:** `Senior`

Một pipeline CI/CD React Native hoàn chỉnh bao gồm nhiều cấp độ kiểm thử. Unit test với Jest chạy trước (nhanh, có tính chặn). Sau đó integration test với React Native Testing Library kiểm tra các component. Cuối cùng, kiểm thử E2E với Detox hoặc Maestro kiểm thử toàn bộ ứng dụng trên trình giả lập. Pipeline phải thất bại ngay lập tức nếu các test không vượt qua, trước khi build các artifact.

### #568. Khái niệm deployment tracks (kênh triển khai) trong bối cảnh cập nhật OTA là gì?
**Mức độ:** `Senior`

Deployment tracks là các kênh riêng biệt cho phép nhắm đến các nhóm người dùng khác nhau với các phiên bản cụ thể. Ví dụ, một kênh staging cho người kiểm thử nội bộ, production cho tất cả người dùng, và canary cho một tỷ lệ nhỏ người dùng. CodePush và EAS Update hỗ trợ khái niệm này, cho phép kiểm thử bản cập nhật trên một nhóm hạn chế trước khi triển khai toàn cục.

### #569. Làm thế nào để cấu hình code signing iOS tự động trong môi trường CI headless?
**Mức độ:** `Senior`

Trong môi trường CI headless (không có giao diện đồ họa), code signing iOS yêu cầu nhập các chứng chỉ vào một keychain tạm thời. Workflow điển hình tạo một keychain, giải mã chứng chỉ p12 từ secret (base64), nhập nó vào keychain, rồi cấu hình dự án Xcode để dùng keychain đó. Fastlane Match đơn giản hóa quy trình này bằng cách tự động quản lý việc nhập từ một repo git an toàn.

### #570. Action nào của Fastlane cho phép triển khai tự động lên TestFlight?
**Mức độ:** `Senior`

Action pilot của Fastlane (còn gọi là upload_to_testflight) cho phép tải tự động các build iOS lên TestFlight. Nó xử lý việc xác thực App Store Connect, tải lên file .ipa, và cũng có thể thông báo cho người kiểm thử. Để xác thực trong CI, nên dùng App Store Connect API Key (file .p8) thay vì thông tin đăng nhập người dùng để tránh các vấn đề về 2FA.

### #571. Làm thế nào để tối ưu thời gian build trong pipeline CI React Native?
**Mức độ:** `Senior`

Một số kỹ thuật giúp tối ưu thời gian build CI. Việc cache các phụ thuộc (node_modules, CocoaPods, Gradle) tránh phải tải lại mỗi lần build. Các build tăng dần (incremental) tái sử dụng các artifact trước đó. Việc song song hóa cho phép chạy đồng thời các build iOS và Android. Hermes với các bundle được biên dịch trước cũng tăng tốc quy trình. Cuối cùng, giới hạn các test E2E cho các PR quan trọng giúp giảm tổng thời gian.

### #572. Sự khác biệt giữa rollback và rollforward trong bối cảnh cập nhật OTA là gì?
**Mức độ:** `Senior`

Rollback là việc quay lại một phiên bản trước khi gặp sự cố, cho phép người dùng khôi phục ngay một phiên bản ổn định. Rollforward là việc triển khai một phiên bản sửa lỗi mới thay vì quay lại. CodePush và EAS Update hỗ trợ rollback về bất kỳ phiên bản trước nào. Rollback nhanh hơn vì phiên bản đã tồn tại, nhưng rollforward được ưu tiên nếu dữ liệu đã được di chuyển (migrate).

### #573. Làm thế nào để cấu hình triển khai tự động lên Google Play với Fastlane?
**Mức độ:** `Senior`

Action supply của Fastlane cho phép tải các build Android lên Google Play Console. Nó yêu cầu một file thông tin xác thực JSON của một tài khoản dịch vụ Google Cloud với các quyền phù hợp. Workflow điển hình tạo một file .aab (Android App Bundle), rồi dùng supply để tải nó lên một track (internal, alpha, beta, production). Việc cấu hình metadata (mô tả, ảnh chụp màn hình) cũng có thể được tự động hóa.

### #574. Chiến lược phân nhánh git nào được khuyến nghị cho một dự án React Native có CI/CD?
**Mức độ:** `Senior`

GitFlow hoặc một biến thể đơn giản hóa thường được khuyến nghị cho các dự án React Native. Nhánh main chứa mã production, develop tích lũy các tính năng, và các nhánh release cho phép ổn định trước khi phát hành. Các PR vào develop kích hoạt các test, merge vào release kích hoạt các build beta, và merge vào main kích hoạt triển khai lên store. Trunk-based development cũng phổ biến cùng với feature flag.

### #575. Làm thế nào để triển khai một hệ thống rollout tăng dần cho các bản cập nhật OTA?
**Mức độ:** `Senior`

Rollout tăng dần (staged rollout) cho phép triển khai một bản cập nhật OTA đến một tỷ lệ người dùng ngày càng tăng. CodePush và EAS Update hỗ trợ tính năng này. Workflow điển hình bắt đầu với 1-5% người dùng, giám sát các sự cố crash và chỉ số, rồi tăng dần (10%, 25%, 50%, 100%). Nếu phát hiện sự cố, có thể dừng rollout và kích hoạt rollback trước khi ảnh hưởng đến tất cả người dùng.
