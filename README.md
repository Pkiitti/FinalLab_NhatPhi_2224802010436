🔐 Login Screen Application - Flutter Lab 7
Sinh viên thực hiện: Trần Nhật Phi

Mã số sinh viên: 2224802010436

📝 Mô tả dự án
Dự án là một ứng dụng di động hoàn chỉnh về màn hình Đăng nhập (Login) được xây dựng bằng Framework Flutter. Mục tiêu của dự án tập trung vào việc tổ chức cấu trúc mã nguồn chuẩn (Clean Architecture), tách biệt mã nguồn thành các thành phần tái sử dụng (Components/Widgets) và xử lý kiểm tra dữ liệu đầu vào (Form Validation) một cách chuyên nghiệp mà không cần phụ thuộc vào cơ sở dữ liệu bên ngoài.

Link livecoding + demo cuối clip: https://drive.google.com/file/d/1KpuCyMn2f5yBRQENT3OZtiAyL1uITE0h/view?usp=sharing

✨ Tính năng chính (Core Features)
Kiểm tra dữ liệu thông minh (Form Validation): Tự động phát hiện và cảnh báo nếu người dùng để trống trường thông tin, nhập sai định dạng Email hoặc mật khẩu ngắn hơn 6 ký tự.

<img width="257" height="442" alt="image" src="https://github.com/user-attachments/assets/4ed1d729-6f0a-4d8d-810a-88a0f5c4efe1" />


Ẩn/Hiện mật khẩu linh hoạt: Tích hợp nút chuyển đổi (Icon con mắt) ở cuối ô nhập liệu giúp người dùng dễ dàng kiểm tra lại mật khẩu đã nhập.

Hiệu ứng chờ trực quan (Loading State): Nút đăng nhập sẽ tự động chuyển thành vòng xoay tải dữ liệu (CircularProgressIndicator) trong 2 giây để giả lập quá trình gửi dữ liệu lên Server.

Trải nghiệm người dùng tối ưu (UX): Tự động ẩn bàn phím ảo khi người dùng chạm vào bất kỳ vùng trống nào trên màn hình hoặc khi nhấn nút Đăng nhập.

Thông báo trạng thái (SnackBar): Hiển thị thanh thông báo nổi bật ở cạnh dưới màn hình (Màu xanh khi thành công, Màu đỏ khi thất bại).

🛠️ Công nghệ sử dụng
Ngôn ngữ lập trình: Dart

Framework di động: Flutter

Kiểm trị trạng thái form: GlobalKey FormState

Thành phần giao diện: Material Design Components

📂 Cấu trúc thư mục dự án
Mã nguồn được tổ chức theo cấu trúc module hóa chuẩn, tách biệt giữa màn hình chính (Screens) và các thành phần giao diện nhỏ hơn (Widgets):

lib/

├── main.dart                  # Cổng khởi chạy chính của ứng dụng

├── screens/

│   └── login_screen.dart      # Giao diện màn hình đăng nhập chính và xử lý logic

└── widgets/

├── custom_text_field.dart # Thành phần ô nhập liệu tái sử dụng (Email, Mật khẩu)

└── primary_button.dart    # Thành phần nút bấm chính tích hợp hiệu ứng loading

⚙️ Hướng dẫn cài đặt và Chạy dự án
Yêu cầu hệ thống

Flutter SDK phiên bản mới nhất đã được cấu hình biến môi trường.

Trình giả lập Android Emulator, iOS Simulator hoặc thiết bị thật đã bật gỡ lỗi USB.

Trình soạn thảo mã nguồn: VS Code hoặc Android Studio.

Các bước khởi chạy

Bước 1: Mở thư mục dự án bằng Terminal hoặc cửa sổ Command Prompt.

Bước 2: Chạy lệnh sau để tải về các gói thư viện cần thiết:

flutter pub get

Bước 3: Khởi chạy ứng dụng trên thiết bị bằng lệnh:

flutter run

Tài khoản thử nghiệm (Hardcoded Credentials)
Do ứng dụng kiểm tra tài khoản trực tiếp trên bộ nhớ tạm, bạn có thể thử nghiệm bằng thông tin sau:

Email hệ thống: admin@gmail.com

Mật khẩu: 123456
