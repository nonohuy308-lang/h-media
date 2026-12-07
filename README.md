# H Media — chuyển sang máy khác

Mã nguồn H Media 0.5.1 được lưu trong **H-Media-GitHub-Chuyen-May.zip** ở kho riêng tư này.

## Tải và chạy

1. Đăng nhập GitHub bằng tài khoản sở hữu kho.
2. Mở [gói mã nguồn](H-Media-GitHub-Chuyen-May.zip), bấm **Download raw file** để tải.
3. Giải nén, mở thư mục **H-Media-GitHub** có file `package.json`.
4. Cài Node.js 24 từ https://nodejs.org/ nếu máy chưa có.
5. Bấm **Mo-H-Media.cmd**. Mở http://127.0.0.1:4173.

Nếu tải bằng **Code → Download ZIP**, cần giải nén tiếp gói H-Media-GitHub-Chuyen-May.zip bên trong.

## Tiếp tục sửa app

Mở thư mục đã giải nén trong công cụ lập trình và đọc **CHECKPOINT.txt** trước. Bản bàn giao cũng có ở [CHECKPOINT-MAY-KHAC.txt](CHECKPOINT-MAY-KHAC.txt).

Kiểm tra: `node --test tests/*.test.mjs`. Đã kiểm tra **63/63** trường hợp đạt trước khi chuyển máy. Các kiểm thử API mạng xã hội dùng phản hồi mô phỏng.

Bản web hiện có: https://h-media-studio-huy.autumnalbasin128.chatgpt.site/ — dùng đúng tài khoản chủ sở hữu.

## Giới hạn hiện tại

Bản cục bộ có dữ liệu riêng, không tự mang theo tài khoản mạng xã hội và dữ liệu máy chủ. Gói không chứa token, cookie, khóa mã hóa hoặc dữ liệu vận hành. Facebook/TikTok còn bước cấu hình và xác minh; chưa xác nhận đăng bài thật thành công. Kết nối Javis bên ngoài chưa hoàn tất. Xem bản bàn giao để tiếp tục đúng tiến độ.
