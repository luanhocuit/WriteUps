# FunboxEasyEnum

![](images/funboxeasynum.png)

![](images/lab_description.png)

**Target:** Lab này yêu cầu chúng ta khai thác **`File Upload Vulnerability`** để kích hoạt được **Reverse Shell**. Sau đó leo thang đặc quyền thông qua đoán mật khẩu để vào được 1 trong các `user` rồi từ đó có quyền `root` và đọc flag.

## 1. Recon & Vulnerability Assessment

### Quét cổng bằng Nmap

Đầu tiên, mình dùng Nmap để kiểm tra các cổng TCP trên máy mục tiêu.

```bash
nmap -sCV -p- -T4 -n --min-rate 500 <IP>
```

![](images/nmap.png)

| Cổng | Trạng thái | Dịch vụ |
| --- | --- | --- |
| `22/tcp` | `open` | SSH |
| `80/tcp` | `open` | HTTP |

Mình bắt đầu từ cổng `80` để khảo sát website. Cổng `22` sẽ dùng ở bước sau, khi mình đã xác nhận được tài khoản có thể đăng nhập.

![](images/main_page.png)

### Dò đường dẫn web bằng Gobuster

Sau khi mở website, mình dùng Gobuster để tìm các đường dẫn không xuất hiện trên trang chủ. Mình dò cả các tệp có đuôi `.php`. Lệnh dưới đây minh họa cú pháp cho bước này.

```bash
gobuster dir -u "http://<IP>:80/" -w /usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt -x php,txt
```

![](images/gobuster.png)

> Kết quả dò đường dẫn cho thấy có **`/mini.php`** và **`/phpmyadmin`**.

## 2. Initial Access

### Từ `/mini.php` đến shell `www-data`

Mình mở `/phpmyadmin` để kiểm tra chức năng của trang.

![](images/login_page.png)

> Đây là trang đăng nhập và mình cũng chưa có thông tin gì để khai thác.

Mình mở `/mini.php` để kiểm tra chức năng của trang.

![](images/mini_page.png)

> Đây là trang mà mình có thể upload các file tùy ý lên. Mình sẽ upload file `reverse-shell` lên đây.

![](images/reverse_shell_upload.png)

Sau khi upload lên thì mình truy cập vào `/php-reverse-shell.php` để kích hoạt.

![](images/initial_access.png)

```bash
nc -nvlp 4444
```

> Đồng thời mình cũng mở cổng 4444 để lắng nghe thì mình đã có `reverse shell`.

### Kiểm tra cấu hình phpMyAdmin

Từ shell `www-data`, mình kiểm tra thư mục phpMyAdmin và tìm thấy một tệp cấu hình kết nối cơ sở dữ liệu có chứa mật khẩu. Mình muốn xác định xem mật khẩu đó có được dùng lại cho tài khoản cục bộ nào không, nên thử chuyển user ngay trong reverse shell đang mở.

![](images/user_pass.png)

![](images/karla_login_success.png)

> Tài khoản **`karla`** chấp nhận mật khẩu tìm được trong tệp cấu hình.

Lần chuyển user này giúp mình xác nhận hai điểm trước khi rời reverse shell. Tài khoản `karla` tồn tại trên máy và mật khẩu tìm được cũng dùng được để xác thực tài khoản đó.

### Đăng nhập lại qua SSH

Sau khi xác nhận `karla` đăng nhập được, mình thoát khỏi phiên ban đầu và kết nối lại qua SSH trên cổng `22`. Mình chọn SSH để có phiên làm việc ổn định hơn cho bước kiểm tra quyền sudo.

```bash
ssh "karla@$IP"
```

## 3. Privilege Escalation

### Kiểm tra quyền sudo của `karla`

Trong phiên SSH, mình kiểm tra những lệnh `karla` được phép chạy qua sudo.

```bash
sudo -l
```

![](images/sudo_l.png)

Kết quả có phần **`(ALL : ALL) ALL`** ở mục tài khoản và nhóm được phép chạy lệnh. Quyền sudo của `karla` cho phép mình chuyển sang một phiên `root`. Mình dùng lệnh sau trong phiên SSH.

```bash
sudo su
```

![](images/root_access.png)

## 4. Result

Cuối cùng, mình đọc `local.txt` trong `/var/www` và `proof.txt` trong `/root`.

```bash
cat /var/www/local.txt
cat /root/proof.txt
```

![](images/flag.png)

## 🚩 Flags

- `local.txt` — **271db21601728acc160b4f51de4159fc**
- `proof.txt` — **eb6916b46f5ea2998db3617f3def0271**