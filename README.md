# Xem TiVi — Bộ Cài Đặt Chính Thức (Public Release)

Ứng dụng **Xem TiVi** cho **Smart TV, Android TV Box (Mbox), Máy tính bảng & Điện thoại Android** (tối ưu cho thiết bị cấu hình thấp, hỗ trợ TV trực tiếp, Kho Phim Miễn Phí đa nguồn, Karaoke YouTube, Thu nhỏ PiP và Hẹn giờ tắt TV / App).

## Danh Sách File Cài Đặt APK

| Tên File | Phù Hợp Cho Thiết Bị | Kích Thước |
|---|---|---|
| `XemTV-Universal.apk` | **Khuyên dùng** cho mọi Smart TV / Android Box / Điện thoại | ~54 MB |
| `XemTV-Mbox-armeabi-v7a-32bit.apk` | Android TV Box / Mbox chip **32-bit (`armeabi-v7a`)** | ~18 MB |
| `XemTV-SmartTV-arm64-v8a-64bit.apk` | Smart TV / Điện thoại Android **64-bit (`arm64-v8a`)** | ~20 MB |
| `XemTV-x86_64.apk` | Giả lập Android / thiết bị chip Intel/AMD (`x86_64`) | ~22 MB |

> Xem hướng dẫn cài đặt & sử dụng chi tiết tại file [`HUONG_DAN_CAI_DAT.txt`](./HUONG_DAN_CAI_DAT.txt) hoặc tải trực tiếp trong mục **[Releases](https://github.com/chimien581/XemTV-Release/releases)**.

## Hướng Dẫn Cài Nhanh Qua ADB

```bash
adb connect <IP_THIET_BI>:5555
adb install -r XemTV-Universal.apk
```
