Nguyễn Đức Hùng MSV 24810310423


# Bài tập WinForms (C#, .NET 8)

Mở file `WinForms_BaiTap.sln` bằng **Visual Studio 2022** (đảm bảo đã cài workload **.NET desktop development**). Sau khi mở Solution, chọn project cần thực hiện, nhấn chuột phải vào project và chọn **Set as Startup Project**, sau đó nhấn F5 để chạy chương trình.

Ngoài ra, có thể chạy ứng dụng trực tiếp bằng dòng lệnh trên Windows:

`dotnet run --project Bai1_DeviceManager`

Toàn bộ giao diện chương trình được xây dựng trực tiếp bằng code C#, không sử dụng file Designer. Vì vậy, không cần thực hiện thao tác kéo thả các control trong Visual Studio.

## Bài 1 – Bai1_DeviceManager (frmDeviceManager)

- Thiết kế Form quản lý thiết bị với đầy đủ các control theo đúng tên yêu cầu: `txtDeviceId`, `txtDeviceName`, `cboCategory`, `txtPrice`, `numQuantity`, `btnAdd`, `btnUpdate`, `btnDelete`, `btnClear` và `dgvDevices`.
- Cấu hình DataGridView với `AutoGenerateColumns = false`, tự tạo các cột bằng code, sử dụng chế độ chọn toàn bộ dòng (`FullRowSelect`) và chỉ cho phép xem dữ liệu (`ReadOnly`).
- Điều chỉnh `FillWeight` để phân chia độ rộng các cột hợp lý, đồng thời định dạng cột đơn giá theo kiểu số nguyên có dấu phân cách hàng nghìn (`N0`).
- Áp dụng cơ chế Data Binding thông qua mô hình `BindingList<Device>` kết hợp với `BindingSource` và `DataGridView`, giúp dữ liệu được liên kết và hiển thị tự động.
- Khi người dùng nhấn chọn một dòng trong bảng, thông tin thiết bị tương ứng sẽ tự động hiển thị lên các ô nhập liệu.
- Sử dụng `ErrorProvider` để kiểm tra dữ liệu đầu vào, bao gồm: tên thiết bị không được để trống, phải chọn loại thiết bị, đơn giá phải là số hợp lệ và không được nhỏ hơn 0.
- Xây dựng các chức năng thêm mới, cập nhật, xóa và làm mới dữ liệu. Trước khi thực hiện thao tác xóa, chương trình hiển thị `MessageBox` với hai lựa chọn Yes/No để xác nhận.
- Sử dụng `INotifyPropertyChanged` để thông báo khi thuộc tính của đối tượng Device thay đổi, giúp DataGridView tự động cập nhật dữ liệu mà không cần tải lại toàn bộ danh sách.

## Bài 2 – Bai2_InventoryManager (frmInventoryManager)

- Xây dựng giao diện quản lý kho hàng với thanh MenuStrip gồm hai nhóm chính:
  - **System:** Open File, Save Report, Exit.
  - **Tools:** Import CSV, Export CSV.
- Bổ sung ToolStrip chứa các nút chức năng kèm biểu tượng (Icon), giúp người dùng thao tác nhanh và thuận tiện hơn.
- Thiết kế StatusStrip ở phía dưới Form để hiển thị các thông tin tổng quan của kho hàng, bao gồm: tổng số sản phẩm, tổng số lượng tồn kho, tổng giá trị hàng tồn và đồng hồ thời gian thực.
- Sử dụng `Timer` để cập nhật thời gian liên tục trên giao diện.
- Bổ sung `PictureBox` có tên `picProductImage` để hiển thị ảnh sản phẩm. Tạo nút **Chọn ảnh** sử dụng `OpenFileDialog`, hỗ trợ các định dạng ảnh `.jpg`, `.png`, `.bmp`.
- Trong DataGridView, chỉ hiển thị tên file ảnh thay vì hiển thị toàn bộ đường dẫn lưu trữ.
- Xây dựng chức năng Export CSV cho phép người dùng chọn vị trí và tên file lưu thông qua `SaveFileDialog`.
- Xây dựng chức năng Import CSV bằng `OpenFileDialog`, hỗ trợ tự động nhận diện và xử lý dữ liệu có dấu phân cách là dấu phẩy (`,`) hoặc dấu chấm phẩy (`;`).
- Chức năng Open File cho phép lựa chọn và đọc dữ liệu từ hai định dạng `.csv` và `.json`.
- Chức năng Save Report thực hiện xuất báo cáo thống kê kho hàng ra file văn bản `.txt`.
- Sử dụng sự kiện `ListChanged` để theo dõi sự thay đổi của danh sách sản phẩm, từ đó tự động tính toán và cập nhật lại các thông tin trên StatusStrip.
- Khi người dùng chọn thoát chương trình hoặc đóng Form, hiển thị hộp thoại xác nhận bằng `MessageBox` với hai lựa chọn Yes/No nhằm tránh đóng nhầm ứng dụng.

## Bài 3 – Bai3_SupermarketMDI

**Tài khoản đăng nhập dùng để kiểm tra chương trình:**
- Tên đăng nhập: `admin`
- Mật khẩu: `123`

- Xây dựng ứng dụng theo mô hình MDI (Multiple Document Interface), trong đó Form chính `frmMain` được thiết lập `IsMdiContainer = true`, đóng vai trò quản lý và hiển thị các Form con.
- Thiết kế MenuStrip gồm các nhóm chức năng: **Hệ thống**, **Danh mục**, **Báo cáo** và **Cửa sổ**. Trong menu Cửa sổ, cung cấp các chức năng sắp xếp Form con:
  - Cascade: Sắp xếp các cửa sổ theo dạng xếp chồng.
  - Tile Horizontal: Sắp xếp các cửa sổ theo chiều ngang.
  - Tile Vertical: Sắp xếp các cửa sổ theo chiều dọc.
- Bổ sung StatusStrip để hiển thị tên tài khoản đang đăng nhập và ProgressBar dùng chung, phục vụ việc theo dõi tiến trình thực hiện các tác vụ.
- Xây dựng phương thức tổng quát `OpenChild<T>()` để quản lý việc mở Form con. Nếu Form đã tồn tại thì kích hoạt lại bằng `Activate()`, nếu chưa được mở thì khởi tạo Form mới, gán `MdiParent = this` và gọi `Show()`. Cách triển khai này giúp tránh mở nhiều cửa sổ trùng lặp.

**Các tình huống cần triển khai và kiểm tra:**

**Scenario A – Quản lý Form con (OpenChild)**

- Kiểm tra khả năng mở và quản lý các Form con thông qua phương thức `OpenChild<T>()`.
- Đảm bảo mỗi loại Form chỉ có một cửa sổ được mở tại cùng một thời điểm.
- Khi người dùng chọn lại chức năng đã mở, chương trình chuyển đến cửa sổ tương ứng thay vì tạo thêm Form mới.

**Scenario B – Xử lý bất đồng bộ với frmAsyncReport**

- Tại Form `frmAsyncReport`, xây dựng nút **Tải Báo Cáo Doanh Thu** để thực hiện quá trình tải và xử lý dữ liệu bất đồng bộ.
- Sử dụng `async/await` kết hợp với `Task.Run()` để mô phỏng quá trình xử lý báo cáo trong khoảng 4 giây.
- Áp dụng `IProgress<int>` để gửi phần trăm tiến độ xử lý về ProgressBar trên Form cha.
- Trong thời gian chương trình đang tải báo cáo, người dùng vẫn có thể kéo thả cửa sổ, thao tác giao diện hoặc mở các Form khác mà không bị treo ứng dụng.

**Scenario C – Đồng bộ dữ liệu nền**

- Tại Form tương ứng, xây dựng nút **Bắt đầu đồng bộ** để mô phỏng quá trình đồng bộ dữ liệu định kỳ.
- Sử dụng `Task.Run()` để chạy tác vụ nền, thực hiện lặp lại sau mỗi 2 giây nhằm mô phỏng việc cập nhật tỷ giá và nhận thông tin đơn hàng mới.
- Sau mỗi lần đồng bộ, cập nhật nội dung trên Label, StatusStrip và DataGridView để thể hiện dữ liệu mới nhất.
- Sử dụng `this.Invoke()` kết hợp với `InvokeRequired` để đảm bảo việc cập nhật giao diện được thực hiện an toàn từ luồng UI.
- Không cho phép luồng phụ truy cập trực tiếp vào các Control của Form nhằm tránh lỗi truy cập đa luồng (Cross-thread Operation).

**Các Form chức năng bổ sung:**

- **frmProductCatalog:** Xây dựng Form quản lý danh mục sản phẩm, kế thừa và tích hợp các chức năng từ Bài 1 và Bài 2, bao gồm thêm, sửa, xóa sản phẩm (CRUD), quản lý hình ảnh và Import/Export CSV.
- **frmStockMovement:** Xây dựng Form phụ phục vụ chức năng quản lý nhập – xuất kho, hỗ trợ theo dõi các hoạt động nhập hàng và xuất hàng trong hệ thống.

**Mục tiêu chung:** Hoàn thiện ứng dụng WinForms quản lý siêu thị theo mô hình MDI, kết hợp các kiến thức về thiết kế giao diện bằng code, quản lý dữ liệu, xử lý sự kiện, Data Binding, thao tác với tệp tin và lập trình bất đồng bộ trong C# .NET 8.
