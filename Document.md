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

# PHẦN 1: KỊCH BẢN DEMO SẢN PHẨM "5 - 7 PHÚT QUẢNG CÁO"
# PHẦN 1: KỊCH BẢN DEMO SẢN PHẨM CHUYÊN SÂU (7 - 9 PHÚT DÀNH CHO NGƯỜI NÓI NHANH)

Thầy dặn: *"Demo nhanh chóng, giống như quảng cáo sản phẩm, nói trong vòng 5 - 7 phút thôi, vừa Desktop vừa Web"*.
> **Mục tiêu cốt lõi của phần Demo:** Không chỉ dừng lại ở việc "bấm nút này chạy ra màn hình kia" như một tester nghiệp dư, mà phải thể hiện được **tư duy kiến trúc kỹ sư**: Vừa thao tác, vừa chỉ rõ luồng dữ liệu chạy ngầm bên dưới (Under the Hood), cơ chế bảo mật, và lý do vì sao lại chọn giải pháp thiết kế đó. Điều này sẽ lập tức đập tan mọi nghi ngờ về việc "dùng AI code bừa mà không hiểu".

### 1.1. Thứ tự mở ứng dụng trước khi bước lên bàn vấn đáp
1. Docker Desktop đã chạy container `mssql` (SQL Server 2022).
2. Backend API đã chạy ngầm tại cổng `http://localhost:5000` (hoặc mở sẵn Swagger `/swagger`).
3. Mở sẵn App Desktop **WinUI 3** (`GymManagement.Desktop`).
4. Mở sẵn Trình duyệt Web **Blazor Server** (`GymManagement.Web`), bấm `F12` chuyển sang chế độ màn hình di động (Responsive Phone).
---

### 1.2. Kịch bản phối hợp thời gian thực (0:00 - 6:30)
### 1.1. Thứ tự chuẩn bị môi trường trước khi bước lên bàn vấn đáp
1. **Docker Database:** Container `mssql` (SQL Server 2022) đang chạy ở cổng `1433`.
2. **Backend API:** Khởi chạy `GymManagement.Server.Api` ở cổng `http://localhost:5000` (mở sẵn một tab trình duyệt trang Swagger `/swagger` để sẵn sàng show khi thầy hỏi).
3. **Desktop App (WinUI 3):** Mở sẵn ứng dụng `GymManagement.Desktop` ở màn hình Dashboard của Lễ tân.
4. **Web Portal (Blazor Server):** Mở trình duyệt `http://localhost:5001`, bấm `F12` chuyển sang chế độ giả lập màn hình di động (iPhone / Pixel) để mô phỏng Hội viên và PT dùng điện thoại.
5. **Cửa sổ hiển thị:** Chia đôi màn hình (Bên trái: WinUI 3 Desktop quầy; Bên phải: Web Portal di động) để trình diễn tính năng đồng bộ dữ liệu thời gian thực giữa 2 nền tảng.

| Thời gian | Hành động trên màn hình | Lời thoại mẫu trước Thầy/Cô |
---

### 1.2. Kịch bản Thuyết trình 6 Chặng Khép Kín (Kèm Cơ Chế Kỹ Thuật Ngầm)

#### 🎙️ CHẶNG 1 (0:00 – 1:30): Mở Đầu, Định Vị Bài Toán & Tuyên Ngôn Kiến Trúc Kép
* **Thao tác trên máy:** Đứng thẳng, trỏ tay vào 2 cửa sổ Desktop và Web đang mở song song.
* **Lời thoại thuyết trình:**
  > *"Kính thưa thầy, bài toán quản lý phòng gym hiện đại đòi hỏi hai nhóm nhu cầu hoàn toàn trái ngược nhau: 
  > Thứ nhất là **tại quầy lễ tân**, nhân viên cần thao tác cực nhanh, tương tác trực tiếp với phần cứng máy in hóa đơn và webcam quét mã QR liên tục, nên một ứng dụng Web truyền thống sẽ không tối ưu hiệu năng. Vì vậy, nhóm em lựa chọn công nghệ **WinUI 3 trên nền Windows App SDK** theo mô hình **MVVM** để xử lý mượt mà và tận dụng tối đa phần cứng máy trạm.
  > Thứ hai là **đối với Hội viên và Huấn luyện viên PT**, họ cần sự tiện lợi để tự phục vụ trên điện thoại di động mọi lúc mọi nơi: từ việc xuất trình mã QR, đặt lịch tập cho đến theo dõi chỉ số cơ thể. Do đó, nhóm em phát triển khối **Web Portal trên nền Blazor Server (.NET 8)** với giao diện Responsive.
  > Cả hai nền tảng này hoàn toàn độc lập với nhau về mặt giao diện, nhưng được đồng bộ hóa thời gian thực 100% thông qua hệ thống **Backend ASP.NET Core Web API** tập trung và CSDL **SQL Server 2022** chạy trên nền Docker container."*
* **Điểm nhấn kỹ thuật chứng minh bạn hiểu sâu:** Bạn đã giải thích được **lý do tại sao dùng Desktop + Web song hành** (Trade-off & Architectural Decision), chứ không phải làm bừa để đối phó.

---

#### 🎙️ CHẶNG 2 (1:30 – 3:30): Nghiệp Vụ Quầy: Đăng Ký, Thanh Toán POS VietQR & Giao Dịch ACID
* **Thao tác trên màn hình Desktop (WinUI 3):**
  1. Vào menu `Hội viên` $\rightarrow$ Bấm `Tiếp nhận mới` $\rightarrow$ Nhập: Họ tên, SĐT, Email.
  2. Chọn đăng ký gói: "VIP 3 Tháng kèm Huấn luyện viên".
  3. Bấm `Chuyển sang POS Thu tiền` $\rightarrow$ Màn hình POS hiện tổng tiền, chọn phương thức `VietQR`.
  4. Màn hình tự động render mã **VietQR động** kèm số tiền và mã hóa đơn.
  5. Bấm nút `Xác nhận đã thanh toán` $\rightarrow$ Hộp thoại `ReceiptPreviewDialog` bật lên mô phỏng hóa đơn in nhiệt chuẩn K80.
* **Lời thoại thuyết trình:**
  > *"Bây giờ em xin demo luồng nghiệp vụ đầu tiên: Tiếp nhận khách hàng tại quầy. 
  > Khi lễ tân nhập thông tin và bấm lưu, Client WinUI 3 đóng gói dữ liệu vào `RegisterMemberDto` và gửi HTTP POST lên API. Tại tầng Core, hệ thống kiểm tra tính duy nhất của SĐT và băm mật khẩu ban đầu bằng thuật toán **BCrypt** trước khi lưu vào bảng `[User]`.
  > Ngay sau đó, lễ tân điều hướng sang màn hình POS. Khi chọn phương thức thanh toán VietQR, thay vì dùng ảnh tĩnh, hệ thống gọi adapter `IVietQrAdapter` để biên dịch chuỗi payload theo chuẩn **NAPAS 247**, tự động gắn mã hóa đơn duy nhất `InvoiceCode` và số tiền chính xác để khách quét chuyển khoản ngân hàng mà không sợ nhầm lẫn.
  > Khi thu ngân bấm 'Xác nhận', đây là nơi diễn ra một **Giao dịch ACID cực kỳ quan trọng** được quản lý bởi **Unit of Work**: 
  > Hệ thống cùng lúc thực thi 3 thao tác: Cập nhật hóa đơn `Invoice` sang `PAID`, kích hoạt gói tập `MemberSubscription` sang `ACTIVE` kèm tự tính ngày hết hạn `EndDate`, và khởi tạo các buổi tập còn lại. Nếu 1 trong 3 thao tác này bị lỗi, `UnitOfWork` sẽ tự động Rollback toàn bộ để đảm bảo dòng tiền kế toán không bị sai lệch. 
  > Cuối cùng, hệ thống mở hộp thoại xem trước biên lai nhiệt chuẩn K80 được thiết kế dưới dạng một **UserControl** độc lập trong WinUI 3."*
* **Điểm nhấn kỹ thuật:** Bạn đã nói được từ khóa **BCrypt**, **DTO**, **Adapter NAPAS 247**, và giải thích cặn kẽ cơ chế **Unit of Work đảm bảo tính nguyên tử (Atomicity - ACID)**.

---

#### 🎙️ CHẶNG 3 (3:30 – 5:15): Cổng Hội Viên: Mã QR Động Chống Gian Lận & Đặt Lịch PT 1-1
* **Thao tác trên màn hình Web (Blazor di động):**
  1. Đăng nhập bằng tài khoản Hội viên vừa tạo.
  2. Mở tab `Thẻ tập số`: Thấy mã QR đang hiển thị cùng thanh đếm lùi thời gian.
  3. Mở tab `Đặt lịch PT` $\rightarrow$ Chọn ngày mai $\rightarrow$ Hệ thống load các khung giờ rảnh của PT phụ trách $\rightarrow$ Bấm chọn ca `08:00 - 09:00` $\rightarrow$ Bấm `Xác nhận đặt lịch`.
* **Lời thoại thuyết trình:**
  > *"Bây giờ em chuyển sang góc nhìn của khách hàng trên điện thoại di động qua cổng Web Blazor. 
  > Khi hội viên đăng nhập, API cấp một chuỗi **JWT Token** mang Claims vai trò `Member`. Khách hàng mở Thẻ tập số, thẻ này đã lập tức được kích hoạt trạng thái `ACTIVE`.
  > **Đặc biệt về mặt bảo mật:** Thầy có thể thấy mã QR này có một thanh đếm lùi 60 giây. Để giải quyết bài toán hội viên chụp ảnh màn hình mã QR gửi cho bạn bè vào tập chui, hệ thống của em sinh mã QR từ một **Token động kèm Timestamp và mã hóa băm HMAC SHA-256**. Cứ sau 60 giây, token này tự động xoay vòng làm mới. Mã chụp màn hình gửi đi sau 60 giây khi đưa vào máy quét sẽ bị từ chối ngay lập tức.
  > Tiếp theo, hội viên vào phân hệ Đặt lịch tập với PT. Hệ thống chỉ query những ca làm việc có `is_Booked = 0` từ bảng `PTAvailability`. Khi hội viên bấm 'Đặt lịch', hệ thống thực hiện hai việc: Chuyển ca rảnh thành `is_Booked = 1` và tạo một bản ghi `PTTrainingSession` ở trạng thái `SCHEDULED`, đồng thời bắn một thông báo thời gian thực vào bảng `Notification` cho Huấn luyện viên."*
* **Điểm nhấn kỹ thuật:** Nêu bật được **giải thuật Token xoay vòng 60s (HMAC + Timestamp) chống gian lận thẻ tập** – đây là tư duy an ninh mà giảng viên rất trân trọng.

---

#### 🎙️ CHẶNG 4 (5:15 – 6:45): Cổng PT: Lịch Dạy, Nghiệm Thu Ca & Quản Trị Chỉ Số Thể Hình InBody
* **Thao tác trên màn hình Web (Blazor di động - Tab PT):**
  1. Đăng nhập tài khoản của Huấn luyện viên PT phụ trách.
  2. Bấm vào icon quả chuông: Thấy thông báo có học viên vừa book lịch.
  3. Mở thời khóa biểu tuần: Thấy ca tập lúc `08:00` sáng mai đã được điền tên học viên.
  4. Mở chi tiết ca tập $\rightarrow$ Bấm `Nghiệm thu ca dạy & Cập nhật thể chất`.
  5. Nhập số liệu máy InBody: Cân nặng 72kg, Chiều cao 175cm, Tỷ lệ mỡ 18%, Cơ xương 34kg.
  6. Bấm `Hoàn tất ca tập`.
* **Lời thoại thuyết trình:**
  > *"Em chuyển sang vai trò Huấn luyện viên PT. 
  > Trên thanh điều hướng, icon quả chuông tự động cập nhật số đếm thông báo chưa đọc. Câu truy vấn đếm thông báo này được tối ưu bằng **Nonclustered Index `IX_Notification_UserName_IsRead`**, giúp quét B-Tree chỉ mất vài mili-giây.
  > PT xem lịch dạy dạng lưới trực quan. Khi ca tập kết thúc, PT đóng vai trò người kiểm soát chất lượng chuyên môn: PT nhập bài tập đã hướng dẫn và cập nhật kết quả đo máy InBody.
  > Hệ thống tự động tính toán chỉ số khối cơ thể **BMI** theo công thức chuẩn y khoa và lưu vào bảng `MemberBodyMetric`. Vì chỉ số thể hình là **dữ liệu biến thiên theo thời gian (Time-series data)**, nên việc tách riêng bảng này cho phép hệ thống vẽ biểu đồ Line Chart thể hiện sự giảm mỡ và tăng cơ của khách hàng qua từng tháng.
  > Khi PT bấm 'Hoàn tất', hệ thống chuyển trạng thái ca tập sang `COMPLETED`, đồng thời **tự động trừ trường `RemainingPtSessions` đi 1 buổi** trong hợp đồng của hội viên."*
* **Điểm nhấn kỹ thuật:** Nêu được **Index B-Tree tối ưu câu lệnh đếm**, công thức tính toán tự động, và lý giải tại sao thiết kế bảng `MemberBodyMetric` dạng **Time-series**.

---

#### 🎙️ CHẶNG 5 (6:45 – 8:30): Kiểm Soát Ra/Vào Quầy (Happy Path & Xử Lý Tình Huống Vi Phạm)
* **Thao tác trên màn hình Desktop (WinUI 3):**
  1. Quay lại Desktop: Mở trang `CheckInCounterPage` (chế độ Kiosk Lễ tân).
  2. **Thao tác 1 (Happy Path):** Đưa mã QR trên điện thoại hội viên vào camera $\rightarrow$ Âm thanh *Bíp*, màn hình chớp **Đèn Xanh: "Hợp lệ - Chào mừng Nguyễn Văn A"** $\rightarrow$ Số buổi tập còn lại giảm đi 1.
  3. **Thao tác 2 (Negative Test - Điểm nhấn ăn tiền):** Cố tình quét lại mã đó lần thứ hai ngay lập tức (hoặc quét một mã thẻ đã hết hạn/bảo lưu) $\rightarrow$ Màn hình chớp **Đèn Đỏ: "Từ chối - Gói tập đang bị bảo lưu / Quét trùng lặp"**.
* **Lời thoại thuyết trình:**
  > *"Bây giờ em quay trở lại quầy lễ tân để thực hiện khâu cuối cùng: Kiểm soát an ninh ra/vào phòng tập bằng camera thời gian thực.
  > Giao diện `CheckInCounterPage` được thiết kế theo chuẩn **Kiosk Mode**: Camera chạy ngầm liên tục qua adapter `CameraScannerAdapter` tích hợp thư viện ZXing, giải mã mã vạch dưới 100 mili-giây mà không bắt lễ tân phải click chuột thủ công.
  > **Thứ nhất (Luồng hợp lệ):** Khi quét mã QR của hội viên vừa rồi, Backend kiểm tra thỏa mãn cả 4 điều kiện: Gói đang `ACTIVE`, còn hạn, còn lượt và không bảo lưu. Hệ thống hiện **Đèn Xanh**, trừ 1 buổi tập và ghi log `ALLOWED`.
  > **Thứ hai (Luồng ngoại lệ - Em xin chủ động thử nghiệm vi phạm):** Em cố tình đưa mã này quét lại lần nữa khi chưa hết thời gian giãn cách, hoặc quét một thẻ đang bị đóng băng `FROZEN`. Hệ thống lập tức kích hoạt cơ chế phòng vệ: Bật **Đèn Đỏ cảnh báo** to bản trên màn hình lễ tân và ghi vào bảng `CheckInLog` với trạng thái `DENIED` kèm lý do cụ thể. 
  > Thầy có thể thấy, dù bị từ chối nhưng hệ thống của em **vẫn INSERT một dòng vào `CheckInLog`**, vì đây là nguyên tắc an ninh tối quan trọng: Giúp phòng gym phát hiện các hành vi gian lận hoặc dùng thẻ lậu để kịp thời xử lý tại cửa."*
* **Điểm nhấn kỹ thuật:** Chủ động demo **Tình huống lỗi (Negative Test / Edge Case)**. 99% sinh viên chỉ dám demo trường hợp chạy đúng; khi bạn chủ động thử quét sai và giải thích cặn kẽ tại sao ghi log `DENIED`, giảng viên sẽ thấy ngay bạn là người làm chủ 100% hệ thống.

---

#### 🎙️ CHẶNG 6 (8:30 – 9:15): Khép Lại Demo & Báo Cáo BI Doanh Thu
* **Thao tác trên màn hình Desktop:** Mở trang `Báo cáo & Thống kê` $\rightarrow$ Thấy hóa đơn vừa thu tiền đã được cộng dồn vào biểu đồ doanh thu ngày và thống kê lưu lượng check-in.
* **Lời thoại thuyết trình kết thúc:**
  > *"Để khép lại toàn bộ vòng đời vận hành, toàn bộ dòng tiền từ hóa đơn lúc nãy và lượt quét check-in vừa rồi đã được hệ thống tổng hợp tức thì lên màn hình **Báo cáo Thống kê BI**. 
  > Quản trị viên có thể theo dõi doanh thu thực thu sau khi trừ hoàn tiền, xem biểu đồ lưu lượng hội viên theo từng khung giờ trong ngày để phân bổ nhân viên dọn dẹp và bảo trì máy tập.
  > Em xin khẳng định: Toàn bộ quy trình từ Desktop WinUI 3 đến Web Blazor đều vận hành trơn tru, tuân thủ chặt chẽ kiến trúc phân tầng, phân tách DTO và bảo đảm toàn vẹn dữ liệu qua Unit of Work. 
  > Em xin kết thúc phần demo thực tế và kính mời thầy đặt câu hỏi về CSDL cũng như mã nguồn của dự án ạ!"*

---

### 1.3. Bảng "Từ Khóa Đắt Giá" Cần Bắn Ra Trong Lúc Thuyết Trình
Trong lúc nói, việc chêm đúng các thuật ngữ kỹ thuật chuyên nghiệp sẽ tạo ấn tượng rất mạnh với thầy:

| Thuật ngữ nghiệp vụ | Thuật ngữ kỹ thuật tương ứng cần nói | Tác dụng ghi điểm |
| :--- | :--- | :--- |
| **0:00 – 1:00** | Đứng thẳng, mở 2 cửa sổ Desktop và Web song song trên màn hình. | *"Kính thưa thầy, hệ thống Gym Management của nhóm em giải quyết bài toán vận hành khép kín cho phòng gym chuyên nghiệp. Hệ thống gồm 2 khối client: **Desktop WinUI 3** cho Lễ tân quầy xử lý tác vụ tốc độ cao; và **Web Blazor** cho Hội viên và Huấn luyện viên PT tự phục vụ trên điện thoại di động."* |
| **1:00 – 2:30** | Trên Desktop: Vào `MembersPage` $\rightarrow$ Đăng ký nhanh 1 hội viên mới $\rightarrow$ Chuyển sang `PosBillingPage` chọn gói VIP 3 Tháng $\rightarrow$ Bấm "Thanh toán". | *"Tại quầy lễ tân, khách đến đăng ký, tiếp tân tạo hồ sơ chỉ với 2 bước. Tại màn hình POS, hệ thống tích hợp sinh mã **VietQR động chuẩn NAPAS 247**. Khách chuyển khoản hoặc trả tiền mặt, thu ngân bấm xác nhận $\rightarrow$ Hệ thống tự động in biên lai in nhiệt chuẩn K80."* |
| **2:30 – 4:30** | Chuyển sang trình duyệt Web: Đăng nhập tài khoản Hội viên vừa tạo $\rightarrow$ Mở Thẻ tập số $\rightarrow$ Vào tab "Đặt lịch PT" $\rightarrow$ Chọn lịch rảnh của PT sáng mai $\rightarrow$ Bấm Đặt lịch. | *"Ngay sau khi hóa đơn thanh toán xong, Hội viên mở Web Portal trên điện thoại: Thẻ tập số đã được kích hoạt kèm **Mã QR động**. Hội viên chủ động xem thời khóa biểu rảnh của Huấn luyện viên được gán để đặt ca tập 1-1 mà không cần gọi điện thoại."* |
| **4:30 – 5:30** | Mở tab ẩn danh Web: Đăng nhập tài khoản PT $\rightarrow$ Thấy lịch hẹn mới $\rightarrow$ Bấm vào nhập chỉ số **InBody** (cân nặng, cơ, mỡ) $\rightarrow$ Xác nhận hoàn tất ca dạy. | *"Phía Huấn luyện viên PT, họ quản lý lịch dạy trực quan. Sau buổi tập, PT cập nhật chỉ số thể hình InBody của học viên và xác nhận hoàn tất buổi dạy $\rightarrow$ Hệ thống tự động trừ 1 buổi tập PT của hội viên."* |
| **5:30 – 6:30** | Quay lại Desktop: Mở trang `CheckInCounterPage` $\rightarrow$ Bật webcam quét mã QR trên điện thoại hội viên $\rightarrow$ Hiện đèn xanh "Chào mừng hội viên". | *"Khép lại quy trình là chức năng điểm danh thường nhật tại quầy: Khi hội viên đến phòng tập, camera quét mã QR trên điện thoại $<100\text{ms}$, hệ thống tự kiểm tra hạn dùng, trừ 1 lượt tập và cho phép vào cửa."* |
| **Kết luận** | Chuyển sang màn hình Diagram CSDL. | *"Toàn bộ dữ liệu giữa Desktop và Web được đồng bộ thông qua Backend ASP.NET Core API và CSDL SQL Server trên Docker. Em xin kết thúc phần demo sản phẩm ạ!"* |
| Giao diện Desktop | **WinUI 3, Windows App SDK, MVVM Pattern, UserControl** | Chứng minh không dùng WinForms hay WPF kéo thả thời xưa. |
| Lưu dữ liệu | **Entity Framework Core 8, Generic Repository, Unit of Work, Transaction ACID** | Chứng minh hiểu sâu về quản lý phiên làm việc CSDL và tính toàn vẹn dữ liệu. |
| Gọi dữ liệu từ web | **RESTful Web API, DTO Projection, ApiResponse envelope** | Chứng minh hiểu chuẩn giao tiếp API hiện đại, không trả Entity thô. |
| Quét mã QR | **Token động xoay vòng 60s, mã hóa HMAC SHA-256, ZXing Optical Decoder** | Chứng minh có tư duy giải quyết bài toán gian lận an ninh trong thực tế. |
| Chuyển khoản | **Adapter Pattern, Chuỗi Payload VietQR chuẩn NAPAS 247** | Chứng minh áp dụng Design Pattern vào tích hợp dịch vụ bên thứ ba. |
| Mật khẩu | **BCrypt Salted Hashing, Claims-based JWT Authorization** | Chứng minh tuân thủ chuẩn an toàn bảo mật OWASP. |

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
  * *Khi Đăng nhập (UC01):* Sau khi người dùng nhập đúng tài khoản, hàm `LoginAsync` chạy lệnh `INNER JOIN Role ON [User].RoleID = Role.RoleID` để lấy `RoleName`. Hệ thống nạp `RoleName` vào danh sách Claims của **JWT Token** (`ClaimTypes.Role`). Phía Client giải mã Token này để điều hướng: nếu là `ADMIN` $\rightarrow$ mở WinUI 3 Desktop; nếu là `PT`/`MEMBER` $\rightarrow$ mở Web Portal.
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
  * *Xác thực đăng nhập (UC01):* Hàm `LoginAsync` truy vấn `SELECT * FROM [User] WHERE UserName = @input AND Status = 'ACTIVE'`. Sau đó gọi `BCrypt.Verify(inputPassword, user.PasswordHash)`. Nếu sai mật khẩu hoặc tài khoản có `Status == 'BLOCKED'`, hệ thống từ chối cấp Token và báo lỗi ra màn hình.
  * *Tiếp nhận hội viên (UC02.1) & Nhân sự (UC07.1):* Tiếp nhận DTO từ form giao diện, kiểm tra trùng SĐT/Email, băm mật khẩu qua `BCrypt.HashPassword(defaultPass)`, thực thi `INSERT INTO [User]` với `Status = 'ACTIVE'`, `created_at = GETDATE()`.
  * *Khóa tài khoản (UC07.3):* Khi nhân viên nghỉ việc hoặc hội viên vi phạm nội quy, Admin bấm khóa $\rightarrow$ Hệ thống chạy lệnh `UPDATE [User] SET Status = 'BLOCKED' WHERE UserName = @targetUser`. Người dùng này sẽ bị thu hồi quyền đăng nhập ngay lập tức.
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
* **Tại Client Desktop (WinUI 3):**
  * Tuân thủ chuẩn **MVVM (Model - View - ViewModel)** qua thư viện `CommunityToolkit.Mvvm`.
  * Tách biệt hoàn toàn XAML và Logic. Các màn hình phức tạp được chia nhỏ thành các **User Control** (VD: `ReceiptPreviewDialog`, `MemberCardControl`), tuyệt đối không viết code xử lý nghiệp vụ trong file `.xaml.cs`.
* **Tại Tầng Nghiệp Vụ (Core Services):**
  * Áp dụng nguyên tắc **Single Responsibility (S trong SOLID)**: Tách riêng 7 service chuyên biệt: `AuthService`, `MemberService`, `CheckInService`, `PtService`, `BillingService`, `ReportService`, `SystemSettingService`.
  * Áp dụng **Dependency Inversion (D trong SOLID)**: Các Controller của API không gọi trực tiếp class thực thi mà phụ thuộc vào Interface Contracts (`IMemberService`, `IBillingService`).

### 4.3. Giao tiếp giữa các Module ("Mối nối") & Vấn đề BẢO MẬT API (Vụ hack BKHN)
> [!IMPORTANT]
> **Điểm thầy nhấn mạnh nhất:** *"Viết Web API có debug không? Dữ liệu có bảo mật không? Vụ BKHN sinh viên hack lộ data giảng viên vì không kiểm soát API!"*

Bạn tự tin trả lời 3 luận điểm kỹ sư:
1. **Công cụ Debug API thực tế:**
   * Sử dụng **Swagger UI** (`/swagger`) và **Postman** để kiểm tra trực quan Schema Request/Response.
   * Viết **Integration Tests tự động** bằng `WebApplicationFactory<Program>` trong project `GymManagement.Server.ApiTests`. Khi chạy `dotnet test`, hệ thống tự dựng WebServer ảo để test HTTP Status Code (`200 OK`, `400 Bad Request`, `401 Unauthorized`).
2. **Nguyên nhân vụ hack lộ dữ liệu BKHN:**
   * Do API trả về nguyên xi Entity CSDL (Over-posting / Data Leakage), để lộ các trường nhạy cảm bên trong.
   * Do lỗ hổng **IDOR (Insecure Direct Object References)**: Người dùng sửa `id` trên đường dẫn URL để xem lén hồ sơ của người khác do hệ thống không kiểm tra quyền sở hữu tài nguyên.
3. **Cách hệ thống Gym Management phòng vệ 100%:**
   * **Không bao giờ trả Entity thô ra ngoài:** Mọi API đều giao tiếp qua **DTO (Data Transfer Object)**. Các trường nhạy cảm như `PasswordHash`, `CreatedByAdminId` tuyệt đối không bao giờ xuất hiện trong DTO trả về.
   * **Bảo mật mặc định (FallbackPolicy):** Mọi endpoint trong hệ thống mặc định đều bị chặn `[Authorize]`. Chỉ mở `[AllowAnonymous]` duy nhất tại endpoint `/login`.
   * **Chống IDOR bằng JWT Claims:** Khi Hội viên gọi API xem thông tin cá nhân hoặc đặt lịch, Controller lấy `UserName` trực tiếp từ **Claims trong Token JWT** của người đang đăng nhập, chứ không tin tưởng tham số `userId` gửi lên từ Client. Do đó, hacker không thể đổi ID để xem lén dữ liệu của người khác.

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
