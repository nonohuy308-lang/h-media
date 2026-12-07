# H Media — chuyển sang máy khác

Mã nguồn H Media 0.5.1 được lưu trong **H-Media-GitHub-Chuyen-May.zip**. Kho đã công khai, có thể tải mà không cần đăng nhập GitHub.

## Tải và chạy

1. Mở [gói mã nguồn](H-Media-GitHub-Chuyen-May.zip), bấm **Download raw file** để tải.
2. Giải nén, mở thư mục **H-Media-GitHub** có file `package.json`.
3. Cài Node.js 24 từ https://nodejs.org/ nếu máy chưa có.
4. Bấm **Mo-H-Media.cmd**, rồi mở http://127.0.0.1:4173.

Nếu dùng **Code → Download ZIP**, cần giải nén tiếp gói H-Media-GitHub-Chuyen-May.zip bên trong.

## Tiếp tục phát triển

Đọc **CHECKPOINT.txt** trong thư mục mã nguồn, hoặc [bản bàn giao](CHECKPOINT-MAY-KHAC.txt). Mở thư mục có `package.json` trong công cụ lập trình.

Kiểm tra: `node --test tests/*.test.mjs`. Đã qua 63/63 kiểm thử trước khi chuyển máy; API mạng xã hội trong kiểm thử dùng phản hồi mô phỏng.

Bản web: https://h-media-studio-huy.autumnalbasin128.chatgpt.site/ — vẫn cần tài khoản chủ sở hữu.

## Trạng thái tích hợp

Bản cục bộ dùng dữ liệu riêng. Gói mã nguồn không chứa token, cookie, khóa mã hóa hay dữ liệu vận hành. Facebook/TikTok còn bước cấu hình và xác minh; chưa xác nhận đăng bài thật thành công. Xác thực Javis bên ngoài chưa hoàn tất. Xem bản bàn giao trước khi tiếp tục.
