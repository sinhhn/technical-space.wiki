## AWS Service Group
### Compute
#### EC2
* Overview
  EC2(Amazon Elastic Compute Cloud) là một dịch vụ cloud service(nền tảng tính toán trên cloud) của Amazon. EC2 giúp giảm chi phí cho phát triển cũng như vận hành.
![EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/images/overview_getting_started.png)
 
* Một số ưu điểm của EC2
  * Không phải đầu tư chi phí phần cứng ban đầu
  * Giảm chi phí bảo trì
  * Deploy nhanh và đơn giản

* Sử dụng EC2
  * Tạo Instance
    * Kết nối tới Amazon EC2 console tại https://console.aws.amazon.com/ec2/
    * Từ console dashboard chọn **Launch Instance**
    * Chọn một **AMI** (một image máy ảo được tạo bởi amazon) 
    * Chọn **Instance Type** (Instance Type là các cấu hình máy ảo được amazon định nghĩa trước ví dụ: t2.micro)
    * Chọn Review and Launch
    * Tại **Review and Launch** chọn các option cho **Security Groups**:
      * Chọn **Edit security groups**
      * Trong **Configure Security Group**, chọn **Select an existing security group**
      * Chọn security group từ danh sách các security group.
      * Chọn **Review and Launch**
    * Trong **Review and Launch** page chọn **Launch**
    * Chọn key có sẵn hoặc tạo key mới
    * Chọn **View Instances** để quay lại màn hình console

  * 


#### ECS

### Storage

### Database


### Artificial intelligence