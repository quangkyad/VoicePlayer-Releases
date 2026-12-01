<div align="center">

# 🎙️ VoicePlayer

### Biến âm thanh của bạn thành tiếng nói trong trò chơi

**Ứng dụng Android dành cho thiết bị đã root · Phát triển tại Việt Nam 🇻🇳**

[![Android](https://img.shields.io/badge/Android-Rooted-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/quangkyad/VoicePlayer-Releases/releases)
[![Version](https://img.shields.io/badge/Version-1.5-2563EB?style=for-the-badge)](https://github.com/quangkyad/VoicePlayer-Releases/releases/tag/v1.5)
[![Status](https://img.shields.io/badge/Status-Experimental-F59E0B?style=for-the-badge)](https://github.com/quangkyad/VoicePlayer-Releases/releases)

[![Tải APK](https://img.shields.io/badge/TẢI_APK-VoicePlayer-2563EB?style=for-the-badge&logo=github&logoColor=white)](https://github.com/quangkyad/VoicePlayer-Releases/releases/tag/v1.5)

[Phiên bản phát hành](https://github.com/quangkyad/VoicePlayer-Releases/releases) • [Báo lỗi](https://github.com/quangkyad/VoicePlayer-Releases/issues) • [Đề xuất tính năng](https://github.com/quangkyad/VoicePlayer-Releases/issues/new)

</div>

---

## ✨ VoicePlayer là gì?

VoicePlayer cho phép phát các đoạn âm thanh có sẵn vào luồng microphone của ứng dụng được chọn trên Android đã root. Điều khiển âm thanh ngay trong trò chơi bằng cửa sổ nổi, không cần chuyển qua lại giữa các ứng dụng.

## 🚀 Tính năng

| Tính năng | Mô tả |
| :--- | :--- |
| 🎙️ Audio Injection | Đưa âm thanh vào luồng thu của ứng dụng đích bằng Android AudioPolicy |
| 🎮 Cửa sổ nổi | Điều khiển phát âm thanh ngay trên giao diện trò chơi |
| 🎯 Chọn ứng dụng | Chọn ứng dụng đích đã cài đặt |
| 🎵 Thư viện âm thanh | Quản lý, đổi tên và xóa các đoạn âm thanh |
| 🔁 Phát lặp | Lặp lại đoạn âm thanh theo nhu cầu |
| 🔊 Âm lượng | Điều chỉnh và lưu mức âm lượng |
| 📍 Ghi nhớ vị trí | Lưu vị trí cửa sổ nổi |
| ⚡ Độc lập | Tích hợp bộ giải mã và Injector, không cần Termux hay FFmpeg riêng |
| 🌙 Giao diện | Phong cách gaming tối, tiếng Việt |
| 🛡️ Chữ ký cố định | APK phát hành được ký bằng khóa RSA 4096 bit |

## 📥 Tải xuống

**VoicePlayer v1.5 — Bản thử nghiệm**

- [Trang phát hành v1.5](https://github.com/quangkyad/VoicePlayer-Releases/releases/tag/v1.5)
- [Tải trực tiếp VoicePlayer-V1.5.apk](https://github.com/quangkyad/VoicePlayer-Releases/releases/download/v1.5/VoicePlayer-V1.5.apk)
- [SHA256SUMS.txt](https://github.com/quangkyad/VoicePlayer-Releases/releases/download/v1.5/SHA256SUMS.txt)

Chỉ tải APK từ repository chính thức này. Không cần tải Source code (zip/tar.gz).

## 📱 Yêu cầu

- Thiết bị Android đã root và có quyền `su` hoạt động.
- Cho phép hiển thị trên ứng dụng khác.
- ROM và hệ thống âm thanh tương thích với AudioPolicy/Remote Submix.
- Khả năng tương thích phụ thuộc thiết bị, ROM và ứng dụng đích; chưa được kiểm thử rộng rãi.

## 🛠️ Hướng dẫn sử dụng

1. Tải APK từ Releases và cài đặt.
2. Mở VoicePlayer, cấp quyền root và quyền cửa sổ nổi khi được yêu cầu.
3. Thêm các tệp âm thanh vào thư viện (thư mục `Download/VoicePlayer`).
4. Chọn ứng dụng đích.
5. Bật cửa sổ nổi, mở ứng dụng đích và sử dụng nút phát âm thanh.

> Nếu bản cũ dùng chữ ký khác, cần gỡ bản cũ trước khi cài. Sao lưu dữ liệu cần thiết trước khi gỡ.

## 📋 Nhật ký phiên bản

### v1.5
- Tích hợp Injector trực tiếp trong APK.
- Kiểm tra quyền root, lưu âm lượng và hỗ trợ phát lặp.
- Bổ sung icon ứng dụng, nút báo lỗi và thông tin tác giả.
- Phát hành APK có chữ ký cố định thông qua GitHub Actions.

## 🔐 An toàn và quyền riêng tư

VoicePlayer cần quyền root để thực hiện chức năng chính. Chỉ cấp quyền khi bạn tin tưởng ứng dụng. Không chia sẻ khóa ký hoặc thông tin nhạy cảm trong báo cáo lỗi. Sử dụng âm thanh có quyền sử dụng, tôn trọng người nghe và quy định của trò chơi hoặc ứng dụng đích.

Repository này dành cho phân phối APK và tiếp nhận phản hồi; mã nguồn ứng dụng được quản lý riêng tư. Không tuyên bố tương thích với mọi thiết bị hoặc mọi hệ thống chống gian lận.

## 🐞 Báo lỗi & đóng góp ý tưởng

Mở [GitHub Issues](https://github.com/quangkyad/VoicePlayer-Releases/issues/new) hoặc nhấn **Báo lỗi** trong ứng dụng. Vui lòng cung cấp phiên bản VoicePlayer, mẫu máy, Android/ROM, phương thức root, ứng dụng đích, các bước tái hiện và log đã loại bỏ dữ liệu nhạy cảm.

## 💙 Ủng hộ dự án

Nếu VoicePlayer hữu ích, hãy dành một ⭐ cho repository và gửi phản hồi để giúp cải thiện các phiên bản tiếp theo.

---

<div align="center">

**VOICEPLAYER**

*Your audio. Your voice.*

**Xây dựng bởi Quang kỳ 🇻🇳**

[GitHub](https://github.com/quangkyad) • [Releases](https://github.com/quangkyad/VoicePlayer-Releases/releases) • [Issues](https://github.com/quangkyad/VoicePlayer-Releases/issues)

</div>
