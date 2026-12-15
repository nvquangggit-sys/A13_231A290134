# CREDITS — Lab A13

**Sinh viên:** Nguyễn Việt Quang
**MSSV:** 231A290134
**Lớp:** CNTT — LTDD
**Môn:** INT4211 — Lập trình di động
**Bài:** Lab A13 — SQLite (2): CRUD hoàn chỉnh, tìm kiếm & sắp xếp

## Nguồn tham khảo

- Đề bài và hướng dẫn thực hành Lab A13, khoa CNTT.
- Android Developers — *Save data using SQLite*:
  https://developer.android.com/training/data-storage/sqlite
- Android Developers — *android.database.sqlite.SQLiteDatabase* (insert/update/delete trả số dòng):
  https://developer.android.com/reference/android/database/sqlite/SQLiteDatabase
- Android Developers — *SQLiteOpenHelper* (`onUpgrade`, `onDowngrade`, transactions):
  https://developer.android.com/reference/android/database/sqlite/SQLiteOpenHelper
- Android Developers — *Access data using Cursor*:
  https://developer.android.com/reference/android/database/Cursor
- Android Developers — *Activity Result API*:
  https://developer.android.com/training/basics/intents/result
- Android Developers — *SearchView* và *menus*:
  https://developer.android.com/develop/ui/views/components/search/searchview
- Material Design — *Snackbar*:
  https://m3.material.io/components/snackbar/overview
- SQLite — *SQL As Understood By SQLite* (ALTER TABLE, LIKE, ORDER BY, transactions):
  https://www.sqlite.org/lang.html
- RFC 4180 — *Common Format and MIME Type for CSV Files*:
  https://www.rfc-editor.org/rfc/rfc4180
- Wikipedia — *Byte order mark* (BOM UTF-8 cho Excel):
  https://en.wikipedia.org/wiki/Byte_order_mark

## Công cụ

- Android Studio Quail 3 | 2026.1.3, JDK 17 (JBR đi kèm Android Studio)
- Gradle 9.5.0, Android Gradle Plugin 9.3.3, compileSdk 36 / minSdk 24 / targetSdk 36
- Emulator Pixel 6 API 34 (1080 × 2400, 420 dpi)
- `adb` (screencap, screenrecord, force-stop, run-as, pull), Database Inspector
- `adb screenrecord` (quay video demo), ffmpeg (kiểm tra thông số video), Word (DOCX → PDF),
  PyMuPDF (kiểm tra PDF), Python (tạo báo cáo, đo số liệu)
- Ảnh minh chứng là ảnh chụp thật từ emulator và cửa sổ Database Inspector; không chỉnh sửa nội dung.

## Thư viện dùng trong project

- AndroidX AppCompat 1.8.0 (AppCompatActivity, AlertDialog, SearchView, Toolbar qua
  `setSupportActionBar`)
- Material Components 1.14.0 (MaterialToolbar, FloatingActionButton, Snackbar; theme
  `Theme.Material3.Light.NoActionBar`)
- AndroidX RecyclerView 1.3.2
- AndroidX Activity / Core (EdgeToEdge, ActivityResultLauncher, ViewCompat — đi kèm AppCompat)
- Ô nhập, nút bấm và hộp thoại còn lại dùng `EditText`, `Button`, `TextView`, `AlertDialog` của
  AndroidX AppCompat / nền tảng Android

Không dùng ORM hay thư viện SQLite bên thứ ba; toàn bộ SQL viết tay trong `SinhVienDao`.
