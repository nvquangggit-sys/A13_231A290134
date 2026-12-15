# Lab A13 — SQLite (2): CRUD hoàn chỉnh, tìm kiếm & sắp xếp

**Sinh viên:** Nguyễn Việt Quang — **MSSV:** 231A290134 — **Lớp:** CNTT (LTDD)
**Môn:** INT4211 — Lập trình di động
**Namespace:** `vn.edu.vhu.ltdd.a13crud` — **applicationId:** `vn.edu.vhu.ltdd.a12sqlite`
**CSDL:** phiên bản 4 (nâng từ v3 của A12 bằng `ALTER TABLE`)

Ứng dụng quản lý sinh viên hoàn chỉnh: thêm, đọc, sửa, xóa; tìm kiếm theo tên / mã / lớp;
ba kiểu sắp xếp; kiểm tra dữ liệu ở ba lớp; xóa có xác nhận và **Hoàn tác**; xóa mềm với
**Thùng rác**; xuất danh sách ra **CSV UTF-8**. Toàn bộ SQL nằm trong một lớp DAO, không có
câu SQL nào trong Activity.

![Màn hình chính với 3 sinh viên mẫu](docs/screenshots/a13_home.png)

## Sản phẩm nộp

| Sản phẩm | Vị trí |
|----------|--------|
| Mã nguồn Android (9 lớp Java, 5 layout, 2 menu) | `app/` |
| Báo cáo DOCX + PDF (52 trang, 19 bảng, 20 hình) | `docs/BaoCao_LabA13_231A290134.docx` / `.pdf` |
| Video demo (42,52 giây, 720 × 1600) | `docs/A13_231A290134_demo.mp4` |
| Ảnh minh chứng (48 tệp PNG) | `docs/screenshots/` |
| Bằng chứng nâng cấp CSDL + CSV | `docs/logs/` |
| Repo công khai | https://github.com/nvquangggit-sys/A13_231A290134 |

## Tính năng

- **CRUD đầy đủ** — `insert` trả id, `update`/`delete` trả số dòng; mọi thao tác ghi đều
  kiểm tra giá trị trả về thay vì giả định thành công.
- **Tìm kiếm** theo họ tên, mã sinh viên và lớp bằng `LIKE ?` với `%` nằm trong tham số
  (`selectionArgs`), không nối chuỗi.
- **Sắp xếp** theo họ tên / điểm giảm dần / mã sinh viên qua danh sách trắng `cotSapXep(int)`.
- **Kiểm tra ba lớp** — XML (`inputType`, `maxLength`), Java (`setError` tại đúng ô),
  CSDL (`NOT NULL`, `UNIQUE`).
- **Một Form cho hai việc** — `FormActivity` phân biệt thêm/sửa bằng extra trong `Intent`.
- **Activity Result API** — một launcher dùng cho cả thêm mới và sửa.
- **Xóa có xác nhận + Hoàn tác** — Snackbar khôi phục đúng bản ghi, giữ nguyên `id`.
- **Xóa mềm + Thùng rác** — cột `da_xoa`, khôi phục / xóa vĩnh viễn / dọn sạch.
- **Xuất CSV UTF-8** — có BOM cho Excel, đúng RFC 4180, ghi vào thư mục riêng của app.
- **Thống kê bằng SQL** — `COUNT`, `AVG`, `COUNT … >= 5`, `MAX`, số mục trong thùng rác.

## Kiến trúc

```
MainActivity ─┐
FormActivity ─┼→ SinhVienDao → DbHelper → /data/data/vn.edu.vhu.ltdd.a12sqlite/databases/quanlysv.db
TrashActivity ┘
```

- **Activity** chỉ đọc ô nhập, kiểm tra dữ liệu và gọi DAO — **0 lời gọi CSDL** trong cả ba Activity.
- **`SinhVienDao`** là nơi duy nhất chứa SQL nghiệp vụ: CRUD, `LIKE`, `ORDER BY`, giao dịch,
  thống kê, xóa mềm. Mọi giá trị đi qua `ContentValues` hoặc `?`.
- **`DbHelper`** giữ `DB_VERSION = 4`, `CREATE TABLE`, dữ liệu mẫu, `onUpgrade` bằng
  `ALTER TABLE` và `onDowngrade`.

## Cấu trúc thư mục

Số trong ngoặc là tổng số dòng thực tế của tệp (đếm cả dòng trống):

```
app/src/main/java/vn/edu/vhu/ltdd/a13crud/
├── MainActivity.java       // toolbar, SearchView, sắp xếp, xóa, CSV, thống kê (315 dòng)
├── FormActivity.java       // một form cho thêm mới + sửa, kiểm tra 3 lớp (185)
├── TrashActivity.java      // thùng rác: khôi phục, xóa vĩnh viễn, dọn sạch (155)
├── SinhVienDao.java        // toàn bộ SQL: CRUD, LIKE, ORDER BY, giao dịch (413)
├── DbHelper.java           // DB_VERSION 4, onCreate/onUpgrade/onDowngrade (161)
├── SinhVienAdapter.java    // adapter danh sách chính, interface OnSuKien (91)
├── ThungRacAdapter.java    // adapter danh sách thùng rác (90)
├── XuatCsv.java            // ghi CSV UTF-8 có BOM (75)
└── SinhVien.java           // mô hình Serializable 8 trường (79)

app/src/main/res/
├── layout/activity_main.xml, activity_form.xml, activity_trash.xml,
│          item_sinh_vien.xml, item_thung_rac.xml
├── menu/menu_main.xml, menu_trash.xml
├── values/strings.xml, colors.xml, dimens.xml, themes.xml
└── drawable/bg_input.xml, bg_stats.xml, divider.xml

docs/
├── screenshots/             // 48 ảnh minh chứng thật
├── logs/                    // logcat nâng cấp, .db v3, .db v4, CSV
├── A13_231A290134_demo.mp4
└── BaoCao_LabA13_231A290134.docx / .pdf
```

## Cấu trúc CSDL (phiên bản 4)

```sql
CREATE TABLE sinh_vien (
    id      INTEGER PRIMARY KEY AUTOINCREMENT,
    ma_sv   TEXT NOT NULL UNIQUE,
    ho_ten  TEXT NOT NULL,
    lop     TEXT,
    diem    REAL DEFAULT 0,
    email   TEXT,
    lop_id  INTEGER,
    da_xoa  INTEGER NOT NULL DEFAULT 0      -- v4: xóa mềm
);
CREATE INDEX idx_sinh_vien_da_xoa ON sinh_vien (da_xoa);

CREATE TABLE lop (
    id      INTEGER PRIMARY KEY AUTOINCREMENT,
    ten_lop TEXT NOT NULL UNIQUE
);
```

Lịch sử phiên bản:

- **v1** — bảng `sinh_vien` cơ bản.
- **v2** (NC4 của A12) — thêm cột `email`.
- **v3** (NC3 của A12) — thêm bảng `lop` và cột `lop_id`.
- **v4** (A13) — thêm cột `da_xoa` và chỉ mục, phục vụ xóa mềm.

## Nâng cấp v3 → v4 — điểm nhấn của đề

`onUpgrade` **không** `DROP TABLE`; dữ liệu A12 được giữ nguyên:

```java
@Override
public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
    Log.w(TAG, "onUpgrade " + oldVersion + " → " + newVersion);

    if (oldVersion < 2) {
        db.execSQL("ALTER TABLE " + TABLE + " ADD COLUMN " + COL_EMAIL + " TEXT");
        Log.d(TAG, "  · đã thêm cột " + COL_EMAIL);
    }
    if (oldVersion < 3) {
        db.execSQL("CREATE TABLE IF NOT EXISTS " + TABLE_LOP + " (" +
                COL_LOP_PK + " INTEGER PRIMARY KEY AUTOINCREMENT, " +
                COL_TEN_LOP + " TEXT NOT NULL UNIQUE)");
        db.execSQL("ALTER TABLE " + TABLE + " ADD COLUMN " + COL_LOP_ID + " INTEGER");
        db.execSQL("INSERT OR IGNORE INTO " + TABLE_LOP + " (" + COL_TEN_LOP + ") " +
                "SELECT DISTINCT " + COL_LOP + " FROM " + TABLE +
                " WHERE " + COL_LOP + " IS NOT NULL AND " + COL_LOP + " <> ''");
        db.execSQL("UPDATE " + TABLE + " SET " + COL_LOP_ID + " = " +
                "(SELECT " + COL_LOP_PK + " FROM " + TABLE_LOP +
                " WHERE " + COL_TEN_LOP + " = " + TABLE + "." + COL_LOP + ")");
        Log.d(TAG, "  · đã thêm bảng " + TABLE_LOP + " và cột " + COL_LOP_ID);
    }
    if (oldVersion < 4) {
        db.execSQL("ALTER TABLE " + TABLE + " ADD COLUMN " + COL_DA_XOA +
                " INTEGER NOT NULL DEFAULT 0");
        db.execSQL(SQL_CREATE_INDEX);
        Log.d(TAG, "  · đã thêm cột " + COL_DA_XOA + " (xóa mềm)");
    }
}
```

Để bản A13 cài đè và kích hoạt đúng `onUpgrade` trên tệp `quanlysv.db` cũ,
`applicationId` **giữ nguyên** `vn.edu.vhu.ltdd.a12sqlite`; chỉ `namespace` đổi thành
`vn.edu.vhu.ltdd.a13crud`.

Bằng chứng thật trong `docs/logs/`:

| Tệp | Nội dung |
|-----|----------|
| `logcat_nang_cap_db.txt` | `onUpgrade 3 → 4` và xác nhận đã thêm cột `da_xoa` |
| `db_v3_truoc_nang_cap.db` | `user_version = 3`, 7 cột, 3 dòng sinh viên, 2 dòng lớp |
| `db_v4_sau_nang_cap.db` | `user_version = 4`, thêm `da_xoa`, chỉ mục, 3 dòng cũ còn nguyên |
| `sinhvien_20261211_012131.csv` | 312 byte, BOM `ef bb bf`, 4 sinh viên, tiếng Việt đúng |

Hai ảnh Database Inspector (`docs/screenshots/db_inspector_truoc.png` / `db_inspector_sau.png`)
chụp trước và sau khi nâng cấp. Ảnh “sau” ở trạng thái `[DETACHED]` vì tiến trình bị khởi động
lại khi cài đè; báo cáo giải thích rõ và đối chiếu thêm bằng hai tệp `.db` đọc trực tiếp.

## Ba lớp kiểm tra dữ liệu

| Lớp | Cơ chế | Người dùng thấy gì |
|-----|--------|--------------------|
| 1. Giao diện (XML) | `inputType="number"` + `maxLength="12"`, `numberDecimal`, `textEmailAddress` | Bàn phím đúng loại, không gõ được chữ/dấu trừ |
| 2. Java (`FormActivity.luu()`) | Rỗng, `NumberFormatException`, `NaN`, 0–10, email thiếu `@`, trùng mã | Viền đỏ + câu giải thích tại đúng ô (`setError`) |
| 3. CSDL | `NOT NULL`, `UNIQUE`, `DEFAULT` | `insert` trả −1, `update` trả 0 — bài kiểm tra và báo lỗi |

## Tìm kiếm và sắp xếp

```java
// LIKE: % nằm trong tham số, giá trị không bao giờ thành mã lệnh
String dieuKien = DK_CON;
String[] thamSo = null;
if (!TextUtils.isEmpty(tuKhoa)) {
    dieuKien = "(" + DbHelper.COL_HO_TEN + " LIKE ? OR "
            + DbHelper.COL_MA_SV + " LIKE ? OR "
            + DbHelper.COL_LOP + " LIKE ?) AND " + DK_CON;
    String mau = "%" + tuKhoa.trim() + "%";
    thamSo = new String[]{mau, mau, mau};
}
Cursor c = db.query(DbHelper.TABLE, null, dieuKien, thamSo,
        null, null, cotSapXep(kieuSapXep));

// ORDER BY: tên cột không thể đi qua ?, nên dùng danh sách trắng
private String cotSapXep(int kieu) {
    switch (kieu) {
        case SX_DIEM_GIAM: return DbHelper.COL_DIEM + " DESC";
        case SX_MA_SV:     return DbHelper.COL_MA_SV + " ASC";
        case SX_HO_TEN:
        default:           return DbHelper.COL_HO_TEN + " COLLATE NOCASE ASC";
    }
}
```

## Xóa mềm, Thùng rác và Hoàn tác

- Xóa thường chỉ đặt `da_xoa = 1`; mọi truy vấn đọc danh sách/thống kê lọc `da_xoa = 0`
  (riêng `trungMaSv` cố ý không lọc để khớp ràng buộc `UNIQUE`).
- Snackbar **Hoàn tác** đặt cờ về 0 — bản ghi giữ nguyên `id`, không tăng `AUTOINCREMENT`,
  không mất liên kết `lop_id`.
- `TrashActivity` cho **Khôi phục**, **Xóa vĩnh viễn** (`DELETE` thật, chỉ khi `da_xoa = 1`)
  và **Dọn sạch** trong một giao dịch.
- Xóa toàn bộ danh sách đang hiển thị dùng `xoaNhieu(ids)` trong giao dịch; Hoàn tác dùng
  `khoiPhucNhieu(ids)`.
- Mã sinh viên trong thùng rác vẫn chiếm `UNIQUE`, nên khi trùng mã app báo riêng:
  “Mã này đang nằm trong thùng rác — khôi phục hoặc xóa vĩnh viễn trước”.

## Xuất CSV

- Ghi vào `getExternalFilesDir(null)` — không cần quyền bộ nhớ.
- Ba byte đầu `EF BB BF` (BOM) để Excel nhận đúng UTF-8.
- Bọc trường trong nháy kép khi chứa `,` `"` hoặc xuống dòng; nhân đôi `"` theo RFC 4180.
- Tên tệp `sinhvien_yyyyMMdd_HHmmss.csv`; điểm luôn dạng `9.50` với `Locale.US`.

## Build & chạy

```bash
# Windows
set JAVA_HOME=C:\Program Files\Android\Android Studio\jbr
gradlew.bat assembleDebug
```

APK: `app/build/outputs/apk/debug/app-debug.apk` (6.962.095 byte, `versionCode 4`).

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
adb shell am start -n vn.edu.vhu.ltdd.a12sqlite/vn.edu.vhu.ltdd.a13crud.MainActivity
adb logcat -s A13_231A290134
```

Cấu hình: Gradle 9.5.0, AGP 9.3.3, compileSdk 36, minSdk 24, targetSdk 36, Java 17.

## Kiểm thử

10 tình huống bắt buộc của đề đã chạy thật trên Pixel 6 API 34; bảng kết quả đầy đủ ở
Mục 6.1 của báo cáo. Tóm tắt:

| # | Tình huống | Kết quả thật |
|---|-----------|--------------|
| 1 | Thêm sinh viên hợp lệ | 4 dòng, ĐTB 8.55, Snackbar “Đã lưu” |
| 2 | Thêm trùng mã | Lỗi đỏ tại ô mã, không thêm |
| 3 | Sửa rồi `force-stop`, mở lại | Thay đổi vẫn còn (ghi xuống đĩa) |
| 4 | Sửa mã thành mã người khác | Báo trùng, không ghi đè |
| 5 | Sửa nhưng giữ nguyên mã | Lưu bình thường (`AND id <> ?`) |
| 6 | Xóa rồi Hoàn tác | Bản ghi trở lại, giữ nguyên `id` |
| 7 | Nhập điểm 11 (và −1) | Báo ngoài khoảng 0–10; dấu trừ bị `numberDecimal` chặn |
| 8 | Gõ `'` và `' OR 1=1 --` khi tìm | 0 kết quả, không crash, không lộ dữ liệu |
| 9 | Đổi sắp xếp rồi xoay máy | Thứ tự giữ nguyên |
| 10 | Xóa toàn bộ, tắt app, mở lại | Vẫn trống, ĐTB 0.00, thông báo danh sách rỗng |

## Video demo

`docs/A13_231A290134_demo.mp4` — 42,52 giây, 720 × 1600: mở danh sách (Bốn 9.5) → sửa thành
8.8 → Cập nhật → “Đã lưu” → `force-stop` → mở lại → Bốn vẫn 8.8.

## Báo cáo

`docs/BaoCao_LabA13_231A290134.docx` và bản PDF: 52 trang, 19 bảng, 20 hình, gồm lý thuyết
`UPDATE`/`DELETE`, nâng cấp CSDL, DAO, FormActivity, MainActivity, 10 kịch bản kiểm thử, hai
tính năng nâng cao, tự đánh giá và bốn phụ lục (danh mục 48 ảnh, cấu trúc project, đối chiếu
quy cách mã, bằng chứng nâng cấp + CSV).

## Ghi chú về ảnh minh chứng

48 ảnh trong `docs/screenshots/` là ảnh chụp thật từ emulator Pixel 6 (API 34, 1080 × 2400)
bằng `adb screencap`, và 2 ảnh chụp vùng cửa sổ Database Inspector. Hai tệp được ghi chú rõ
trong Phụ lục A và **không** dùng làm bằng chứng: `a13_loi_diem_am.png` (khung hình chuyển
cảnh bị chồng bàn phím) và `a13_fix_binh.png` (ô mã bị gõ thừa chữ số, chỉ minh hoạ bố cục).
