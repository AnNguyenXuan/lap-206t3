### Managing Software
```
DNF là trình quản trị package thay thế YUM cũ, hỗ trợ từ RHEL 8, chạy mặc định từ RHEL 9, 10. Phân phối 2 loại repo chính
1. BaseOS : chứa RPM package cung cấp dịch vụ lớp OS
2. AppStream : chứa các package chạy ở lớp người dùng

Application Stream là các thành phần phần mềm, có 3 dạng
RPM : Gói truyền thống, File được cài vào các vị trí chuẩn như /usr/bin và /usr/lib64. Các thư viện phụ thuộc thường được dùng chung trong hệ thống.
SCL : Vẫn dùng gói RPM, nhưng cài vào khu vực riêng, thường là /opt/rh/. Nhờ vậy một phiên bản khác có thể tồn tại song song với bản mặc định.
    sudo dnf install gcc-toolset-N
    scl enable gcc-toolset-N bash   # mở shell dùng bản này
    gcc --version
    exit                            # quay về môi trường cũ
Flatpak : Thường dùng cho ứng dụng desktop có giao diện. Ứng dụng chạy trong sandbox và dùng một runtime (bộ thư viện nền) tách khỏi thư viện của hệ thống. Mức cách ly phụ thuộc vào quyền cấp cho từng ứng dụng.
    flatpak remotes                 # các nguồn đã cấu hình
    flatpak remote-ls <tên-remote>  # ứng dụng có trong nguồn
    flatpak install <tên-remote> <app-id>
    flatpak run <app-id>

Lớp module bị loại bỏ trên RHEL 10 mà được phát hành dưới dạng RPM thường hoặc Software Collection, với Ứng dụng desktop có Flatpak
Ví dụ với RHEL 8,9:
    dnf module list
    sudo dnf module install nodejs:<stream>
Tuy nhiên với RHEL 10:
    dnf list 'nodejs*'
    sudo dnf install <tên-gói>

Đăng ký repo RHEL 10
subscription-manager register
subscription-manager repos --list-enabled

Local DNF Repo
Mount ISO DVD vào hệ thống
mount /dev/sr0 /mnt
mkdir -p /root/BaseOS
mkdir -p /root/AppStream
cp -av /mnt/BaseOS/* /root/BaseOS
cp -av /mnt/AppStream/* /root/AppStream

Tạo local repo
vi /etc/yum/local.repo
[BaseOS]
name=BaseOS-Repo
baseurl=file:///root/BaseOS
enabled=1
gpgcheck=1
gpgkey=/etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release

[AppStream]
name=AppStream-Repo
baseurl=file:///root/AppStream
enabled=1
gpgcheck=1
gpgkey=/etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release

Đọc docs về cấu hình dnf
man dnf.conf

Flatpak là một hệ thống đóng gói và phân phối ứng dụng cho Linux, cho phép cài cùng một ứng dụng trên hầu hết các bản phân phối (RHEL, Fedora, Ubuntu, Arch...) mà không phụ thuộc vào gói riêng của từng distro.
Đặc điểm chính:
      Tự chứa (bundled): ứng dụng mang theo thư viện cần thiết, hoặc dùng các "runtime" dùng chung, nên ít bị lỗi thiếu dependency.
      Sandbox: ứng dụng chạy trong môi trường cô lập, bị giới hạn quyền truy cập file, mạng, thiết bị. An toàn hơn so với cài bằng RPM.
      Độc lập với hệ thống: cập nhật ứng dụng không ảnh hưởng đến các gói của OS, và ngược lại.
      Nguồn phổ biến: kho Flathub (flathub.org) có hàng nghìn ứng dụng như Firefox, Spotify, Discord, GIMP...
```