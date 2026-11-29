# ChuHieu MCP Server — Kho Phát Hành Chính Thức (Android • macOS • Windows)

Kho lưu trữ công khai các bộ cài đặt chính thức và gói cập nhật nóng **In-App Update** cho **ChuHieu MCP Server** (`v1.2.0` • Build `3`) — biến điện thoại Android, máy Mac hoặc máy tính Windows thành trạm 51 công cụ AI tiếng Việt & máy chủ nhạc 24kHz chạy nền 24/7 cho loa thông minh XiaoZhi.

## 📥 Bảng tải trực tiếp (v1.2.0)

| Nền tảng | Gói cài đặt | Dung lượng | SHA-256 (rút gọn) |
| :--- | :--- | :---: | :---: |
| 📱 **Android 8.0+ (arm64)** | [`ChuHieu-MCP-Server-v1.2.0-arm64.apk`](https://github.com/chuhieu173/chuhieu-mcp-releases/releases/latest/download/ChuHieu-MCP-Server-v1.2.0-arm64.apk) | 53.1 MB | `21b6073c6d8a40e0…` |
| 🍎 **macOS (Apple Silicon)** | [`ChuHieu-MCP-Server-v1.2.0-macOS-arm64.dmg`](https://github.com/chuhieu173/chuhieu-mcp-releases/releases/latest/download/ChuHieu-MCP-Server-v1.2.0-macOS-arm64.dmg) | 144.4 MB | `658fc2b599893307…` |
| 🪟 **Windows 10/11 (Bộ cài chuẩn)** | [`ChuHieu-MCP-Server-v1.2.0-Windows-x64-Setup.exe`](https://github.com/chuhieu173/chuhieu-mcp-releases/releases/latest/download/ChuHieu-MCP-Server-v1.2.0-Windows-x64-Setup.exe) | 127.7 MB | `2834522904607413…` |
| 🪟 **Windows 10/11 (Bản Portable)** | [`ChuHieu-MCP-Server-v1.2.0-Windows-x64-Portable.zip`](https://github.com/chuhieu173/chuhieu-mcp-releases/releases/latest/download/ChuHieu-MCP-Server-v1.2.0-Windows-x64-Portable.zip) | 146.6 MB | `b16e106c946efecb…` |
| ⚡ **Hot-Update Backend & 51 Tools** | [`chuhieu-backend-ota.zip`](https://github.com/chuhieu173/chuhieu-mcp-releases/releases/latest/download/chuhieu-backend-ota.zip) | 238 KB | `396bb164e2806613…` |
| 📄 **Manifest Tự động Cập nhật** | [`manifest.json`](https://github.com/chuhieu173/chuhieu-mcp-releases/releases/latest/download/manifest.json) | JSON | — |

## 🛡️ Chống trùng LAN & Dự phòng tự động (Auto-Failover)

- Khi trong nhà vừa có **điện thoại Android** vừa có **máy Mac / Windows** cài ChuHieu MCP Server:
  - Ứng dụng tự động quét mạng Wi-Fi nội bộ, nhận diện nếu 2 máy đang giữ trùng cùng 1 loa XiaoZhi (qua mã băm ẩn danh 10 ký tự SHA-256, tuyệt đối không lộ WSS token).
  - Cho phép đặt máy tính ở chế độ **Chờ dự phòng tự động (`STANDBY`)**: không tranh chấp kết nối khi điện thoại đang chạy, và **tự động bật Server tiếp quản sau ~45 giây** nếu điện thoại hết pin hoặc rời khỏi nhà!

## 🚀 Hướng dẫn cài đặt nhanh

- **Trên macOS**: Mở file `.dmg` -> kéo **ChuHieu MCP Server** vào thư mục **Applications** -> mở ứng dụng (biểu tượng `MCP` sẽ xuất hiện trên thanh Menu Bar góc trên màn hình).
- **Trên Windows 10/11**: Chạy file `Setup.exe` (tự động tạo biểu tượng Desktop, tùy chọn khởi động cùng Windows và mở cổng LAN `8320` trong Windows Firewall) hoặc giải nén bản `Portable.zip` để chạy ngay.
- **Trên Android**: Tải file `.apk` -> mở ứng dụng -> chạm **BẬT SERVER** và tắt tối ưu pin 1 chạm.
