# Family Vault

Ứng dụng Windows **quản lý mật khẩu & gia phả**, chạy hoàn toàn trên máy bạn.

- Kho mật khẩu mã hóa AES-256-GCM, khóa dẫn xuất từ master password bằng Argon2id.
- Cây gia phả: tìm kiếm, xem theo nhánh, xuất PDF, đổi lịch âm ⇄ dương.
- Tự động sao lưu vào thư mục OneDrive (nếu máy có).
- Giao diện phong cách coder (mưa Matrix, terminal), đổi được sang nền sáng hoặc tối.
  Tắt hiệu ứng bằng nút **FX** ở thanh dưới cùng.

![Màn hình khóa](man-hinh-khoa.png)
![Gia phả, dữ liệu minh họa](gia-pha.png)

## Cài đặt

1. Vào mục **Releases**, tải `FamilyVault.exe`.
2. Bấm đúp để mở cửa sổ ứng dụng. Không cần cài Python. Lần mở đầu có thể lâu hơn do phần mềm
   diệt virus quét file.
3. Dùng nút **Khóa / Mở khóa** và nút nguồn ở góc phải để khóa vault hoặc tắt app.

Cần Windows 10/11 có WebView2 (thường có sẵn). Thiếu WebView2 thì app mở trong trình duyệt.

## Cập nhật

Từ bản 0.2.0, app tự kiểm tra bản mới khi mở và sau mỗi 6 giờ. Khi có, nút phiên bản ở góc phải sẽ
sáng lên; bấm **Cập nhật và mở lại** để tải, đối chiếu SHA-256 và cài. Việc kiểm tra chỉ hỏi GitHub số
phiên bản, không gửi dữ liệu của bạn, và tắt được trong cùng hộp thoại.

Đang dùng 0.1.0 thì cần tải bản mới thủ công một lần.

File chưa có chữ ký số nên Windows SmartScreen có thể cảnh báo. Đối chiếu mã SHA-256 với
`SHA256SUMS.txt` trong cùng bản phát hành trước khi chạy.

## Lưu ý

- **Quên master password và mất Recovery Kit thì không thể khôi phục dữ liệu.** Hãy tạo và in
  Recovery Kit ngay sau khi tạo vault.
- File gia phả (`family-tree.json`) **không mã hóa**, để xem được mà không cần mật khẩu.
- Phần mềm đang phát triển, chưa qua kiểm toán bảo mật độc lập.
