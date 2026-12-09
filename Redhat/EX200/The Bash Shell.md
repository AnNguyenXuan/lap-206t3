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

Redirect dữ liệu
ls > ls.out : tương đương ls 1>ls.out ghi đè dữ liệu vào
ls >> ls.out : tương đương ls 1>>ls.out ghi thêm dữ liệu vào
```