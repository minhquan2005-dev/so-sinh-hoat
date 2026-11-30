# Sổ sinh hoạt — hướng dẫn đưa lên mạng cho cả nhà dùng

Kết quả: 1 link duy nhất (ví dụ `https://tenban.github.io/so-sinh-hoat/`). Mỗi người đăng nhập bằng Google hoặc email,
có sổ riêng, mọi thứ tự lưu và đồng bộ giữa điện thoại – máy tính. Cài lên màn hình chính như một app.
Tất cả miễn phí. Làm một lần khoảng 15 phút.

Thư mục này có 8 file: `index.html`, `config.js`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`,
`firestore.rules`, `HUONG-DAN.md`.

---

## Bước 1 — Tạo Firebase (chỗ lưu dữ liệu + đăng nhập)

1. Vào https://console.firebase.google.com → đăng nhập Gmail → **Create a project / Tạo dự án**.
   Đặt tên `so-sinh-hoat`, tắt Google Analytics → Create.
2. Menu trái **Build → Authentication → Get started**. Ở tab **Sign-in method** bật:
   - **Google** (chọn email hỗ trợ là Gmail của bạn) → Save
   - **Email/Password** → bật dòng đầu → Save

## Bước 2 — Tạo cơ sở dữ liệu

1. Menu trái **Build → Firestore Database → Create database**.
2. Location chọn `asia-southeast1 (Singapore)` → chọn **Start in production mode** → Create.
3. Sang tab **Rules**, xoá hết, dán nội dung file `firestore.rules` vào → **Publish**.
   (Luật này đảm bảo mỗi người chỉ đọc/ghi được sổ của chính mình.)

## Bước 3 — Lấy cấu hình, dán vào `config.js`

1. Bấm bánh răng ⚙️ cạnh "Project Overview" → **Project settings** → kéo xuống **Your apps** → bấm biểu tượng **</>** (Web).
2. Đặt tên app `so-sinh-hoat` (không tick Hosting) → Register app.
3. Firebase hiện đoạn `const firebaseConfig = { apiKey: "...", authDomain: "...", ... }`.
4. Mở `config.js` bằng Notepad, chép từng giá trị vào đúng dòng (giữ dấu ngoặc kép) → Lưu.

## Bước 4 — Đưa web lên GitHub Pages (lấy link)

1. Tạo tài khoản ở https://github.com (nhớ **username**).
2. Bấm **+ → New repository**, tên `so-sinh-hoat`, chọn **Public** → Create repository.
3. Bấm link **uploading an existing file** → kéo **tất cả file** trong thư mục này vào → **Commit changes**.
4. Vào **Settings → Pages** → Source: **Deploy from a branch**, Branch: `main`, thư mục `/ (root)` → Save.
5. Đợi 1–2 phút, link sẽ là: `https://USERNAME.github.io/so-sinh-hoat/`
6. Quay lại Firebase → **Authentication → Settings → Authorized domains → Add domain** → nhập `USERNAME.github.io` → Add.
   (Thiếu bước này thì đăng nhập sẽ báo "Tên miền web chưa được thêm vào Firebase".)

## Bước 5 — Dùng như app

- Mở link, đăng nhập. Mỗi người trong nhà tự đăng nhập bằng Gmail/email của họ.
- **iPhone:** mở link bằng Safari → nút Chia sẻ → **Thêm vào MH chính**.
- **Android:** mở bằng Chrome → menu ⋮ → **Cài đặt ứng dụng / Thêm vào màn hình chính**.
- Máy tính (Chrome/Edge): biểu tượng cài đặt ở thanh địa chỉ.

## Cập nhật web sau này

Chỉ cần thay file **`index.html`** trên GitHub (vào repo → Add file → Upload files → kéo file mới vào → Commit).
**Không thay `config.js`.** Cả nhà mở lại app là có bản mới, dữ liệu giữ nguyên vì nằm trên Firebase.

## Chuyển dữ liệu từ bản cũ (link Claude)

Mở link Claude cũ → **Cài đặt → Sao chép dữ liệu**. Sang web mới, đăng nhập → **Cài đặt** → dán vào ô
"Hoặc dán dữ liệu đã sao chép" → **Nhập dữ liệu đã dán**.

## Giao diện Rừng / Biển

Mỗi người tự chọn trong **Cài đặt → Giao diện**. Lựa chọn được lưu theo tài khoản, sáng/tối tự theo chế độ của máy.

## Lưu ý

- Nhắc việc chỉ kêu chuông khi app đang mở (kể cả để chạy nền trên máy tính). Trên điện thoại, đóng app thì không có thông báo.
- Gói miễn phí của Firebase dư sức cho một gia đình dùng hằng ngày.
