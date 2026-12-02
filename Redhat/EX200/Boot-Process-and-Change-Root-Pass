### Boot Process & Change Root Pass
```
Cơ chế boot
1. BIOS/UEFI   Khởi tạo phần cứng, chọn thiết bị boot
      ▼
2. GRUB2       Nạp kernel và initramfs, truyền tham số kernel
      ▼
3. Kernel      Khởi tạo, giải nén initramfs vào RAM
      ▼
4. initramfs   Nạp driver, mở LUKS, kích hoạt LVM,
      │        mount root thật vào /sysroot
      │  ◄──── rd.break dừng ở đây
      ▼
5. switch_root Chuyển / sang root thật
      ▼
6. init thật   Mặc định là systemd: nạp SELinux policy,
      │        khởi động dịch vụ, hiện màn hình đăng nhập
      └──◄──── init=/bin/bash thay systemd bằng bash

Cách đổi pass root 
Với Redhat 9
1. Vào giao diện Grub nhấn e
2. Cuối dòng Linux nhập rd.break
3. Nhấn Ctrl + X để boot
4. mount -o remount,rw /sysroot
5. chroot /sysroot
6. passwd root
7. touch /.autorelabel
8. exit & exit

Với Redhat 10
1. Vào giao diện Grub nhấn e
2. Cuối dòng Linux nhập init=/bin/bash
3. Nhấn Ctrl + X để boot
4. mount -o remount,rw /
5. passwd root
6. touch /.autorelabel
7. exec /sbin/init

Systemd : Pid 1 được khởi chạy sau khi hệ thống boot kernal thành công
Cả 2 phương thức này đều ngăn Systemd khởi động, do đó các tiến trình xác thực như login, PAM đều chưa được load
```