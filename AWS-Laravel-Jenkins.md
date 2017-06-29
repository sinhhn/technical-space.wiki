## Mục tiêu
* Cài đặt LEMP
* Cài đặt Jenkins
* Tạo job trên Jenkins
* Setting Webhook giữa Jenkins và Github
* Deploy
## Kiến trúc
![CI](https://github.com/sinhhn/technical-space/blob/master/images/CI.png)
## Cài đặt môi trường
### Production Environment
* Java SDK
  ```
  sudo add-apt-repository ppa:webupd8team/java
  sudo apt-get update
  sudo apt-get install oracle-java8-installer 
  ```
* Jenkins
  ```
  wget -q -O - https://pkg.jenkins.io/debian/jenkins-ci.org.key | sudo apt-key add -
  sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
  sudo apt-get update
  sudo apt-get install jenkins
  ```

* PHP
  ```
  sudo add-apt-repository ppa:ondrej/php
  sudo apt-get update
  sudo apt-get install php7.1 php-fpm7.1 
  ```
* nginx
  ```
  sudo apt-get install nginx
  ```
* Config nginx
  ``/etc/nginx/sites-available/default``
  ```
  server {
    listen 80 default_server;
    listen [::]:80 default_server ipv6only=on;

    server_name ec2-54-64-249-5.ap-northeast-1.compute.amazonaws.com;
    #server_name localhost;
    root /var/www/public;
    index index.php index.html index.htm;

    location / {
         try_files $uri $uri/ /index.php$is_args$args;
    }

    location ~ \.php$ {
        try_files $uri /index.php =404;
        fastcgi_index index.php;
        fastcgi_buffers 16 16k;
        fastcgi_buffer_size 32k;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_pass unix:/var/run/php/php7.1-fpm.sock;
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
  }

  ```

## Tạo jon trong jenkins và setting với Github
* Tạo job
