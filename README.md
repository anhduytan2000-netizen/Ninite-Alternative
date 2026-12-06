# 🛠️ WinMaster Utility 2.0 & App Installer

**Bộ công cụ bảo trì, sửa lỗi hệ thống Windows 10 / 11 và trình cài đặt hơn 50 phần mềm tự động (Giải pháp thay thế Ninite dành cho người dùng Việt Nam).**

---

## 🚀 Chạy nhanh chỉ với 1 dòng lệnh (Không cần tải file)

1. Nhấn chuột phải vào nút **Start** của Windows, chọn **Windows PowerShell (Admin)** hoặc **Terminal (Admin)**.
2. Sao chép và dán chính xác lệnh dưới đây rồi nhấn **Enter**:

```powershell
irm https://raw.githubusercontent.com/anhduytan2000-netizen/Ninite-Alternative/main/code | iex
```

*(**Lưu ý:** Nếu bạn đã đổi tên tài khoản hoặc đổi tên file `code` thành `WinMaster.ps1`, hãy sửa lại cho khớp với đường dẫn **Raw** thực tế trên GitHub của bạn).*

---

## ✨ Tính năng nổi bật

### 1. Trình cài đặt 52+ ứng dụng tự động (Thay thế Ninite)
* **Cài đặt hàng loạt im lặng (Silent Install):** Chỉ cần nhập danh sách số thứ tự cách nhau bằng dấu phẩy (ví dụ: `1,9,14,27,30`), hệ thống sẽ tự động tải và cài đặt từ A-Z mà không cần bấm *Next* thủ công.
* **Tối ưu cho người dùng Việt Nam:** Tích hợp sẵn các phần mềm Việt phổ biến mà Ninite quốc tế không có như **Zalo PC, EVKey, UniKey, OpenKey, GoTiengViet, Cốc Cốc**...
* **Đa nguồn tải thông minh:** Tự động điều phối cài đặt qua **WinGet**, **Chocolatey** hoặc tải trực tiếp từ máy chủ chính thức của nhà phát triển.
* **Tra cứu thông tin trước khi cài:** Hỗ trợ lệnh `info <số>` hoặc `allinfo` để xem công dụng, dung lượng và lưu ý của từng phần mềm ngay trong cửa sổ dòng lệnh.

### 2. Công cụ bảo trì & Sửa lỗi Windows
* Kiểm tra chi tiết thông số phần cứng (CPU, dung lượng RAM trống/đang dùng, tình trạng ổ đĩa hệ thống).
* Liệt kê danh sách ứng dụng khởi động cùng Windows (chế độ chỉ đọc, an toàn tuyệt đối).
* Dọn dẹp sạch sẽ thư mục rác hệ thống (`%TEMP%` và `C:\Windows\Temp`), tự động bỏ qua các tệp đang chạy.

---

## 📦 Danh sách 52 phần mềm tích hợp sẵn

| Nhóm phần mềm | Danh sách ứng dụng hỗ trợ |
| :--- | :--- |
| **Trình duyệt Web** | Google Chrome, Chromium, Zen Browser, Cốc Cốc, Brave, Mozilla Firefox, Vivaldi, Supermium |
| **Bộ gõ Tiếng Việt** | EVKey, UniKey, OpenKey, GoTiengViet, VietKey (bản tương thích) |
| **Nhắn tin & Mạng XH** | Zalo PC, Messenger (FMess), Telegram Desktop, Discord, WhatsApp, Zoom |
| **Giả lập Android** | BlueStacks 5, LDPlayer 9, NoxPlayer, MEmu Play |
| **Trình quản lý gói** | Chocolatey, WinGet (App Installer), UniGetUI (WingetUI) |
| **Nén & Giải nén** | NanaZip, 7-Zip, WinRAR |
| **Tiện ích & Dọn dẹp** | Revo Uninstaller Free, WizTree, Everything Search, LocalSend, Free Download Manager (FDM), Windhawk, Flow Launcher, CPU-Z, CrystalDiskInfo |
| **Văn phòng & Media** | ONLYOFFICE Desktop, LibreOffice, VLC Media Player, OBS Studio, ShareX, SumatraPDF |
| **Lập trình & Gaming** | Visual Studio Code, Git, Notepad++, Windows Terminal, Playnite, Modrinth App |
| **Thư viện hệ thống** | Visual C++ Redistributable AIO (2015-2022), .NET Desktop Runtime 8 |

---

## ⚠️ Lưu ý & Hướng dẫn quan trọng

1. **Bắt buộc chạy bằng quyền Administrator:** Để cài đặt phần mềm tự động và dọn dẹp thư mục hệ thống không bị lỗi từ chối truy cập (*Access Denied*), bạn phải mở PowerShell với quyền Quản trị viên (*Run as Administrator*).
2. **Đối với Windows 10 / 11 IoT LTSC:** Các bản Windows LTSC rút gọn thường chưa cài sẵn trình quản lý gói `winget`. Nếu gặp lỗi không nhận lệnh `winget`, hãy chọn cài mục **24 (Chocolatey)** hoặc **25 (WinGet AppInstaller)** trong menu trước khi cài các ứng dụng khác.
3. **Cài đặt trình giả lập Android:** Để **BlueStacks, LDPlayer hoặc NoxPlayer** hoạt động mượt mà và không bị treo ở màn hình khởi động, hãy đảm bảo máy tính của bạn đã bật tính năng ảo hóa (**Intel VT-x / AMD-V**) trong BIOS.
4. **An toàn & Minh bạch:** Toàn bộ mã nguồn đều ở dạng văn bản thuần túy, không chứa mã độc, không tự ý tắt dịch vụ hệ thống hay chỉnh sửa Registry trái phép. Mọi link tải đều trỏ trực tiếp về kho lưu trữ chính thức của Microsoft, Chocolatey hoặc trang chủ phần mềm.

---

## 📄 Giấy phép sử dụng
Dự án được chia sẻ miễn phí cho mục đích học tập, cá nhân và kỹ thuật viên cài đặt máy tính.
