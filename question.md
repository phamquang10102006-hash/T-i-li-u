# BỘ 250 CÂU HỎI ONBOARDING & PHẢN BIỆN KIẾN TRÚC HỆ THỐNG
# HỆ THỐNG QUẢN LÝ PHÒNG TẬP THỂ THAO (GYM MANAGEMENT SYSTEM)

> **Mục đích:** Bộ câu hỏi toàn diện (250 câu — 50 câu/phần) dành cho lập trình viên mới tham gia dự án (zero context) và hội đồng phản biện kỹ thuật nhằm nắm bắt từ tổng quan nghiệp vụ đến từng chi tiết cài đặt, bẫy kỹ thuật và quy chuẩn mã nguồn.  
> **Cấu trúc phân tầng trong mỗi phần:** Câu **1–15** (*Tổng quan & Kiến trúc*) $\rightarrow$ Câu **16–35** (*Cơ chế & Cấu trúc chi tiết*) $\rightarrow$ Câu **36–50** (*Xử lý biên, Hiệu năng & Bẫy kỹ thuật*).

---

## MỤC LỤC ĐIỀU HƯỚNG

* [Phần 1: Yêu cầu & Phân tích thiết kế hệ thống (50 câu)](#phần-1-yêu-cầu--phân-tích-thiết-kế-hệ-thống)
* [Phần 2: Thiết kế Cơ sở dữ liệu & Chức năng liên quan (50 câu)](#phần-2-thiết-kế-cơ-sở-dữ-liệu--chức-năng-liên-quan)
* [Phần 3: Phương pháp lập trình & Các thành phần của dự án (50 câu)](#phần-3-phương-pháp-lập-trình--các-thành-phần-của-dự-án)
* [Phần 4: Quản lý code & Bố trí code (50 câu)](#phần-4-quản-lý-code--bố-trí-code)
* [Phần 5: Quy định code (50 câu)](#phần-5-quy-định-code)

---

## Phần 1: Yêu cầu & Phân tích thiết kế hệ thống

### Tổng quan nghiệp vụ & Ranh giới hệ thống (Câu 1–15)
1. Bài toán kinh doanh cốt lõi mà Hệ thống Quản lý Phòng tập Thể thao giải quyết là gì, và tại sao dự án phải tách làm hai ứng dụng khách riêng biệt (WinUI 3 Desktop và Blazor Web) thay vì gộp chung một Web App? `[predevrule.md]`
2. Ba nhóm tác nhân chính (Admin/Thu ngân/Lễ tân, Huấn luyện viên PT, Hội viên Member) có ranh giới thao tác và thiết bị sử dụng khác nhau như thế nào trong mô hình C4 Context? `[system_context_diagram.png, predevrule.md]`
3. Hệ thống bao phủ tất cả bao nhiêu Use Case (UC01–UC10) và Epics, và đâu là luồng nghiệp vụ "xương sống" liên kết nhiều phân hệ nhất? `[User_Stories_Chi_Tiet.md, UC-tổng-Quát.md]`
4. Tại sao vai trò Quản trị viên (Admin) bắt buộc phải dùng ứng dụng Desktop WinUI 3 tại quầy thay vì dùng chung cổng Web với Hội viên và PT? `[predevrule.md, GymManagement.Desktop]`
5. Cổng Web Blazor Server (`GymManagement.Web`) phục vụ song song cả Hội viên lẫn PT — hệ thống phân tách không gian làm việc và thanh điều hướng (NavMenu) giữa hai vai trò này như thế nào? `[NavMenu.razor, Routes.razor]`
6. Trong ma trận phân quyền RBAC, sự khác biệt giữa vai trò `Admin` và `SuperAdmin` (ví dụ trong các policy `AdminOnly` hoặc khi quản lý nhân sự) là gì? `[Program.cs, SettingsController.cs]`
7. Hệ thống giao tiếp với những hệ thống ngoại vi (External Systems) nào, và giao thức truyền thông cụ thể cho từng kết nối (VietQR, Camera/Webcam, Email/SMS) là gì? `[predevrule.md, Adapters/*]`
8. Tại sao mục tiêu phản hồi của thao tác đăng nhập, lưu cấu hình và quét mã QR check-in tại quầy đều yêu cầu dưới 1 giây (`< 1s`)? `[User_Stories_Chi_Tiet.md]`
9. Nếu phòng gym mất kết nối Internet cục bộ hoặc đang demo không có Backend/Database, ứng dụng Desktop và Web xử lý ra sao thông qua chế độ `USE_MOCK_API`? `[App.xaml.cs, Program.cs, MockApiClient.cs]`
10. Tại sao toàn bộ logic nghiệp vụ (kiểm tra hạn thẻ, trừ buổi, chống trùng lịch PT) đều được dồn về `GymManagement.Server.Core` thay vì xử lý một phần trên Client? `[predevrule.md]`
11. Trong sơ đồ System Context, khối `MainFrame Gym Management System` tương ứng với những thành phần nào trong mã nguồn thực tế? `[Database_System_Architecture_Mapping.md]`
12. Những yêu cầu phi chức năng (Non-functional Requirements) nào về tính toàn vẹn giao dịch tài chính (ACID) và kiểm toán nội bộ (Audit Trail) được đặt ra ngay từ giai đoạn thiết kế? `[predevrule.md, User_Stories_Chi_Tiet.md]`
13. Hệ thống hỗ trợ những phương thức thanh toán nào tại quầy POS và trên cổng Web, và luồng đối soát giữa chúng khác nhau ra sao? `[BillingService.cs, PosBillingPage.xaml]`
14. Khi một gói tập được đánh dấu ngừng kinh doanh (`DISCONTINUED`), quyền lợi của các hội viên đã mua gói đó trước đây bị ảnh hưởng như thế nào? `[User_Stories_Chi_Tiet.md, SystemSettingService.cs]`
15. Vai trò của Trung tâm thông báo trong ứng dụng (`NotificationBell.razor`) là gì khi so sánh với kênh Email/SMS truyền thống? `[NotificationService.cs, NotificationBell.razor]`

### Cơ chế nghiệp vụ & Luồng người dùng (Câu 16–35)
16. Luồng đăng ký hội viên mới (UC02) tại quầy lễ tân diễn ra qua những bước nào từ lúc nhập liệu trên `RegisterMemberWizard` đến khi thẻ tập chuyển sang trạng thái `ACTIVE`? `[RegisterMemberWizard.xaml, MemberService.cs]`
17. Sự khác biệt nghiệp vụ giữa Gia hạn gói tập (`Renew`), Nâng cấp gói tập (`Upgrade`) và Bảo lưu gói tập (`Freeze`) là gì? `[MemberService.cs, RenewUpgradeModal.xaml]`
18. Khi bảo lưu gói tập (`FROZEN`), ngày hết hạn (`EndDate`) của hội viên được tính toán cộng thêm như thế nào và có giới hạn số ngày bảo lưu tối đa hay không? `[MemberService.cs, FreezeSubscriptionDialog.xaml]`
19. Quy trình Check-in tại quầy (UC03) kiểm tra tuần tự những điều kiện gì trước khi quyết định `GRANTED` hay `DENIED`? `[CheckInService.cs, CheckInCounterPage.xaml]`
20. Trong trường hợp thẻ hội viên gặp lỗi kỹ thuật hoặc lý do đặc biệt tại cửa, lễ tân sử dụng chức năng ghi đè check-in (`OverrideCheckInDialog` / `ManualCheckInAsync`) theo quy trình nào? `[CheckInController.cs, OverrideCheckInDialog.xaml]`
21. Tại sao hệ thống phải lưu lại lý do từ chối chi tiết (`DenialReason`) khi không cho hội viên vào phòng tập thay vì chỉ trả về đúng/sai? `[CheckInService.cs, CheckInLog.cs]`
22. Luồng thanh toán bằng VietQR động (UC05) hoạt động như thế nào từ lúc sinh mã QR qua `VietQrAdapter` đến lúc `ConfirmPaymentAsync` kích hoạt thẻ tập? `[BillingService.cs, VietQrPaymentDialog.xaml]`
23. Quy trình hủy hóa đơn và hoàn tiền (`RefundInvoiceAsync`) xử lý đồng thời trạng thái hóa đơn và trạng thái thẻ tập của hội viên như thế nào? `[BillingService.cs, RefundInvoiceDialog.xaml]`
24. Biên lai in nhiệt K80 (`ReceiptPreviewDialog`) lấy thông tin tên thu ngân lập phiếu động như thế nào thay vì ghi cứng? `[ReceiptPreviewDialog.xaml.cs, InvoicesController.cs]`
25. Cơ chế gán Huấn luyện viên cố định (`AssignedPtId`) cho hội viên trước khi đặt lịch tập PT hoạt động ra sao? `[PtAssignDialog.xaml, MemberService.cs]`
26. Hội viên đặt lịch tập PT (UC10) trên Web Portal qua `PtBookingWizard.razor` trải qua những bước kiểm tra điều kiện nào? `[PtBookingWizard.razor, PtService.cs]`
27. Quy tắc phạt hủy lịch tập PT dưới 2 giờ (`< 2h`) hoạt động cụ thể như thế nào đối với `RemainingPtSessions` và trạng thái của slot `PTAvailability`? `[PtService.cs, CancelBookingModal.razor]`
28. Nếu hội viên chọn Đổi lịch tập (`Reschedule`) thay vì Hủy lịch, hệ thống xử lý slot cũ và slot mới như thế nào? `[RescheduleBookingModal.razor, PtService.cs]`
29. Trong phân hệ PT (UC08), Huấn luyện viên đăng ký khung giờ rảnh theo tuần trên `PtAvailabilityGrid.razor` có thể xóa slot đã đăng ký khi nào? `[PtAvailabilityGrid.razor, PtService.cs]`
30. Sau khi hoàn tất buổi tập, ai là người bấm xác nhận hoàn thành ca dạy (`CompleteSessionByPtAsync`) và hành động đó kích hoạt những thay đổi gì về số buổi tập và thông báo? `[PtWeeklySchedule.razor, PtService.cs]`
31. Hội viên chỉ được phép chấm điểm sao (`1–5 sao`) và viết nhận xét (`SessionRatingModal.razor`) vào thời điểm nào của vòng đời ca tập? `[SessionRatingModal.razor, PtService.cs]`
32. Quy trình ghi nhận chỉ số thể hình InBody (`InBodyEntryModal.razor`) và vẽ biểu đồ tiến trình (`InBodyDashboard.razor`) liên kết giữa PT và Hội viên ra sao? `[InBodyEntryModal.razor, InBodyDashboard.razor]`
33. Phân hệ Báo cáo BI (UC06) tổng hợp những nhóm số liệu nào (Doanh thu, Biến động hội viên, Mật độ check-in, Hiệu suất PT) và hỗ trợ xuất những định dạng file nào? `[ReportService.cs, ReportExportHelper.cs]`
34. Khi Admin quản trị nhân sự trên `SettingsPage`, hệ thống ngăn chặn rủi ro Admin tự khóa hoặc tự hạ quyền tài khoản của chính mình bằng cơ chế gì? `[SystemSettingService.cs, User_Stories_Chi_Tiet.md]`
35. Khi có sự kiện đặt lịch PT mới, hủy ca, hoặc hoàn tất thanh toán, hệ thống tự động bắn thông báo In-App cho những đối tượng nào? `[PtService.cs, BillingService.cs, NotificationService.cs]`

### Xử lý biên, Bảo mật & Tình huống ngoại lệ (Câu 36–50)
36. Điều gì xảy ra nếu tài khoản đang ở trạng thái `LOCKED` nhưng vẫn nhập đúng tên đăng nhập và mật khẩu tại màn hình Login? `[AuthService.cs, User_Stories_Chi_Tiet.md]`
37. Nếu hai hội viên cùng bấm đặt vào một khung giờ rảnh (`PTAvailability`) của cùng một PT tại cùng một thời điểm (Race Condition), hệ thống xử lý tranh chấp đồng thời như thế nào? `[PtService.cs, UnitOfWork.cs]`
38. Trong trường hợp khách hàng quét mã QR chuyển khoản VietQR thành công trên app ngân hàng nhưng kết nối API xác nhận bị ngắt giữa chừng, luồng Webhook Callback (`/api/v1/payments/vietqr/callback`) xử lý ra sao để tránh kích hoạt trùng? `[PaymentsController.cs, BillingService.cs]`
39. Nếu quá trình xác nhận thanh toán (`ConfirmPaymentAsync`) cập nhật hóa đơn thành `PAID` thành công nhưng bước kích hoạt `MemberSubscription` gặp lỗi DB, cơ chế nào đảm bảo không bị mất tiền oan? `[BillingService.cs, UnitOfWork.cs]`
40. Khi một gói tập vẫn còn hội viên đang sử dụng (`ACTIVE` hoặc `FROZEN`), nếu Admin bấm xóa gói tập đó trên Desktop App thì hệ thống phản hồi và xử lý như thế nào? `[SystemSettingService.cs, PackagePlansPage.xaml]`
41. Nếu một Huấn luyện viên (PT) chuẩn bị nghỉ việc và Admin muốn vô hiệu hóa tài khoản PT đó, hàm `CheckTrainerDeactivationSafetyAsync` kiểm tra những ràng buộc an toàn gì? `[PtService.cs, TrainerProfileDialog.xaml]`
42. Làm thế nào hệ thống ngăn chặn việc một hội viên quét cùng một mã QR Check-in liên tục nhiều lần trong vài giây (Double-scan / Anti-passback) trước webcam tại quầy? `[CheckInCounterViewModel.cs, CheckInService.cs]`
43. Khi gói tập bị hủy (`CANCELLED`) hoặc hoàn tiền (`REFUNDED`), toàn bộ lịch hẹn PT trong tương lai (`SCHEDULED`) của hội viên đó có được tự động giải phóng hay xử lý như thế nào? `[MemberService.cs, BillingService.cs]`
44. Đối với các gói tập không giới hạn lượt vào (Unlimited check-in), hệ thống phân biệt với gói giới hạn lượt (`MaxCheckInSessions`) khi trừ buổi lúc check-in như thế nào? `[PackagePlan.cs, CheckInService.cs]`
45. Trong kịch bản mất kết nối SQL Server tạm thời (Transient Fault), chính sách `EnableRetryOnFailure` của EF Core được cấu hình chịu lỗi tối đa bao nhiêu lần và có xung đột với `ExecuteTransactionAsync` không? `[DependencyInjection.cs, UnitOfWork.cs]`
46. Nếu cổng VietQR bên thứ 3 bị timeout hoặc sập trong giờ cao điểm, `VietQrAdapter` có cơ chế fallback hoặc báo lỗi cho thu ngân tại quầy POS như thế nào? `[VietQrAdapter.cs, VietQrPaymentDialog.xaml]`
47. Tại sao giao diện `LoginPage` trên Desktop lại được thiết kế loại bỏ tính năng tự động điền sẵn mật khẩu (autofill) trước khi phát hành? `[LoginPage.xaml, LoginViewModel.cs]`
48. Khi webcam tại quầy lễ tân bị ngắt kết nối đột ngột hoặc không có quyền truy cập camera trên Windows, `CameraCaptureService` xử lý ngoại lệ và thông báo ra UI ra sao? `[CameraCaptureService.cs, CheckInCounterPage.xaml.cs]`
49. Nếu đồng hồ hệ thống giữa Client và Server bị lệch nhẹ vài giây, cấu hình `ClockSkew` trong `JwtBearerOptions` đang cho phép sai số tối đa bao nhiêu để tránh lỗi `401 Unauthorized` oan? `[Program.cs]`
50. Giả sử một hội viên đổi mật khẩu hoặc bị Admin khóa tài khoản ngay sau khi vừa đăng nhập, JWT Token đã cấp trước đó còn hiệu lực trong bao lâu và hệ thống có cơ chế thu hồi tức thì không? `[AuthService.cs, Program.cs]`

---

## Phần 2: Thiết kế Cơ sở dữ liệu & Chức năng liên quan

### Tổng quan lược đồ & Mô hình quan hệ (Câu 1–15)
1. Cơ sở dữ liệu `GymManagementDb` sử dụng hệ quản trị nào và tổng cộng có bao nhiêu bảng vật lý chính thức trong mô hình hiện tại? `[GymManagement_Physical_Model.sql, init_docker_db.sql]`
2. Tại sao toàn bộ khóa chính (Primary Key) của cả 10 bảng đều chọn kiểu chuỗi cố định `VARCHAR(10)` (như `USR0000001`, `INV0000001`) thay vì dùng `INT IDENTITY` hay `UNIQUEIDENTIFIER (GUID)`? `[GymManagement_Physical_Model.sql]`
3. Hệ thống ánh xạ 10 bảng vật lý này vào 4 phân hệ nghiệp vụ (User & Role, Package & Subscription, PT Scheduling & Tracking, Check-in & Billing, cộng thêm Notification) như thế nào? `[Database_System_Architecture_Mapping.md]`
4. Tại sao bảng `[User]` phải đặt trong dấu ngoặc vuông `[User]` trong các câu lệnh T-SQL của SQL Server? `[GymManagement_Physical_Model.sql]`
5. Tại sao tất cả các bảng trong hệ thống đều gộp chung vào một bảng `[User]` duy nhất thay vì tách thành 3 bảng `Admin`, `Trainer` và `Member` riêng biệt? `[User.cs, Role.cs]`
6. Trong bảng `MemberSubscription`, tại sao có tới hai khóa ngoại cùng trỏ về bảng `[User]` (`UserName` và `AssignedPtId`)? `[MemberSubscriptionConfiguration.cs]`
7. Bảng `Invoice` và bảng `CheckInLog` đều có các trường khóa ngoại lưu vết nhân viên thao tác (`CreatedByAdminId`, `VerifiedByAdminId`) — ý nghĩa của việc tách biệt với `UserName` (hội viên) là gì? `[Invoice.cs, CheckInLog.cs]`
8. Tại sao bảng `Notification` lại được bổ sung thành bảng thứ 10 sau khi 9 bảng ban đầu đã được thiết kế? `[NotificationConfiguration.cs, GymManagement_Physical_Model.sql]`
9. Tại sao các trường ngày tháng trong DDL (`created_at`, `StartDate`, `EndDate`, `paid_at`, `check_in_at`, `AvailableDate`) lại được định kiểu `DATE` hoặc `TIME(7)` thay vì `DATETIME2` toàn bộ? `[GymManagement_Physical_Model.sql]`
10. Ý nghĩa của việc chuẩn hóa toàn bộ các cột văn bản mô tả, họ tên, ghi chú và lý do (`FullName`, `RoleName`, `WorkoutNotes`, `DenialReason`, `RefundReason`) từ `VARCHAR` sang `NVARCHAR` là gì? `[GymManagement_Physical_Model.sql, init_docker_db.sql]`
11. Tại sao trong `GymManagement_Physical_Model.sql`, cột `TotalAmount` của bảng `Invoice` và các chỉ số của `MemberBodyMetric` lại sử dụng kiểu `DECIMAL(19, 0)` thay vì `INT` hay `FLOAT`? `[InvoiceConfiguration.cs, MemberBodyMetricConfiguration.cs]`
12. Trong `MemberSubscriptionConfiguration.cs`, cột `PTSessionId` từng xuất hiện ở bản thiết kế nháp nhưng đã bị loại bỏ khỏi CSDL thực tế — lý do chuẩn hóa đằng sau quyết định này là gì? `[MemberSubscriptionConfiguration.cs, GymManagement_Physical_Model.sql]`
13. Trong bảng `Invoice`, hai cột `SubtotalAmount` và `CheckInLogCheckInId` đã được tinh giản ra khỏi CSDL thực tế như thế nào để gọn nhẹ hơn? `[Invoice.cs, InvoiceConfiguration.cs]`
14. Thứ tự xóa bảng (`DROP TABLE`) ở đầu file `GymManagement_Physical_Model.sql` bắt buộc phải tuân theo quy tắc gì để không bị lỗi khóa ngoại? `[GymManagement_Physical_Model.sql]`
15. Khi khởi tạo database từ file `init_docker_db.sql`, những dữ liệu mẫu (Seed Data) nào được nạp sẵn cho `Role`, `[User]`, `PackagePlan` và `Notification`? `[init_docker_db.sql, database_setup.md]`

### Chi tiết bảng, Ràng buộc & Tương tác chức năng (Câu 16–35)
16. Các giá trị hợp lệ của trường `Status` trong bảng `[User]` là gì, và những Service nào đọc/ghi trường này? `[User.cs, AuthService.cs, SystemSettingService.cs]`
17. Trường `Gender` (`TINYINT NULL`) trong bảng `[User]` quy ước giá trị số nguyên ra sao và được hiển thị/cập nhật ở những màn hình nào trên Desktop và Web? `[User.cs, RegisterMemberWizard.xaml]`
18. Bảng `PackagePlan` dùng cặp cờ `is_PtIncluded` (`TINYINT`) và `TotalPtSessions` (`INT`) như thế nào để phân biệt gói tự tập và gói kèm PT? `[PackagePlan.cs, PackagePlanConfiguration.cs]`
19. Cột `is_Active` trong `PackagePlan` ảnh hưởng đến truy vấn danh mục gói tập ở màn hình bán hàng (`PosBillingPage`) và cổng hội viên (`PackageCatalog.razor`) ra sao? `[PackagePlan.cs, SettingsController.cs]`
20. Chức năng nào chịu trách nhiệm sinh chuỗi `QrCode` trong bảng `MemberSubscription`, và tại sao ràng buộc duy nhất `UQ_MemberSubscription_QrCode` lại phải là **Filtered Unique Index** (`WHERE QrCode IS NOT NULL`)? `[MemberSubscriptionConfiguration.cs, BillingService.cs]`
21. Bảng `MemberSubscription` quản lý vòng đời trạng thái (`PENDING`, `ACTIVE`, `FROZEN`, `EXPIRED`, `CANCELLED`) qua những phương thức nào của `MemberService` và `BillingService`? `[SubscriptionStatus.cs, MemberService.cs, BillingService.cs]`
22. Hai cột `FreezeStartDate` và `FreezeEndDate` trong `MemberSubscription` được sử dụng như thế nào khi tính toán gia hạn ngày `EndDate` và khi kiểm tra điều kiện check-in? `[MemberService.cs, CheckInService.cs]`
23. Bảng `PTAvailability` dùng cờ `is_Booked` (`TINYINT`) để khóa khung giờ rảnh của PT — những chức năng nào thay đổi cờ này từ `0` sang `1` và ngược lại từ `1` về `0`? `[PTAvailability.cs, PtService.cs]`
24. Bảng `PTTrainingSession` có đồng thời 3 khóa ngoại (`MemberID`, `PtID`, `AvailabilityId`); trường hợp nào `AvailabilityId` được phép mang giá trị `NULL`? `[PTTrainingSessionConfiguration.cs, PtService.cs]`
25. Hai cột `RatingStars` (`TINYINT`) và `ReviewComment` (`NVARCHAR(255)`) được gộp thẳng vào bảng `PTTrainingSession` thay vì tách bảng `SessionReview` riêng — ưu nhược điểm của thiết kế này là gì? `[PTTrainingSession.cs]`
26. Khi PT bấm hoàn thành buổi tập, những bảng nào bị ghi dữ liệu (Write) đồng thời trong cùng một thao tác? `[PtService.cs]`
27. Bảng `MemberBodyMetric` liên kết với cả `[User]` (`UserName`, `RecordedByPtId`) và `PTTrainingSession` (`PTSessionId`) — khi nào `PTSessionId` có giá trị và khi nào là `NULL`? `[MemberBodyMetricConfiguration.cs]`
28. Những công thức hoặc dữ liệu nào được tính toán trước khi lưu vào 5 cột chỉ số (`WeightKg`, `HeightCm`, `SkeletalMuscleMass`, `BodyFatPercentage`, `Bmi`) của `MemberBodyMetric`? `[MemberBodyMetric.cs, PtService.cs]`
29. Bảng `CheckInLog` ghi nhận cả lượt vào thành công (`GRANTED`) lẫn lượt bị từ chối (`DENIED`) — chức năng nào đọc bảng này để vẽ biểu đồ mật độ phòng tập theo giờ? `[CheckInLog.cs, ReportService.cs]`
30. Cột `InvoiceCode` trên bảng `Invoice` khác gì với khóa chính `InvoiceId`, và ràng buộc `UQ_Invoice_InvoiceCode` bảo vệ nghiệp vụ gì? `[InvoiceConfiguration.cs, BillingService.cs]`
31. Khi hoàn tiền hóa đơn (`RefundInvoiceAsync`), tại sao hệ thống không xóa dòng `Invoice` cũ hoặc tạo dòng âm mới mà lại ghi trực tiếp vào `RefundAmount` và `RefundReason` trên bản ghi gốc? `[Invoice.cs, BillingService.cs, ReportService.cs]`
32. `ReportService` tính "Doanh thu thực thu (Net Revenue)" từ bảng `Invoice` bằng công thức truy vấn nào giữa `TotalAmount`, `RefundAmount` và `Status`? `[ReportService.cs]`
33. Bảng `Notification` được thiết lập giá trị mặc định ở tầng SQL (`DF_Notification_IsRead = 0`, `DF_Notification_CreatedAt = CAST(GETDATE() AS DATE)`) nhằm mục đích gì? `[NotificationConfiguration.cs, GymManagement_Physical_Model.sql]`
34. Tại sao bảng `Notification` lại dùng `ON DELETE CASCADE` cho khóa ngoại `FK_Notification_User`, trong khi hầu hết các bảng khác trong `GymDbContext` đều dùng `DeleteBehavior.Restrict`? `[NotificationConfiguration.cs, InvoiceConfiguration.cs]`
35. Mọi thao tác đọc/ghi giữa C# và SQL Server đều đi qua `GymDbContext` — làm thế nào `GymDbContext` và các file `*Configuration.cs` xử lý việc ánh xạ tên cột `snake_case` dưới DB (như `created_at`, `paid_at`, `check_in_at`, `is_Booked`) sang `PascalCase` trong C#? `[InvoiceConfiguration.cs, MemberSubscriptionConfiguration.cs]`

### Hiệu năng truy vấn, Indexes & Bẫy CSDL (Câu 36–50)
36. Tại sao chỉ mục `IX_Notification_UserName_IsRead` lại được thiết kế là chỉ mục phức hợp (Composite Index) trên đúng 2 cột `(UserName, IsRead)` theo thứ tự đó? `[NotificationConfiguration.cs]`
37. Khi chạy lệnh `CountAsync` hoặc `FindAsync` kiểm tra số buổi check-in trong ngày trên bảng `CheckInLog`, những cột nào hiện chưa có Index và có nguy cơ gây Table Scan khi dữ liệu lớn? `[CheckInLogConfiguration.cs, GymManagement_Physical_Model.sql]`
38. Tại sao tất cả các Entity trong `Server.Core/Entities` lại có thêm property alias (ví dụ `paid_at` song song với `PaidAt`, `created_at` song song với `CreatedAt`) và phải gọi `builder.Ignore(...)` trong Fluent API? `[Invoice.cs, InvoiceConfiguration.cs, Notification.cs]`
39. Việc dùng `DeleteBehavior.Restrict` cho toàn bộ 9 bảng nghiệp vụ có gây ra lỗi gì khi viết Integration Test hoặc khi cần xóa dữ liệu thử nghiệm trong SQL Server? `[GymManagement_Physical_Model.sql, UnitOfWorkTests.cs]`
40. Vì `Invoice.TotalAmount` là `DECIMAL(19, 0)` (không có phần thập phân), nếu trong code C# truyền số thực có lẻ thập phân xuống SQL Server thì chuyện gì sẽ xảy ra? `[InvoiceConfiguration.cs]`
41. Sự cố `InvalidCastException: Unable to cast object of type 'System.Int32' to type 'System.Decimal'` xảy ra trong trường hợp nào khi lệch phiên bản giữa `init_docker_db.sql` cũ và Entity mới? `[Invoice.cs, BillingService.cs]`
42. Sự cố `Violation of UNIQUE KEY constraint 'UQ_MemberSubscription_QrCode'... duplicate key value is (<NULL>)` xảy ra khi nào và tại sao Filtered Index giải quyết triệt để lỗi này? `[MemberSubscriptionConfiguration.cs]`
43. Khóa chính `VARCHAR(10)` tự sinh (như `MEM0001`, `INV000001`) được sinh ở tầng ứng dụng như thế nào để đảm bảo không bị trùng lặp khi có nhiều request tạo mới cùng lúc? `[BillingService.cs, MemberService.cs]`
44. Tại sao `init_docker_db.sql` kiểm tra `IF OBJECT_ID(...) IS NULL` thay vì `DROP TABLE` như `GymManagement_Physical_Model.sql`, và điều này gây bẫy gì khi muốn re-seed dữ liệu từ đầu? `[init_docker_db.sql, GymManagement_Physical_Model.sql]`
45. Trên cột `PTTrainingSession.SessionStartTime` và `SessionEndTime`, kiểu dữ liệu trong DDL hiện là `DATE` hay `DATETIME` — làm thế nào hệ thống lưu trữ và so sánh chính xác khung giờ (giờ:phút) của một ca tập PT? `[PTTrainingSession.cs, PTTrainingSessionConfiguration.cs]`
46. Trong `PackagePlan`, cột `DurationDays` và `Price` đều cho phép `NULL` ở mức DDL — tầng Domain/Service kiểm soát giá trị bắt buộc của chúng bằng cách nào? `[PackagePlanConfiguration.cs, SystemSettingService.cs]`
47. Khi chạy `GymManagement.Server.DataTests`, các bài test sử dụng SQLite/In-Memory hay Docker SQL Server thật, và có sự khác biệt nào về hành vi constraint (ví dụ Filtered Index hoặc Cascade Delete) giữa In-Memory và SQL Server thật? `[TestGymDbContext.cs, ci.yml]`
48. Nếu cần thêm một cột mới vào bảng `[User]` (như cách cột `Gender` vừa được bổ sung ở PR #92), cần phải cập nhật đồng bộ những file nào từ SQL đến Client? `[User.cs, UserConfiguration.cs, init_docker_db.sql, GymManagement_Physical_Model.sql]`
49. Tại sao không sử dụng EF Core Migrations (`dotnet ef migrations add`) để quản lý thay đổi schema mà lại duy trì script DDL thuần (`GymManagement_Physical_Model.sql` và `init_docker_db.sql`)? `[GymManagement.Server.Data.csproj, GymManagement_Physical_Model.sql]`
50. Cơ chế `IUnitOfWork.ExecuteTransactionAsync` phối hợp với `EnableRetryOnFailure` của EF Core hoạt động như thế nào để tránh lỗi `InvalidOperationException` khi SQL Server thực thi retry trong Transaction thủ công? `[UnitOfWork.cs, DependencyInjection.cs]`

---

## Phần 3: Phương pháp lập trình & Các thành phần của dự án

### Kiến trúc tổng thể & Các thành phần (Câu 1–15)
1. Dự án áp dụng phong cách kiến trúc nào (3-Tier Architecture + Modular Services + Repository/Unit of Work), và ranh giới phụ thuộc giữa `Server.Api`, `Server.Core` và `Server.Data` được thiết lập theo chiều nào? `[predevrule.md, GymManagement.sln]`
2. Tại sao `GymManagement.Server.Core` lại chứa cả Entities, DTOs, Contracts và Service Implementations mà không cần tham chiếu ngược tới `EntityFrameworkCore` hay `Server.Data`? `[GymManagement.Server.Core.csproj]`
3. `GymManagement.Server.Data` đóng vai trò gì trong kiến trúc 3 lớp ngoài việc cấu hình EF Core `GymDbContext`? `[DependencyInjection.cs, Adapters/*]`
4. Hai ứng dụng Client (`GymManagement.Desktop` và `GymManagement.Web`) tái sử dụng những thành phần nào từ `GymManagement.Server.Core`? `[GymManagement.Desktop.csproj, GymManagement.Web.csproj]`
5. Tại sao WinUI 3 Desktop App (`GymManagement.Desktop`) lại sử dụng mô hình **MVVM (Model-View-ViewModel)** với thư viện `CommunityToolkit.Mvvm`? `[ViewModels/*, GymManagement.Desktop.csproj]`
6. Trong Blazor Server (`GymManagement.Web`), việc render giao diện diễn ra ở Server qua kết nối SignalR (`InteractiveServerRenderMode`) mang lại ưu nhược điểm gì so với Blazor WebAssembly? `[Program.cs, App.razor]`
7. Tám Service Components cốt lõi trong `Server.Core/Services` (`AuthService`, `MemberService`, `CheckInService`, `PtService`, `BillingService`, `ReportService`, `SystemSettingService`, `NotificationService`) phân chia trách nhiệm với nhau ra sao? `[Modules_Interface_And_Wiring.md]`
8. Vai trò của 3 External Adapters (`VietQrAdapter`, `NotificationAdapter`, `CameraScannerAdapter`) là gì và tại sao chúng được định nghĩa Interface ở `Server.Core` nhưng lại cài đặt ở `Server.Data`? `[Contracts/Adapters/*, Adapters/*]`
9. Trên Desktop App, tại sao lại tồn tại song song cả `HttpApiClient` và `MockApiClient` cùng triển khai `IApiClient`? `[IApiClient.cs, HttpApiClient.cs, MockApiClient.cs]`
10. Tương tự trên Web Portal, `WebApiClient` và `MockWebApiClient` được chuyển đổi linh hoạt qua cấu hình môi trường nào? `[Program.cs, IWebApiClient.cs]`
11. `ApiControllerBase` trong `Server.Api` cung cấp những tiện ích dùng chung nào cho toàn bộ 9 Controllers kế thừa nó? `[ApiControllerBase.cs]`
12. `GlobalExceptionHandlingMiddleware` hoạt động ở vị trí nào trong HTTP Request Pipeline của ASP.NET Core và xử lý những loại ngoại lệ nào? `[Program.cs, GlobalExceptionHandlingMiddleware.cs]`
13. Hệ thống xử lý việc xuất file báo cáo Excel (`.xlsx`) và PDF thông qua thành phần helper nào ở tầng Core mà không làm phình to `ReportService`? `[ReportExportHelper.cs, ReportService.cs]`
14. Trên Desktop App, dịch vụ phần cứng `ICameraCaptureService` và `IQrDecoderService` tương tác với nhau như thế nào để biến luồng hình ảnh webcam thành mã check-in? `[CameraCaptureService.cs, QrDecoderService.cs]`
15. `CustomAuthenticationStateProvider` trên Blazor Server quản lý trạng thái đăng nhập của Hội viên và PT thông qua cơ chế lưu trữ trình duyệt nào? `[CustomAuthenticationStateProvider.cs, Program.cs]`

### Vòng đời Request, DI Wiring & Giao tiếp nội bộ (Câu 16–35)
16. Hãy mô tả đầy đủ vòng đời của một HTTP Request từ lúc người dùng bấm nút trên WinUI 3 (`PosBillingPage`) đến khi `InvoicesController` trả về JSON và cập nhật lại UI? `[PosBillingViewModel.cs, HttpApiClient.cs, InvoicesController.cs]`
17. Trong `Program.cs` của `Server.Api`, tại sao tất cả 8 Core Services, `IUnitOfWork` và `IGenericRepository<>` đều được đăng ký với lifetime `Scoped`, còn `ICameraScannerAdapter` lại là `Singleton`? `[Program.cs, DependencyInjection.cs]`
18. Trên Desktop App (`App.xaml.cs`), tại sao `LoginViewModel`, `ShellViewModel` và `IApiClient` được đăng ký `Singleton`, trong khi các trang ViewModel như `PosBillingViewModel` hay `MembersViewModel` lại là `Transient`? `[App.xaml.cs]`
19. Cơ chế tự động đính kèm JWT Bearer Token vào mọi request gửi đi từ WinUI 3 Desktop được `JwtAuthenticationHeaderHandler` (DelegatingHandler) thực hiện như thế nào? `[JwtAuthenticationHeaderHandler.cs, AdminSessionService.cs]`
20. Trên Blazor Web Portal, `WebApiClient` lấy JWT Token từ đâu để gắn vào `Authorization` header khi gọi sang `Server.Api`? `[WebApiClient.cs, CustomAuthenticationStateProvider.cs]`
21. Chính sách `FallbackPolicy` trong `AddAuthorization` của `Server.Api` có tác dụng bảo vệ mặc định gì đối với các API Endpoint mới thêm sau này? `[Program.cs]`
22. Khi một Request gửi lên API bị thiếu Token (`401`) hoặc sai Role (`403`), sự kiện `OnChallenge` và `OnForbidden` trong `JwtBearerEvents` tùy biến JSON trả về như thế nào? `[Program.cs]`
23. Khi payload gửi lên Controller bị sai kiểu dữ liệu hoặc vi phạm Data Annotations, `InvalidModelStateResponseFactory` chặn lại và chuẩn hóa lỗi `VALIDATION_ERROR` trước khi vào Controller ra sao? `[Program.cs]`
24. Các Service ở tầng `Server.Core` giao tiếp ngang (Inter-module communication) với nhau theo cách nào — ví dụ khi `BillingService` hoặc `PtService` cần tạo thông báo In-App qua `INotificationService`? `[BillingService.cs, PtService.cs]`
25. Mẫu thiết kế `UnitOfWork` quản lý danh sách các `GenericRepository<T>` thông qua cơ chế cache nội bộ (Dictionary/ConcurrentDictionary) như thế nào trong phạm vi một HTTP Request? `[UnitOfWork.cs]`
26. Khi cần thực hiện một tác vụ ghi đa bảng phức tạp (ví dụ vừa tạo `User`, vừa tạo `MemberSubscription`, vừa tạo `Invoice`), `MemberService` và `BillingService` sử dụng `ExecuteTransactionAsync` như thế nào? `[UnitOfWork.cs, BillingService.cs]`
27. `VietQrAdapter` sử dụng `IHttpClientFactory` (`AddHttpClient<IVietQrAdapter, VietQrAdapter>()`) kết hợp `IOptions<VietQrOptions>` để đọc cấu hình ngân hàng thụ hưởng ra sao? `[DependencyInjection.cs, VietQrAdapter.cs]`
28. Trong `App.xaml.cs` của Desktop, ngoài `USE_MOCK_API`, những biến môi trường nào của VietQR (như `VIETQR_BANK_BIN`, `VIETQR_ACCOUNT_NO`) được cấu hình trong `launchSettings.json`? `[launchSettings.json, App.xaml.cs]`
29. Trong toàn hệ thống hiện tại có sử dụng Background Worker, Message Queue (RabbitMQ/Kafka) hay Distributed Cache (Redis) thực sự không, hay mọi xử lý đều chạy đồng bộ theo request (`async/await`)? `[Program.cs, predevrule.md]`
30. Component `NotificationBell.razor` trên Blazor Web cập nhật số lượng thông báo chưa đọc (`unread-count`) theo cơ chế nào (Polling định kỳ, EventCallback, hay SignalR push)? `[NotificationBell.razor]`
31. Các Dialog/Modal trên Desktop WinUI 3 (như `RegisterMemberWizard`, `FreezeSubscriptionDialog`, `VietQrPaymentDialog`) trao đổi dữ liệu qua lại với Page cha thông qua pattern nào? `[MembersPage.xaml.cs, Dialogs/*]`
32. `QrCodeService` trên Web Portal sử dụng thư viện `QRCoder` để chuyển chuỗi mã thẻ tập thành định dạng ảnh nào hiển thị lên trình duyệt? `[QrCodeService.cs, DigitalSubscriptionWidget.razor]`
33. Trên Desktop App, `ShellViewModel` và `MainWindow.xaml.cs` phối hợp với `MainPage.xaml.cs` điều hướng chuyển trang (NavigationView) giữa các module nghiệp vụ như thế nào? `[MainWindow.xaml.cs, MainPage.xaml.cs, ShellViewModel.cs]`
34. `ICameraScannerAdapter` ở `Server.Data` và `IQrDecoderService` ở `Client.Desktop` đều dùng `ZXing.Net` — sự khác biệt về vai trò giữa hai lớp này là gì? `[CameraScannerAdapter.cs, QrDecoderService.cs]`
35. Toàn bộ DTOs trong `Server.Core/DTOs` được thiết kế bất biến bằng C# `record` — điều này mang lại lợi ích gì khi truyền dữ liệu giữa các tầng và serialize JSON? `[DTOs/*, predevrule.md]`

### Trạng thái, Đồng bộ & Bẫy kỹ thuật (Câu 36–50)
36. Trong `DependencyInjection.cs` của `Server.Data`, việc gọi cả `services.AddHttpClient<IVietQrAdapter, VietQrAdapter>()` và `services.AddScoped<IVietQrAdapter, VietQrAdapter>()` liền kề nhau có tạo ra xung đột hoặc ghi đè DI registration không? `[DependencyInjection.cs]`
37. Trên Desktop App (`App.xaml.cs`), `IApiClient` được đăng ký là `Singleton`, trong khi `IAdminSessionService` cũng là `Singleton` — điều gì xảy ra nếu `HttpClient` được giữ suốt vòng đời ứng dụng (DNS refresh, socket exhaustion)? `[App.xaml.cs, HttpApiClient.cs]`
38. Khi chuyển đổi qua lại giữa `MockApiClient` và `HttpApiClient`, làm thế nào đảm bảo dữ liệu giả lập (mock) phản ánh đúng cấu trúc DTO và quy tắc nghiệp vụ của Server thật (ví dụ lỗi `TotalAmount` hay `Gender`)? `[MockApiClient.cs, MockWebApiClient.cs]`
39. Trong Blazor Server, `CustomAuthenticationStateProvider` dùng `ProtectedSessionStorage` — điều gì xảy ra trong giai đoạn **Prerendering** khi JS Interop chưa sẵn sàng để đọc SessionStorage? `[CustomAuthenticationStateProvider.cs, App.razor]`
40. Trong `App.xaml.cs` của WinUI 3, `UnhandledException` handler đặt `e.Handled = true` và chỉ ghi log ra Debug/Console — rủi ro gì có thể xảy ra nếu một lỗi nghiêm trọng bị nuốt im lặng khiến UI bị treo trạng thái? `[App.xaml.cs]`
41. Nếu một Controller ở `Server.Api` cố ý hoặc vô tình inject trực tiếp `GymDbContext` thay vì qua Service Interface, cơ chế nào trong dự án sẽ phát hiện và chặn lại? `[ci.yml, dev_rule.md]`
42. Trong `CheckInCounterPage` trên WinUI 3, luồng xử lý frame từ Webcam chạy trên background thread nhưng cập nhật UI/Dialog phải chạy trên UI thread — `DispatcherQueue` được sử dụng ở đâu để tránh lỗi `COMException (RPC_E_WRONG_THREAD)`? `[CheckInCounterPage.xaml.cs, App.xaml.cs]`
43. Tại sao ở `CameraCaptureService`, việc không gọi `DisposeAsync()` khi rời khỏi trang `CheckInCounterPage` lại có thể làm treo thiết bị Webcam cho lần mở trang tiếp theo? `[CameraCaptureService.cs, CheckInCounterPage.xaml.cs]`
44. Khi `MockApiClient` chạy trên Desktop và `MockWebApiClient` chạy trên Web đồng thời, hai mock client này có chia sẻ dữ liệu với nhau không hay hoàn toàn cô lập trong RAM của từng process? `[MockApiClient.cs, MockWebApiClient.cs]`
45. Trong `ReportService`, toàn bộ các truy vấn thống kê tải dữ liệu từ `IUnitOfWork.Repository<T>()` về xử lý LINQ-to-Objects hay đẩy xuống SQL Server — rủi ro hiệu năng nào xảy ra nếu bảng `CheckInLog` và `Invoice` đạt hàng triệu dòng? `[ReportService.cs]`
46. Khi `UnitOfWork.ExecuteTransactionAsync` bắt exception và gọi `RollbackTransactionAsync`, trạng thái `ChangeTracker` của `GymDbContext` (Scoped) có bị giữ lại các entity lỗi nếu cùng DbContext đó tiếp tục được dùng không? `[UnitOfWork.cs]`
47. Trong `PtService`, nếu một thuật toán kiểm tra trùng lịch so sánh khoảng thời gian theo `DateOnly` và `TimeSpan`/`TimeOnly`, những trường hợp biên như ca tập kết thúc đúng lúc ca tiếp theo bắt đầu (`10:00` vs `10:00`) được xử lý là trùng hay hợp lệ? `[PtService.cs]`
48. Việc đóng gói `GymManagement.Desktop` thành bộ cài đặt Windows (`.exe` / Installer) thông qua thư mục `installer/` xử lý các dependency của Windows App SDK (Self-contained vs Framework-dependent) như thế nào? `[GymManagement.Desktop.csproj, installer/*]`
49. Trên `NotificationBell.razor`, nếu người dùng mở nhiều tab trình duyệt Blazor Server cùng lúc, việc đánh dấu đã đọc ở tab 1 có tự động đồng bộ sang tab 2 hay không? `[NotificationBell.razor, NotificationService.cs]`
50. Nếu cần thêm một tính năng hoàn toàn mới (ví dụ: Quản lý Tủ đồ Locker hoặc Nhập kho thực phẩm bổ sung), một lập trình viên mới cần đi qua đúng trình tự các layer và interface nào để không phá vỡ kiến trúc? `[dev_rule.md, Modules_Interface_And_Wiring.md]`

---

## Phần 4: Quản lý code & Bố trí code

### Chiến lược Repo & Cấu trúc thư mục (Câu 1–15)
1. Dự án đang tổ chức theo chiến lược **Monorepo** (`GymManagement.sln`) hay Polyrepo, và tại sao lại có thêm file `GymManagement.Server.slnf` nằm ở thư mục gốc? `[GymManagement.sln, GymManagement.Server.slnf]`
2. Trong thư mục gốc của repository, vai trò của các thư mục `src/`, `tests/`, `Document/`, `scripts/`, `installer/`, và `.github/` được phân chia như thế nào? `[task.md, README.md]`
3. Nếu một lập trình viên mới mở `GymManagement.sln` trên macOS hoặc Linux, tại sao project `GymManagement.Desktop` lại báo lỗi `NETSDK1100` và giải pháp chính thức của dự án là gì? `[GymManagement.Server.slnf, ci.yml]`
4. File `global.json` ở thư mục gốc có tác dụng gì đối với phiên bản .NET SDK trên máy trạm của lập trình viên và trên GitHub Actions Runner? `[global.json, ci.yml]`
5. Trong `src/Server/`, tại sao mã nguồn lại được tách thành đúng 3 project (`GymManagement.Server.Core`, `GymManagement.Server.Data`, `GymManagement.Server.Api`) mà không gộp thành 1 project Web API duy nhất? `[task.md, dev_rule.md]`
6. Trong `src/Client/GymManagement.Desktop/`, các thư mục `Views/`, `ViewModels/`, `Dialogs/`, `Converters/`, `Styles/` và `Services/` chứa những loại file nào? `[GymManagement.Desktop]`
7. Trong `src/Client/GymManagement.Web/`, sự khác biệt giữa `Components/Pages/` và `Components/Member/`, `Components/PT/`, `Components/Layout/` là gì? `[GymManagement.Web]`
8. Thư mục `tests/` chứa 3 project (`UnitTests`, `DataTests`, `ApiTests`) — ranh giới phạm vi kiểm thử của từng project được quy định ra sao? `[tests/*, dev_rule.md]`
9. Tại sao thư mục `Document/` lại lưu trữ đồng thời cả `PRD.md`, `predevrule.md`, `dev_rule.md`, `dev_mapping.md`, `task.md` và các file đặc tả `UC01.md`–`UC10.md`? `[Document/*]`
10. Vai trò của sổ ánh xạ kỹ thuật `Document/dev_mapping.md` là gì và khi nào lập trình viên bắt buộc phải cập nhật file này? `[dev_mapping.md, dev_rule.md]`
11. Trong thư mục gốc có cả `database_setup.md`, `init_docker_db.sql` và `Document/database_setup.md`, `Document/GymManagement_Physical_Model.sql` — hai cặp file này khác nhau ở điểm nào? `[init_docker_db.sql, GymManagement_Physical_Model.sql]`
12. File `.env.example` và `docker-compose.prod.yml` nằm ở thư mục gốc dùng để điều phối những container và biến môi trường nào khi triển khai? `[.env.example, docker-compose.prod.yml]`
13. Thư mục `scripts/` chứa `setup-docker-db.ps1` phục vụ công việc gì và hỗ trợ những tham số đầu vào (`-ContainerName`, `-Password`, `-SqlFile`) nào? `[setup-docker-db.ps1]`
14. Thư mục `installer/` và `publish/` liên quan đến quy trình đóng gói phát hành ứng dụng Desktop nào, và file nào cần được commit vs bị `.gitignore` bỏ qua? `[.gitignore, installer/*]`
15. Khi tra cứu tài liệu dự án, tại sao trong `README.md` có các liên kết Google Docs/Slides bên cạnh tài liệu Markdown trong `Document/`? `[README.md]`

### Định vị mã nguồn, Cấu hình & Quy trình Git/CI/CD (Câu 16–35)
16. Nếu muốn tìm và sửa logic tính tiền gia hạn thẻ tập của một hội viên, lập trình viên cần lần lượt mở những file nào từ Controller $\rightarrow$ Service $\rightarrow$ DTO $\rightarrow$ Test? `[MembersController.cs, MemberService.cs, MemberDtos.cs, MemberServiceTests.cs]`
17. Nếu cần thêm một màn hình quản trị mới trên Desktop WinUI 3, cần tạo và đăng ký file ở những thư mục/file nào (`Views/`, `ViewModels/`, `App.xaml.cs`, `MainPage.xaml.cs`)? `[App.xaml.cs, MainPage.xaml.cs]`
18. Nếu cần thêm một API endpoint mới cho Hội viên trên Blazor Web, cần cập nhật những file nào từ `Server.Api` đến `IWebApiClient` và `MockWebApiClient`? `[IWebApiClient.cs, WebApiClient.cs, MockWebApiClient.cs]`
19. Chuỗi kết nối database (`ConnectionStrings:DefaultConnection`), cấu hình JWT (`Jwt:SigningKey`) và VietQR Sandbox được lưu trữ ở đâu trong môi trường Development vs Production? `[appsettings.Development.json, docker-compose.prod.yml]`
20. Tại sao trong `Program.cs` của `Server.Api` có đoạn kiểm tra `if (jwtOptions is null || !jwtOptions.IsValid)` và yêu cầu `SigningKey` dài tối thiểu 32 byte UTF-8? `[Program.cs, JwtOptions.cs]`
21. Quy trình vòng đời 8 bước để thực hiện một Task mới theo `Document/dev_rule.md` bắt đầu từ bước nhận diện task đến bước đóng task như thế nào? `[dev_rule.md]`
22. Quy chuẩn đặt tên nhánh Git trong dự án (`<type>/<story-id>-<short-description>`) hỗ trợ những prefix nào (`feat/`, `fix/`, `test/`, `refactor/`, `chore/`, `docs/`) và cấm những kiểu đặt tên nào? `[dev_rule.md]`
23. Tại sao `dev_rule.md` lại nghiêm cấm việc đưa đường dẫn file vào tên nhánh Git (ví dụ `feat/src/...`) trên hệ điều hành Windows? `[dev_rule.md]`
24. Chuẩn thông điệp commit (Conventional Commits) của dự án quy định ngôn ngữ viết commit là gì và có cho phép commit trực tiếp lên nhánh `main` không? `[dev_rule.md]`
25. Pipeline CI trong `.github/workflows/ci.yml` gồm tất cả bao nhiêu job chính (`detect-changes`, `security-scan`, `server-compile-and-lint`, `server-test`, `client-compile-and-build`, `ci-gate`)? `[ci.yml]`
26. Job `detect-changes` sử dụng `dorny/paths-filter@v3` để tách phạm vi thay đổi giữa `src/Server/**` và `src/Client/**` nhằm tối ưu hóa điều gì? `[ci.yml]`
27. Job `security-scan` chạy công cụ `gitleaks/gitleaks-action@v2` để quét lỗi bảo mật gì trong toàn bộ lịch sử Git? `[ci.yml]`
28. Trong job `server-compile-and-lint`, bước `Enforce 3-Tier Layering Boundaries (Pre-dev Rule 1)` tự động kiểm tra những vi phạm tham chiếu `.csproj` nào? `[ci.yml, predevrule.md]`
29. Job `server-test` trên GitHub Actions kiểm tra những gì đối với `GymManagement_Physical_Model.sql` và `init_docker_db.sql` bằng Python và Docker SQL Server tạm thời (ephemeral container)? `[ci.yml]`
30. Tại sao trong `ci.yml`, job `client-compile-and-build` phải chạy trên runner `windows-latest` thay vì `ubuntu-latest` như các job của Server? `[ci.yml]`
31. Hai file `Dockerfile` trong `src/Server/GymManagement.Server.Api/Dockerfile` và `src/Client/GymManagement.Web/Dockerfile` đóng gói những thành phần nào và có chứa SQL Server bên trong không? `[Dockerfile, docker-compose.prod.yml]`
32. Pipeline CD trong `.github/workflows/cd.yml` được kích hoạt (trigger) bởi những sự kiện nào (`push main`, `tags v*.*.*`, `workflow_dispatch`) và bỏ qua những thư mục nào (`paths-ignore`)? `[cd.yml]`
33. Các Docker Image sau khi build trong `cd.yml` được đẩy lên Registry nào (GHCR) và gắn những tag phiên bản nào (`latest`, `sha-...`, `v*.*.*`)? `[cd.yml]`
34. Quy trình phát hành bộ cài đặt `.exe` mới cho WinUI 3 Desktop App trên GitHub Releases được kích hoạt tự động như thế nào khi đẩy Git Tag? `[cd.yml, installer/*]`
35. Trong `GymManagement.Server.Api`, file `GymManagement.Server.Api.http` dùng để làm gì trong quá trình kiểm thử nhanh API cục bộ? `[GymManagement.Server.Api.http]`

### Bẫy cấu hình, Build & Vận hành CI/CD (Câu 36–50)
36. Tại sao file `GymManagement.Server.slnf` lại có thể bị lỗi `MSB5028` nếu đường dẫn project bên trong không khớp 100% với `GymManagement.sln`? `[GymManagement.Server.slnf, GymManagement.sln]`
37. Khi chạy `dotnet test` trong môi trường bị chặn quyền đọc `NuGet.Config` hoặc không có mạng, tại sao cần truyền cờ `--no-restore` và sự khác biệt khi chạy `dotnet test GymManagement.sln` trên Windows? `[dev_rule.md]`
38. Khi chạy script PowerShell `scripts/setup-docker-db.ps1` trên Windows PowerShell 5.1, tại sao file `.ps1` chứa ký tự tiếng Việt/emoji bắt buộc phải được lưu ở định dạng **UTF-8 with BOM**? `[setup-docker-db.ps1]`
39. Trong `docker-compose.prod.yml`, làm thế nào container `server-api` biết được container `mssql` đã thực sự sẵn sàng nhận kết nối trước khi khởi động Web API? `[docker-compose.prod.yml]`
40. Khi chạy `docker-compose.prod.yml` lần đầu tiên, container `mssql` tự động tạo database `GymManagementDb` hay người vận hành vẫn phải chạy script nạp bảng? `[docker-compose.prod.yml, init_docker_db.sql]`
41. Trong `DependencyInjection.cs`, nếu không cấu hình `ConnectionStrings:DefaultConnection` lẫn biến môi trường `ConnectionStrings__DefaultConnection`, hệ thống sẽ tự fallback về chuỗi kết nối cứng nào — điều này có nguy hiểm ở Production không? `[DependencyInjection.cs]`
42. Khi thay đổi mã nguồn ở `Server.Core` (ví dụ sửa DTO), tại sao cả `Server.Api`, `Client.Desktop` và `Client.Web` đều bị ảnh hưởng và cần kiểm tra build lại toàn bộ Solution? `[GymManagement.sln]`
43. Trong `.gitignore`, những thư mục và tệp nhạy cảm nào (như `bin/`, `obj/`, `.env`, `*.pfx`, `publish/`) đang được loại trừ để tránh làm phình repo hoặc lộ secret? `[.gitignore]`
44. Tại sao trong `cd.yml`, khi đẩy thay đổi chỉ nằm trong `Document/**` hoặc `**.md` lên nhánh `main` thì pipeline CD không chạy build lại Docker Image? `[cd.yml]`
45. Nếu một PR sửa code ở `src/Client/GymManagement.Desktop` làm gãy build trên Windows nhưng lập trình viên chỉ test `GymManagement.Server.slnf`, job nào trong `ci.yml` sẽ chặn PR đó trước khi merge? `[ci.yml]`
46. Khi đổi mật khẩu `MSSQL_SA_PASSWORD` trong Docker container `mssql` nhưng quên xóa Docker named volume `mssql_data`, tại sao mật khẩu mới không có hiệu lực? `[database_setup.md, docker-compose.prod.yml]`
47. Trong `MockApiClient.cs` (hơn 1.000 dòng) và `MockWebApiClient.cs`, dữ liệu mẫu khởi tạo cứng nằm trong bộ nhớ — rủi ro gì xảy ra nếu lập trình viên sửa DTO thật mà quên cập nhật Mock Client? `[MockApiClient.cs, MockWebApiClient.cs]`
48. Khi triển khai `GymManagement.Server.Api` sau Reverse Proxy hoặc Docker (chạy HTTP cổng 8080 nội bộ), middleware `app.UseHttpsRedirection()` có thể gây ra cảnh báo hoặc lỗi chuyển hướng nào nếu không cấu hình HTTPS port? `[Program.cs, Dockerfile]`
49. Trong `ci.yml`, job `ci-gate` đóng vai trò Quality Gate tổng hợp — điều kiện nào để `ci-gate` pass khi một trong hai phân hệ (`server` hoặc `client`) không thay đổi và bị skip? `[ci.yml]`
50. Trước khi đóng một task và mở Pull Request, 10 tiêu chí trong **Definition of Done (DoD)** tại Chương 7 của `dev_rule.md` yêu cầu những kiểm tra bắt buộc nào? `[dev_rule.md]`

---

## Phần 5: Quy định code

### Quy chuẩn đặt tên & Tổ chức file (Câu 1–15)
1. Chính sách song ngữ (Bilingual Language Policy) trong `dev_rule.md` quy định như thế nào về việc sử dụng **Tiếng Anh** vs **Tiếng Việt** cho tên biến/hàm, comment nghiệp vụ và commit message? `[dev_rule.md]`
2. Quy chuẩn đặt tên thư mục và tệp mã nguồn trong từng tầng (`Controllers`, `Services`, `Repositories`, `Configurations`, `DTOs`, `Entities`, `ViewModels`, `Dialogs`) theo Chương 3 của `dev_rule.md` là gì? `[dev_rule.md]`
3. Tất cả các Interface trong dự án (từ Service, Repository, Adapter đến Client API) phải tuân thủ quy tắc tiền tố nào (`I...`) và lớp cài đặt tương ứng đặt tên ra sao? `[dev_rule.md, Contracts/*]`
4. Đối với các phương thức bất đồng bộ (`async/await`), quy chuẩn đặt tên hậu tố (`...Async`) được áp dụng ở những tầng nào và có ngoại lệ nào (ví dụ Action trong Controller hoặc Event handler) không? `[dev_rule.md, Controllers/*]`
5. Quy tắc đặt tên các DTO yêu cầu và phản hồi (`...Request`, `...Response`, `...Dto`) trong `Server.Core/DTOs` được chuẩn hóa ra sao? `[dev_rule.md, DTOs/*]`
6. Quy tắc đặt tên biến cục bộ, tham số hàm (`camelCase`), private fields (`_camelCase`), hằng số (`PascalCase` hoặc `UPPER_SNAKE_CASE`) và properties (`PascalCase`) trong dự án là gì? `[dev_rule.md]`
7. Chương 3.6 của `dev_rule.md` quy định thứ tự sắp xếp thành viên bên trong một file C# (Fields $\rightarrow$ Constructors $\rightarrow$ Properties $\rightarrow$ Public Methods $\rightarrow$ Private Methods) như thế nào? `[dev_rule.md]`
8. Tại sao nhiều lớp Service, Controller và Entity trong dự án được đánh dấu từ khóa `sealed` (ví dụ `public sealed class Invoice`, `public sealed class AuthController`)? `[Invoice.cs, AuthController.cs, dev_rule.md]`
9. Trong thiết kế giao diện XAML của WinUI 3 (`GymManagement.Desktop`), quy chuẩn đặt tên `x:Name` cho control (ví dụ `Btn...`, `Txt...`, `Cmb...`) và tái sử dụng token màu sắc (`ColorTokens.xaml`) được quy định ra sao? `[Styles/ColorTokens.xaml, Views/*]`
10. Trong Blazor Server (`GymManagement.Web`), quy tắc tách code-behind/component giữa thư mục `Components/Pages/` (định tuyến `@page`) và `Components/Member/` hoặc `Components/PT/` (widget tái sử dụng) là gì? `[Components/*]`
11. Quy chuẩn đặt tên file test và phương thức test trong `tests/` tuân theo mẫu `MethodName_StateUnderTest_ExpectedBehavior` như thế nào? `[dev_rule.md, tests/*]`
12. Khi viết cấu hình EF Core Fluent API (`IEntityTypeConfiguration<T>`), quy chuẩn đặt tên Constraint (`PK_...`, `FK_...`, `UQ_...`, `IX_...`) phải khớp với tài liệu nào? `[GymManagement_Physical_Model.sql, Configurations/*]`
13. Quy tắc đặt tên Route URL trong các API Controller (chữ thường `kebab-case`, phiên bản `/api/v1/...`, danh từ số nhiều) được áp dụng như thế nào? `[Controllers/*]`
14. Khi định nghĩa các hằng số trạng thái nghiệp vụ (như `ACTIVE`, `LOCKED`, `FROZEN`, `PAID`, `REFUNDED`), dự án quy định dùng `Enum` hay chuỗi hằng số, và ánh xạ xuống SQL Server ra sao? `[Enums/*, dev_rule.md]`
15. Quy chuẩn sử dụng tính năng C# 12 & .NET 8 (như Primary Constructors, Collection Expressions `[]`, File-scoped namespaces, Nullable reference types `<Nullable>enable</Nullable>`) được áp dụng ở mức nào trong codebase? `[dev_rule.md, *.csproj]`

### Formatting, Linting, Error Handling & Testing (Câu 16–35)
16. Công cụ nào được chạy trong CI để bắt buộc chuẩn định dạng mã nguồn C# (`dotnet format GymManagement.sln --verify-no-changes`), và file cấu hình `.editorconfig` (nếu có) kiểm soát những quy tắc gì? `[dev_rule.md, ci.yml]`
17. Nguyên tắc **KISS, YAGNI, DRY, SOLID** và **Guard Clauses / Fail-Fast** (tránh `if-else` lồng sâu) được thể hiện cụ thể như thế nào trong các Service như `BillingService` và `PtService`? `[dev_rule.md, BillingService.cs]`
18. Quy tắc **Zero Hardcoded Secrets** trong Chương 2 của `dev_rule.md` cấm tuyệt đối việc đưa những thông tin nào vào code C#? `[dev_rule.md]`
19. Cấu trúc phản hồi API chuẩn (`ApiResponse<T>`) và phản hồi lỗi (`ApiErrorResponse`) chứa những trường JSON nào (`Success`, `Data`, `ErrorCode`, `Message`, `Errors`)? `[ApiResponse.cs, Program.cs]`
20. Hệ thống phân loại các **Domain Exceptions** trong `Server.Core/Exceptions` (ví dụ `NotFoundException`, `BusinessRuleException`, `UnauthorizedException`, `ValidationException`) tương ứng với những HTTP Status Code nào trong `GlobalExceptionHandlingMiddleware`? `[Exceptions/*, GlobalExceptionHandlingMiddleware.cs]`
21. Tại sao các Service trong `Server.Core` chỉ được phép ném Domain Exception thay vì trả về trực tiếp `IActionResult` hay `HttpStatusCode`? `[dev_rule.md]`
22. Quy tắc sử dụng `CancellationToken` xuyên suốt từ Controller $\rightarrow$ Service $\rightarrow$ Repository $\rightarrow$ EF Core `SaveChangesAsync` bắt buộc phải tuân thủ như thế nào? `[Contracts/*, Controllers/*]`
23. Quy chuẩn **Test-Alongside** và mô hình **Arrange - Act - Assert (AAA)** trong Chương 6 của `dev_rule.md` yêu cầu cấu trúc một bài Unit Test mẫu ra sao? `[dev_rule.md, UnitTests/*]`
24. Thư viện kiểm thử nào được sử dụng trong `tests/` (`xUnit`, `Moq`, `FluentAssertions`), và mục tiêu độ phủ code (Code Coverage) tối thiểu đặt ra trong `dev_rule.md` là bao nhiêu? `[dev_rule.md, GymManagement.Server.UnitTests.csproj]`
25. Khi viết XML Documentation Comments (`/// <summary>`) cho Interface, Entity và Public Methods, dự án quy định viết bằng ngôn ngữ nào và mức độ chi tiết ra sao? `[Contracts/*, Entities/*]`
26. Quy tắc kiểm soát luồng dữ liệu đầu vào (`ArgumentNullException.ThrowIfNull`, `ArgumentException.ThrowIfNullOrWhiteSpace`) được áp dụng ở đầu phương thức của các Service và Client như thế nào? `[MockApiClient.cs, BillingService.cs]`
27. Khi viết các truy vấn EF Core chỉ phục vụ đọc dữ liệu báo cáo hoặc danh sách (`GetAllAsync`, `FindAsync`), quy chuẩn sử dụng `.AsNoTracking()` được áp dụng ra sao để tối ưu bộ nhớ? `[GenericRepository.cs]`
28. Trong các Dialog và ViewModel của WinUI 3, quy định xử lý `async` command (`[RelayCommand]` từ `CommunityToolkit.Mvvm`) và hiển thị trạng thái loading (`IsBusy`) như thế nào để tránh đóng băng UI? `[ViewModels/*]`
29. Quy tắc Logging bằng `ILogger<T>` (ví dụ trong `GlobalExceptionHandlingMiddleware` và `UnitOfWork`) quy định không được log những dữ liệu nhạy cảm nào (mật khẩu, JWT token)? `[GlobalExceptionHandlingMiddleware.cs, UnitOfWork.cs]`
30. Trong `Controllers`, việc trích xuất thông tin người dùng đang đăng nhập (`UserName`, `Role`) từ `User.Claims` được thực hiện qua helper nào của `ApiControllerBase` thay vì lặp lại code ở từng Action? `[ApiControllerBase.cs]`
31. Quy tắc **Boy Scout Rule** trong `dev_rule.md` khuyến khích lập trình viên làm gì khi chạm vào một file code cũ có mùi code (code smell)? `[dev_rule.md]`
32. Khi viết biểu thức điều kiện và Lambda trong C# (Chương 3.8 của `dev_rule.md`), những quy tắc nào về độ phức tạp điều kiện hoặc tránh side-effect trong LINQ được đặt ra? `[dev_rule.md]`
33. Đối với các chuỗi ngày tháng truyền qua JSON API giữa Client và Server, hệ thống chuẩn hóa sử dụng kiểu `DateOnly`, `TimeOnly` hay `DateTime` (ISO-8601 UTC)? `[DTOs/*]`
34. Khi viết bài kiểm thử cho Controller trong `GymManagement.Server.ApiTests`, dự án dùng `WebApplicationFactory<Program>` (Integration test thật qua HTTP pipeline) hay mock Controller trực tiếp? `[ApiPipelineTests.cs, JwtAuthenticationTests.cs]`
35. Trong `GymManagement.Server.DataTests`, `TestGymDbContext` và các bài test `UnitOfWorkTests` kiểm chứng tính năng Rollback Transaction như thế nào? `[TestGymDbContext.cs, UnitOfWorkTests.cs]`

### Bẫy kỹ thuật, Anti-patterns & Lưu ý ngầm ("Gotchas") (Câu 36–50)
36. **Bẫy `ApiResponse<T>` vs tài liệu thiết kế:** Trong tài liệu thiết kế cũ có nhắc trường `timestamp` ở `ApiResponse` và `details` (mảng) ở `ApiErrorResponse`, nhưng code thực tế dùng `ErrorCode` và `Errors` (dictionary) — lập trình viên mới cần bám theo chuẩn nào khi viết Client mới? `[ApiResponse.cs]`
37. **Bẫy Entity Alias Properties:** Nếu một lập trình viên mới dùng `paid_at` hoặc `created_at` (chữ thường có gạch dưới) bên trong biểu thức LINQ `.Where(i => i.paid_at == ...)` gửi xuống EF Core, điều gì sẽ xảy ra khi chúng đã bị `builder.Ignore(...)` trong Fluent API? `[Invoice.cs, InvoiceConfiguration.cs]`
38. **Bẫy `DateOnly` trong .NET 8 & SQL Server:** Khi ánh xạ `DateOnly` giữa C# và SQL Server (`DATE`) hoặc serialize JSON, có điểm lưu ý nào khi so sánh với `DateTime.UtcNow` vs giờ địa phương Việt Nam (`UTC+7`)? `[BillingService.cs, CheckInService.cs]`
39. **Bẫy `decimal` vs `int` cho tiền tệ:** Tại sao tuyệt đối không được khai báo biến hoặc DTO chứa tiền VNĐ bằng kiểu `int` hoặc `double`/`float` mà bắt buộc dùng `decimal`? `[Invoice.cs, PackagePlan.cs]`
40. **Bẫy `async void` trong WinUI 3 / Blazor:** Ngoại trừ Event Handler giao diện (`Click`, `Loaded`), tại sao việc dùng `async void` trong ViewModel hoặc Service lại là một anti-pattern nguy hiểm gây crash app không bắt được bằng `try/catch`? `[Views/*, ViewModels/*]`
41. **Bẫy Memory Leak trên Blazor Server & WinUI 3:** Khi đăng ký sự kiện (ví dụ `FrameArrived` của `ICameraCaptureService` hoặc timer trong `NotificationBell.razor`), tại sao bắt buộc phải implement `IDisposable`/`IAsyncDisposable` để hủy đăng ký sự kiện? `[CameraCaptureService.cs, NotificationBell.razor]`
42. **Bẫy `HttpClient` trong `.NET`:** Tại sao không được khởi tạo `new HttpClient()` liên tục trong vòng lặp hoặc trong từng hàm gọi API, mà phải dùng `IHttpClientFactory` (`AddHttpClient`) ở Server/Web và `Singleton HttpClient` ở Desktop? `[DependencyInjection.cs, Program.cs, App.xaml.cs]`
43. **Bẫy `DbContext` Thread-Safety:** Vì `GymDbContext` là `Scoped` và **không thread-safe**, điều gì sẽ xảy ra nếu lập trình viên dùng `Task.WhenAll(...)` để chạy song song nhiều truy vấn trên cùng một `IUnitOfWork` trong một Service? `[UnitOfWork.cs, GymDbContext.cs]`
44. **Bẫy EF Core Tracking khi Update:** Khi lấy một Entity bằng hàm không tracking (hoặc tạo đối tượng mới chỉ gán Id) rồi gọi `_unitOfWork.Repository<T>().Update(entity)`, lỗi gì có thể xảy ra nếu trước đó cùng Entity có cùng khóa chính đã được load vào `ChangeTracker`? `[GenericRepository.cs]`
45. **Bẫy `SingleOrDefaultAsync`:** Trong `GenericRepository.cs`, hàm `FindSingleOrDefaultAsync` ném lỗi `InvalidOperationException` nếu có từ 2 bản ghi trở lên khớp điều kiện — những chỗ nào từng gặp lỗi này nếu dữ liệu không có Unique Constraint? `[GenericRepository.cs, MemberService.cs]`
46. **Bẫy `StringComparison` & Tiếng Việt có dấu:** Khi tìm kiếm tên hội viên hoặc mã hóa đơn (`SearchMembersAsync`), việc so sánh chuỗi trên C# vs SQL Server Collation có nhạy cảm với chữ hoa/thường và dấu tiếng Việt không? `[MemberService.cs]`
47. **Bẫy `Navigation` giữa các trang trên WinUI 3:** Nếu mở một `ContentDialog` mới trên WinUI 3 khi đã có một `ContentDialog` khác đang mở (hoặc thiếu `XamlRoot`), ứng dụng Desktop sẽ văng lỗi gì? `[Dialogs/*, MembersPage.xaml.cs]`
48. **Bẫy `Role` Claims trên JWT:** Tại sao trong `Program.cs` phải cấu hình rõ `RoleClaimType = ClaimTypes.Role`, và điều gì xảy ra nếu `AuthService` ghi claim tên `"role"` nhưng Middleware lại đọc `http://schemas.microsoft.com/ws/2008/06/identity/claims/role`? `[Program.cs, AuthService.cs]`
49. **Bẫy `dotnet format` trong CI:** Những lỗi nhỏ nào như thừa `using`, sai thụt lề 4 spaces, thiếu dòng trống cuối file, hoặc dùng `var` sai quy chuẩn có thể khiến PR bị đánh trượt ở bước `server-compile-and-lint`? `[ci.yml, dev_rule.md]`
50. **Bẫy ranh giới phụ thuộc chéo giữa các Service:** Nếu `MemberService` inject `IBillingService` và `BillingService` lại inject ngược `IMemberService`, lỗi `Circular Dependency` sẽ làm crash DI Container ngay khi khởi động — dự án ngăn chặn vòng lặp này bằng quy tắc gì? `[Program.cs, Services/*]`
