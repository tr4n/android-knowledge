# 03. Vòng đời Android

- **Công nghệ:** Android (Mobile)
- **Số lượng câu hỏi:** 30
- **Phân bố mức độ:** Junior: 30 | Mid-level: 0 | Senior: 0
- **Quay lại:** [Mục lục Android](./README.md) · [Mục lục tổng](../README.md)

---

## Danh sách câu hỏi

- **#55** (`Junior`) — Thứ tự vòng đời chính xác của một Activity khi khởi động là gì?
- **#56** (`Junior`) — Phương thức vòng đời đầu tiên nào được gọi khi Activity chuyển sang background?
- **#57** (`Junior`) — Bạn nên khởi tạo View (findViewById, ViewBinding) trong phương thức nào?
- **#58** (`Junior`) — Sự khác biệt giữa onPause() và onStop() là gì?
- **#59** (`Junior`) — Mặc định, điều gì xảy ra khi xoay màn hình?
- **#60** (`Junior`) — Phương thức nào cho phép lưu trạng thái tạm thời của Activity?
- **#61** (`Junior`) — Bạn lấy lại trạng thái được lưu bởi onSaveInstanceState() ở đâu?
- **#62** (`Junior`) — Làm cách nào để ngăn tạo lại Activity khi xoay?
- **#63** (`Junior`) — onConfigurationChanged() là gì?
- **#64** (`Junior`) — Thứ tự vòng đời của một Fragment là gì?
- **#65** (`Junior`) — Bạn nên khởi tạo View của Fragment trong phương thức nào?
- **#66** (`Junior`) — Sự khác biệt giữa onDestroyView() và onDestroy() trong Fragment là gì?
- **#67** (`Junior`) — Process death trong Android là gì?
- **#68** (`Junior`) — Tại sao nên lưu dữ liệu quan trọng trong onPause() thay vì onStop()?
- **#69** (`Junior`) — LifecycleOwner là gì?
- **#70** (`Junior`) — LifecycleObserver là gì?
- **#71** (`Junior`) — Khi nào dùng onStart() so với onResume()?
- **#72** (`Junior`) — Bundle trong onSaveInstanceState() chứa gì?
- **#73** (`Junior`) — Phương thức nào được gọi khi người dùng quay lại Activity (nút back)?
- **#74** (`Junior`) — Tại sao bạn không nên thực hiện các thao tác dài trong onCreate()?
- **#75** (`Junior`) — Đảm bảo của onPause() là gì?
- **#76** (`Junior`) — Làm cách nào để kiểm tra việc tạo lại Activity (xoay, process death)?
- **#77** (`Junior`) — Trạng thái 'Stopped' của Activity có nghĩa là gì?
- **#78** (`Junior`) — Tại sao Fragment có nhiều phương thức vòng đời hơn Activity?
- **#79** (`Junior`) — Khi nào dùng onRestoreInstanceState() thay vì onCreate()?
- **#80** (`Junior`) — Điều gì xảy ra nếu bạn không override onSaveInstanceState()?
- **#81** (`Junior`) — Giới hạn kích thước Bundle trong onSaveInstanceState() là gì?
- **#82** (`Junior`) — lifecycle.addObserver() là gì?
- **#83** (`Junior`) — Tại sao onDestroy() không phải lúc nào cũng được gọi?
- **#84** (`Junior`) — Làm cách nào để quản lý vòng đời của dịch vụ vị trí?

---

## Câu hỏi & Câu trả lời nhanh

### #55. Thứ tự vòng đời chính xác của một Activity khi khởi động là gì?
**Mức độ:** `Junior`

Vòng đời của Activity bắt đầu với onCreate() (khởi tạo và tạo view), tiếp theo là onStart() (Activity trở nên hiển thị nhưng chưa tương tác được), rồi onResume() (Activity ở foreground và có thể tương tác). Trình tự này luôn giống nhau cho mỗi lần khởi động Activity.

### #56. Phương thức vòng đời đầu tiên nào được gọi khi Activity chuyển sang background?
**Mức độ:** `Junior`

onPause() là phương thức đầu tiên được gọi khi Activity bắt đầu mất focus. Tiếp theo là onStop() khi Activity không còn hiển thị nữa. Dữ liệu quan trọng nên được lưu trong onPause() vì hệ thống có thể giết tiến trình sau phương thức này mà không gọi onStop().

### #57. Bạn nên khởi tạo View (findViewById, ViewBinding) trong phương thức nào?
**Mức độ:** `Junior`

onCreate() là phương thức thích hợp để khởi tạo View vì đây là nơi setContentView() được gọi và phân cấp View được tạo. View chưa khả dụng trước onCreate(). Bạn cũng có thể sử dụng onViewCreated() trong Fragment.

### #58. Sự khác biệt giữa onPause() và onStop() là gì?
**Mức độ:** `Junior`

onPause() được gọi khi Activity mất focus nhưng vẫn có thể hiển thị một phần (ví dụ: dialog trong suốt). onStop() được gọi khi Activity hoàn toàn không hiển thị nữa. Giữa onPause() và onStop(), Activity hiển thị nhưng không thể tương tác. Sau onStop(), Activity không hiển thị.

### #59. Mặc định, điều gì xảy ra khi xoay màn hình?
**Mức độ:** `Junior`

Mặc định, khi xoay màn hình, Activity bị hủy (onPause → onStop → onDestroy) rồi được tạo lại (onCreate → onStart → onResume). Dữ liệu chưa lưu sẽ bị mất trừ khi onSaveInstanceState() được sử dụng. Điều này có thể được ngăn chặn với android:configChanges trong Manifest.

### #60. Phương thức nào cho phép lưu trạng thái tạm thời của Activity?
**Mức độ:** `Junior`

onSaveInstanceState(Bundle) được gọi trước khi một Activity bị hủy tạm thời (xoay, hết bộ nhớ). Trạng thái được lưu trong Bundle được khôi phục trong onCreate(Bundle) hoặc onRestoreInstanceState(Bundle). Điều này rất quan trọng để không mất trạng thái UI tạm thời (văn bản trong EditText, vị trí cuộn, v.v.).

### #61. Bạn lấy lại trạng thái được lưu bởi onSaveInstanceState() ở đâu?
**Mức độ:** `Junior`

Trạng thái được lưu có thể được lấy lại trong onCreate(Bundle savedInstanceState) nơi Bundle không phải null nếu Activity được tạo lại, hoặc trong onRestoreInstanceState(Bundle) được gọi sau onStart(). Hầu hết các nhà phát triển thích onCreate() vì đó là nơi View được khởi tạo.

### #62. Làm cách nào để ngăn tạo lại Activity khi xoay?
**Mức độ:** `Junior`

Thêm android:configChanges='orientation|screenSize' vào Manifest cho Activity này. Khi các thay đổi này xảy ra, onConfigurationChanged() được gọi thay vì hủy/tạo lại Activity. Cảnh báo: bạn phải xử lý thay đổi layout thủ công nếu cần.

### #63. onConfigurationChanged() là gì?
**Mức độ:** `Junior`

onConfigurationChanged(newConfig) được gọi khi xảy ra thay đổi cấu hình (xoay, ngôn ngữ, bàn phím) nếu bạn đã khai báo thay đổi này trong android:configChanges. Điều này tránh việc hủy/tạo lại Activity. Bạn nhận Configuration mới và phải thích ứng UI thủ công nếu cần.

### #64. Thứ tự vòng đời của một Fragment là gì?
**Mức độ:** `Junior`

Vòng đời Fragment: onAttach() (đính kèm vào Activity) → onCreate() → onCreateView() (tạo View) → onViewCreated() → onStart() → onResume(). Fragment có nhiều bước hơn Activity vì phải quản lý view riêng và sự gắn kết với Activity host.

### #65. Bạn nên khởi tạo View của Fragment trong phương thức nào?
**Mức độ:** `Junior`

onViewCreated() là phương thức thích hợp vì nó được gọi ngay sau onCreateView() khi phân cấp View được tạo và được đảm bảo không null. Không khởi tạo View trong onCreate() của Fragment vì chúng chưa tồn tại. onCreateView() trả về View root nhưng các View con chưa được đính kèm.

### #66. Sự khác biệt giữa onDestroyView() và onDestroy() trong Fragment là gì?
**Mức độ:** `Junior`

onDestroyView() hủy View của Fragment (nó sẽ được tạo lại nếu Fragment quay lại). onDestroy() hủy chính Fragment. Một Fragment có thể tồn tại sau khi View của nó bị hủy (ví dụ trong ViewPager), do đó có sự tách biệt. Dọn dẹp tham chiếu View trong onDestroyView().

### #67. Process death trong Android là gì?
**Mức độ:** `Junior`

Process death xảy ra khi hệ thống Android giết tiến trình của ứng dụng để giải phóng bộ nhớ (ứng dụng ở background). Khi trở lại, Android tạo lại Activity với Bundle từ onSaveInstanceState(). onStop() và onDestroy() có thể KHÔNG được gọi trong process death, do đó việc lưu trong onPause() rất quan trọng.

### #68. Tại sao nên lưu dữ liệu quan trọng trong onPause() thay vì onStop()?
**Mức độ:** `Junior`

onPause() LUÔN được gọi trước khi Activity chuyển sang background, nhưng hệ thống có thể giết tiến trình sau onPause() mà không gọi onStop() hoặc onDestroy(). Dữ liệu chỉ lưu trong onStop() có thể bị mất. onPause() là sự đảm bảo cuối cùng trước khi có thể bị hủy.

### #69. LifecycleOwner là gì?
**Mức độ:** `Junior`

LifecycleOwner là một interface cho biết rằng một class có một Lifecycle. Activity và Fragment triển khai LifecycleOwner. Điều này cho phép các thành phần khác (LiveData, ViewModel) đăng ký vòng đời và thực hiện các hành động tự động (cleanup, v.v.).

### #70. LifecycleObserver là gì?
**Mức độ:** `Junior`

LifecycleObserver là một interface cho phép một class quan sát vòng đời của LifecycleOwner. Sử dụng các annotation @OnLifecycleEvent(Lifecycle.Event.ON_START) để phản ứng với các sự kiện vòng đời. Hữu ích để tách logic nghiệp vụ khỏi code Activity/Fragment.

### #71. Khi nào dùng onStart() so với onResume()?
**Mức độ:** `Junior`

onStart(): Activity trở nên hiển thị nhưng chưa ở foreground (có thể có dialog bán trong suốt). onResume(): Activity ở foreground và có thể tương tác. Bắt đầu animation/sensor trong onResume(), dừng chúng trong onPause(). Các thao tác UI không quan trọng có thể bắt đầu trong onStart().

### #72. Bundle trong onSaveInstanceState() chứa gì?
**Mức độ:** `Junior`

Bundle chứa các cặp key-value của các kiểu nguyên thủy hoặc Parcelable (String, Int, Boolean, v.v.). Android tự động lưu trạng thái của một số View (EditText, ScrollView) nếu chúng có ID. Bạn phải lưu dữ liệu tùy chỉnh của mình thủ công. Tránh đặt các đối tượng lớn (giới hạn ~1MB).

### #73. Phương thức nào được gọi khi người dùng quay lại Activity (nút back)?
**Mức độ:** `Junior`

Khi người dùng quay lại từ Activity khác qua nút back, Activity đi qua onRestart() → onStart() → onResume(). onRestart() chỉ được gọi khi quay lại (không phải khi khởi động lần đầu). Hữu ích để làm mới dữ liệu có thể đã thay đổi.

### #74. Tại sao bạn không nên thực hiện các thao tác dài trong onCreate()?
**Mức độ:** `Junior`

onCreate() chạy trên main thread (UI thread). Các thao tác dài sẽ chặn giao diện và có thể gây ANR (Application Not Responding). Các tác vụ dài (mạng, database, file) phải được thực hiện ở background (coroutines, threads, WorkManager).

### #75. Đảm bảo của onPause() là gì?
**Mức độ:** `Junior`

onPause() LUÔN được gọi trước khi Activity chuyển sang background hoặc bị hủy. Đây là phương thức duy nhất được đảm bảo được gọi trước process death. onStop() và onDestroy() có thể bị bỏ qua nếu hệ thống thiếu bộ nhớ. Do đó việc lưu trong onPause() rất quan trọng.

### #76. Làm cách nào để kiểm tra việc tạo lại Activity (xoay, process death)?
**Mức độ:** `Junior`

Đối với xoay: xoay thiết bị thật sự hoặc sử dụng Ctrl+F11/F12 trong trình giả lập. Đối với process death: trong Developer Options, bật 'Don't keep activities' hoặc dùng adb shell am kill. Hoặc trong Android Studio: Run > Stop app rồi quay lại. Quan trọng để kiểm tra onSaveInstanceState().

### #77. Trạng thái 'Stopped' của Activity có nghĩa là gì?
**Mức độ:** `Junior`

Trạng thái Stopped: Activity đã gọi onStop(), không còn hiển thị nhưng vẫn tồn tại trong bộ nhớ. Có thể quay lại foreground (onRestart → onStart → onResume) hoặc bị hủy (onDestroy). Hệ thống có thể giết tiến trình khi Activity ở Stopped để giải phóng bộ nhớ.

### #78. Tại sao Fragment có nhiều phương thức vòng đời hơn Activity?
**Mức độ:** `Junior`

Fragment phải quản lý việc đính kèm/tách ra khỏi Activity (onAttach, onDetach), việc tạo/hủy riêng View của chúng (onCreateView, onDestroyView) và trạng thái của riêng chúng. Một Fragment có thể tồn tại sau khi View của nó bị hủy (ViewPager), do đó có nhiều mức độ chi tiết hơn trong vòng đời.

### #79. Khi nào dùng onRestoreInstanceState() thay vì onCreate()?
**Mức độ:** `Junior`

onRestoreInstanceState() được gọi sau onStart(), đảm bảo tất cả View được khởi tạo. Hữu ích khi bạn muốn tách logic khôi phục khỏi việc tạo ban đầu. Trong onCreate(), phải kiểm tra if (savedInstanceState != null). onRestoreInstanceState() CHỈ được gọi trong khi khôi phục.

### #80. Điều gì xảy ra nếu bạn không override onSaveInstanceState()?
**Mức độ:** `Junior`

Android tự động lưu trạng thái cơ bản của View có ID (văn bản EditText, vị trí ScrollView, trạng thái CheckBox, v.v.). Nhưng dữ liệu tùy chỉnh của bạn (biến, danh sách, đối tượng) bị mất. Bạn phải override onSaveInstanceState() để lưu dữ liệu nghiệp vụ của mình.

### #81. Giới hạn kích thước Bundle trong onSaveInstanceState() là gì?
**Mức độ:** `Junior`

Bundle có giới hạn khoảng 500KB-1MB (thay đổi tùy thiết bị). Vượt quá giới hạn này có thể gây TransactionTooLargeException. Chỉ lưu trạng thái UI tối thiểu (ID, vị trí, flag). Đối với dữ liệu lớn, sử dụng ViewModel (tồn tại qua xoay) hoặc database.

### #82. lifecycle.addObserver() là gì?
**Mức độ:** `Junior`

lifecycle.addObserver(observer) thêm một LifecycleObserver vào Lifecycle của Activity/Fragment. Observer sẽ tự động nhận các sự kiện vòng đời (@OnLifecycleEvent). Hữu ích để tách code nghiệp vụ và làm cho nó có thể tái sử dụng, thay vì override các phương thức trong Activity.

### #83. Tại sao onDestroy() không phải lúc nào cũng được gọi?
**Mức độ:** `Junior`

Nếu hệ thống thiếu bộ nhớ hoặc tiến trình bị giết (kill -9, crash), onDestroy() có thể bị bỏ qua. onPause() và onSaveInstanceState() được gọi, nhưng không nhất thiết phải gọi onStop() hoặc onDestroy(). Đừng bao giờ dựa vào onDestroy() cho cleanup quan trọng, hãy dùng onPause() hoặc onStop().

### #84. Làm cách nào để quản lý vòng đời của dịch vụ vị trí?
**Mức độ:** `Junior`

Bắt đầu vị trí trong onResume() (khi Activity có thể tương tác), dừng trong onPause() (khi mất focus). Hoặc sử dụng LifecycleObserver với @OnLifecycleEvent để đóng gói logic này. Đừng để vị trí hoạt động ở background nếu không cần thiết (pin).
