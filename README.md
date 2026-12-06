# WINMASTER — Ninite Alternative & OS / Office / Games Center

Bộ script PowerShell gọn nhẹ hỗ trợ cài đặt ứng dụng hàng loạt qua `winget` và mở nhanh trang tải chính thức cho hệ điều hành (ISO), bộ văn phòng và game/launcher.

---

## 1. Danh sách hỗ trợ (71 mục: 51 Apps + 20 OS / Office / Games)

### A. Nhóm 51 ứng dụng (ID `1` – `51`)

| Nhóm | Ứng dụng hỗ trợ |
| :--- | :--- |
| **Trình duyệt Web** | Google Chrome, Chromium, Zen Browser, Cốc Cốc, Brave, Mozilla Firefox, Vivaldi, Supermium |
| **Bộ gõ Tiếng Việt** | EVKey, UniKey, OpenKey, GoTiengViet, VietKey |
| **Nhắn tin & Mạng XH** | Zalo PC, Messenger (FMess), Telegram Desktop, Discord, WhatsApp, Zoom |
| **Giả lập Android** | BlueStacks 5, LDPlayer 9, NoxPlayer, MEmu Play |
| **Trình quản lý gói** | Chocolatey, WinGet (App Installer), UniGetUI (WingetUI) |
| **Nén & Giải nén** | NanaZip, 7-Zip, WinRAR |
| **Tiện ích & Dọn dẹp** | Revo Uninstaller Free, WizTree, Everything Search, LocalSend, Free Download Manager (FDM), Windhawk, Flow Launcher, CPU-Z, CrystalDiskInfo |
| **Văn phòng & Media** | ONLYOFFICE Desktop, LibreOffice, VLC Media Player, OBS Studio, ShareX, SumatraPDF |
| **Lập trình & Gaming** | Visual Studio Code, Git, Notepad++, Windows Terminal, Playnite, Modrinth App |
| **Thư viện hệ thống** | Visual C++ Redistributable AIO (2015-2022) & .NET Desktop Runtime 8 |

### B. Nhóm OS / Office / Games Center (ID `101` – `120`)

* **Windows ISO (`101` – `104`):** Windows 7 (trang thông tin hết hỗ trợ), Windows 8 / 8.1 (trang thông tin hết hỗ trợ), Windows 10, Windows 11.
* **Linux ISO (`105` – `110`):** Ubuntu, Lubuntu, Kubuntu, Xubuntu, Linux Mint, Zorin OS.
* **Office (`111` – `115`):** WPS Office, Microsoft Office 2016, Microsoft Office 2019, Microsoft Office 2024, Microsoft 365.
* **Game / Launcher (`116` – `120`):** Roblox, Roblox VNG, Prism Launcher (trang chính thức), SKLauncher, Legacy Launcher (trang thông báo ngừng tải xuống).

---

## 2. Hướng dẫn sử dụng

### Cách 1: Chạy trực tiếp bằng `irm | iex` (PowerShell Administrator)

```powershell
irm "[https://raw.githubusercontent.com/anhduytan2000-netizen/Ninite-Alternative/main/code](https://raw.githubusercontent.com/anhduytan2000-netizen/Ninite-Alternative/main/code)" | iex
