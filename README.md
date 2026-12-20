# Comic Downloader App

Công cụ hỗ trợ lưu trữ truyện tranh và album hình ảnh từ phiên duyệt web cá nhân, bao gồm:
- **ComicDownloaderApp (.exe):** Ứng dụng Desktop chạy độc lập trên Windows (đã tích hợp sẵn môi trường .NET và `Magick.NET`).
- **ComicExtension (.zip):** Tiện ích mở rộng cho trình duyệt Chrome / Edge / Brave (Manifest V3).

---

## 📥 Tải về
Truy cập mục **[Releases](../../releases)** để tải 2 file của phiên bản mới nhất:
1. `ComicDownloader-v1.0.0-win-x64.exe`
2. `ComicStreamCatcher-Extension-v1.0.0.zip`

---

## Hướng dẫn cài đặt

### 1. Cài đặt Extension trên trình duyệt
1. Giải nén file `ComicStreamCatcher-Extension-v1.0.0.zip` vào một thư mục cố định *(không xóa thư mục này sau khi cài)*.
2. Mở trình duyệt và truy cập `chrome://extensions` (hoặc `edge://extensions`).
3. Bật **Developer mode (Chế độ dành cho nhà phát triển)** ở góc trên bên phải.
4. Bấm **Load unpacked (Tải tiện ích đã giải nén)** và chọn thư mục vừa giải nén.
5. Ghim (Pin) biểu tượng ứng dụng lên thanh công cụ trình duyệt.

### 2. Chạy ứng dụng Desktop
Mở trực tiếp file `ComicDownloader-v1.0.0-win-x64.exe`.
> **Lưu ý:** Do file phát hành chưa có chứng chỉ chữ ký số (Code Signing Certificate), Windows SmartScreen có thể hiện cảnh báo ở lần mở đầu tiên. Bạn chọn **More info** → **Run anyway** để khởi chạy bình thường.

---

## Cách sử dụng
1. Mở ứng dụng Desktop **`ComicDownloaderApp`** trên máy tính.
2. Mở trang truyện tranh hoặc album ảnh trên trình duyệt.
3. Bấm biểu tượng **Comic Stream Catcher** trên thanh công cụ và bật chế độ bắt ảnh.
4. Lướt xem trang web như bình thường — ảnh sẽ tự động được chuyển về ứng dụng Desktop.
5. Quay lại ứng dụng Desktop để đặt tên thư mục và bấm lưu về máy.

---

## Lưu ý
Công cụ chỉ phục vụ mục đích lưu trữ cá nhân từ chính phiên duyệt web của người dùng. Vui lòng tôn trọng bản quyền tác giả và không phát tán lại nội dung trái phép.
