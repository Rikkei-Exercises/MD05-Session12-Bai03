# Báo cáo bài tập: Cấu hình HTTP Security Headers trong Nginx

## 1. Mục tiêu

Bổ sung các HTTP Security Headers trên Nginx nhằm bảo vệ ứng dụng web khỏi các lỗ hổng phổ biến như Clickjacking, MIME-sniffing và tấn công hạ cấp giao thức HTTPS (SSL stripping).

---

## 2. Cấu hình Nginx sau khi cập nhật

File cấu hình hoàn chỉnh được lưu tại [`app.conf`](./app.conf):

```diff
     ssl_certificate /etc/nginx/ssl/server.crt;
     ssl_certificate_key /etc/nginx/ssl/server.key;

+    # Security Headers
+    add_header X-Frame-Options "SAMEORIGIN" always;
+    add_header X-Content-Type-Options "nosniff" always;
+    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
+
     location / {
         proxy_pass http://localhost:8080;
     }
```

Nội dung đầy đủ của `app.conf`:

```nginx
server {
    listen 443 ssl;
    server_name secure.example.com;

    ssl_certificate /etc/nginx/ssl/server.crt;
    ssl_certificate_key /etc/nginx/ssl/server.key;

    # Security Headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    location / {
        proxy_pass http://localhost:8080;
    }
}
```

---

## 3. Ý nghĩa các Security Headers

| Header | Giá trị | Tác dụng |
| --- | --- | --- |
| `X-Frame-Options` | `SAMEORIGIN` | Chống tấn công **Clickjacking** — chỉ cho phép nhúng trang trong `<iframe>` cùng origin (cùng domain, protocol, port). |
| `X-Content-Type-Options` | `nosniff` | Chống **MIME-sniffing** — buộc trình duyệt tuân thủ đúng `Content-Type` server trả về, tránh thực thi nhầm file độc hại (giảm nguy cơ XSS). |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Bật **HSTS** — yêu cầu trình duyệt chỉ truy cập site (và các subdomain) qua HTTPS trong 1 năm (`31536000` giây), chống tấn công hạ cấp xuống HTTP. |

> **Lưu ý:**
> - Tham số `always` giúp Nginx luôn trả về các header bảo mật ngay cả với các mã lỗi `4xx`/`5xx`.
> - Đặt `add_header` ở cấp `server` để áp dụng cho toàn bộ các `location` bên trong. Lưu ý trong Nginx, nếu một `location` con tự khai báo bất kỳ `add_header` nào khác thì nó sẽ không kế thừa các `add_header` từ block `server`.

---

## 4. Lệnh áp dụng và kiểm chứng

### Áp dụng cấu hình

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### Kiểm chứng HTTP Security Headers bằng `curl -I`

```bash
curl -I https://secure.example.com
```

*(Nếu đang test trên môi trường local/lab dùng chứng chỉ SSL tự ký, thêm cờ `-k`:)*

```bash
curl -Ik https://secure.example.com
```

Kết quả mong đợi trong phản hồi sẽ có đầy đủ 3 header:

```http
HTTP/1.1 200 OK
...
X-Frame-Options: SAMEORIGIN
X-Content-Type-Options: nosniff
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

---

## 5. Lưu ý nộp bài

Khởi tạo Git trong thư mục `Example-03-Nginx-Security-Headers`, đẩy hai file `app.conf` và `README.md` lên GitHub repository mới, sau đó copy link dán vào bài tập trên Portal.
