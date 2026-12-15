# 15. Android MVVM Architecture

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 18
- **Phân bố mức độ:** Junior: 0 | Mid-level: 18 | Senior: 0
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#362** (`Mid-level`) — ViewModel trong Android là gì?
- **#363** (`Mid-level`) — Làm thế nào để tạo một instance ViewModel trong Activity?
- **#364** (`Mid-level`) — Tại sao không bao giờ nên truyền Context của Activity hoặc View vào ViewModel?
- **#365** (`Mid-level`) — LiveData là gì?
- **#366** (`Mid-level`) — Sự khác biệt giữa LiveData và MutableLiveData là gì?
- **#367** (`Mid-level`) — Làm thế nào để quan sát LiveData trong Activity?
- **#368** (`Mid-level`) — Sự khác biệt giữa setValue() và postValue() trên MutableLiveData là gì?
- **#369** (`Mid-level`) — MediatorLiveData là gì?
- **#370** (`Mid-level`) — Transformations.map() được dùng để làm gì với LiveData?
- **#371** (`Mid-level`) — Mẫu MVVM là gì?
- **#372** (`Mid-level`) — Nguyên tắc Separation of Concerns trong MVVM là gì?
- **#373** (`Mid-level`) — Single Source of Truth trong MVVM là gì?
- **#374** (`Mid-level`) — Unidirectional Data Flow trong MVVM là gì?
- **#375** (`Mid-level`) — StateFlow là gì?
- **#376** (`Mid-level`) — Sự khác biệt chính giữa StateFlow và LiveData là gì?
- **#377** (`Mid-level`) — ViewModelFactory là gì và khi nào nên sử dụng?
- **#378** (`Mid-level`) — Lợi thế chính mà ViewModel cung cấp cho các thay đổi cấu hình là gì?
- **#379** (`Mid-level`) — Điều gì xảy ra khi phương thức onCleared() được gọi trong ViewModel?

---

## Câu hỏi & Câu trả lời nhanh

### #362. ViewModel trong Android là gì?
**Mức độ:** `Mid-level`

ViewModel là một thành phần Jetpack lưu trữ và quản lý dữ liệu liên quan đến UI theo cách lifecycle-aware. Nó tồn tại qua các thay đổi cấu hình (xoay màn hình) và cho phép tách biệt logic nghiệp vụ khỏi UI.

### #363. Làm thế nào để tạo một instance ViewModel trong Activity?
**Mức độ:** `Mid-level`

Sử dụng ViewModelProvider để tạo hoặc lấy một instance ViewModel. ViewModelProvider(this).get(MyViewModel.class) đảm bảo bạn nhận được cùng một instance ngay cả sau khi xoay màn hình.

### #364. Tại sao không bao giờ nên truyền Context của Activity hoặc View vào ViewModel?
**Mức độ:** `Mid-level`

ViewModel tồn tại qua các thay đổi cấu hình và sống lâu hơn Activity. Giữ tham chiếu Activity Context sẽ gây rò rỉ bộ nhớ. Sử dụng AndroidViewModel với Application Context nếu cần.

### #365. LiveData là gì?
**Mức độ:** `Mid-level`

LiveData là một data holder có thể quan sát được và lifecycle-aware. Nó tự động thông báo cho các observer khi dữ liệu thay đổi, chỉ khi chúng đang hoạt động (STARTED hoặc RESUMED), từ đó tránh crash và rò rỉ bộ nhớ.

### #366. Sự khác biệt giữa LiveData và MutableLiveData là gì?
**Mức độ:** `Mid-level`

LiveData chỉ đọc (chỉ cung cấp observe()), trong khi MutableLiveData cho phép sửa đổi dữ liệu qua setValue() và postValue(). Chúng ta cung cấp LiveData cho View và sử dụng MutableLiveData trong ViewModel.

### #367. Làm thế nào để quan sát LiveData trong Activity?
**Mức độ:** `Mid-level`

Sử dụng phương thức observe() bằng cách truyền LifecycleOwner (this trong Activity) và Observer lambda. LiveData sẽ tự động thông báo cho observer khi dữ liệu thay đổi.

### #368. Sự khác biệt giữa setValue() và postValue() trên MutableLiveData là gì?
**Mức độ:** `Mid-level`

setValue() phải được gọi từ luồng chính (UI thread), trong khi postValue() có thể được gọi từ bất kỳ luồng nào. postValue() gửi giá trị đến luồng chính một cách bất đồng bộ.

### #369. MediatorLiveData là gì?
**Mức độ:** `Mid-level`

MediatorLiveData là một LiveData có thể quan sát các nguồn LiveData khác và phản ứng với các thay đổi của chúng. Nó cho phép kết hợp nhiều LiveData thành một hoặc chuyển đổi dữ liệu từ nhiều nguồn.

### #370. Transformations.map() được dùng để làm gì với LiveData?
**Mức độ:** `Mid-level`

Transformations.map() biến đổi các giá trị được phát ra bởi LiveData nguồn bằng cách áp dụng một hàm. Phép biến đổi là lazy và chỉ thực thi khi LiveData kết quả được quan sát.

### #371. Mẫu MVVM là gì?
**Mức độ:** `Mid-level`

MVVM (Model-View-ViewModel) tách ứng dụng thành ba lớp: Model (dữ liệu), View (UI), ViewModel (logic trình bày). ViewModel cung cấp dữ liệu có thể quan sát cho View, View tự động phản ứng với các thay đổi.

### #372. Nguyên tắc Separation of Concerns trong MVVM là gì?
**Mức độ:** `Mid-level`

Separation of Concerns tách biệt trách nhiệm: View chỉ xử lý hiển thị, ViewModel xử lý logic nghiệp vụ và dữ liệu, Model xử lý lưu trữ. Mỗi lớp có một trách nhiệm duy nhất và rõ ràng.

### #373. Single Source of Truth trong MVVM là gì?
**Mức độ:** `Mid-level`

Single Source of Truth có nghĩa là có một nguồn chính thức cho mỗi dữ liệu. Trong MVVM, ViewModel là nguồn sự thật cho dữ liệu UI, tránh sự không nhất quán và đồng bộ hóa phức tạp.

### #374. Unidirectional Data Flow trong MVVM là gì?
**Mức độ:** `Mid-level`

Unidirectional Data Flow có nghĩa là dữ liệu chảy theo một chiều: sự kiện đi từ View đến ViewModel, và dữ liệu đi từ ViewModel đến View. Điều này làm cho luồng dữ liệu có thể dự đoán và dễ debug.

### #375. StateFlow là gì?
**Mức độ:** `Mid-level`

StateFlow là một Flow đại diện cho một trạng thái với giá trị hiện tại. Đây là giải pháp thay thế hiện đại cho LiveData, dựa trên coroutines Kotlin, luôn phát ra giá trị mới nhất cho các collector mới.

### #376. Sự khác biệt chính giữa StateFlow và LiveData là gì?
**Mức độ:** `Mid-level`

StateFlow yêu cầu giá trị ban đầu, hoạt động với coroutines, có thể sử dụng ngoài Android. LiveData tự động lifecycle-aware, đơn giản hơn cho Android, nhưng bị giới hạn ở Android. StateFlow cung cấp nhiều linh hoạt và toán tử hơn.

### #377. ViewModelFactory là gì và khi nào nên sử dụng?
**Mức độ:** `Mid-level`

ViewModelFactory cho phép tạo ViewModel với các tham số trong constructor (Repository, UseCases, v.v.). Không có Factory, ViewModel phải có constructor rỗng. Triển khai ViewModelProvider.Factory.

### #378. Lợi thế chính mà ViewModel cung cấp cho các thay đổi cấu hình là gì?
**Mức độ:** `Mid-level`

ViewModel tồn tại qua các thay đổi cấu hình (xoay màn hình, thay đổi ngôn ngữ). Dữ liệu không bị mất và không cần tải lại, cải thiện trải nghiệm người dùng và hiệu suất.

### #379. Điều gì xảy ra khi phương thức onCleared() được gọi trong ViewModel?
**Mức độ:** `Mid-level`

Phương thức onCleared() được gọi ngay trước khi ViewModel bị hủy. Đây là thời điểm lý tưởng để giải phóng tài nguyên: hủy coroutines, đóng kết nối, hủy đăng ký observer, v.v.
