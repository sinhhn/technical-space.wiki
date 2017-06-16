## Refactor là gì
Refactor nôm na là quá trình thay đổi thiết kế của ứng dụng mà không làm ảnh hưởng đến logic của chương trình. Trong phát triển phần mềm, chúng ta nên refactor một cách thường xuyên. Điều này đảm bảo cho chương trình sẽ dễ bảo trì và mở rộng hơn. 

## Bắt đầu Refactor
### Bài toán
Giả sử chúng ta xây dựng một ứng dụng thuê movie idol như sau:
* Mỗi khách hàng sẽ thuê 1 số movie nào đó
* Có 3 loại movie: **CHILDRENS**, **REGULAR**, **NEW_RELEASE**
* Tuỳ thuộc vào số ngày thuê, mỗi loại movie có 1 giá thuê và hệ số tích điểm khác 
  * Nếu movie là **CHILDRENS** 3 ngày đầu hết 1.5$. Các ngày tiếp theo đó thì mỗi ngày 1.5$ và được 1 point.
  * Nếu movie là **REGULAR** thì hai ngày đầu hết 2$. Các ngày tiếp theo hết 1.5$ và được 1 point.
  * Nếu movie là **NEW_RELEASE** thì mỗi ngày hết 3$. Nếu số ngày thuê > 1 thì được 2 point ngược lại là 1 point.
* Chương trình cần in ra tổng số tiền cần trả và số point người ấy đạt được.

### Xác định bài toán
Dựa vào yêu cầu trên, ta có thể phân tích bài toán như sau:






## Extract to method
## Move method
## Xoá biến temp