# Landing page Mầm non Tân Thời Đại – cơ sở An Khánh

Trang tuyển sinh năm học 2026–2027 (1 file `index.html` + thư mục `assets/`), không cần build.

## Chạy trang
- **Netlify:** Add new site → Import from Git → chọn repo này, để trống build command, publish directory `.`
  (hoặc bật GitHub Pages: Settings → Pages → Deploy from branch `main`, thư mục `/`).
- Tên miền phụ (nếu dùng): thêm CNAME trên PA Vietnam trỏ về `<ten-site>.netlify.app`.

## Form đăng ký
- Đầu phần `<script>` trong `index.html`: `const API_URL = '';` → dán link `/exec` của Apps Script.
  Để trống = chế độ demo (không gửi đi đâu).
- Code Apps Script nhận lead (Sheet → Getfly CRM → email báo qua SendGrid) nằm ở repo `ttd-gas`,
  thư mục `gas/landing-mn-an-khanh/`. Không để code hay API key backend trong repo này (repo công khai).
- Meta Pixel `1192439804923408`: PageView khi tải trang, `Lead` khi gửi form thành công.

## Chạy trên GitHub Pages
Settings → Pages → Source: Deploy from a branch → Branch `main`, thư mục `/ (root)` → Save.
Sau 1–2 phút trang chạy tại https://chiennv2311.github.io/landing-page-mnak/ . Mỗi lần push lên `main` trang tự cập nhật.
Gắn tên miền riêng: nhập vào ô Custom domain (vd `mnak.tanthoidai.edu.vn`), rồi thêm CNAME trên PA Vietnam trỏ về `chiennv2311.github.io`, bật Enforce HTTPS.
