# Monitoring

![](images/monitoring.png)

![](images/lab_description.png)

**Target:** Lab **Monitoring** trên **OffSec Proving Grounds Play** chạy Nagios XI 5.6.0. Lab này yêu cầu mình exploit **authenticated RCE** và ứng dụng này có **`misconfigured file`** có thể chạy dưới quyền `root` rồi đọc flag `proof.txt`.

## 1. Recon & Vulnerability Assessment

### Quét cổng bằng Nmap

Đầu tiên, mình dùng Nmap để quét toàn bộ cổng TCP và thu thập thông tin dịch vụ.

```bash
nmap -sCV -p- -sS -T4 --open -n --min-rate 500 "$TARGET_IP"
```

![](images/nmap.png)

> Máy mục tiêu mở các cổng **22, 25, 80, 389, 443 và 5667**.

### Dò đường dẫn web bằng Gobuster

Mình thử mở web qua cả cổng `80` và `443`, nhưng trình duyệt cứ tải mãi. Mình chuyển sang Gobuster để xem máy chủ có phản hồi ở đường dẫn cụ thể nào không. Trong lệnh tham khảo này, tham số `-x php` thêm biến thể có đuôi `.php` vào các đường dẫn được thử.

```bash
gobuster dir -u "http://$TARGET_IP/" -w /usr/share/wordlists/dirb/common.txt
```

> Gobuster báo **`/index.php`** ở thư mục gốc trả về **HTTP `200`**. Khi mở đường dẫn này trên trình duyệt, mình vẫn gặp tình trạng tải mãi.

![](images/gobuster.png)

### Kiểm tra phản hồi bằng curl

Mình dùng `curl -I` để xem header phản hồi và đối chiếu với kết quả Gobuster. Hai lệnh dưới đây minh họa cách kiểm tra qua HTTP và HTTPS.

```bash
curl -v "http://$TARGET_IP/"
```

Các dấu hiệu trỏ tới `/nagiosxi/` khiến mình nghi ứng dụng là **Nagios XI**. Khi thử đường dẫn dành cho bản XI, trình duyệt chuyển hướng sang trang đăng nhập. Đây là lần đầu mình mở được một trang của ứng dụng trên trình duyệt.

![](images/curl.png)

![](images/login_page.png)

## 2. Initial Access

### Đăng nhập vào Nagios XI

Mình thử thông tin đăng nhập mặc định và vào được giao diện quản trị. Phiên bản hiển thị trên giao diện là **Nagios XI 5.6.0**.

![](images/admin_page.png)

### Từ Core Config Manager đến shell `nagios`

Trong **Core Config Manager → Commands**, mình thấy có thể định nghĩa lệnh kiểm tra. Sau khi tạo một command mới, mình tìm tiếp xem phần nào của Nagios sẽ gọi command đó.

![](images/core_config.png)

![](images/command.png)

Ở mục **Services**, mình mở dịch vụ **Ping** và thấy trường **Check Command**. Trường này xác định lệnh Nagios dùng khi chạy kiểm tra. Sau khi mình đổi cấu hình và bài kiểm tra chạy, Kali nhận được kết nối trên cổng `4444`.


> Shell ban đầu chạy dưới quyền **`nagios`**. Dùng `id` trong phiên shell để ghi lại UID và nhóm của tài khoản.

```bash
id
```

![](images/shell.png)

## 3. Privilege Escalation

### `sudo -l` bị treo sau khi ổn định shell

Mình dùng Python 3 để ổn định shell rồi kiểm tra các quyền sudo của tài khoản hiện tại.

```bash
sudo -l
```

> Các lệnh khác vẫn phản hồi, riêng `sudo -l` bị treo.

![](images/sudo_treo.png)

Mình chuyển sang Metasploit, tìm module theo từ khóa `nagiosxi` và chạy thử khoảng bốn đến năm lần nhưng đều thất bại. Sau đó, mình tìm được một script Python trên GitHub và thử thành công, lấy được shell `root`.

![](images/python_online.png)

### Thử lại `sudo -l` trên shell ban đầu

Mình muốn kiểm tra xem tài khoản `nagios` đã có những quyền gì ngay từ lúc kết nối. Lần này, mình chạy lệnh trên shell ban đầu, trước bước ổn định shell bằng Python 3.

```bash
sudo -l
```

> Lệnh trả kết quả và cho thấy tài khoản `nagios` được phép gọi script **`manage_service.sh`** qua sudo.

![](images/sudo_success.png)

### Kiểm tra quyền trên Bash

Khi xem cách `manage_service.sh` khởi động lại dịch vụ Nagios, mình thấy tài khoản `nagios` có thể thay đổi tệp mà quá trình khởi động lại sử dụng.

Nội dung của `manage_service.sh` :

![](images/manage_service_script.png)

Mình thực hiện các bước để fake file nagios để chèn **SUID Bit** vào /bin/bash.

```bash
find / -name "nagios" -type f 2>/dev/null
cd $PATH
mv nagios nagios2
echo -e '#!/bin/bash\nchmod u+s /bin/bash' > nagios
chmod +x nagios
python3 -c 'import pty; pty.spawn("/bin/bash")'
ls -la /bin/bash
```

![](images/priv_esc_1.png)

![](images/priv_esc_2.png)

> Bit **SUID** đã được bật trên Bash. Dấu `s` xuất hiện ở vị trí quyền thực thi của chủ sở hữu.

## 4. Result

Mình dùng `id` để xác nhận quyền của shell cuối cùng. Cuối cùng, mình đọc flag `proof.txt`. Lệnh dưới đây dùng khi đang đứng trong thư mục chứa file.

```bash
id
cat proof.txt
```

![](images/flag.png)

## 🚩 Flags

- `proof.txt` — **a6dc6c3475b2349cb3a0a1ed7e704d51**