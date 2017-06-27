## Mục đích
Tạo môi trường phát triển ứng dụng Web trên AWS

## Prerequiment
* EC2 Ubuntu AIM Instance 
* RDB MySQL Instance

## Kiến trúc
![kt](https://github.com/sinhhn/technical-space/blob/master/images/ar.png)

## Setup
* php
```
sudo add-apt-repository ppa:ondrej/php
sudo apt-get update
sudo apt-get -y install php7.1-fpm
```

* nginx
```
sudo apt-get install nginx
```
Sau khi nginx được cài đặt xong, tiến hành start service và kiểm tra kết quả cài đặt
```
sudo service nginx start
```
![nginx](https://github.com/sinhhn/technical-space/blob/master/images/nginx1.png)
Kết quả hiển thị như trên là đà cài nginx thành công.

## Optimize nginx
### Worker Processes and Worker Connections
Đây là 2 giá trị đầu tiên chúng ta nên xem xét để tối ưu.

**worker_processes**: Là số process đồng thời có thể được dùng để xử lý các connection đến nginx. Best practice là số này chúng ta dựa vào số core của CPU. Cứ 1 core thì tương đương với 1 ``worker_process``. Check số core của cpu:
```
grep processor /proc/cpuinfo | wc -l
```
Kết quả của ``t2.micro`` là 1

 **worker_connection**: là số kết nối nginx có thể đáp ứng đồng thời trên 1 ``worker_process``. Thông thường nginx 
sẽ set giá trị mặc định là 768, tuy nhiên ta nhớ rằng, đa phần các browser sẽ tạo 2 connection/server mỗi lần kết nối. Chính vì vậy ta nên chỉnh số này. Tham số này phụ thuộc vào giới hạn của mỗi core của CPU của chúng ta. Hãy kiểm tra giới hạn đó bằng cách sau:
```
ulimit -n   
```
Kết quả của ``t2.micro`` là 1024
Vậy hãy update nginx config:
``sudo vi /etc/nginx/nginx.conf``
```
worker_processes 1;
worker_connections 1024;
```
Chú ý rằng, số client mà nginx có thể đáp ứng được đồng thời trong 1s là phép nhân của tham số trên. Tức là với cấu hình như trên chúng ta có thể phục vụ được 1024 clients / 1s.

### Buffer
Buffer là vùng đệm nginx dùng để lưu dữ liệu từ client. Khi buffer bị đầy, nginx sẽ lưa ra disk khiến tốc độ truy vấn có thể bị ảnh hưởng.

**client_body_buffer_size**: Quy định vùng buffer dùng cho các request dạng POST.

**client_header_buffer_size**: Vùng buffer để lưu header của request

**client_max_body_size**: Maximum size của request từ client. Nếu request size vượt quá giá trị này thì nginx sẽ trả về lỗi 413 cho client.

**large_client_header_buffers**: maximum number và size của buffer cho large client headers.
```
client_body_buffer_size 10K;
client_header_buffer_size 1k;
client_max_body_size 8m;
large_client_header_buffers 2 1k;
```
### Timeouts 
Việc set timeout cũng có thể làm tăng hiệu năng của performance.
 
**client_body_timeout** và **client_header_timeout** là thời gian mà server sẽ chờ request header và request body của client kể từ khi request được tạo. Nếu không có body hoặc header được gửi đến, nginx sẽ báo lỗi 408.

Cuối cùng là **send_timeout**. Giá trị này là khoảng thời gian nginx sẽ chờ giữa 2 operation hoặc reading từ client. Nếu sau khoảng thời gian này client không có hoạt động gì thì nginx sẽ tự động close connection từ client đó.
```
client_body_timeout 12;
client_header_timeout 12;
keepalive_timeout 15;
send_timeout 10;
```

### Gzip Compression
Gzip giúp chúng ta giảm lượng data transfer trên network. Khi lượng data transfer được giảm thì thời gian nginx dành ra để phục vụ cho 1 request cũng giảm đi. Tuy nhiên chúng ta cũng nên chú ý rằng, nếu zip với hệ số cao thì CPU sẽ bị chiếm nhiều. Thế nên hãy setting nó 1 cách hợp lý
```
gzip             on;
gzip_comp_level  2;
gzip_min_length  1000;
gzip_proxied     expired no-cache no-store private auth;
gzip_types       text/plain application/x-javascript text/xml text/css application/xml;
```

### Caching file tĩnh
```
location ~* .(jpg|jpeg|png|gif|ico|css|js)$ {
expires 365d;
}
```
### Logging
```
access_log off;
```

Sau cùng chúng ta restart lại nginx
```
sudo service nginx restart
```
## Kết nối Webserver với RDS
Tạo RDS instance (MySQL) như dưới:

![rds](https://github.com/sinhhn/technical-space/blob/master/images/rds.png)

Sau đó từ Webserver ta có thể tạo 1 file PHP để kết nối tới RDS
```
<?php
$dbhost = $_SERVER['RDS_HOSTNAME'];
$dbport = $_SERVER['RDS_PORT'];
$dbname = $_SERVER['RDS_DB_NAME'];
$charset = 'utf8' ;

$dsn = "mysql:host={$dbhost};port={$dbport};dbname={$dbname};charset={$charset}";
$username = $_SERVER['RDS_USERNAME'];
$password = $_SERVER['RDS_PASSWORD'];

$pdo = new PDO($dsn, $username, $password);
?>
```
Trong đó: 
* RDS_HOSTNAME: connection endpoint (ie:techspace-dev.cr182u6pdgv9.ap-northeast-1.rds.amazonaws.com)
* RDS_PORT: MySQL port (ie 3306)
* RDS_DB_NAME: RDS Database name
* RDS_USERNAME: RDS Database user
* RDS_PASSWORD: RDS Database password
