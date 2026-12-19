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
2. Bấm đúp để chạy, trình duyệt sẽ tự mở `http://127.0.0.1:8787`. Không cần cài Python.
3. Giữ cửa sổ đen mở khi đang dùng; đóng cửa sổ là tắt app.

File chưa có chữ ký số nên Windows SmartScreen có thể cảnh báo. Đối chiếu mã SHA-256 với
`SHA256SUMS.txt` trong cùng bản phát hành trước khi chạy.

## Lưu ý

- **Quên master password và mất Recovery Kit thì không thể khôi phục dữ liệu.** Hãy tạo và in
  Recovery Kit ngay sau khi tạo vault.
- File gia phả (`family-tree.json`) **không mã hóa**, để xem được mà không cần mật khẩu.
- Phần mềm đang phát triển, chưa qua kiểm toán bảo mật độc lập.
