# Digital Portfolio — Sample Template (Bản mẫu trắng)

Đây là bản mẫu giao diện **Digital Portfolio** (Intro 3D toàn màn hình + 9 tab riêng biệt) đã **xóa trắng toàn bộ thông tin cá nhân, ảnh thật và báo cáo gốc** để bạn tự điền và đăng lên GitHub Pages.

## Cấu trúc thư mục

```text
sample-template/
├── index.html          # Toàn bộ giao diện, tương tác và dữ liệu mẫu
├── avt.jpg             # Thay bằng ảnh đại diện của bạn
├── avt2.jpg            # Thay bằng ảnh polaroid phụ
├── back.jpg            # Hình nền bàn làm việc 3D (có thể giữ nguyên hoặc đổi)
├── assets/             # Bộ 11 sticker đất sét 3D & vector dùng sẵn
└── ảnh báo cáo/
    └── Hình 1.jpg      # Đặt ảnh minh chứng báo cáo (Hình 1.jpg, Hình 2.jpg, ...)
```

## Cách tùy chỉnh nhanh

1. **Thay thông tin cá nhân:** Mở `index.html`, nhấn `Ctrl + F` tìm dấu `[` và lần lượt điền vào các ô `[Họ và tên]`, `[MSSV]`, `[Lớp / Khóa]`, `[Tên Trường – Khoa]`, `[Tên học phần]`.
2. **Đổi chữ cái tên lớn trên thẻ Giới thiệu:** Tìm `class="name-display"` và đổi 4 chữ `N A M E` thành tên của bạn.
3. **Thay ảnh:** Chép đè ảnh thật vào đúng tên `avt.jpg`, `avt2.jpg` và thêm các ảnh báo cáo vào thư mục `ảnh báo cáo/` (cập nhật lại đường dẫn `ảnh báo cáo/Hình X.jpg` tương ứng từng bước).
4. **Nhúng PDF từ Google Drive:** Thay `YOUR_DRIVE_FILE_ID_1` .. `YOUR_DRIVE_FILE_ID_6` và `YOUR_DRIVE_FOLDER_ID` bằng ID chia sẻ công khai từ Google Drive của bạn.
5. **Sửa danh sách tài liệu Bài 2 & ma trận Bài 6:** Tìm `const B2_SOURCES =` và `const B6_MATRIX =` ở cuối file `index.html`.
6. **Đăng lên GitHub Pages:** Copy toàn bộ nội dung **bên trong** thư mục `sample-template/` vào repo GitHub của bạn → `Settings` → `Pages` → chọn nhánh `main` và thư mục `/ (root)` → `Save`.
