
# DriftingBlues6

![](images/driftingblues6.png)

![](images/lab_description.png)

**Target:** Lab này yêu cầu chúng ta khai thác lỗi **Textpattern CMS 4.8.3** để chèn có được Reverse Shell. Sau đó leo thang đặc quyền bằng **`Dirty COW Kernel CVE`** để có quyền `root`. 

## 1. Recon & Vulnerability Assessment

### Quét cổng TCP

Đầu tiên, mình dùng Nmap để xác định các cổng mở trên máy mục tiêu. Đây là cú pháp tham khảo để quét toàn bộ cổng TCP và nhận diện dịch vụ.

```bash
nmap -sS -p- -T4 -n --min-rate 500 "$TARGET_IP"
```

> Kết quả quét cho thấy cổng **`80/tcp`** mở và có dịch vụ HTTP.

![](images/nmap.png)

Mình mở trang chủ trên trình duyệt. Trang này chưa cho mình manh mối để đi tiếp, nên mình kiểm tra các đường dẫn web khác.

![](images/page.png)

### Tìm trang đăng nhập qua `robots.txt`

Mình kiểm tra `/robots.txt` để xem website có liệt kê đường dẫn nào chưa thấy trên trang chủ không.

![](images/robots.png)

> Nội dung `robots.txt` dẫn mình tới **`/textpattern/textpattern`**.

Khi mở đường dẫn này, mình thấy trang đăng nhập của **Textpattern**. Lúc này mình đã biết giao diện quản trị nằm ở đâu, nên tiếp tục tìm các tệp công khai có thể chứa thông tin liên quan.

![](images/login_page.png)

### Tìm file ZIP qua Gobuster

Mình dùng Gobuster để dò đường dẫn từ thư mục gốc của website. Đây là cú pháp tham khảo.

```bash
gobuster dir -u "http://<IP>:80/" -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

![](images/gobuster1.png)

> Gobuster tìm thấy thư mục **`/spammer/`** ngay ở gốc web.

Khi mở thư mục này trên trình duyệt, mình thấy tệp **`spammer.zip`** và tải về máy. File ZIP được bảo vệ bằng mật khẩu, nên mình dùng `fcrackzip` để tìm mật khẩu trước khi giải nén.

![](images/spammer_dir.png)

![](images/fcrackzip.png)

### Đọc thông tin trong `creds.txt`

Sau khi tìm được mật khẩu của file ZIP, mình giải nén và nhập mật khẩu khi `unzip` yêu cầu.

```bash
7z x spammer.zip
```

![](images/unzip.png)

> File giải nén được là **`creds.txt`**, bên trong có một cặp username và password (mayer:lionheart) 


## 2. Initial Access

### Đăng nhập Textpattern

Mình quay lại `/textpattern/textpattern` và thử cặp thông tin đăng nhập trong `creds.txt`.

![](images/main_page.png)

> Đăng nhập thành công và vào được giao diện quản trị **Textpattern**.

### Kiểm tra chức năng tải tệp lên

Trong giao diện quản trị, mình mở mục quản lý tệp và thử tải lên một tệp PHP và cũng dùng thêm `gobuster` để dò ra vị trí mà **file** được upload lên.

```bash
gobuster dir -u "http://<IP>:80/textpattern" -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

![](images/file_page.png)

![](images/upload_success.png)

![](images/gobuster2.png)

![](images/textpattern_files.png)

Máy chủ thực thi tệp và kết nối shell được thiết lập. Mình dùng `id` ngay trong phiên mới để xác định quyền của tiến trình.

```bash
id
```

![](images/shell_login.png)

> Kết quả xác nhận shell ban đầu chạy dưới quyền **`www-data`**.

## 3. Privilege Escalation

### Kiểm tra hướng Dirty COW

Sau khi xác nhận mình đang ở shell `www-data`, mình đọc lại mô tả lab. Mô tả nhắc đến **Dirty COW**, nên mình chuyển sang kiểm tra hướng leo thang đặc quyền ở Linux kernel. Đây là bước chuyển từ quyền thực thi mã trong ngữ cảnh máy chủ web sang việc kiểm tra đặc quyền cục bộ trên máy.

Mình dùng SearchSploit để tìm mã thử nghiệm liên quan, chuyển mã sang máy lab rồi biên dịch tại đó. Trong lần chạy của mình, chương trình yêu cầu đặt mật khẩu mới và sau đó trả về thông tin tài khoản để đăng nhập. Mình dùng thông tin đó để chuyển sang tài khoản mới.

![](images/priv_esc.png)

### Xác nhận quyền của phiên mới

Sau khi chuyển tài khoản, mình chạy lại `id` trong chính phiên shell mới.

```bash
id
```

![](images/root_access.png)

> Kết quả xác nhận phiên mới có **UID `0`**, tức quyền `root`.

## 4. Result

Sau khi xác nhận quyền `root`, mình đọc flag trong thư mục `/root`.

```bash
cat /root/proof.txt
```

![](images/flag.png)

## 🚩 Flags

- `proof.txt` — **0c201a7d964f9b2eb36bdd2f49490794**


