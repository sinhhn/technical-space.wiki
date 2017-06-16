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
    * Chọn **Review and Launch**
    * Tại **Review and Launch** chọn các option cho **Security Groups**:
      * Chọn **Edit security groups**
      * Trong **Configure Security Group**, chọn **Select an existing security group**
      * Chọn security group từ danh sách các security group.
      * Chọn **Review and Launch**
    * Trong **Review and Launch** page chọn **Launch**
    * Chọn key có sẵn hoặc tạo key mới
    * Chọn **View Instances** để quay lại màn hình console

  * Kết nối đến instance

    Có một vài cách để kết nối đến 1 instance được tạo ra ở trên. Tuy nhiên có hai cách phổ biến nhất đó là dùng       web browser và ssh. Phần này cách bạn có thể xem cụ thể:
    * Kết nối bằng browser
      * Cài java và enable nó trên browser
      * Từ Amazon EC2 console chọn **Instances**
      * Chọn một instance và **Connect**
      * Chọn **A Java SSH client directly from my browser (Java required)**
      * Amazone EC2 sẽ tự động xác nhận DNS của instance và tạo public DNS cho bạn. Hoàn thành quá trình trên và chọn **Launch SSH Client**
        * Nhập thông tin đăng nhập
        * Trong **Private Key Path** chọn path đến file private key của bạn.
      * Chọn **run** (nếu cần thiết chọn Yes để xác nhận certificate)

    * Kết nối bằng ssh 
      * Tạo ssh config tại ```~/.ssh/config```
        ```
        Host Your_Host
        Hostname EC2_HOST
        Port 22
        User Your_Username
        IdentityFile FULL_PATH_TO_PRIVATE_KEY_FILE
        ```
      * ssh: ```ssh  Your_Host```

### Database
#### RDS
* Overview

  Amazon RDS(Amazon Relational Database Service) là một cloud service của Amazon. RDS giúp cho việc cài đặt, mở  rộng, một Relational Database trở nên dễ dàng hơn.

* Các thành phần của RDS
  * DB Instance
     Là một database environment trên cloud. Một DB instance có thể chứa nhiều database user tương tác với database instance đó qua cùng công cụ và ứng dụng. Mỗi một DB instance tương ứng chạy một DB Engine. Mỗi DB Engine lại có các chức năng mà engine đó hỗ trợ. 

  * Regions and Availability Zones

     Khu vực chứa DB instance. Ví dụ như **North America, Europe, or Asia**

  * Security Groups

     Security group định nghĩa kiểm soát truy cập đến DB. Tức là chỉ khi set DB instance sử dụng một security group xác định nào đó thì chỉ những client thoả mãn điều kiện của group đó mới có quyền truy cập vào DB.

  * DB Parameter Groups

    Một DB Parameter Group là tập các tham số định nghĩa ra để config một hay nhiều DB instance. Tức là chẳng hạn khi bạn có 1 cluster có nhiều DB instance sử dụng MySQL. Khi đó bạn muốn config cho các instance này có tham số giống nhau bạn có thể sử dụng DB Parameter Group.

  * DB Option Groups

    Một DB Option Group chứa các tool đi kèm đối với mỗi Database engine xác định. 

* RDS interface

  Như các service khác của Amazon, RDS cũng được cung cấp các interface tương tác với client.

  * Amazon RDS Console

    Là một web-base user interface. Từ console bạn có thể thực hiện hầu hết các task bạn cần đối với RDS. Tham khảo thêm [tại đây](https://console.aws.amazon.com/rds/)

  * Command Line Tools

    Commnad Line Tool là một user interface tương tác trực tiếp với RDS Api. 
    Bạn có thể tham khảo thêm [tại đây](http://docs.aws.amazon.com/cli/latest/reference/rds/index.html)

  * Programmatic interfaces

    Là các thư viện được viết bằng nhiều ngôn ngữ khác nhau, cung cấp API để làm việc vs RDS.

    | Resource         |      Description      |
    |------------------|-----------------------|
    | AWS SDK          |Chứa Code, Libraries, tools, documentation và templates. [Download](https://aws.amazon.com/code/)      |
    | Libraries        |Chứa các thư viện, tutorial, và sample code ([Java](https://goo.gl/L4GpmH), [PHP](https://goo.gl/7H4CWY), [Python](https://goo.gl/rGN27b), [Ruby](https://goo.gl/rnN4Yx), [.NET](https://goo.gl/Fj2uQD))|
    | Amazon RDS API   |Dùng cho mục đích trực tiếp sử dụng các RDS API. Chi tiết xem thêm [tại đây](http://docs.aws.amazon.com/AmazonRDS/latest/APIReference/)         |

    
#### DynamoDB
* Overview
  DynamoDB là một database dạng NoSQL được Amazon cung cấp như một service trên cloud của mình. Để hiểu rõ về NoSQL các bạn có thể tham khảo [tại đây](https://vi.wikipedia.org/wiki/NoSQL).
* Các khái niệm trong DynamoDB
  * **Tables**

    Tables là khái niệm tương đồng với các Database management system khác. *DynamoDB* lưu trữ dữ liệu dưới dạng các table. Một table là một collection của data. 
  * Items

    Mỗi table lại chứa nhiều item. Một item là một group của các attribute. Trong *DynamoDB*, mỗi table không bị giới hạn số lượng item mà nó chứa. 
  * **Attributes**

    Mỗi 1 item lại được tạo bởi một hoặc nhiều attribute. Một attribute được xem như là một phần tử data. Ví dụ một *Department* item có thể có các attribute như là *DepartmentID*, *Name*, *Manager*.
  * **Primary Key**

    Khi tạo 1 *table*, ngoài *table name* chúng ta phải định nghĩa *primary key* của table đó. Cũng như khái niệm *PK* trong các database khác, 2 item bất kỳ của table không thể có giá trị *PK* giống nhau. Các loại *Primary Key* được support bởi DynamoDB:
     * Partition key: Đây là 1 loại *PK* đơn giản được tạo bằng cách kết hợp 1 hoặc nhiều attributte lại với nhau. 
     * Partition key and sort key: Với loại này *PK* gồm có 2 thành phần chính. Một là *Partition key* còn lại là *sort key*

  * **Secondary Indexes**

    Trong DynamoDB bạn có thể đọc dữ liệu dựa vào *Primary Key*. Tuy nhiên nếu bạn muốn lấy dữ liệu dựa trên một *attribute* nào đó khác, thì bạn có thể sử dụng *Secondary Index*. 

### Storage
#### S3
* Overview
  Amazon S3(Amazon Simple Storage Service) là một cloud service cung cấp dịch vụ lưu trữ cho internet. Bạn có thể sử dụng S3 để lưu trữ và sử dụng data ở bất cứ thời điểm nào, từ bất kỳ đâu trên web. S3 cho phép bạn thực hiện các task qua AWS Console. Tham khảo hình dưới đây

* Sử dụng S3
  * Đăng ký S3

    * Chọn **Get started with Amazon S3** [tại đây](https://aws.amazon.com/s3/)
    * Làm theo hướng dẫn 

  * Tạo bucket

    * Đăng nhập vào **AWS Management Console**
    * Chọn **Create bucket**

        ![Create Bucket](http://docs.aws.amazon.com/AmazonS3/latest/gsg/images/create-bucket.png)

    * Điền **Bucket Name**. Tham khảo rule [tại đây](http://amzn.to/2sz5yIp)
    * Chọn **Region** bạn muốn.
    * Chọn **Create**
　　　　 ![Chi tiết](http://docs.aws.amazon.com/AmazonS3/latest/gsg/images/gsg-create-bucket-name-region.png)

  * Add vào Bucket

    * Trong **Bucket Name** list, chọn bucket muốn add file.

       ![Bucket Select](http://docs.aws.amazon.com/AmazonS3/latest/gsg/images/choose-bucket-name.png)
    * Chọn **Upload**
       ![Upload](http://docs.aws.amazon.com/AmazonS3/latest/gsg/images/choose-upload.png)
    * Trong **Upload** dialog box, chọn **Add files**
       ![Select](http://docs.aws.amazon.com/AmazonS3/latest/gsg/images/upload-add-files.png)
    * Chọn file để upload và chọn **Open**
    * Chọn **Upload**
       ![Upfile](http://docs.aws.amazon.com/AmazonS3/latest/gsg/images/upload-display-files.png)


  * View file trên bucket

    * Chọn bucket vừa tạo

      ![bucket](http://docs.aws.amazon.com/AmazonS3/latest/gsg/images/choose-bucket-name.png)
    
    * Trong **Name** list, chọn **check box next to the object that you uploaded**, sau đó chọn ** Download**
      ![down](http://docs.aws.amazon.com/AmazonS3/latest/gsg/images/download-select-box.png)

  * Di chuyển 1 file

    * Chọn bucket vừa tạo

      ![bucket](http://docs.aws.amazon.com/AmazonS3/latest/gsg/images/choose-bucket-name.png)

    * **Create Folder** và đặt tên folder đó. Sau đó chọn **Save**
      ![create](http://docs.aws.amazon.com/AmazonS3/latest/gsg/images/choose-create-folder.png)

    * Trong **Name** list, chọn thư mục được tạo ở trên
      ![folder](http://docs.aws.amazon.com/AmazonS3/latest/gsg/images/choose-folder-name.png)

    * Chọn **More**, và chọn **Paste** 
      ![more](http://docs.aws.amazon.com/AmazonS3/latest/gsg/images/more-menu-paste.png)
      ![paste](http://docs.aws.amazon.com/AmazonS3/latest/gsg/images/more-menu-paste.png) 

    * Chọn **Paste**
      ![paste_img](http://docs.aws.amazon.com/AmazonS3/latest/gsg/images/copy-and-paste.png)

 * Xoá file

    * Chọn bucket vừa tạo

      ![bucket](http://docs.aws.amazon.com/AmazonS3/latest/gsg/images/choose-bucket-name.png)

    * Chọn file cần xoá, chọn **More** và chọn **Delete**
      ![Delete](http://docs.aws.amazon.com/AmazonS3/latest/gsg/images/more-menu-delete.png)

    * Chọn **Delete**
      ![delfile](http://docs.aws.amazon.com/AmazonS3/latest/gsg/images/objects-delete-confirm.png)
