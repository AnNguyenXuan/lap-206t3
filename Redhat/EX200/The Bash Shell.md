## Bash Shell Linux
```
echo : In ra kết quả

Định nghĩa biến 
VR1=RHEL
VR2="I love linux"
export VR3="I love linux"
echo $VR1

Biến Local: Biến này được tạo và chỉ có giá trị trong phiên shell
Biến Môi trường: Biến này được tạo và có giá trị trongg mọi phiên shell

export VR1: Nạp biến VR1 vào môi trường
unset VR1: Loại VR1 khỏi biến môi trường

set,env,printenv: Hiển thị biến môi trường

PS1: \u@\h \W\$ -> root@lab-redhat10 ~#
\u : User
\h : hostname
\W : current diretory
\$ : Dấu hiệu kết thúc

alias : tùy biến tham số thực thi
ctrl + z: thoát về cửa sổ mà không ảnh hưởng lệnh hiện tại

Redirect dữ liệu
ls > ls.out : tương đương ls 1>ls.out ghi đè dữ liệu vào
ls >> ls.out : tương đương ls 1>>ls.out ghi thêm dữ liệu vào

Linux có 3 số đại diện các kênh vào ra
Số	Tên	    Dùng để	                    Mặc định
0	stdin	nhận dữ liệu vào	        bàn phím
1	stdout	xuất kết quả bình thường	màn hình
2	stderr	xuất thông báo lỗi	        màn hình

find / -name core -print 2>/dev/null 1>output.data
find / -name core -print &>output.data
find / -name core -print 1>output.data 2>&1

Ký tự & được sử dụng để đẩy dữ liệu cả hai kênh 1,2 ra cùng một file tuy nhiên không chạy đúng trên mọi shell
Do đó còn một cách viết khác ở dưới, lưu ý shell xử lý ký tự từ trái sang phải, lệnh sẽ đẩy kết quả vào output, sau đó đẩy nối lỗi vào phiên đang mở
/dev/null : là một file đặc biệt dùng để loại bỏ dữ liệu

[]: đại diện cho tìm kiếm trong khoảng
ví dụ [yw]: tìm kiếm match có chữ y hoặc w
[m-o]: tìm kiếm match có chữ từ m - o

!: khác
ví dụ [!m-o]: tìm kiếm match khác chữ từ m - o

^: bắt đầu 
ví dụ ^root: những dòng bắt đầu bằng chữ root

$: kết thúc
ví dụ root$: những dòng kết thúc bằng chữ root

.: thêm 1 ký tự
ví dụ accp.: sẽ tương đương ký tự accpt, accp1, v.v.

grep: in ra các dòng khớp với chuỗi
grep -v: in ra các dòng không khớp với chuỗi
grep -i: tìm không phân biệt hoa thường
grep -w: khớp đúng từ
grep -e: khai báo một mẫu cần tìm. có thể khai báo nhiều lần
grep -E 'cron|ly': biểu thức chính quy, in ra các dòng khớp một trong hai chuỗi dùng cho các mẫu + ? { } ( ) |

() & |: nhóm và hoặc, dùng khi có tham số -E
ví dụ ($|#): nhóm các dòng có kết thúc hoặc bắt đầu bằng #
nếu không có -E, ta sẽ phải dùng dấu \ để định nghĩa các mẫu trên

grep -ve '^$' -ve '^#' /etc/sshd/sshd_config
grep -vE '^($|#)' /etc/sshd/sshd_config
grep -v '^\($\|#\)' /etc/ssh/sshd_config  

\: dấu escape trong shell. loại bỏ hoàn toàn đặc tính các chữ đi sau nó
ví dụ rm \*: do có dấu \, * giờ chỉ là ký tự, không phải toàn bộ file trong thư mục hiện tại

"": cho phép shell xử lý các ký tự $,'',\ trong một số trường hợp
'': giữ nguyên mọi ký tự bên trong

system-wide file
/etc/bashrc
/etc/profile
/etc/profile.d

user shell startup file
.bashrc
.bash_profile
.gnome2
```