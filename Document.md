# SỔ TAY VẤN ĐÁP ĐỒ ÁN TOÀN DIỆN (DEFENSE MASTER HANDBOOK)
# HỆ THỐNG QUẢN LÝ PHÒNG TẬP THỂ THAO (GYM MANAGEMENT SYSTEM)

> **Tài liệu tham chiếu mã nguồn:** [`Document/init_docker_db.sql`](init_docker_db.sql) | [`Document/predevrule.md`](predevrule.md) | [`Document/dev_rule.md`](dev_rule.md) | [`Document/dev_mapping.md`](dev_mapping.md) | [`.github/workflows/ci.yml`](../.github/workflows/ci.yml)

---

## LỜI MỞ ĐẦU: ĐỊNH VỊ TÂM LÝ GIẢNG VIÊN & TIÊU CHÍ ĐÁNH GIÁ
Thầy chấm đồ án theo tư duy **Kỹ sư Phần mềm (Software Engineer)**:
1. **Không chấm học vẹt cú pháp C#:** C#/.NET chỉ là phương tiện. Mục tiêu là phương pháp luận giải quyết bài toán thực tế.
2. **Cực kỳ dị ứng với "Code do AI sinh mà bản thân không hiểu":** Thầy sẽ soi kỹ mối nối, luồng dữ liệu, cách debug và bảo mật API.
3. **Trọng tâm đánh giá:** 
   * Lược đồ CSDL & Quy trình nghiệp vụ phối hợp lớn (End-to-End).
   * Kiến trúc phần mềm (C4 Container, Module, Mối nối API, ORM).
   * Quy trình kiểm thử (Unit test, CI Pipeline, đo lường chất lượng).
   * Khả năng làm việc nhóm trên Git & Docker.

---

# PHẦN 1: KỊCH BẢN DEMO SẢN PHẨM CHUẨN ĐỒNG HỒ 7 PHÚT (KHÔNG SỢ LỐ GIỜ)

> **Chiến lược kiểm soát thời gian (Timeboxing):** Thầy khống chế thời gian demo tối đa **khoảng 7 phút**. Nếu nói lan man sẽ bị thầy ngắt lời giữa chừng; nếu chỉ bấm chuột lướt qua thì thầy sẽ nghĩ "code AI không hiểu gì". 
> Kịch bản dưới đây được **căn chỉnh chính xác 6 phút 45 giây** (dành 15 giây đệm an toàn), chia thành 6 mốc nhịp nhàng: **Mỗi thao tác click chuột đều đi kèm 1 câu chốt kỹ thuật ngầm (Under the Hood)**. Dù bạn nói nhanh thì thời lượng thực tế sẽ rơi vào khoảng **5 phút 30 giây đến 6 phút 15 giây** — hoàn toàn chuẩn chỉ!

---

### 1.1. Chuẩn bị sẵn trước khi bấm giờ (0 giây)
1. **Docker:** Container `mssql` (SQL Server 2022) cổng `1433` đang chạy.
2. **Backend API:** Chạy ngầm tại `http://localhost:5000` (mở sẵn 1 tab Swagger `/swagger`).
3. **Màn hình chia đôi:**
   * **Nửa trái:** Desktop WinUI 3 (`GymManagement.Desktop`) ở trang Dashboard Lễ tân.
   * **Nửa phải:** Trình duyệt Web Blazor (`GymManagement.Web`), bấm `F12` ở chế độ Phone di động.

---

### 1.2. Kịch bản Bấm Giờ Chi Tiết (Timeline: 0:00 - 6:45)

```
[0:00] ──(45s)── [0:45] ──(1m30s)── [2:15] ──(1m30s)── [3:45] ──(1m15s)── [5:00] ──(1m15s)── [6:15] ──(30s)── [6:45]
 Khởi động &       Quầy POS:         Cổng Hội viên:      Cổng PT: Dạy,        Camera Check-in:    Báo cáo BI &
 Tuyên ngôn C4     ACID Transaction  QR động HMAC 60s    InBody Time-series   Green & Red Test    Kết luận chốt
```

---

#### ⏱️ MỐC 1 (0:00 – 0:45) | 45 giây: Khởi Động & Tuyên Ngôn Kiến Trúc Kép
* **Thao tác:** Đứng thẳng, chỉ tay vào 2 cửa sổ Desktop và Web đang mở song song.
* **Lời thoại chốt:**
  > *"Kính thưa thầy, hệ thống Gym Management giải quyết trọn vẹn bài toán vận hành phòng gym qua mô hình kiến trúc kép: 
  > Tại quầy tiếp tân, nhóm em chọn **WinUI 3 trên Windows App SDK (mô hình MVVM)** để xử lý mượt mà tác vụ phần cứng máy in và camera quét mã liên tục. 
  > Đối với Hội viên và PT, nhóm em chọn **Blazor Server (.NET 8)** responsive trên di động để họ tự phục vụ mọi lúc mọi nơi. 
  > Hai khối giao diện này hoàn toàn độc lập, nhưng đồng bộ thời gian thực qua **Backend ASP.NET Core API** và CSDL **SQL Server 2022** trên Docker."*
* **Ý nghĩa:** Trả lời ngay câu hỏi *"Tại sao vừa làm Desktop vừa làm Web?"*, khẳng định có tư duy kiến trúc ngay từ giây đầu tiên.

---

#### ⏱️ MỐC 2 (0:45 – 2:15) | 1 phút 30 giây: Quầy POS: Tiếp Nhận, VietQR & Giao Dịch ACID
* **Thao tác trên Desktop (WinUI 3):**
  1. Vào `Hội viên` $\rightarrow$ `Tiếp nhận mới`: Nhập Tên, SĐT, chọn gói "VIP kèm PT".
  2. Bấm `Sang POS Thu tiền` $\rightarrow$ Chọn phương thức `VietQR` $\rightarrow$ Hiện mã QR động.
  3. Bấm `Xác nhận thanh toán` $\rightarrow$ Hiện preview hóa đơn in nhiệt K80.
* **Lời thoại chốt:**
  > *"Tại quầy, lễ tân nhập thông tin khách. Client gửi DTO lên API, mật khẩu được băm bằng **BCrypt** trước khi ghi vào bảng `[User]`. 
  > Khi sang POS, hệ thống gọi `IVietQrAdapter` để sinh mã **VietQR động chuẩn NAPAS 247** kèm mã hóa đơn duy nhất `InvoiceCode`. 
  > Khi bấm xác nhận, đây là một **Giao dịch ACID** do **Unit of Work** quản lý: Cùng lúc cập nhật `Invoice` sang `PAID`, kích hoạt `MemberSubscription` sang `ACTIVE`, tự tính ngày hết hạn `EndDate` và nạp số buổi tập. Nếu 1 bước lỗi, hệ thống Rollback 100% để chống sai lệch sổ cái. Hóa đơn K80 được render qua hộp thoại `ReceiptPreviewDialog` kế thừa `ContentDialog` tách biệt trong WinUI 3."*
* **Ý nghĩa:** Bắn ra các từ khóa then chốt: **BCrypt**, **Adapter NAPAS**, **Giao dịch ACID**, **Unit of Work**, **ContentDialog / MVVM**.

---

#### ⏱️ MỐC 3 (2:15 – 3:45) | 1 phút 30 giây: Cổng Hội Viên: Mã QR Động 60s & Đặt Lịch PT 1-1
* **Thao tác trên Web (Blazor di động):**
  1. Đăng nhập tài khoản Hội viên vừa tạo $\rightarrow$ Mở `Thẻ tập số`.
  2. Vào `Đặt lịch PT` $\rightarrow$ Chọn ca sáng mai `08:00 - 09:00` $\rightarrow$ Bấm `Xác nhận đặt lịch`.
* **Lời thoại chốt:**
  > *"Chuyển sang góc nhìn hội viên trên di động: Khách đăng nhập bằng **JWT Token (Role Member)**. 
  > Thẻ tập số lập tức hiển thị trạng thái `ACTIVE`. **Điểm mấu chốt về an ninh:** Mã QR này được sinh từ **Token động kèm Timestamp và mã hóa băm HMAC SHA-256**, tự xoay vòng mỗi 60 giây. Nếu khách chụp màn hình gửi bạn bè thì sau 60 giây mã đó sẽ vô giá trị, triệt tiêu nạn đi tập chui. 
  > Khi hội viên vào đặt lịch, hệ thống chỉ lọc các ca có `is_Booked = 0` từ bảng `PTAvailability`. Bấm đặt ca $\rightarrow$ Hệ thống chuyển `is_Booked = 1`, tạo dòng `PTTrainingSession: SCHEDULED`, và gửi thông báo vào bảng `Notification` cho PT."*
* **Ý nghĩa:** Chứng minh giải thuật **HMAC SHA-256 Token 60s chống gian lận** và cơ chế cập nhật trạng thái liên bảng.

---

#### ⏱️ MỐC 4 (3:45 – 5:00) | 1 phút 15 giây: Cổng PT: Lịch Dạy, Nghiệm Thu & InBody Time-Series
* **Thao tác trên Web (Tab PT):**
  1. Đăng nhập PT $\rightarrow$ Thấy thông báo ở icon quả chuông $\rightarrow$ Mở thời khóa biểu thấy ca `08:00` đã được book.
  2. Bấm vào ca tập $\rightarrow$ Nhập số đo InBody (Cân nặng, Cơ, Mỡ) $\rightarrow$ Bấm `Hoàn tất ca dạy`.
* **Lời thoại chốt:**
  > *"Chuyển sang Huấn luyện viên PT: Quả chuông hiển thị số thông báo chưa đọc, truy vấn này chạy cực nhanh nhờ **Index B-Tree `IX_Notification_UserName_IsRead`**. 
  > PT thấy ca dạy đã được lên lịch. Dạy xong, PT cập nhật giáo án và nhập chỉ số InBody. Hệ thống tự động tính chỉ số **BMI** và lưu vào bảng `MemberBodyMetric`. Em thiết kế bảng này tách rời dạng **chuỗi thời gian (Time-series data)** để vẽ biểu đồ theo dõi tiến độ giảm mỡ qua từng tháng. 
  > Bấm 'Hoàn tất' $\rightarrow$ Ca tập chuyển sang `COMPLETED`, đồng thời **tự động trừ 1 buổi tập PT** của khách hàng."*
* **Ý nghĩa:** Chứng minh hiểu sâu về **Index B-Tree tối ưu đếm**, thiết kế bảng **Time-series**, và sự liên kết trừ buổi tập.

---

#### ⏱️ MỐC 5 (5:00 – 6:15) | 1 phút 15 giây: Camera Check-In Quầy: Thử Nghiệm Đúng & Cố Tình Thử Sai
* **Thao tác trên Desktop (WinUI 3):**
  1. Mở trang `CheckInCounterPage` (chế độ Kiosk).
  2. **Thao tác 1 (Quét đúng):** Đưa mã QR trên điện thoại vào webcam $\rightarrow$ Âm thanh *Bíp*, chớp **Đèn Xanh: "Hợp lệ - Chào mừng"** $\rightarrow$ Số buổi tập giảm đi 1.
  3. **Thao tác 2 (Chủ động quét sai/vi phạm):** Đưa mã quét lại ngay lập tức (hoặc quét mã hết hạn) $\rightarrow$ Chớp **Đèn Đỏ: "Từ chối - Gói tập đang bảo lưu / Quét trùng lặp"**.
* **Lời thoại chốt:**
  > *"Em quay lại quầy lễ tân với màn hình Check-in Kiosk tự động nhận diện webcam qua thư viện ZXing dưới 100 mili-giây. 
  > **Trường hợp 1:** Quét mã hợp lệ, Backend kiểm tra đủ 4 điều kiện (Active, còn hạn, còn buổi, không bảo lưu) $\rightarrow$ Bật **Đèn Xanh**, trừ 1 lượt tập và ghi `CheckInLog: ALLOWED`. 
  > **Trường hợp 2 (Em xin chủ động thử nghiệm vi phạm):** Em cố tình quét trùng lặp hoặc quét thẻ bị đóng băng `FROZEN` $\rightarrow$ Hệ thống lập tức bật **Đèn Đỏ cảnh báo** và ghi `CheckInLog: DENIED` kèm lý do. 
  > Việc vẫn lưu log khi bị từ chối giúp phòng gym phát hiện các nỗ lực dùng thẻ lậu để xử lý tại cửa."*
* **Ý nghĩa:** Cú hích quyết định! **Chủ động thử sai (Negative Test)** chứng minh bạn làm chủ 100% phần mềm, không sợ lỗi, tư duy thực tế.

---

#### ⏱️ MỐC 6 (6:15 – 6:45) | 30 giây: Báo Cáo BI Doanh Thu & Câu Kết Quyết Định
* **Thao tác trên Desktop:** Bấm mở trang `Báo cáo Thống kê` $\rightarrow$ Thấy số liệu tiền và lượt check-in vừa rồi đã nhảy lên biểu đồ.
* **Lời thoại chốt hạ:**
  > *"Toàn bộ doanh thu vừa thu và lượt check-in vừa quét đã được tổng hợp tức thì lên màn hình **Báo cáo BI** để quản trị viên theo dõi theo thời gian thực. 
  > Hệ thống vận hành trơn tru, khép kín, phân tách DTO sạch sẽ và bảo đảm toàn vẹn dữ liệu qua Unit of Work. 
  > Đúng 6 phút 45 giây, em xin kết thúc phần demo sản phẩm và sẵn sàng trả lời các câu hỏi chuyên sâu của thầy ạ!"*

---

### 1.3. Nhớ Nằm Lòng "Quy Tắc 3 KHÔNG" Khi Demo
1. **KHÔNG bấm chuột trong im lặng:** Tay bấm đến đâu, miệng giải thích nghiệp vụ và luồng kỹ thuật ngầm đến đó.
2. **KHÔNG giải thích vụn vặt UI:** Đừng nói *"Chỗ này em dùng màu xanh, chỗ kia em bo góc tròn"*. Thầy muốn nghe: *"Chỗ này em dùng MVVM tách ViewModel + Dialog tái sử dụng, chỗ kia em dùng Transaction ACID"*.
3. **KHÔNG chờ thầy nhắc chuyển cảnh:** Cứ hết 1 phân hệ là chủ động nói: *"Bây giờ em chuyển sang..."* để giữ nhịp thuyết trình chủ động của một kỹ sư!

---

---

# PHẦN 2: BẢN ĐỒ 10 BẢNG CSDL (ĐỐI PHÓ VIỆC CHỌN NGẪU NHIÊN 1 BẢNG)

Thầy dặn: *"Mở CSDL ra xem... bảng này phục vụ chức năng nào, quy trình nghiệp vụ của nó ra sao?"*

```mermaid
erDiagram
    Role ||--o{ User : "phân quyền (1:N)"
    User ||--o{ MemberSubscription : "sở hữu gói (1:N)"
    PackagePlan ||--o{ MemberSubscription : "danh mục gói (1:N)"
    MemberSubscription ||--o{ Invoice : "thanh toán (1:N)"
    MemberSubscription ||--o{ CheckInLog : "quét vào cổng (1:N)"
    User ||--o{ PTAvailability : "PT mở lịch rảnh (1:N)"
    User ||--o{ PTTrainingSession : "PT phụ trách (1:N)"
    User ||--o{ PTTrainingSession : "Hội viên tham gia (1:N)"
    PTTrainingSession ||--o| MemberBodyMetric : "chỉ số sau ca (1:1)"
    User ||--o{ Notification : "nhận thông báo (1:N)"
```

### 2.1. Ma trận ánh xạ 10 Bảng CSDL
| STT | Bảng CSDL | Use Case (Phân hệ) | Màn hình Giao diện (UI) | Tác nhân chính |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `Role` | UC01, UC07 | `StaffManagementPage` (Desktop) | Super Admin |
| 2 | `[User]` | UC01, UC02, UC04, UC07 | `LoginPage`, `MembersPage` (Desktop/Web) | Toàn bộ tác nhân |
| 3 | `PackagePlan` | UC07, UC02 | `PackageCatalogPage` (Desktop), Web Portal | Super Admin, Lễ tân |
| 4 | `MemberSubscription` | UC02, UC03, UC09 | `MembersPage` (Desktop), `Profile` (Web) | Lễ tân, Hội viên |
| 5 | `Invoice` | UC05, UC06 | `PosBillingPage`, `ReceiptPreviewDialog` | Thu ngân, Quản lý |
| 6 | `CheckInLog` | UC03, UC06 | `CheckInCounterPage` (Desktop) | Lễ tân |
| 7 | `PTAvailability` | UC08.1, UC10.1 | `PtSchedulePage` (Web), `BookPtPage` (Web) | Huấn luyện viên PT |
| 8 | `PTTrainingSession` | UC04, UC08, UC10 | `PtSessionDetailPage` (Web), `MemberSessions` | PT, Hội viên |
| 9 | `MemberBodyMetric` | UC08.2, UC09 | `InBodyProgressPage` (Web Portal) | PT, Hội viên |
| 10 | `Notification` | UC02, UC04, UC05, UC10 | `NotificationBell.razor` (Web/Desktop) | Toàn bộ tác nhân |

---

### 2.2. Phân tích Chi tiết Từng Bảng (10/10 Bảng)

---

#### ⭐ BẢNG 1: `Role` (Phân quyền Vai trò)
* **Ý nghĩa & Khóa:** 
  * Định nghĩa 4 nhóm quyền hạn truy cập: `SUPERADMIN`, `ADMIN` (Lễ tân/Thu ngân), `PT` (Huấn luyện viên), `MEMBER` (Hội viên).
  * `PK`: `RoleID` (`VARCHAR(10)`).
* **Phục vụ chức năng nào?**
  * **UC01 (Đăng nhập & Phân quyền truy cập):** Màn hình `LoginPage` (Desktop/Web).
  * **UC07.1 (Tạo tài khoản & Phân quyền nhân sự):** Màn hình `StaffManagementPage` (Desktop).
* **Phục vụ như thế nào (Cơ chế kỹ thuật)?**
  * *Khi Đăng nhập (UC01):* Sau khi xác thực thành công trong `AuthService.LoginAsync`, hệ thống lấy `user.RoleId` (khóa ngoại trỏ sang `Role`), chuẩn hóa qua `NormalizeRole(user.RoleId)` thành `"SuperAdmin"`, `"Admin"`, `"PT"`, hoặc `"Member"`, rồi nạp vào `ClaimTypes.Role` trong danh sách `var claims = new List<Claim>` tại hàm `GenerateJwtToken` (`AuthService.cs`). Sau khi ký HMAC-SHA256 thành chuỗi JWT gửi về Client, mỗi request tiếp theo gửi lên sẽ được `AddJwtBearer` (`Program.cs`, cấu hình `RoleClaimType = ClaimTypes.Role`) giải mã lại để kiểm tra Policy (`AdminOnly`, `PtOnly`, `MemberOnly`). Đồng thời Client dựa vào `LoginResponse.Role` (hoặc `ClaimsPrincipal` trong `CustomAuthenticationStateProvider` trên Web Blazor) để điều hướng đúng không gian làm việc.
  * *Khi Tạo tài khoản nhân sự (UC07.1):* Super Admin mở modal thêm nhân viên, chọn chức vụ trong ComboBox. Hệ thống đọc danh sách từ bảng `Role` để render dropdown, đồng thời kiểm tra tính hợp lệ của `RoleID` qua khóa ngoại `FK_User_Role` trước khi ghi vào CSDL.
* **Câu hỏi xoáy:** *"Sao không dùng Enum số nguyên trong code C# mà phải tạo bảng trong CSDL?"*
  * $\rightarrow$ **Đáp án:** *"Dạ để đảm bảo tính **Toàn vẹn tham chiếu (Referential Integrity)** thông qua Foreign Key với bảng `[User]`. CSDL sẽ tự động từ chối nếu có ai cố tình INSERT một tài khoản có Role rác không hợp lệ."*

---

#### ⭐ BẢNG 2: `[User]` (Tài khoản & Người dùng)
* **Ý nghĩa & Khóa:**
  * Quản lý hồ sơ định danh duy nhất của toàn bộ nhân viên và hội viên trong phòng gym.
  * `PK`: `UserName` (`VARCHAR(10)`); `FK`: `RoleID` $\rightarrow$ `Role(RoleID)`.
  * Thuộc tính đắt giá: `PasswordHash` (`VARCHAR(255)` lưu mã băm BCrypt); `FullName` (`NVARCHAR(50)` hỗ trợ tiếng Việt có dấu); `Status` (`ACTIVE`, `BLOCKED`).
* **Phục vụ chức năng nào?**
  * **UC01:** Đăng nhập và xác thực danh tính.
  * **UC02.1 & UC02.2:** Tiếp nhận đăng ký hội viên mới và cập nhật hồ sơ khách hàng.
  * **UC04.1 & UC04.4:** Quản lý hồ sơ chuyên môn PT và phân công PT phụ trách.
  * **UC07.1 & UC07.3:** Quản trị tài khoản nhân viên và khóa/mở khóa tài khoản.
* **Phục vụ như thế nào (Cơ chế kỹ thuật)?**
  * *Xác thực đăng nhập (UC01):* Hàm `LoginAsync` trong `AuthService.cs` truy vấn bảng `[User]` theo `UserName` hoặc `Email`, kiểm tra `Status` (nếu `LOCKED` $\rightarrow$ chặn báo khóa; khác `ACTIVE` $\rightarrow$ từ chối). Sau đó gọi `BCrypt.Verify(request.Password, user.PasswordHash)`. Nếu sai mật khẩu, hệ thống ném `UnauthorizedAccessException` và trả về `401 Unauthorized`.
  * *Tiếp nhận hội viên (UC02.1) & Nhân sự (UC07.1):* Tiếp nhận DTO từ form giao diện, kiểm tra trùng SĐT/Email, băm mật khẩu qua `BCrypt.HashPassword(...)`, thực thi `INSERT INTO [User]` với `Status = 'ACTIVE'`, `created_at = GETDATE()`.
  * *Khóa tài khoản (UC07.3):* Khi nhân viên nghỉ việc hoặc hội viên vi phạm nội quy, Admin bấm khóa $\rightarrow$ Hệ thống cập nhật `Status = 'LOCKED'` (hoặc khóa qua `SetUserStatusAsync`) trên bảng `[User]` để thu hồi quyền đăng nhập ở lần xác thực tiếp theo.
* **Câu hỏi xoáy:** *"Tại sao em không tách làm 3 bảng: `Admin`, `PT`, `Member`?"*
  * $\rightarrow$ **Đáp án:** *"Dạ để **tối ưu hóa luồng xác thực đăng nhập duy nhất (Single Authentication Pipeline)**. API chỉ cần truy vấn đúng 1 bảng duy nhất khi người dùng đăng nhập, tránh lặp lại các cột chung (Họ tên, SĐT, PasswordHash), và giúp việc luân chuyển vai trò nhân sự cực kỳ linh hoạt mà không phải di chuyển dữ liệu giữa các bảng."*

---

#### ⭐ BẢNG 3: `PackagePlan` (Danh mục Gói tập)
* **Ý nghĩa & Khóa:**
  * Bảng giá và chính sách quyền lợi của phòng gym (như bảng thực đơn dịch vụ).
  * `PK`: `PlanId` (`VARCHAR(10)`).
  * Thuộc tính đắt giá: `DurationDays` (Số ngày hiệu lực); `Price` (`DECIMAL(19, 0)`); `is_PtIncluded` (Cờ có PT kèm không); `TotalPtSessions` (Số buổi PT tối đa); `is_Active` (Cờ kinh doanh).
* **Phục vụ chức năng nào?**
  * **UC07.2 (Quản lý danh mục gói tập):** Thêm mới, chỉnh sửa giá, ngừng kinh doanh gói tập.
  * **UC02.1 & UC02.3 (Bán gói & Gia hạn gói):** Lấy thông tin quyền lợi gói để đăng ký cho khách.
  * **UC05.1 (Thu ngân POS):** Cung cấp đơn giá để tự động tính tiền trên hóa đơn.
* **Phục vụ như thế nào (Cơ chế kỹ thuật)?**
  * *Hiển thị bảng giá (Web/Desktop):* Giao diện gọi API `GetActivePlansAsync`, hệ thống chạy `SELECT * FROM PackagePlan WHERE is_Active = 1` để hiển thị menu các gói tập còn đang mở bán cho khách lựa chọn.
  * *Tự động tính quyền lợi hợp đồng (UC02.1 & UC05.1):* Khi lễ tân chọn 1 gói (`PlanId`), hệ thống đọc các thuộc tính của gói đó:
    * Lấy `Price` nạp vào `TotalAmount` của hóa đơn `Invoice`.
    * Lấy `DurationDays` để tự động cộng ngày: `EndDate = StartDate.AddDays(plan.DurationDays)`.
    * Lấy `MaxCheckInSessions` và `TotalPtSessions` để nạp số buổi tập ban đầu vào bảng `MemberSubscription`.
  * *Ngừng kinh doanh gói (UC07.2):* Khi bỏ 1 gói tập, hệ thống chạy `UPDATE PackagePlan SET is_Active = 0 WHERE PlanId = @id` (Xóa mềm), giúp các hợp đồng cũ đã ký trong lịch sử không bị lỗi ràng buộc.
* **Câu hỏi xoáy:** *"Tại sao bảng này không lưu ngày bắt đầu và kết thúc gói tập của khách?"*
  * $\rightarrow$ **Đáp án:** *"Dạ vì đây là **bảng danh mục dùng chung**. Ngày bắt đầu và kết thúc cụ thể của từng khách hàng phải lưu ở bảng hợp đồng `MemberSubscription`."*

---

#### ⭐ BẢNG 4: `MemberSubscription` (Hợp đồng Gói tập - Trái tim hệ thống)
* **Ý nghĩa & Khóa:**
  * Quản lý hợp đồng dịch vụ cụ thể của từng hội viên sau khi mua gói.
  * `PK`: `SubscriptionId` (`VARCHAR(10)`); `FK`: `UserName` $\rightarrow$ `[User]`, `PlanId` $\rightarrow$ `PackagePlan`, `AssignedPtId` $\rightarrow$ `[User]` (PT phụ trách).
  * Thuộc tính đắt giá: `QrCode` (`UNIQUE INDEX`); `RemainingCheckInSessions` & `RemainingPtSessions`; `FreezeStartDate` & `FreezeEndDate`; `Status` (`PENDING`, `ACTIVE`, `FROZEN`, `EXPIRED`, `CANCELLED`).
* **Phục vụ chức năng nào?**
  * **UC02 (Quản lý Hội viên & Gói tập):** Đăng ký mới, gia hạn, nâng cấp, bảo lưu, hủy gói.
  * **UC03 (Điểm danh Check-in quầy):** Xác thực điều kiện vào cửa trong thời gian thực.
  * **UC09 (Cổng Hội viên):** Tra cứu hạn dùng, số buổi còn lại và xuất trình mã QR thẻ tập số.
  * **UC10.1 (Đặt lịch PT):** Kiểm tra điều kiện số buổi PT còn lại trước khi cho phép học viên đặt lịch.
* **Phục vụ như thế nào (Cơ chế kỹ thuật)?**
  * *Kiểm tra điều kiện vào cửa (UC03):* Khi máy quét đọc được `QrCode` hoặc lễ tân nhập SĐT, Backend truy vấn `MemberSubscription` và kiểm định nghiêm ngặt 4 điều kiện:
    1. `Status == 'ACTIVE'` (Nếu `FROZEN`, `EXPIRED`, `CANCELLED` $\rightarrow$ Từ chối).
    2. Ngày hiện tại nằm trong hạn: `StartDate <= Today && Today <= EndDate`.
    3. Còn lượt tập: `RemainingCheckInSessions > 0`.
    4. Không trong thời gian bảo lưu: `Today < FreezeStartDate || Today > FreezeEndDate`.
    * Nếu hợp lệ: Chạy lệnh `UPDATE MemberSubscription SET RemainingCheckInSessions = RemainingCheckInSessions - 1` và phản hồi cho phép vào cửa.
  * *Kích hoạt gói tập (UC02 & UC05):* Khi hóa đơn `Invoice` chuyển sang `PAID`, hệ thống `UPDATE MemberSubscription SET Status = 'ACTIVE', QrCode = @generatedQr, StartDate = TODAY, EndDate = TODAY + DurationDays`.
  * *Bảo lưu gói tập (UC02.4):* Khi khách xin bảo lưu, Admin nhập ngày bắt đầu và kết thúc bảo lưu $\rightarrow$ Hệ thống cập nhật `Status = 'FROZEN'`, lưu `FreezeStartDate` và `FreezeEndDate`. Khi mở lại, hệ thống lấy số ngày đã bảo lưu cộng dồn thêm vào `EndDate` để đảm bảo quyền lợi cho khách.
* **Câu hỏi xoáy:** *"Làm sao hệ thống biết khi nào một gói tập hết hạn?"*
  * $\rightarrow$ **Đáp án:** *"Dạ có 2 điều kiện kiểm tra đồng thời: Khi `RemainingCheckInSessions <= 0` HOẶC ngày hiện tại `GETDATE() > EndDate`. Khi đó Backend Service sẽ tự chuyển `Status = 'EXPIRED'`."*

---

#### ⭐ BẢNG 5: `Invoice` (Hóa đơn Thanh toán POS & VietQR)
* **Ý nghĩa & Khóa:**
  * Chứng từ kế toán xác nhận dòng tiền thu - chi của phòng gym.
  * `PK`: `InvoiceId` (`VARCHAR(10)`); `UQ`: `InvoiceCode` (Mã phiếu in như `INV-2026-001`); `FK`: `SubscriptionId`, `UserName`, `CreatedByAdminId`.
  * Thuộc tính đắt giá: `TotalAmount` & `RefundAmount` (`DECIMAL(19, 0)`); `PaymentMethod` (`CASH`, `VIETQR_NAPAS`, `POS_CARD`); `Status` (`PENDING`, `PAID`, `REFUNDED`).
* **Phục vụ chức năng nào?**
  * **UC05.1 (Lập hóa đơn & Thu tiền POS):** Thu tiền mặt, quét mã VietQR động, quẹt thẻ POS.
  * **UC05.2 (In lại biên lai):** Xem trước và in biên lai nhiệt K80 cho khách hàng.
  * **UC05.3 (Xử lý hoàn tiền):** Hủy gói tập và hoàn lại tiền theo quy định tài chính.
  * **UC06 (Báo cáo doanh thu BI):** Nguồn dữ liệu để tổng kết doanh thu định kỳ.
* **Phục vụ như thế nào (Cơ chế kỹ thuật)?**
  * *Lập hóa đơn & Tạo mã thanh toán (UC05.1):* Khi lễ tân bấm thanh toán gói tập, hệ thống chạy lệnh `INSERT INTO Invoice` với `Status = 'PENDING'`, sinh mã `InvoiceCode` độc nhất. Nếu khách chọn VietQR, hệ thống truyền `InvoiceCode` và `TotalAmount` sang `IVietQrAdapter` để render mã QR chuẩn NAPAS lên màn hình.
  * *Xác nhận thanh toán:* Khi khách chuyển khoản hoặc trả tiền mặt, thu ngân bấm xác nhận $\rightarrow$ Hệ thống chạy lệnh `UPDATE Invoice SET Status = 'PAID', paid_at = GETDATE(), CreatedByAdminId = @currentStaff`.
  * *In phiếu thu nhiệt K80 (UC05.2):* Hệ thống chạy truy vấn `SELECT` kết hợp `Invoice` $\bowtie$ `User` $\bowtie$ `PackagePlan` để lấy đầy đủ: Tên khách, Tên gói, Số tiền, Tên thu ngân; sau đó gửi dữ liệu sang `ReceiptPreviewDialog` để in ra máy in nhiệt quầy.
  * *Xử lý hoàn tiền (UC05.3):* Cập nhật `Status = 'REFUNDED'`, ghi nhận số tiền hoàn vào `RefundAmount` và lý do vào `RefundReason`. **Tuyệt đối không DELETE dòng này để bảo toàn sổ cái kiểm toán.**
  * *Thống kê doanh thu (UC06):* Hàm `GetRevenueReportAsync` chạy truy vấn: `SELECT SUM(TotalAmount - ISNULL(RefundAmount, 0)) FROM Invoice WHERE Status = 'PAID' AND paid_at BETWEEN @from AND @to` để vẽ biểu đồ doanh số.
* **Câu hỏi xoáy:** *"Tại sao cần lưu `CreatedByAdminId`?"*
  * $\rightarrow$ **Đáp án:** *"Dạ phục vụ **Kiểm toán nội bộ (Audit Trail)**: Giúp chủ phòng gym đối soát cuối ngày xem thu ngân nào thu tiền của hóa đơn nào, chống thất thoát tiền mặt."*

---

#### ⭐ BẢNG 6: `CheckInLog` (Nhật ký Ra / Vào Phòng tập)
* **Ý nghĩa & Khóa:**
  * Lưu vết an ninh toàn bộ các lượt quét mã vào cổng phòng tập.
  * `PK`: `CheckInId` (`VARCHAR(10)`); `FK`: `SubscriptionId`, `UserName`, `VerifiedByAdminId`.
  * Thuộc tính đắt giá: `Status` (`ALLOWED`, `DENIED`); `DenialReason` (`NVARCHAR(100)`).
* **Phục vụ chức năng nào?**
  * **UC03.1 & UC03.2 (Điểm danh quầy lễ tân):** Ghi nhận lượt vào cửa qua quét webcam QR hoặc tìm SĐT.
  * **UC03.3 (Tra cứu lịch sử ra vào):** Hội viên xem lịch sử tập luyện cá nhân trên Web.
  * **UC06 (Thống kê lưu lượng phòng tập):** Phân tích mật độ khách theo từng khung giờ trong ngày.
* **Phục vụ như thế nào (Cơ chế kỹ thuật)?**
  * *Ghi nhận điểm danh tức thì (UC03):* Khi có lượt quét mã tại cửa, sau khi kiểm tra logic ở `MemberSubscription`:
    * Nếu hợp lệ: Chạy `INSERT INTO CheckInLog (CheckInId, check_in_at, Status, DenialReason, SubscriptionId, UserName, VerifiedByAdminId) VALUES (@id, GETDATE(), 'ALLOWED', NULL, @subId, @user, @admin)`.
    * Nếu không hợp lệ: Chạy lệnh `INSERT` với `Status = 'DENIED'`, `DenialReason = N'Gói tập hết hạn'` (hoặc `N'Đang bảo lưu'`).
  * *Tra cứu lịch sử hội viên (UC03.3):* Trên Web Portal của hội viên, hàm `GetCheckInHistoryAsync` chạy lệnh `SELECT * FROM CheckInLog WHERE UserName = @currentUser ORDER BY check_in_at DESC`.
  * *Báo cáo giờ cao điểm (UC06):* Quản lý xem biểu đồ lưu lượng khách, hệ thống chạy: `SELECT DATEPART(HOUR, check_in_at) AS HourOfDay, COUNT(*) AS TotalCheckIn FROM CheckInLog WHERE Status = 'ALLOWED' GROUP BY DATEPART(HOUR, check_in_at)` để tìm ra khung giờ cao điểm nhất (thường là 17:00 - 20:00).
* **Câu hỏi xoáy:** *"Check-in bị từ chối (DENIED) sao vẫn INSERT vào CSDL làm gì?"*
  * $\rightarrow$ **Đáp án:** *"Dạ để **phát hiện thẻ lậu và gian lận an ninh**. Nếu một mã bị quét từ chối 5 lần liên tiếp trong vài phút, bảo vệ và lễ tân sẽ phát hiện có người dùng thẻ giả để xử lý ngay tại chỗ."*

---

#### ⭐ BẢNG 7: `PTAvailability` (Lịch Rảnh của Huấn luyện viên)
* **Ý nghĩa & Khóa:**
  * Đăng ký khung giờ làm việc rảnh của PT để học viên đăng ký học 1-1.
  * `PK`: `AvailabilityId` (`VARCHAR(10)`); `FK`: `PtID` $\rightarrow$ `[User]`.
  * Thuộc tính đắt giá: `AvailableDate` (`DATE`), `StartTime` (`TIME`), `EndTime` (`TIME`), `is_Booked` (`TINYINT`: 0 = Trống, 1 = Đã có người đặt).
* **Phục vụ chức năng nào?**
  * **UC08.1.1 (PT đăng ký lịch rảnh):** Huấn luyện viên mở ca làm việc tuần mới.
  * **UC08.1.2 (Xem thời khóa biểu PT):** PT xem lịch rảnh và lịch dạy trong tuần.
  * **UC10.1 (Hội viên tìm ca trống):** Học viên xem danh sách các ca trống của PT để đặt lịch.
* **Phục vụ như thế nào (Cơ chế kỹ thuật)?**
  * *PT mở ca làm việc (UC08.1.1):* PT chọn ngày và khung giờ (VD: Thứ Hai, 08:00 - 09:00). Trước khi lưu, hệ thống chạy câu kiểm tra chống trùng giờ: `SELECT COUNT(*) FROM PTAvailability WHERE PtID = @ptId AND AvailableDate = @date AND (StartTime < @newEnd AND EndTime > @newStart)`. Nếu không trùng, chạy lệnh `INSERT INTO PTAvailability` với `is_Booked = 0`.
  * *Hiển thị ca trống cho Hội viên (UC10.1):* Khi Hội viên bấm "Đặt lịch PT", hệ thống chạy lệnh: `SELECT * FROM PTAvailability WHERE PtID = @assignedPt AND AvailableDate >= CAST(GETDATE() AS DATE) AND is_Booked = 0 ORDER BY AvailableDate, StartTime`. Chỉ những ca có `is_Booked = 0` mới hiện lên cho khách chọn.
  * *Giữ chỗ và Nhả chỗ:* Khi hội viên bấm chọn ca và xác nhận đặt $\rightarrow$ Hệ thống chạy `UPDATE PTAvailability SET is_Booked = 1 WHERE AvailabilityId = @id`. Nếu hội viên hủy ca tập trước giờ quy định $\rightarrow$ Hệ thống chạy `UPDATE PTAvailability SET is_Booked = 0` để mở lại ca rảnh cho người khác vào đặt.
* **Câu hỏi xoáy:** *"Làm sao chống việc PT mở 2 ca rảnh trùng giờ nhau?"*
  * $\rightarrow$ **Đáp án:** *"Dạ ở tầng Business Logic (`PtService`), hệ thống có thuật toán **Collision Detection**: Trước khi INSERT, hệ thống kiểm tra câu truy vấn xem PT đó đã có ca nào cùng ngày mà giao thoa khung giờ `(StartTime < NewEnd && EndTime > NewStart)` hay chưa, nếu có sẽ chặn ngay lập tức."*

---

#### ⭐ BẢNG 8: `PTTrainingSession` (Ca Dạy 1-1 Thực tế)
* **Ý nghĩa & Khóa:**
  * Đại diện cho một buổi tập cụ thể giữa 1 Hội viên và 1 PT.
  * `PK`: `PTSessionId` (`VARCHAR(10)`); `FK`: `MemberID` $\rightarrow$ `[User]`, `PtID` $\rightarrow$ `[User]`, `AvailabilityId` $\rightarrow$ `PTAvailability`.
  * Thuộc tính đắt giá: `Status` (`SCHEDULED`, `COMPLETED`, `CANCELLED`); `WorkoutNotes` (Giáo án); `RatingStars` (1-5 sao); `ReviewComment`.
* **Phục vụ chức năng nào?**
  * **UC10.1 & UC10.4 (Đặt lịch & Đổi/Hủy ca tập):** Hội viên chủ động điều phối ca học với PT.
  * **UC08.2.3 (Nghiệm thu ca dạy):** PT xác nhận hoàn thành buổi dạy và lưu giáo án.
  * **UC10.3 (Đánh giá chất lượng):** Hội viên chấm sao và phản hồi dịch vụ sau buổi tập.
  * **UC04.5 (Admin giám sát ca tập):** Quản lý đối soát các ca tập hoàn tất để tính lương/hoa hồng cho PT.
* **Phục vụ như thế nào (Cơ chế kỹ thuật)?**
  * *Đặt ca tập (UC10.1):* Khi hội viên chọn ca rảnh từ `PTAvailability`, hệ thống kiểm tra `RemainingPtSessions > 0` ở hợp đồng, sau đó `INSERT INTO PTTrainingSession (PTSessionId, SessionStartTime, SessionEndTime, Status, MemberID, PtID, AvailabilityId) VALUES (@id, @start, @end, 'SCHEDULED', @memberId, @ptId, @availId)`.
  * *Nghiệm thu hoàn tất buổi tập (UC08.2.3):* Sau khi hướng dẫn học viên tập xong, PT nhập nội dung buổi tập vào ô ghi chú và bấm "Hoàn tất ca dạy" $\rightarrow$ Hệ thống chạy: `UPDATE PTTrainingSession SET Status = 'COMPLETED', WorkoutNotes = @notes, completed_at = GETDATE() WHERE PTSessionId = @id`. Đồng thời tự động trừ 1 buổi tập PT: `UPDATE MemberSubscription SET RemainingPtSessions = RemainingPtSessions - 1 WHERE UserName = @memberId AND Status = 'ACTIVE'`.
  * *Chấm điểm dịch vụ (UC10.3):* Hội viên nhận thông báo ca tập đã hoàn tất, mở app chấm sao $\rightarrow$ Hệ thống chạy lệnh `UPDATE PTTrainingSession SET RatingStars = @stars, ReviewComment = @comment WHERE PTSessionId = @id`.
* **Câu hỏi xoáy:** *"Tại sao bảng này liên kết với cả MemberID và PtID?"*
  * $\rightarrow$ **Đáp án:** *"Dạ vì đây là bản chất của **Mối quan hệ Nhiều - Nhiều (N - N)** giữa Hội viên và PT: Một PT dạy nhiều học viên, và một học viên có thể học với nhiều PT. Bảng này đóng vai trò là Junction Table (Bảng cầu nối)."*

---

#### ⭐ BẢNG 9: `MemberBodyMetric` (Chỉ số Thể hình InBody)
* **Ý nghĩa & Khóa:**
  * Lưu lại kết quả đo lường thể chất định kỳ: Cân nặng, Chiều cao, Tỷ lệ mỡ, Cơ xương, BMI.
  * `PK`: `BodyMetricId` (`VARCHAR(10)`); `FK`: `UserName` $\rightarrow$ `[User]`, `PTSessionId` $\rightarrow$ `PTTrainingSession`, `RecordedByPtId` $\rightarrow$ `[User]`.
* **Phục vụ chức năng nào?**
  * **UC08.2.2 (Ghi nhận chỉ số thể chất):** Huấn luyện viên PT nhập thông số đo InBody của học viên sau các bài test.
  * **UC09 (Theo dõi tiến độ thể hình):** Hội viên xem biểu đồ tăng cơ, giảm mỡ qua từng giai đoạn tập luyện.
* **Phục vụ như thế nào (Cơ chế kỹ thuật)?**
  * *Ghi nhận số đo (UC08.2.2):* Khi PT dẫn học viên đo máy InBody, PT mở ứng dụng, chọn học viên và ca tập tương ứng, nhập các chỉ số: `WeightKg`, `HeightCm`, `SkeletalMuscleMass`, `BodyFatPercentage`. 
  * *Tự động tính toán:* Backend Service tự động tính chỉ số $BMI = \frac{\text{WeightKg}}{(\text{HeightCm}/100)^2}$, sau đó thực thi lệnh `INSERT INTO MemberBodyMetric (BodyMetricId, WeightKg, HeightCm, SkeletalMuscleMass, BodyFatPercentage, Bmi, Notes, measured_at, UserName, PTSessionId, RecordedByPtId) VALUES (...)`.
  * *Vẽ biểu đồ tiến độ (UC09):* Khi hội viên mở tab "Tiến độ thể hình" trên Web Portal, hệ thống chạy truy vấn: `SELECT measured_at, WeightKg, BodyFatPercentage, SkeletalMuscleMass FROM MemberBodyMetric WHERE UserName = @currentUser ORDER BY measured_at ASC`. Kết quả JSON được truyền vào thư viện biểu đồ (Chart.js / Blazor Chart) để vẽ đồ thị đường thể hiện rõ sự giảm mỡ và tăng cơ qua từng tháng.
* **Câu hỏi xoáy:** *"Sao không lưu cân nặng, chiều cao vào bảng `[User]`?"*
  * $\rightarrow$ **Đáp án:** *"Dạ vì thể số thể chất là **dữ liệu chuỗi thời gian (Time-series data)**. Nếu lưu ở `[User]` thì chỉ biết được giá trị hiện tại, không thể vẽ biểu đồ theo dõi sự thay đổi tăng cơ/giảm mỡ qua từng tháng của khách hàng."*

---

#### ⭐ BẢNG 10: `Notification` (Thông báo Ứng dụng)
* **Ý nghĩa & Khóa:**
  * Trung tâm thông báo tự động (Nhắc lịch tập trước 2 tiếng, biên lai thanh toán, cảnh báo gói tập sắp hết hạn).
  * `PK`: `NotificationId` (`VARCHAR(10)`); `FK`: `UserName` $\rightarrow$ `[User]`.
  * Chỉ mục đắt giá: `IX_Notification_UserName_IsRead` trên cặp `(UserName, IsRead)`.
* **Phục vụ chức năng nào?**
  * **UC02, UC04, UC05, UC10:** Kênh thông báo đẩy (In-App Notification) cho toàn bộ 10 phân hệ nghiệp vụ.
  * Giao diện: Icon Quả chuông (`NotificationBell.razor`) hiển thị số lượng thông báo chưa đọc trên thanh tiêu đề của Desktop và Web.
* **Phục vụ như thế nào (Cơ chế kỹ thuật)?**
  * *Tự động kích hoạt khi có sự kiện (Event-driven Notification):*
    * Khi hội viên đặt lịch PT thành công $\rightarrow$ Hệ thống tự động `INSERT` 1 dòng thông báo cho PT: *"Học viên Nguyễn Văn A vừa đặt lịch ca tập sáng Thứ Hai"*.
    * Khi gói tập của hội viên còn 3 ngày nữa hết hạn $\rightarrow$ Background worker tự động `INSERT` 1 dòng thông báo: *"Gói tập VIP của bạn sắp hết hạn vào ngày 30/11, vui lòng gia hạn"*.
  * *Đếm số lượng thông báo chưa đọc (Real-time Counter):* Khi người dùng mở app, component quả chuông gọi API `GetUnreadCountAsync`, hệ thống chạy lệnh: `SELECT COUNT(*) FROM Notification WHERE UserName = @user AND IsRead = 0`. Nhờ có Index `IX_Notification_UserName_IsRead`, câu lệnh đếm thực thi trong thời gian $< 5\text{ms}$ mà không làm chậm giao diện.
  * *Đánh dấu đã đọc:* Khi người dùng bấm vào một thông báo để xem chi tiết, hệ thống chạy: `UPDATE Notification SET IsRead = 1 WHERE NotificationId = @id`, số đếm trên quả chuông tự động giảm đi 1.
* **Câu hỏi xoáy:** *"Tại sao phải tạo Index `IX_Notification_UserName_IsRead`?"*
  * $\rightarrow$ **Đáp án:** *"Dạ để tối ưu hiệu năng: Mỗi khi người dùng mở app, hệ thống phải liên tục đếm số thông báo chưa đọc (`IsRead = 0`). Chỉ mục này giúp câu lệnh đếm quét trực tiếp trên cây B-Tree cực nhanh mà không cần quét toàn bộ bảng (Table Scan)."*

---

---

# PHẦN 3: QUY TRÌNH NGHIỆP VỤ LỚN & LUỒNG GIAO DIỆN (WIRE-SCREEN)

Thầy dặn: *"Cho thầy 1 quy trình nghiệp vụ LỚN phối hợp nhiều người dùng chứ không phải use case bấm nút... luồng màn hình wire-screen di chuyển"*.

### 3.1. Đặc tả Quy trình Nghiệp vụ Lớn (End-to-End Business Process)
**Tên quy trình:** *Quy trình Vòng đời Khách hàng & Dịch vụ Huấn luyện Cá nhân (PT)*  
**Các tác nhân phối hợp:** Lễ tân (Admin quầy Desktop), Hội viên (Web Portal), Huấn luyện viên PT (Web Portal).

```mermaid
sequenceDiagram
    autonumber
    actor Admin as 1. Lễ tân (WinUI 3 Desktop)
    actor Member as 2. Hội viên (Blazor Web)
    actor PT as 3. Huấn luyện viên (Blazor Web)
    participant Core as Backend API & CSDL

    Note over Admin,Core: GIAI ĐOẠN 1: TIẾP NHẬN & THANH TOÁN TẠI QUẦY
    Admin->>Core: 1. Tạo hồ sơ [User] & Lập hợp đồng [MemberSubscription: PENDING]
    Admin->>Core: 2. Thu tiền tại POS (Tiền mặt / VietQR) [Invoice: PAID]
    Core-->>Member: 3. Tự động kích hoạt [Subscription: ACTIVE] & Cấp mã QR

    Note over Member,PT: GIAI ĐOẠN 2: PHỐI HỢP ĐẶT LỊCH & THỰC HIỆN CA TẬP
    PT->>Core: 4. Đăng ký khung giờ làm việc rảnh tuần [PTAvailability: is_Booked=0]
    Member->>Core: 5. Chọn lịch rảnh & Đặt ca [PTTrainingSession: SCHEDULED]
    PT->>Core: 6. Dạy xong, nhập chỉ số InBody [MemberBodyMetric] & Bấm hoàn tất ca
    Core-->>Core: 7. Tự động trừ 1 buổi tập PT [RemainingPtSessions - 1]
    Member->>Core: 8. Chấm sao đánh giá chất lượng (1 - 5 sao)

    Note over Admin,Member: GIAI ĐOẠN 3: ĐIỂM DANH CHECK-IN THƯỜNG NHẬT
    Member->>Admin: 9. Đưa mã QR trên điện thoại trước camera quầy lễ tân
    Admin->>Core: 10. Quét camera giải mã Token QR
    Core->>Core: 11. Xác thực hợp lệ: Trừ 1 buổi [RemainingCheckInSessions - 1] & Ghi log [CheckInLog: ALLOWED]
    Core-->>Admin: 12. Màn hình lễ tân bật đèn xanh: "Chào mừng vào phòng tập"
```

### 3.2. Phân tích Luồng Giao diện (Wire-screen Flow)
Thầy dặn không chụp ảnh tĩnh vô nghĩa, bạn phân tích **Chu trình luân chuyển màn hình (Screen Workflow)**:
1. **Nguyên tắc thiết kế cốt lõi:**
   * **Nguyên tắc 3 Cú Click (3-Click Rule):** Lễ tân từ Dashboard không mất quá 3 thao tác để hoàn tất một ca Check-in hoặc lập hóa đơn POS.
   * **Phản hồi thị giác tức thì (Visual Feedback):** Check-in thành công hiện nền Xanh lá; vi phạm (hết hạn/bảo lưu) hiện nền Đỏ kèm nguyên nhân to bản để lễ tân xử lý ngay.
   * **Chế độ Kiosk tự động (Hands-free Mode):** Trang `CheckInCounterPage` chạy liên tục, tự động nhận diện khung hình camera QR mà không bắt nhân viên phải bấm chuột mỗi lượt.
2. **Luồng di chuyển màn hình thực tế (Desktop Quầy):**
   $$\text{Dashboard} \longrightarrow \text{Danh sách Hội viên} \longrightarrow \text{Form Đăng ký Gói} \longrightarrow \text{Màn hình POS Thu tiền} \longrightarrow \text{Hộp thoại In Hóa đơn K80}$$

---

# PHẦN 4: PHƯƠNG PHÁP LẬP TRÌNH & KIẾN TRÚC HỆ THỐNG

Thầy dặn: *"Tổng quan kiến trúc, C4 Container, bao nhiêu module, quy tắc viết code, giao tiếp module, debug Web API, bảo mật chống hack data như BKHN, lập trình CSDL ORM"*.

### 4.1. Sơ đồ Kiến trúc C4 Container (Level 2)
```mermaid
flowchart TB
    subgraph Clients ["Tầng Hiển Thị (Presentation Layer)"]
        Desktop["<b>Desktop Client</b><br>[WinUI 3 / C# .NET 8]<br>Lễ tân: Quản lý hội viên, POS, Quét Webcam QR"]
        Web["<b>Web Portal</b><br>[Blazor Server / C# .NET 8]<br>Hội viên & PT: Thẻ QR, Đặt lịch, Đo InBody"]
    end

    subgraph Backend ["Tầng Máy Chủ (Core Backend API)"]
        ApiGateway["<b>RESTful Web API</b><br>[ASP.NET Core Web API 8.0]<br>Routing, JWT Authentication, Swagger"]
        CoreLib["<b>GymManagement.Server.Core</b><br>[Business Logic Layer]<br>Domain Entities, Service Interfaces, DTOs, Enums"]
        DataLib["<b>GymManagement.Server.Data</b><br>[Data Access Layer]<br>EF Core 8, DbContext, Repositories, Unit of Work"]
    end

    subgraph Storage ["Tầng Lưu Trữ & Ngoại Vi"]
        Database[("<b>SQL Server 2022</b><br>[Docker Container]<br>10 Bảng DDL quan hệ chuẩn hóa")]
        VietQR["<b>VietQR NAPAS 247</b><br>[External Gateway]"]
    end

    Desktop -->|"HTTPS / JSON"| ApiGateway
    Web -->|"HTTPS / JSON"| ApiGateway
    ApiGateway --> CoreLib
    CoreLib --> DataLib
    DataLib -->|"TCP / Port 1433"| Database
    DataLib -->|"REST API"| VietQR
```

### 4.2. Quy tắc Lập trình Module (Clean Architecture & SOLID)
* **Tại Client Desktop (WinUI 3) & Web (Blazor):**
  * Tuân thủ chuẩn **MVVM (Model - View - ViewModel)** qua thư viện `CommunityToolkit.Mvvm` (`[ObservableProperty]`, `[RelayCommand]`) và tiêm phụ thuộc qua `IServiceProvider` trong `App.xaml.cs`.
  * Tách biệt giao diện và xử lý: Trên Desktop, các luồng thao tác phức tạp được tách thành các `ContentDialog` tái sử dụng trong thư mục `Dialogs/` (như `ReceiptPreviewDialog`, `VietQrPaymentDialog`, `RegisterMemberWizard`, `FreezeSubscriptionDialog`); trên Web, tách thành các Razor Components dùng lại (`NotificationBell.razor`, `DigitalSubscriptionWidget.razor`, `PtBookingWizard.razor`). Toàn bộ logic gọi API nằm ở `ViewModel` / `Services`, không dồn nghiệp vụ vào code-behind.
* **Tại Tầng Nghiệp Vụ (Core Services):**
  * Áp dụng nguyên tắc **Single Responsibility (S trong SOLID)**: Tách riêng 8 service chuyên biệt trong `Server.Core/Services/`: `AuthService`, `MemberService`, `CheckInService`, `PtService`, `BillingService`, `ReportService`, `SystemSettingService`, `NotificationService`.
  * Áp dụng **Dependency Inversion (D trong SOLID)**: Các Controller của API không gọi trực tiếp class thực thi mà phụ thuộc vào Interface Contracts (`IMemberService`, `IBillingService`, `ICheckInService`...).

### 4.3. Giao tiếp giữa các Module ("Mối nối"), Tham số truyền qua & Bảo mật API

> [!IMPORTANT]
> **Điểm thầy soi kỹ nhất ở Phần Lập trình:** *"Các module liên lạc với nhau qua mối nối nào? Quá trình xây dựng tham số qua chỗ nối ra sao? Có lưu ý gì ở mối nối không? Có debug Web API và chặn lộ dữ liệu kiểu vụ BKHN không?"*

#### A. Sơ đồ 5 Mối Nối (Module Interfaces & Wiring) trong Hệ thống
Hệ thống kết nối xuyên suốt từ giao diện xuống CSDL thông qua **5 mối nối chuẩn hóa** (mỗi mối nối đều đi qua **Interface / Contract**, không gọi cứng trực tiếp):

```mermaid
flowchart LR
    UI["1. UI View / Razor<br>(XAML / .razor)"]
    VM["ViewModel / Component<br>(CommunityToolkit.Mvvm)"]
    API_C["IApiClient / IWebApiClient<br>+ JwtAuthHandler"]
    PIPE["ASP.NET Middleware<br>+ JWT + ApiControllerBase"]
    CORE["Core Services<br>(Billing, CheckIn, Member...)"]
    ADAPT["Adapters<br>(IVietQr, INotification, ICamera)"]
    UOW["IUnitOfWork<br>+ IGenericRepository"]
    DB[("SQL Server 2022")]

    UI -->|"Mối nối 1:<br>Data Binding & RelayCommand"| VM
    VM -->|"Mối nối 2:<br>DTO Request/Response"| API_C
    API_C -->|"Mối nối 3:<br>HTTPS JSON + Bearer Token<br>ApiResponse&lt;T&gt;"| PIPE
    PIPE -->|"Mối nối 4:<br>Service Contracts + Claims"| CORE
    CORE -->|"Mối nối 4b:<br>Adapter Contracts"| ADAPT
    CORE -->|"Mối nối 5:<br>Entity + Transaction ACID"| UOW
    UOW -->|"EF Core 8 / TCP 1433"| DB
```

Chi tiết từng mối nối dựa trên mã nguồn thực tế:

1. **Mối nối 1 — Trong nội bộ Client (View $\leftrightarrow$ ViewModel $\leftrightarrow$ Hardware/Session):**
   * *Desktop (WinUI 3):* Giao diện XAML (`CheckInCounterPage.xaml`, `LoginPage.xaml`) nối với `ViewModel` qua cơ chế **Two-Way Data Binding** (`[ObservableProperty]`, `[RelayCommand]`) của `CommunityToolkit.Mvvm` và các Event (như `OnLoginSuccess`). ViewModel không tự bật HTTP mà gọi qua `IApiClient` và các dịch vụ phần cứng `ICameraCaptureService`, `IQrDecoderService`.
   * *Web (Blazor Server):* Các component (`.razor`) nối với `IWebApiClient`, `CustomAuthenticationStateProvider` (quản lý phiên qua `ProtectedLocalStorage` / `ProtectedSessionStorage`) và `IQrCodeService`.

2. **Mối nối 2 — Mối nối Mạng (Client $\leftrightarrow$ Backend API qua `IApiClient` / `IWebApiClient`):**
   * **Cầu nối dùng chung Contract:** Cả `GymManagement.Desktop.csproj` và `GymManagement.Web.csproj` **chỉ** tham chiếu tới `GymManagement.Server.Core.csproj` (để dùng chung DTOs như `LoginRequest`, `CheckInRequest`, `InvoiceDto`), tuyệt đối **không** tham chiếu `Server.Data`. Nhờ đó Client và Server dùng chung 1 khuôn mẫu dữ liệu, không bao giờ bị lệch tên trường JSON.
   * **Cơ chế cắm rút linh hoạt (Pluggable Client):** Trong `App.xaml.cs` (Desktop) và `Program.cs` (Web), biến môi trường `USE_MOCK_API` cho phép tráo đổi ngay lập tức giữa `HttpApiClient`/`WebApiClient` (gọi API thật) và `MockApiClient`/`MockWebApiClient` (test giao diện độc lập khi chưa bật Server) mà **không cần sửa 1 dòng code ở ViewModel**.
   * **Cơ chế tự động gắn Token:** Ở Desktop, mọi request đi qua `JwtAuthenticationHeaderHandler` (`DelegatingHandler`). Mối nối này tự động lấy JWT từ `IAdminSessionService` nhét vào Header `Authorization: Bearer <token>`, và nếu Server trả về `401 Unauthorized` thì tự động gọi `NotifySessionExpired()` để đá người dùng về trang đăng nhập.

3. **Mối nối 3 — Đường ống API & Chuyển đổi Lỗi (`Program.cs` $\leftrightarrow$ `ApiControllerBase` $\leftrightarrow$ `Core Services`):**
   * Mọi request từ mạng vào đều phải đi qua trạm kiểm soát tuần tự: `GlobalExceptionHandlingMiddleware` $\rightarrow$ `UseHttpsRedirection()` $\rightarrow$ `UseAuthentication()` $\rightarrow$ `UseAuthorization()` $\rightarrow$ `Controller`.
   * **Chuẩn hóa đầu ra (`ApiResponse<T>`):** Mọi Controller đều kế thừa `ApiControllerBase` (route chuẩn `api/v1/[controller]`) và trả về thống nhất 1 phong bì JSON: `ApiResponse<T>(Success, Data, ErrorCode, Message)`.
   * **Mối nối xử lý ngoại lệ (Exception Translation):** Tầng `Server.Core` hoàn toàn "mù" về HTTP — khi có lỗi nghiệp vụ, Service chỉ ném `ValidationException`, `NotFoundException`, hoặc `BusinessRuleException`. Tại ranh giới API, `GlobalExceptionHandlingMiddleware` bắt các ngoại lệ này và dịch sang HTTP Status Code chuẩn (`400 Bad Request`, `404 Not Found`, `409 Conflict`, `401 Unauthorized`) kèm JSON `ApiErrorResponse`.

4. **Mối nối 4 — Liên Module trong Nghiệp vụ & Cổng Ngoại vi (`Core Services` $\leftrightarrow$ `Adapters`):**
   * Các module nghiệp vụ (`BillingService`, `CheckInService`, `PtService`...) không phụ thuộc trực tiếp vào thư viện bên thứ ba hay HTTP của ngân hàng. Chúng giao tiếp qua 3 Adapter Contracts: `IVietQrAdapter`, `INotificationAdapter`, `ICameraScannerAdapter`.
   * *Ví dụ mối nối phối hợp trong `BillingService.ConfirmPaymentAsync`:*
     1. Gọi `IVietQrAdapter` để đối soát giao dịch ngân hàng.
     2. Mở Transaction qua `IUnitOfWork.ExecuteTransactionAsync(...)` để đồng thời cập nhật `Invoice` (`PAID`) và kích hoạt `MemberSubscription` (`ACTIVE`).
     3. **Chỉ sau khi Transaction Commit thành công** (`shouldSendReceipt == true`), `BillingService` mới gọi `INotificationAdapter` (`SendReceiptAsync`) để gửi biên lai. *(Tách khỏi transaction để tránh gửi thông báo thật khi DB lỡ bị Rollback).*

5. **Mối nối 5 — Ranh giới Lưu trữ (`Server.Core` $\leftrightarrow$ `Server.Data` qua `IUnitOfWork`):**
   * Áp dụng **Dependency Inversion**: `Server.Core` định nghĩa `IUnitOfWork` và `IGenericRepository<T>`; `Server.Data` triển khai bằng EF Core 8 và đăng ký vào DI Container thông qua `AddServerDataRepositories()` & `AddServerDataAdapters()` trong `DependencyInjection.cs`.
   * Trong `UnitOfWork.cs`, tất cả các Repository (`Invoice`, `MemberSubscription`, `CheckInLog`...) được quản lý trong `ConcurrentDictionary` dùng chung **1 thể hiện `GymDbContext` duy nhất** trong mỗi HTTP Request, giúp nhiều module ghi nhiều bảng vẫn nằm trọn trong 1 Transaction ACID.

---

#### B. Quá trình xây dựng Tham số qua Mối nối & Những Lưu ý Sống còn
Khi thầy hỏi: *"Tham số đi qua chỗ nối được đóng gói và kiểm soát như thế nào? Có lưu ý gì không?"*, bạn trình bày luồng đi của một tham số cụ thể (ví dụ: `CheckInRequest` hoặc `CreateInvoiceRequest`):

1. **Bước 1 — Đóng gói từ Client:** ViewModel thu thập input trên UI, bọc vào immutable **DTO/Record** (ví dụ `LoginRequest(Username, Password)` hoặc `CheckInRequest`) rồi serialize thành JSON gửi qua `HttpClient`.
2. **Bước 2 — Sàng lọc tại cửa ngõ API:** ASP.NET Core tự động chạy Model Binding & Validation; nếu sai định dạng, `InvalidModelStateResponseFactory` trong `Program.cs` chặn ngay tại cửa và trả `400 Bad Request` (`VALIDATION_ERROR`) trước khi chạm vào Controller.
3. **Bước 3 — Bơm ngữ cảnh bảo mật tại Controller (Chống giả mạo tham số):** Controller **không nhận `AdminId` hay `UserName` từ body/URL do Client tự khai** cho các tác vụ nhạy cảm. Thay vào đó, Controller gọi `GetCurrentUserName()` trong `ApiControllerBase` để rút `ClaimTypes.NameIdentifier` / `sub` trực tiếp từ **JWT Token đã được giải mã**, rồi mới truyền làm tham số xuống Service:
   ```csharp
   // CheckInController.cs: Lấy danh tính Admin trực tiếp từ JWT Claims, không tin input client
   string adminId = GetCurrentUserName();
   var response = await _checkInService.CheckInWithQrAsync(request.QrCode, adminId, cancellationToken);
   ```
4. **4 Lưu ý kỹ thuật quan trọng ở các mối nối:**
   * *Chống lệch Contract & Tham chiếu vòng:* Kiểm soát trong CI để `Server.Core` và `Client` không bao giờ tham chiếu `Server.Data`.
   * *Timeout & Hủy tác vụ (`CancellationToken`):* Mọi `HttpClient` đặt `Timeout = 15s`; mọi mối nối từ Controller $\rightarrow$ Service $\rightarrow$ Repository đều truyền xuyên suốt `CancellationToken` để giải phóng kết nối SQL Server ngay nếu người dùng tắt app giữa chừng.
   * *Idempotency / Chống nhấn đúp ở mối nối UI:* Trong `LoginViewModel` và `CheckInCounterViewModel` luôn kiểm tra cờ `if (IsLoading) return;` hoặc `Interlocked` flag để tránh bắn 2 request trùng nhau qua mạng.
   * *Không rò rỉ dữ liệu ở DTO đầu ra:* Chỉ map đúng các trường cần hiển thị sang `MemberDto`/`InvoiceDto`, loại bỏ `PasswordHash`.

---

#### C. Debug Web Service & Phòng thủ Bảo mật API (Bài học từ vụ lộ dữ liệu BKHN)
1. **Công cụ Debug mối nối Web API thực tế:**
   * **Swagger UI (`/swagger`) & file `.http` (`GymManagement.Server.Api.http`):** Kiểm tra trực quan Schema JSON input/output, test Bearer Token và mã HTTP trả về ngay trên trình duyệt/IDE.
   * **Integration Tests (`GymManagement.Server.ApiTests`):** Dùng `WebApplicationFactory<Program>` dựng server ảo trong bộ nhớ để debug tự động toàn bộ đường đi từ HTTP Request $\rightarrow$ Middleware $\rightarrow$ Controller $\rightarrow$ Service $\rightarrow$ Response (`200 OK`, `400`, `401`, `403`, `409`).
   * **Structured Logging:** `GlobalExceptionHandlingMiddleware` và `UnitOfWork` ghi log chi tiết khi có lỗi tại mối nối mà vẫn che giấu StackTrace nội bộ (`"An unexpected error occurred."`) khi trả về Client ở lỗi `500`.
2. **Tại sao vụ BKHN bị hack lộ dữ liệu giảng viên & Cách hệ thống em phòng chống 100%:**
   * *Nguyên nhân phổ biến:* Trả thẳng Entity CSDL ra API (lộ cột mật khẩu/nội bộ), bỏ quên `[Authorize]` ở API nội bộ, và dính lỗ hổng **IDOR (Insecure Direct Object References)** — kẻ tấn công sửa `id` trên URL/Request để đọc dữ liệu người khác.
   * *Lớp phòng vệ trong Gym Management:*
     * **Bảo mật mặc định (`FallbackPolicy`):** Trong `Program.cs`, cấu hình `FallbackPolicy = RequireAuthenticatedUser()` khóa toàn bộ API. Chỉ những endpoint công khai mới được mở bằng `[AllowAnonymous]` (như `/login`, `/health`); các endpoint quản trị khóa chặt bằng Policy `AdminOnly`, `PtOnly`, `MemberOnly`.
     * **Chống rò rỉ Entity:** 100% dùng DTO đầu ra, không bao giờ serialize trực tiếp Entity EF Core.
     * **Chống IDOR triệt để:** Controller rút danh tính người dùng từ JWT Claims (`GetCurrentUserName()`) chứ không tin tham số ID do Client gửi lên.

---

### 4.4. Lập trình Cơ sở Dữ liệu (ORM & Data Access)
* **Công nghệ:** ORM **Entity Framework Core 8.0** trên nền **SQL Server 2022**.
* **Cấu hình Fluent API:** Toàn bộ cấu hình 10 bảng được tách riêng thành các file kế thừa `IEntityTypeConfiguration<T>` trong `Server.Data/Configurations/`. Giúp các Entity thuần khiết (POCO), không bị bẩn bởi Data Annotations.
* **Mô hình Generic Repository & Unit of Work:**
  * `GenericRepository<T>`: Đóng gói các hàm CRUD chuẩn, tái sử dụng code.
  * `UnitOfWork`: Quản lý **Transaction ACID**. Khi hội viên thanh toán: vừa tạo `Invoice`, vừa kích hoạt `MemberSubscription`, vừa ghi log thông báo. `UnitOfWork.SaveChangesAsync()` đảm bảo tất cả cùng thành công hoặc tự động Rollback nếu có lỗi xảy ra.
* **Chống SQL Injection 100%:** Toàn bộ truy vấn thông qua EF Core LINQ đều được biên dịch thành Parameterized Queries (`@p0`, `@p1`), triệt tiêu hoàn toàn nguy cơ chèn mã độc SQL.

---

# PHẦN 5: TRIỂN KHAI, KIỂM THỬ & VẬN HÀNH NHÓM (DEVOPS & QA)

Thầy dặn: *"GitHub tổ chức thế nào? Docker test môi trường gì? Làm sao biết phần mềm chất lượng? Chia việc thế nào?"*

### 5.1. Tổ chức GitHub & Quy trình Làm việc nhóm
* **Chiến lược phân nhánh Git (Branching Strategy):**
  * Nhánh `main` là nhánh sản phẩm ổn định, được bảo vệ (Protected Branch).
  * Mỗi tính năng tạo một nhánh riêng xuất phát từ mã User Story: `feat/us-02.1-member-registration`, `fix/us-05.2-pt-collision`.
* **Phân chia công việc theo chiều dọc (Vertical Slices):**
  * Nhóm không chia theo kiểu "1 người làm toàn bộ DB, 1 người làm toàn bộ UI" (dễ gây tắc nghẽn).
  * Nhóm chia theo **Phân hệ chức năng**: Mỗi thành viên chịu trách nhiệm trọn gói từ Entity $\rightarrow$ Service $\rightarrow$ API $\rightarrow$ Giao diện của một phân hệ để tránh xung đột mã nguồn (Merge Conflict).
* **Quy chuẩn Commit:** Tuân thủ 100% chuẩn **Conventional Commits** bằng tiếng Anh (`feat:`, `fix:`, `refactor:`, `test:`).

### 5.2. Môi trường Ảo hóa Docker
* Toàn bộ CSDL SQL Server 2022 chạy trong Docker Container với cổng `1433`.
* Sử dụng **Docker Named Volume** (`mssql_data:/var/opt/mssql`) để bảo toàn dữ liệu vĩnh viễn khi tắt máy.
* Cung cấp sẵn script khởi tạo 1-click `setup-docker-db.ps1`: Thành viên mới kéo code về chỉ cần chạy 1 lệnh là có ngay CSDL hoàn chỉnh kèm dữ liệu mẫu (`init_docker_db.sql`) trong 30 giây, loại bỏ hoàn toàn lỗi *"máy chạy được máy không"*.

### 5.3. "Làm sao bạn biết phần mềm của bạn chất lượng / tốt?"
Trả lời dứt khoát bằng **3 trụ cột kỹ thuật**:
1. **Kim tự tháp Kiểm thử (Testing Pyramid) với 200+ bài test tự động:**
   * *Unit Tests (`Server.UnitTests`):* xUnit + Moq kiểm tra cô lập toàn bộ logic tính tiền, phạt hủy ca, kiểm tra trùng lịch.
   * *Data Tests (`Server.DataTests`):* Kiểm tra tính toàn vẹn 10 bảng, giao dịch ACID của Unit of Work trên Docker SQL Server thật.
   * *API Tests (`Server.ApiTests`):* Dùng `WebApplicationFactory` giả lập client gọi endpoint thực tế, kiểm tra phân quyền JWT.
2. **Cổng kiểm soát chất lượng tự động (CI Quality Gate trên GitHub Actions):**
   * Mọi Pull Request đều phải vượt qua workflow `ci.yml`: Quét lộ mật khẩu bằng **Gitleaks**, kiểm tra chuẩn format code bằng `dotnet format`, và chạy pass 100% bài test thì mới cho phép merge.
3. **Bộ tiêu chuẩn nghiệm thu DoD (Definition of Done):**
   * Tuân thủ 10 tiêu chí trong `dev_rule.md`: 0 lỗi biên dịch, 0 cảnh báo, có bài test đi kèm, cập nhật tài liệu truy vết `dev_mapping.md`.

---

# PHẦN 6: KỊCH BẢN ĐỐI PHÓ KHI BỊ BẮT "NGỒI CODE 20 - 25 PHÚT"

Thầy dặn: *"Nếu thấy không yên tâm, thầy sẽ cho 20 - 25 phút ngồi code/sửa một chức năng nhỏ"*.

Dưới đây là 3 tình huống phổ biến nhất thầy hay yêu cầu và cách xử lý nhanh trong mã nguồn:

### Tình huống 1: Thêm/Sửa ràng buộc Nghiệp vụ (Validation Rule)
* **Đề bài ví dụ:** *"Hãy sửa code sao cho số điện thoại hội viên phải đúng 10 chữ số và bắt đầu bằng số 0, nếu sai thì quăng lỗi."*
* **Cách làm trong 3 phút:**
  1. Mở file `src/Server/GymManagement.Server.Core/Services/MemberService.cs`.
  2. Tìm đến hàm `CreateMemberAsync`.
  3. Thêm đoạn Guard Clause ở ngay đầu hàm:
     ```csharp
     if (string.IsNullOrWhiteSpace(dto.Phone) || !System.Text.RegularExpressions.Regex.IsMatch(dto.Phone, @"^0\d{9}$"))
     {
         throw new ValidationException("Số điện thoại không hợp lệ. Phải gồm 10 chữ số và bắt đầu bằng số 0.");
     }
     ```
  4. Mở terminal gõ: `dotnet test tests/GymManagement.Server.UnitTests` $\rightarrow$ Xác nhận test pass.

### Tình huống 2: Thêm 1 trường dữ liệu mới (Xuyên suốt 3 tầng)
* **Đề bài ví dụ:** *"Thêm trường `Address` (Địa chỉ) vào thông tin Hội viên."*
* **Cách làm trong 5 phút:**
  1. **Tầng Data/Core:** Mở `src/Server/GymManagement.Server.Core/Entities/User.cs`, thêm:
     ```csharp
     public string? Address { get; set; }
     ```
  2. Mở DTO `MemberDto.cs`, thêm `public string? Address { get; set; }`.
  3. **Tầng Mapping/Service:** Trong `MemberService.cs`, gán `user.Address = dto.Address;`.
  4. **Tầng UI (WinUI 3):** Mở `MembersPage.xaml`, copy 1 khối `TextBox` đổi `Header="Địa chỉ"` và bind `{Binding SelectedMember.Address, Mode=TwoWay}`.

### Tình huống 3: Tùy biến câu truy vấn LINQ / Báo cáo
* **Đề bài ví dụ:** *"Sửa API báo cáo để lọc ra Top 3 gói tập có doanh thu cao nhất."*
* **Cách làm trong 3 phút:**
  1. Mở file `src/Server/GymManagement.Server.Core/Services/ReportService.cs`.
  2. Tìm đến hàm lấy báo cáo gói tập `GetPackageRevenueReportAsync`.
  3. Thêm vào cuối câu truy vấn LINQ:
     ```csharp
     var top3Plans = resultList
         .OrderByDescending(p => p.TotalRevenue)
         .Take(3)
         .ToList();
     return top3Plans;
     ```

---

# PHẦN 7: BẢNG HỎI - ĐÁP PHẢN XẠ NHANH (FAQ VẤN ĐÁP)

| Thầy cô hỏi | Câu trả lời ăn điểm ngay lập tức |
| :--- | :--- |
| **"Tại sao dùng WinUI 3 thay vì WPF thuần?"** | *"Dạ WinUI 3 thuộc Windows App SDK mới nhất của Microsoft, hỗ trợ giao diện Fluent Design hiện đại, đồ họa tăng tốc phần cứng mượt mà, và tương thích hoàn hảo với .NET 8 dài hạn hơn WPF cũ ạ."* |
| **"Bảng CSDL của em có đạt chuẩn 3NF không?"** | *"Dạ đạt chuẩn 3NF 100%: Mọi thuộc tính đều là đơn trị (1NF), phụ thuộc hàm đầy đủ vào khóa chính (2NF), và không có bất kỳ phụ thuộc hàm bắc cầu nào giữa các cột không khóa (3NF) ạ."* |
| **"Tại sao dùng kiểu DECIMAL cho tiền mà không dùng FLOAT?"** | *"Dạ kiểu FLOAT/DOUBLE lưu trữ dưới dạng dấu phẩy động nhị phân xấp xỉ, sẽ gây sai số làm tròn trong tính toán tài chính. Kiểu DECIMAL lưu trữ chính xác tuyệt đối từng con số theo chuẩn kế toán ạ."* |
| **"Hội viên chụp màn hình mã QR gửi cho bạn vào tập chui thì sao?"** | *"Dạ mã QR của hội viên trên Web Portal được sinh ra từ Token động kèm Timestamp và mã hóa HMAC, tự động làm mới sau mỗi 60 giây. Mã chụp màn hình sau 60s sẽ bị camera quầy từ chối vì hết hạn ạ."* |
| **"Nếu xóa 1 Hội viên thì hóa đơn cũ có bị xóa mất không?"** | *"Dạ KHÔNG. Hệ thống áp dụng Xóa mềm (Soft Delete): chỉ đổi `Status = 'INACTIVE'`, giữ nguyên khóa ngoại để bảo toàn trọn vẹn dữ liệu kế toán và nhật ký kiểm toán ạ."* |

---
*Tài liệu này được biên soạn độc quyền cho đồ án Gym Management System. Hãy lưu trữ và đọc kỹ trước khi bước vào phòng vấn đáp!*
