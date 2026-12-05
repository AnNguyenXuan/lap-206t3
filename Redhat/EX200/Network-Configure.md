### Managing Basic Network
```
hostnamectl : xem toàn bộ thông tin host
hostname : hiển thị tên đang chạy
man hostnamectl : xem docs về cấu hình 
hostnamectl hostname : đổi tên

Network Manager là tool sử dụng trên RHEL 10 dùng để cấu hình network
Cấu hình lưu tại /etc/NetworkManager/system-connections

nmcli con show
nmcli con del <name>
nmcli con con-name system-lab ipv4.add 192.168.20.99/24 ipv4.dns 192.168.20.254 ipv4.dns-search example.com ipv4.gateway 192.168.20.1 ipv4.method manual ipv6.method disabled type ethernet ifname enp0s3
nmcli con down <name> && nmcli con up <name>
Nếu muốn thêm 1 dns dùng +ipv4.dns 192.168.20.253

dns-search là domain mà hệ thống tự gắn thêm vào tên ngắn trước khi gửi truy vấn tới DNS server
Quy tắc ndots (mặc định là 1)

Resolver đếm số dấu chấm trong tên bạn nhập:
Tên nhập	Số dấu chấm	Cách xử lý
app	0 (ít hơn ndots)	Thử nối search domain trước (app.corp.local), nếu fail mới thử app
app.corp.local	2 (từ ndots trở lên)	Thử tên gốc trước, nếu fail mới nối search domain (app.corp.local.corp.local)
google.com	1 (bằng ndots)	Thử tên gốc trước

Dấu chấm ở cuối = chắc chắn là FQDN
ping app.corp.local.


Dnsmasq là một phần mềm nhỏ gọn, nhẹ, gộp nhiều dịch vụ mạng cơ bản vào một tiến trình duy nhất, thường dùng cho mạng nhỏ (lab, văn phòng, router gia đình, VM)
Split DNS là kỹ thuật dùng Dnsmasq để phân tách các truy vấn DNS vào các DNS Server khác nhau tùy cấu hình
Có 2 cách triển khai chính 

1. Triển khai NetworkManager tích hợp dnsmasq
dnf install dnsmasq

```