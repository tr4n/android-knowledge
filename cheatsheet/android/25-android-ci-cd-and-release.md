# 25. Android CI/CD and Release

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 15
- **Phân bố mức độ:** Junior: 0 | Mid-level: 0 | Senior: 15
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#534** (`Senior`) — CI/CD là gì?
- **#535** (`Senior`) — Làm thế nào để cấu hình GitHub Actions cho Android?
- **#536** (`Senior`) — Fastlane cho Android là gì?
- **#537** (`Senior`) — Làm thế nào để tự động hóa các bài kiểm thử trong pipeline CI?
- **#538** (`Senior`) — Làm thế nào để xuất bản một ứng dụng lên Google Play Store?
- **#539** (`Senior`) — Sự khác biệt giữa App Bundle và APK là gì?
- **#540** (`Senior`) — Các track phát hành khác nhau trên Play Store là gì?
- **#541** (`Senior`) — Làm thế nào để quản lý hiệu quả phiên bản của ứng dụng Android?
- **#542** (`Senior`) — Staged Rollout là gì và tại sao nên sử dụng nó?
- **#543** (`Senior`) — Làm thế nào để tự động ký APK/AAB trong pipeline CI?
- **#544** (`Senior`) — Làm thế nào để quản lý secret trong dự án Android?
- **#545** (`Senior`) — Làm thế nào để theo dõi và phân tích crash sau khi phát hành?
- **#546** (`Senior`) — Pre-launch Report trên Play Store là gì?
- **#547** (`Senior`) — Làm thế nào để xử lý rollback của một bản phát hành có vấn đề?
- **#548** (`Senior`) — Làm thế nào để tối ưu hóa các bản build Gradle trong CI?

---

## Câu hỏi & Câu trả lời nhanh

### #534. CI/CD là gì?
**Mức độ:** `Senior`

CI/CD là viết tắt của Continuous Integration / Continuous Delivery (hoặc Deployment). CI đề cập đến việc tích hợp mã liên tục, với việc thực thi kiểm thử tự động trên mỗi commit để đảm bảo tính ổn định. CD tập trung vào việc chuyển giao hoặc triển khai mã tự động đến các môi trường khác nhau (staging, production). Lợi ích chính bao gồm phát hiện lỗi nhanh chóng, phát hành thường xuyên hơn và chất lượng phần mềm nhất quán.

### #535. Làm thế nào để cấu hình GitHub Actions cho Android?
**Mức độ:** `Senior`

Tạo một file .github/workflows/android.yml định nghĩa: 1) trigger (on: push, pull_request), 2) runner (runs-on: ubuntu-latest), 3) cấu hình Java (actions/setup-java@v3), 4) cache Gradle để tăng tốc build, 5) thực thi ./gradlew build test, và 6) upload artifact. Sử dụng GitHub secrets cho khóa ký.

### #536. Fastlane cho Android là gì?
**Mức độ:** `Senior`

Fastlane là một công cụ tự động hóa giúp đơn giản hóa các tác vụ build, test, ký và triển khai cho ứng dụng Android. Nó tự động hóa việc tạo build, chụp screenshot, phân phối beta và xuất bản lên Play Store. Cấu hình được thực hiện trong file Fastfile với các lane (ví dụ: lane :beta, lane :release).

### #537. Làm thế nào để tự động hóa các bài kiểm thử trong pipeline CI?
**Mức độ:** `Senior`

Để tự động hóa kiểm thử trong CI: 1) Chạy unit test với ./gradlew test (nhanh, không cần emulator), 2) Chạy instrumented test với ./gradlew connectedAndroidTest (cần emulator), 3) Sử dụng GitHub Action reactivecircus/android-emulator-runner để tự động thiết lập emulator, 4) Tạo báo cáo kiểm thử và coverage (JaCoCo), 5) Làm fail pipeline nếu bất kỳ test nào thất bại để ngăn deploy.

### #538. Làm thế nào để xuất bản một ứng dụng lên Google Play Store?
**Mức độ:** `Senior`

Để xuất bản một ứng dụng: 1) Tạo tài khoản Google Play Console (phí một lần 25$), 2) Tạo một ứng dụng mới, 3) Điền thông tin Play Store (tiêu đề, mô tả, ảnh chụp màn hình, biểu tượng, v.v.), 4) Ký APK hoặc AAB, 5) Tải ứng dụng lên một track (Internal, Alpha, Beta hoặc Production), 6) Hoàn thành các biểu mẫu bắt buộc (Content Rating, chính sách bảo mật), 7) Gửi ứng dụng để xem xét trước khi xuất bản.

### #539. Sự khác biệt giữa App Bundle và APK là gì?
**Mức độ:** `Senior`

APK là một gói hoàn chỉnh có thể cài đặt trực tiếp trên thiết bị Android. App Bundle (.aab) là một định dạng phân phối cho Google Play, chứa tất cả mã và tài nguyên của ứng dụng. Sau đó Google tự động tạo các APK được tối ưu hóa cho từng thiết bị (mật độ màn hình, kiến trúc CPU, ngôn ngữ). Lợi ích của AAB: kích thước tải xuống giảm (lên đến ~35%), tối ưu hóa tốt hơn và bắt buộc cho các ứng dụng mới trên Play Store.

### #540. Các track phát hành khác nhau trên Play Store là gì?
**Mức độ:** `Senior`

Có 4 track phát hành chính trên Google Play: 1) Internal Testing – tối đa 100 tester, triển khai gần như tức thì để kiểm tra nhanh. 2) Alpha – phân phối cho một nhóm kín để kiểm thử sớm. 3) Beta – phân phối cho nhóm mở hoặc kín để kiểm thử rộng hơn và nhận phản hồi từ người dùng. 4) Production – làm cho ứng dụng có sẵn cho tất cả người dùng. Bạn cũng có thể thực hiện staged rollout trong production để phát hành dần dần (ví dụ: 10%, 50%, 100%).

### #541. Làm thế nào để quản lý hiệu quả phiên bản của ứng dụng Android?
**Mức độ:** `Senior`

Versioning dựa trên hai yếu tố: 1) versionCode: một số nguyên phải được tăng lên ở mỗi lần phát hành và được Play Store sử dụng để xác định bản cập nhật, 2) versionName: một chuỗi hiển thị cho người dùng (ví dụ: 1.2.3), thường theo Semantic Versioning (MAJOR.MINOR.PATCH). Khuyến nghị tự động hóa việc tăng số bằng các script Gradle hoặc các công cụ như Fastlane trong CI/CD.

### #542. Staged Rollout là gì và tại sao nên sử dụng nó?
**Mức độ:** `Senior`

Staged Rollout là một chiến lược triển khai dần dần phát hành phiên bản mới của ứng dụng cho một tỷ lệ người dùng tăng dần (ví dụ: 10% → 25% → 50% → 100%). Nó giúp phát hiện các vấn đề nghiêm trọng trước khi phát hành đầy đủ, giảm tác động tiềm tàng và cung cấp tùy chọn tạm dừng hoặc rollback nếu cần. Được cấu hình trực tiếp trong Play Console.

### #543. Làm thế nào để tự động ký APK/AAB trong pipeline CI?
**Mức độ:** `Senior`

Để tự động hóa việc ký ứng dụng trong pipeline CI, bạn nên: 1) Lưu trữ keystore và thông tin xác thực ký trong các secret an toàn (như GitHub Secrets hoặc biến môi trường đã mã hóa), 2) Giải mã keystore nếu nó được mã hóa base64 trong quá trình thực thi, 3) Cấu hình signingConfigs trong build.gradle sử dụng các biến môi trường này, 4) Kích hoạt build với ./gradlew assembleRelease hoặc ./gradlew bundleRelease. ⚠️ Không bao giờ commit keystore hoặc mật khẩu vào repository của bạn.

### #544. Làm thế nào để quản lý secret trong dự án Android?
**Mức độ:** `Senior`

Thực hành tốt nhất: 1) Sử dụng local.properties (bị Git bỏ qua) cho môi trường phát triển, 2) Truyền giá trị thông qua BuildConfig được lưu trữ trong gradle.properties, 3) Sử dụng Secrets Gradle Plugin để quản lý khóa một cách an toàn, 4) Trong các pipeline CI/CD, lưu trữ secret dưới dạng biến môi trường được mã hóa, 5) Đối với các khóa rất nhạy cảm, sử dụng backend proxy thay vì để lộ ở phía client. Không bao giờ hardcode secret trong mã nguồn hoặc commit chúng vào repository Git. Ngoài ra, hãy đảm bảo cấu hình file .gitignore đúng cách.

### #545. Làm thế nào để theo dõi và phân tích crash sau khi phát hành?
**Mức độ:** `Senior`

Để đảm bảo tính ổn định của ứng dụng sau khi phát hành, việc triển khai một hệ thống giám sát crash là rất cần thiết. Các giải pháp được sử dụng phổ biến nhất bao gồm: 1) Firebase Crashlytics (miễn phí, tích hợp dễ dàng, stack trace đã được desymbolize), 2) Play Console (báo cáo pre-launch và Android Vitals), và 3) Sentry hoặc Bugsnag làm các lựa chọn thay thế. Để phân tích chính xác, khuyến nghị tích hợp một SDK giám sát crash và upload các file mapping ProGuard/R8 để desymbolize. Cảnh báo tự động giúp nhanh chóng phát hiện các crash nghiêm trọng.

### #546. Pre-launch Report trên Play Store là gì?
**Mức độ:** `Senior`

Pre-launch Report là một dịch vụ tự động từ Google Play kiểm thử ứng dụng của bạn trên nhiều thiết bị thực trước khi phát hành production. Nó giúp xác định các vấn đề nghiêm trọng như crash, ANR, lỗ hổng bảo mật hoặc vấn đề về khả năng tiếp cận. Báo cáo cũng cung cấp screenshot, video và log chi tiết để dễ debug hơn. Có sẵn cho các track Internal, Alpha và Beta, dịch vụ này miễn phí và là bước thiết yếu để phát hiện vấn đề trước khi phát hành công khai.

### #547. Làm thế nào để xử lý rollback của một bản phát hành có vấn đề?
**Mức độ:** `Senior`

Trên Play Store không có rollback thực sự, nhưng có một số chiến lược có thể giúp giảm tác động của một bản phát hành có lỗi. Bạn có thể: 1) tạm dừng việc triển khai đang diễn ra (halt rollout), 2) giảm phần trăm rollout để hạn chế ảnh hưởng, 3) đẩy lại phiên bản trước cho người dùng mới (mặc dù điều này không thay thế hoàn toàn phiên bản đã được triển khai), 4) nhanh chóng xuất bản một hotfix dưới dạng phiên bản mới. Người dùng đã cài đặt phiên bản có vấn đề sẽ tiếp tục sử dụng nó cho đến khi có bản cập nhật. Vì vậy, giám sát chủ động vẫn rất cần thiết để phát hiện vấn đề nhanh chóng.

### #548. Làm thế nào để tối ưu hóa các bản build Gradle trong CI?
**Mức độ:** `Senior`

Để cải thiện đáng kể hiệu suất build trong pipeline CI, một số tối ưu hóa được khuyến nghị: 1) Bật Gradle daemon (org.gradle.daemon=true) để tránh tạo lại tiến trình mỗi lần, 2) Bật thực thi song song (org.gradle.parallel=true), 3) Sử dụng configuration cache (--configuration-cache) để giảm thời gian phân tích script, 4) Bật build cache (org.gradle.caching=true) và, nếu có thể, sử dụng cache từ xa được chia sẻ giữa các build, 5) Tối ưu hóa các tham số JVM (org.gradle.jvmargs=-Xmx4g), 6) Triển khai cache dependency (~/.gradle/caches), 7) Tận dụng biên dịch tăng dần. Các tối ưu hóa này thường có thể giảm thời gian build từ hơn 10 phút xuống chỉ còn 2 hoặc 3 phút.
