## Quản lý người dùng nâng cao
```
chage : lệnh để kiểm tra trạng thái người dùng 
-d : Set the last password change date, corresponds field 3 in shadow file
-E : Set the account expiration date, corresponds field 8 in shadow file (YYYY-MM-DD)
-l : Display password aging attributes for a user account
-m : Minimum number of days that must elapse before the password can be changed, corresponds field 4 in shadow file
-M : Maximum number of days of password validity before the password expires and it must be changed, corresponds field 5 in shadow file

passwd
-d : Remove user password without expiring the account
-e : Forces password change at next login
-i : Defines the number of days of inactivity after the password expiry and before the account is locked. It corresponds to field 7 in the shadow file
-l : Locks a user account
-n : Specifies the number of days that must elapse before the password can be changed. It corresponds to field 4 in the shadow file
-S : Displays the status information for a user
-u : Unlock user account
-x : Denotes the maximum number of days of password validity before the user password expires and it must be changed. It corresponds to field 5 in the shadow file

usermod
-L : Lock
-u : Unlock

sudoers là file được thiết kế để định nghĩa user có quyền gì khi thực thi sudo

chown and chgrp : sử dụng để đổi quyền user và group của file, folder
whoami : Hiển thị tên
su - : khởi động môi trường đăng nhập User đầy đủ, nếu không có thì môi trường shell hiện tại không thay đổi
```