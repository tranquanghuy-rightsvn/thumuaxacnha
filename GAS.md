# GAS.md — quy ước phần Google Apps Script của site Thành Nam

Phạm vi hiện tại: **chỉ nhận form "Liên hệ báo giá"**, lưu vào Google Sheet và báo qua email.
Chưa có trang quản trị nội dung.

I. Đăng nhập: Không áp dụng (chưa có trang quản trị).

II–IV. Quản lý / sửa / xoá nội dung: Không áp dụng (nội dung sửa trực tiếp trong `html/`).

V. Form công khai "Liên hệ báo giá" (`/lien-he`):
   - Field: `name` (họ tên), `phone` (BẮT BUỘC), `service` (dịch vụ), `address` (địa chỉ công
     trình), `message` (nhu cầu). Kèm `page` (trang gửi) và `formType` = "contact".
   - Honeypot: `_hp`, ẩn bằng class `.hp-field` trong `html/css/style.css`. Mất rule này thì
     form hỏng im lặng, nên sau mỗi lần sửa CSS phải kiểm tra lại.
   - Mỗi số điện thoại gửi tối đa 1 lần / 20 giây.
   - Lưu Sheet và gửi mail độc lập nhau: chỉ báo lỗi cho khách khi CẢ HAI cùng hỏng.
   - Mail gửi tới Script Property `NOTIFY_EMAIL`. Gmail thường giới hạn 100 mail/ngày; vượt
     quá thì yêu cầu vẫn nằm trong Sheet.
   - Site gọi bằng `fetch()` với `Content-Type: text/plain;charset=utf-8` để né CORS preflight.

VI. Form công khai khác: Không áp dụng.

VII. UX: nút gửi khoá trong lúc chờ; gửi xong hiện thông báo; lỗi thì giữ nguyên nội dung khách
   đã nhập và hiện số điện thoại + Zalo.

VIII. Lưu trữ: Google Sheet "Thành Nam - Yêu cầu báo giá", tab `Contacts`, các cột:
   `id, created_at, name, phone, service, address, message, page, status`
   (`status` mặc định là "Mới").

IX. Bug đã gặp: chưa có.

X. Script Properties (tên cố định):
   - `NOTIFY_EMAIL` — email nhận yêu cầu. Hàm `setup` điền datka44444@gmail.com nếu còn trống.
   - `SPREADSHEET_ID` — `setup` tự tạo Sheet và tự lưu.

## Triển khai

- `gas/` nằm trong `.gitignore`, đưa lên bằng `clasp push`, rồi cập nhật đúng deployment đang dùng
  để giữ nguyên URL `/exec` (hằng `GAS_EXEC_URL` trong `html/js/main.js`).
- Lần đầu: chủ script mở Apps Script, chọn hàm `setup`, bấm Run và cấp quyền.
