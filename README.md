# Trang gọi món tại bàn (đặt trên GitHub Pages)

Thư mục này là trang khách mở khi quét mã QR trên bàn. Trang chạy trên GitHub Pages, **không** chạy trên Apps Script, và chỉ gọi dữ liệu từ Web App qua đường link `/exec`.

## Đưa lên GitHub (làm một lần)

1. Tạo tài khoản tại https://github.com (nếu chưa có).
2. Bấm **New repository** → đặt tên, ví dụ `goi-mon` → chọn **Public** → **Create repository**.
3. Trong repository vừa tạo, bấm **Add file → Upload files**, kéo thả 4 file `goimon.html`, `index.html`, `config.js` và `phien-ban.json` → **Commit changes**.
4. Vào **Settings → Pages** → mục *Branch* chọn `main` và `/ (root)` → **Save**.
5. Đợi khoảng 1–2 phút. Link trang gọi món sẽ có dạng `https://<tên-tài-khoản>.github.io/goi-mon/goimon.html`.

> Trang gọi món là file **`goimon.html`**. File `index.html` là **ứng dụng quản lý của nhân viên**, chạy thẳng trên GitHub Pages và lấy dữ liệu từ link `/exec` trong `config.js` (không cần dán `Index.html` vào Apps Script). Link có mã bàn `?b=…` (mã QR in trước đây) tự chuyển sang `goimon.html`.

## Nối với ứng dụng

1. Mở `config.js` trên GitHub (biểu tượng ✏️ để sửa) và kiểm tra `API_URL` là link `/exec` của Web App đang dùng → **Commit changes**.
2. Trong ứng dụng: **Quản trị → Thông tin quán → Khách gọi món bằng mã QR tại bàn** → dán link GitHub Pages ở bước 5 → **Lưu thông tin quán**.
3. **Quản trị → Bàn & khu vực → 🔳 Mã QR gọi món → 🖨 In tất cả**, cắt và dán mã lên từng bàn.

Khi tạo bản triển khai mới có link `/exec` khác, chỉ cần sửa `API_URL` trong `config.js`; mã QR đã in vẫn dùng được.

## Trang chỉ hiện "Đang tải thực đơn…" hoặc báo không kết nối được

Mở link sau trong **cửa sổ ẩn danh** (thay bằng link /exec của bạn): `https://script.google.com/macros/s/.../exec?api=ping`
- Thấy dòng chữ bắt đầu bằng `{"ok":true` → Web App đúng; kiểm tra lại `API_URL` trong `config.js`.
- Ra **trang đăng nhập Google** → Web App chưa cho khách truy cập: Apps Script → **Triển khai → Quản lý các bản triển khai → ✏️** → *Người có quyền truy cập*: **Bất kỳ ai** → *Phiên bản*: **Phiên bản mới** → **Triển khai**. (Không chọn "Bất kỳ ai có Tài khoản Google".)
- Thấy chữ khác / trang ứng dụng → chưa dán file `GoiMon.gs` hoặc chưa triển khai Phiên bản mới.

## Cập nhật trang

Khi có bản mới: thay `goimon.html`, `index.html` **và** `phien-ban.json` (giữ nguyên `config.js`). Khách đang mở trang sẽ thấy thanh "Trang gọi món đã có bản mới – Tải lại"; ứng dụng của chủ quán báo đỏ nếu trang trên GitHub chưa được cập nhật.
