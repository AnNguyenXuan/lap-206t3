## Các loại file cơ bản trong linux
```
Ký hiệu	Loại
-	File thường
d	Thư mục
l	Liên kết mềm (symlink)
c	File thiết bị ký tự
b	File thiết bị khối
p	Named pipe
s	Socket

2 câu lệnh để xem loại file hiện tại file & stat

Cơ chế nén file trên linux 
tar : gom các file và thư mục thành một file duy nhất và giữ nguyên cấu trúc, do đó kích thước gần như không thay đổi, có metadata ở đầu file định dạng tar
các công cụ nén gzip và bzip2, hay xz và zstd sẽ thực thi việc nén dữ liệu, mỗi công cụ có điểm lợi thế khác nhau
có thể thực thi nén song song để tăng tốc độ

lệnh nén 
tar -cvf : tạo nén
tar -rvf : nén thêm các file, thư mục vào file nén có sẵn

restore
tar -xvf <tên file nén> <file bên trong> : chỉ giải nén 1 file chỉ định
tar -xvf <tên file nén> : giải nén toàn bộ file

Để nén với gzip : tham số z
Để nén với bzip2 : tham số j

Thêm cờ --selinux để lưu thông tin SELinux
```