# ChuHieu MCP Server — Kho Phát Hành Android Chính Thức

Kho lưu trữ công khai các bản cài đặt **Android APK (arm64-v8a)** và gói cập nhật nóng **In-App Update** cho ứng dụng **ChuHieu MCP Server** (biến điện thoại Android thành máy chủ 51 công cụ AI XiaoZhi & trạm phát nhạc 24kHz chạy nền 24/7).

## 📥 Tải bản mới nhất (v1.1.0 • Build 2)

- **Gói cài đặt đầy đủ (arm64-v8a)**: [`ChuHieu-MCP-Server-v1.1.0-arm64.apk`](https://github.com/chuhieu173/chuhieu-mcp-releases/releases/latest/download/ChuHieu-MCP-Server-v1.1.0-arm64.apk)
- **Manifest tự động cập nhật (JSON)**: [`manifest.json`](https://github.com/chuhieu173/chuhieu-mcp-releases/releases/latest/download/manifest.json)
- **Gói cập nhật nóng Backend Python & 51 Tools**: [`chuhieu-backend-ota.zip`](https://github.com/chuhieu173/chuhieu-mcp-releases/releases/latest/download/chuhieu-backend-ota.zip)

## 🚀 Tính năng nổi bật trên v1.1.0

- **Cập nhật trực tiếp kép ngay trong ứng dụng (Dual In-App Update)**:
  - **Cập nhật APK 1 chạm**: Tự kiểm tra bản mới từ GitHub Releases hoặc máy Mac trong mạng LAN (`:8320`), xác thực chữ ký số `SHA-256`, cài đè giữ nguyên dữ liệu và tự bật lại dịch vụ chạy nền sau khi nâng cấp.
  - **Cập nhật nóng Backend & 51 Tools trong ~3 giây**: Tải gói `chuhieu-backend-ota.zip`, kiểm định cú pháp Python và nạp nóng tức thì không cần cài lại APK.
- **51 công cụ AI tiếng Việt & Trạm phát nhạc 24kHz**: Phát Album/Playlist liên tục (`/next_pcm`), lời bài hát Karaoke đồng bộ và tự động cập nhật URL nhạc cho loa qua giọng nói không cần Reset Wi-Fi.

## 📱 Hướng dẫn cài đặt nhanh

1. Tải file `.apk` ở trên về điện thoại Android (Android 8.0+, chip 64-bit `arm64-v8a`).
2. Mở ứng dụng **ChuHieu MCP Server** -> chạm nút tròn **BẬT SERVER** và bấm **Tắt giới hạn Pin cho App (1 chạm)**.
3. Dán link `wss://api.xiaozhi.me/mcp/?token=...` vào ô **Kết nối nhanh Loa XiaoZhi** để nhận URL nhạc cá nhân.
4. Từ các phiên bản tiếp theo, chỉ cần mở app và bấm **Kiểm tra cập nhật** ngay trên màn hình chính!
