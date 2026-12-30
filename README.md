<img src="icon.png" width="96" alt="Biểu tượng PersonalCRM">

# PersonalCRM

Trợ lý AI cá nhân chạy trên máy của bạn: danh bạ khách hàng, Zalo, hộp gọi Callbox, ghi âm và biên bản cuộc họp. Dùng miễn phí, dữ liệu lưu trên máy bạn.

Kho này chỉ chứa gói cài đặt.

## Tải về

**[Tải bản mới nhất](https://github.com/nguyenduchoai/PersonalCRM-releases/releases/latest)**, rồi chọn tệp theo máy của bạn:

| Máy | Tệp cần tải |
|---|---|
| Mac chip Apple (M1 trở lên) | `PersonalCRM-…-macos-arm64.zip` |
| Windows 10/11, 64-bit | `PersonalCRM-…-win-x64.zip` |
| Ubuntu 22.04 trở lên, 64-bit | `PersonalCRM-…-linux-x64.deb` |

Tệp `release-manifest.json` dành cho tính năng tự cập nhật của app, bạn không cần tải.

## Cài đặt

### macOS
1. Giải nén, kéo **PersonalCRM** vào thư mục **Applications** rồi mở.
2. Nếu macOS chặn lần mở đầu: vào **Cài đặt hệ thống > Quyền riêng tư & Bảo mật**, chọn **Vẫn mở**. App chưa có chứng chỉ Apple Developer.

### Windows
1. Giải nén cả thư mục, giữ các tệp nằm cạnh nhau, rồi mở **PersonalCRM.exe**.
2. Nếu hiện "Windows protected your PC": bấm **More info**, chọn **Run anyway**. App chưa có chứng chỉ ký.
3. Nếu Windows Firewall hỏi quyền mạng: chỉ cho phép trên mạng riêng khi bạn dùng hộp Callbox qua Wi-Fi, còn lại chọn **Cancel**.
4. Đóng cửa sổ thì app vẫn chạy nền; mở PersonalCRM lần nữa để hiện lại. Muốn tắt hẳn: vào **Cài đặt**, bấm **Thoát PersonalCRM**.

Máy cần có [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/). Windows 11 đã có sẵn.

### Ubuntu
```bash
sudo apt install ./PersonalCRM-*-linux-x64.deb
```
Sau đó mở **PersonalCRM** trong danh sách ứng dụng.

## Cập nhật

- **macOS, Windows:** app tự báo khi có bản mới.
- **Ubuntu:** tải tệp `.deb` mới rồi cài đè bằng lệnh trên. Dữ liệu được giữ nguyên.

Mỗi bản cập nhật đều được ký; app từ chối gói không đúng chữ ký.
