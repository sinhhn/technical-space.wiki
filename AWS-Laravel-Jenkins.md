## Mục tiêu
* Tạo project với Angular CLI
* Cài đặt Jenkins
* Tạo job trên Jenkins
* Setting Webhook giữa Jenkins và Github
* Cài đặt môi trường production
* Deploy
## Cài đặt môi trường
### Production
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
### Development
* NodeJs
  ```
  curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
  sudo apt-get install -y nodejs
  ```
* Angular CI
  ```
  sudo npm install -g @angular/cli
  ```
* Git
  ```
  sudo apt-get install git
  ``` 
## Tạo jon trong jenkins và setting với Github
* Tạo job
