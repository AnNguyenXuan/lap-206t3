## Quản lý người dùng cơ bản
```
who : ai đang login
w (what) : đang làm gì
last : lịch sử login và reboot thành công (/var/log/wtmp)
lastb : lịch sử login không thành công (var/log/btmp)

/etc/passwd : chứa thông tin user
/etc/shadow : chứa password user và các setup liên quan đến password được tham chiếu đến /etc/login.defs
/etc/group : chứa thông tin group
/etc/gshadow : chứa password group
```