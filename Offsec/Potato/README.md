# Potato

![](images/potato.png)

![](images/lab_description.png)

**Target:** Lab này yêu cầu chúng ta `bypass PHP authentication` để từ đó lợi dụng lỗi **`Local File Inclusion`** để đọc **credentials** để có thông tin của các user. Từ đó, lợi dụng **misconfigured sudo permissions** để leo thang đặc quyền lên `root`.

## 1. Recon & Vulnerability Assessment

### Quét cổng bằng Nmap

Đầu tiên, mình dùng Nmap để xác định các cổng đang mở và dịch vụ trên máy mục tiêu.

```bash
nmap -sCV -p- -T4 -n --min-rate 500 <IP>
```

![](images/nmap.png)

| Cổng | Trạng thái | Dịch vụ |
| --- | --- | --- |
| `22/tcp` | `open` | SSH |
| `80/tcp` | `open` | HTTP |
| `2112/tcp` | `open` | FTP |

### Tìm mã nguồn trang đăng nhập qua FTP

Mình kiểm tra FTP và đăng nhập bằng tài khoản `anonymous`. Trong danh sách tệp, mình tìm được **`index.php.bak`**.

![](images/ftp_connect.png)

> Bản backup chứa mã nguồn PHP của trang đăng nhập. Đọc mã nguồn giúp mình xem ứng dụng xử lý yêu cầu đăng nhập như thế nào và chọn hướng kiểm tra tiếp trên web.

![](images/index_php.png)

Tại đây có thể thấy server cấu hình lỗi ở đoạn như sau :

```php
strcmp($_POST['username'], "admin") == 0 && strcmp($_POST['password'], $pass) == 0)
```

→ Đoạn code ở đây lỗi là do dùng `==` thay vì `===` làm cho việc nếu người dùng nhập NULL thì `==` vẫn trả về 0 → `Bypass`

![](images/bypass_login.png)

> Mình truyền password dưới dạng mảng thì `Bypass` được

Song với đó mình cũng dùng gobuster để dò trang đăng nhập do truy cập ban đầu vào web chả có thông tin gì hết.

```bash
gobuster dir -u http://<IP>:80 -w /usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt -x php,txt
```

![](images/gobuster.png)

> Xác nhận trang `/admin` là trang đăng nhập

## 2. Initial Access

### Xác nhận phiên quản trị bằng cookie

Ứng dụng trả về một cookie phiên sau lần thử vượt qua bước xác thực. Mình dùng lại cookie đó trong một yêu cầu tới trang quản trị để xem máy chủ gán quyền gì cho phiên.

> Trang quản trị tải thành công khi gửi cookie vừa nhận. Kết quả này xác nhận phiên được ứng dụng chấp nhận với quyền truy cập quản trị.

Có thể gán cookie trước vô trình duyệt rồi truy cập thẳng vào `/admin/dashboard.php` do có hint từ lúc dùng **BurpSuite** → **`Go to the <a href="dashboard.php">`**

![](images/dashboard.png)

### Kiểm tra chức năng Logs bằng Burp Suite

Trong giao diện quản trị, mình mở mục **Logs** rồi bấm xem một log. Mình quan sát yêu cầu tương ứng trong Burp Suite để xem ứng dụng nhận thông tin chọn tệp như thế nào.

![](images/logs.png)

Khi kiểm tra **path traversal**, mình nhận được nội dung của một tệp hệ thống nằm ngoài thư mục log. Điều này cho thấy chức năng xem log có thể bị dùng để đọc tệp ở vị trí ngoài phạm vi dự kiến.

![](images/etc_passwd.png)

> Trong phản hồi khi đọc `/etc/passwd`, mình thấy bản ghi của tài khoản **`webadmin`** cùng một giá trị hash liên quan đến tài khoản này.

![](images/webadmin_pass.png)

### Đăng nhập SSH dưới quyền `webadmin`

Mình dùng John the Ripper để kiểm tra giá trị hash thu được. Sau khi tìm được mật khẩu phù hợp, mình thử đăng nhập SSH bằng tài khoản `webadmin` trên cổng `22`.

![](images/crack_hash.png)

> Đăng nhập thành công và có shell dưới quyền **`webadmin`**.

## 3. Privilege Escalation

### Kiểm tra quyền sudo của `webadmin`

Trong phiên SSH, mình chạy `sudo -l` để xem tài khoản hiện tại được phép chạy những lệnh nào với quyền cao hơn.

```bash
sudo -l
```

![](images/sudo_l.png)

Kết quả có mục cho phép chạy `/bin/nice` với mẫu đối số sau.

```text
(ALL : ALL) /bin/nice /notes/*
```

Điểm mình chú ý là `nice` nhận một chương trình để khởi chạy, còn quy tắc sudo dùng wildcard để so khớp đối số. Mẫu `/notes/*` trong quy tắc là điều kiện so khớp chuỗi. Bản thân điều kiện này không xác minh đường dẫn đích sau khi hệ thống phân giải nó.

Mình kiểm tra tác động của quyền này trong lab và mở được một phiên shell có quyền cao hơn.

![](images/root_access.png)

## 4. Result

Cuối cùng, mình đọc `local.txt` trong thư mục home của `webadmin` và `proof.txt` trong `/root`.

```bash
cat /home/webadmin/local.txt
cat /root/proof.txt
```

![](images/flag.png)

## 🚩 Flags

- `local.txt` — **36e27603f0263d1146d9017a3e70c8fc**
- `proof.txt` — **2a98ebb9d759ac50bb6452ef7feb3862**













