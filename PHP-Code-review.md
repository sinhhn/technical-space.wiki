PHP Code review basic rule
=============


## Tổng quát
- Code có chạy không
- Code đọc có dễ hiểu không

	```
	// NG
	public class Foo 
	{
		public function getThem() {
			$list1 = collect(['cell', 'list']);
			foreach($theList as $element) {
				if($element[0] == 4) {
					$list1.combine(['BS', $element[0]]);
				}
			}
			return $list1;
		}
	}
	```
	
- Code có theo conventions không
- Naming đã đơn giản và đủ ngắn chưa
* Name có đọc được và meaningful hay meaningless

	```
	// Naming sample
	class Foo 
	{
		public function getList() {
			// list1!!! what??? 
			$list1 = array();
			
			// How i can read the name???ddd
			$dankeNachricht = "Thank you!!!";
		}
	}
	
	
	```
* Có không sử dụng [magic numbers](http://c2.com/cgi/wiki?MagicNumber) không

	```
	// Magic number sample
	// NG
	class Foo
	{
		public function setPassword($password) {
			if (mb_strlen($password) > 7) {
				throw new InvalidArgumentException("Invalid password");
			}
		}
	}

	// OK
	class Foo
	{
		const MAX_PASSWORD_LENGTH = 7;
		public function setPassword($password) {
			if (mb_strlen($password) > self::MAX_PASSWORD_LENGTH) {
				throw new InvalidArgumentException("Invalid password");
			}
		}
	}
	```

* Có sử dụng const có khả năng thay đổi sau này không

	```
	// NG
	class Foo 
	{
		const TAX_RATE = 1.08;
		public function caculatePrice() {
			return $price * TAX_RATE;
		}
	}
	```
	
* Tất cả các biến có phạm vi nhỏ nhất có thể chưa

	```
	// Scope violation
	class Foo
	{
	   // Variable scope violation
		$count = 0;
		public function getNumOfPost() {
			$count++;
		}
	}
	```

* Có tồn tại code đã comment mà không có lý do đặc biệt không
* Có tồn tại dead code không

	```
	// Dead code sample
	class Foo
	{
		public function getNumOfPost() {
			return $posts->count();

			// Here is dead code
			$count++;
		}
	}
	```
	
* Có logic nào thay thế được bằng method sẵn có của framework không

	```
	// NG
	class Foo
	{
		// Don't create a wheel
		public function getNumOfPost($posts) {
			$count = 0;
			foreach ($category->posts as $post) {
				$count++;
			}
			return $count;
		}
	}

	// OK
	class Foo
	{
		public function getNumOfPost($posts) {
			$category->posts()->count();
		}
	}
	```
	
* Xảy ra null pointer exception hay không
* Có repeated or duplicated code không

	```
	// NG
	class Foo
	{
		public function findMinMax() {
			$min = 0;
			$max = 0;
			foreach($arr as $ele) {
				if($ele > $max) {
					$max = $ele;
				}
			}

			foreach($arr as $ele) {
				if($ele < $min) {
					$min = $ele;
				}
			}
			return new array (
				"min" => min,
				"max" => max
			);
		}
	}

	// OK
	class Foo
	{
		public function findMinMax() {
			$min = 0;
			$max = 0;
			foreach($arr as $ele) {
				if($ele > $max) {
					$max = $ele;
				}
				if($ele < $min) {
					$min = $ele;
				}
			}
			return new array (
				"min" => min,
				"max" => max
			);
		}
	}
	```
	
* Có hay không biểu thức logic quá dài và quá phức tạp
* Có hay không empty block code
* Kiểm tra các cấu trúc dữ liệu đã dùng đã phù hợp chưa
* Hàm khởi tạo không nên chấp nhận các giá trị null / none
* Có tồn tại method có quá nhiều tham số không. 
* Có logic nào làm thay đổi giá trị tham số truyền vào không.

	```
	// NG
	public function discount($inputVal) 
	{
		$inputVal = $inputVal > 50 ? inputVal - 2 : inputVal;
	}
	
	```
	
	``` php
	// OK
	public function discount($inputVal)
	{
		$result = $inputVal;
		if($result > 50) $result -= 2;
	} 
	```
	
* Bắt exception có đúng không
	
	```
	//NG
	class Foo
	{
		public function connect($usr,$pw,$db,$host) {
			try {
				$mysqli = new mysqli($host,$usr,$pw,$db); 
      			$connected = true; 
   			} catch (IOException $e) { 
   				throw $e; 
   			} 
		}
	}
	```

* Các event liên quan đến IO (files, socket, DB) đã được close chưa
* Không nên return null từ bất kì method nào
* ``==`` và ``===`` không bị sử dụng lẫn lộn
* Có hay không loop vô hạn
* Block code nằm trong loop ngắn nhất có thể chưa
* Có hay không method chứa tham số là boolean
* Object tồn tài lâu hơn cần thiết
* Mem leak
* Code có unit test được không

	```
	// NG
	class User
	{
		// Cannot unit test method
		public function getUser() {
			$userId = $_SESSION('user_id');
			$user = App::db->select('id, username')
							  ->where('id', $userId)
							  ->limit(1)
							  ->get();
			return $user->row();
		}
	}
	
	// OK 
	class User
	{
		protected $dbConnection;
		
		public function __contruct($dbConnection) {
			$this->dbConnection = $dbConnection;
		}
		
		public function getUser($userId) {
			$user = $this->dbConnection->select('user')->where('id', $userId)->limit(1)->get();
			if($user->count() > 0) {
				return $user->row();
			}
			else {
				return false;
			}
		}
	}
	```
	
* Testcase đã được viết ở tất cả các nơi có thể chưa
* Performance đã được quan tâm đúng mức chưa

## Kiến trúc tổng thể
* Áp dụng design pattern đúng đắn chưa
* Đảm bảo tính SOLID không


	Ví dụ về SRP

	```
	// NG
	class Post
	{
		public function getTitle() {
			return "Welcome to PHP's world";
		}

		public function getAuthor() {
			return "PHP newbie";
		}

		public function getContent() {
			return "PHP is awsome but not easy";
		}

		public function getPostDetails() {
			return [
				'title' => $this->getTitle(),
				'author' => $this->getAuthor(),
				'content' => $this->getContent()
			];
		}

		// Why post need format itself to json?
		public function format() {
			return json_encode($this->getDetails());
		}
	}
	
	// OK
	class Post
	{
		public function getTitle() {
			return "Welcome to PHP's world";
		}

		public function getAuthor() {
			return "PHP newbie";
		}

		public function getContent() {
			return "PHP is awsome but not easy";
		}

		public function getPostDetails() {
			return [
				'title' => $this->getTitle(),
				'author' => $this->getAuthor(),
				'content' => $this->getContent()
			];
		}
	}
	interface Formattable
	{
		public funtion format(Post $post);
	}

	public class JsonFormatter implements Formattable
	{
		public function format(Post $post) {
			return json_encode($post->getPostDetails())
		}
	}

	// We can add Html format with out modification of Post's implementation
	public class HtmlFormatter implements Formattable
	{
		public function format(Post $post) {
			return html_encode($post->getPostDetails());
		}
	}
   ```
   
   Ví dụ về OCP
   
   ```
	// NG
	class Square 
	{
		protected $width;
		protected $height;
		
		public function __constructor($width, $height) {
			$this->width = $width;
			$this->height = $height;
		}

		public function getWidth() {
			return $this->width;
		}

		public function getHeight() {
			return $this->height;
		}
	}

	class AreaCalculator 
	{
		public function calculate($squares) {
			foreach ($squares as $square) {
				$area[] = $square->getWidth() * $square->getHeight();
			}
			return array_sum($area);
		}
	}

	// OK
	public interface Shape 
	{
		public function area();
	}

	public class Square implements Shape 
	{
		protected $witdh;
		protected $height;

		public function __constructor($width, $height) {
			$this->width = $width;
			$this->height = $height;
		}

		public function getWidth() {
			return $this->width;
		}

		public function getHeight() {
			return $this->height;
		}

		public function area() {
			return  $this->width * $this->height;
		}
	}
	class AreaCalculator 
	{
		public function calculate($squares) {
			foreach ($squares as $square) {
				$area[] = $square->area();
			}
		}
	}
	```
	
* Interface có được thiết kế cho specific ko ``no more general interface``

	Ví dụ về ``general interface``:

	```
	// NG
	interface Workable
	{
		public function canCode();
		public function code();
		public function test();
	}
	
	class Programmer implements Workable
	{
		public function canCode() {
			return true;
		}
		
		public function code() {
			return 'console.log("Hello World")';
		}
		
		public function test() {
			return 'testing from localhost';
		}
	}
	
	class Tester implements Workable 
	{
		public function canCode() {
			return false;
		}
		
		public function code() {
			throw new Exception('Opps! I can not code');
		}
		
		public function test() {
			return 'testing in test server';
		}
	}
	```
	
	Ví dụ về ``specific interface``:
	
	```
	interface Codeable
	{
		public function code();
	}
	
	interface Testable
	{
		public function test();
	}
	
	class Programmer implements Codeable, Testable
	{
		public function code() {
			return 'I am coding';
		}
		
		public function test() {
			return 'I am testing on localhost';
		}
	}
	
	class Tester implement Testable
	{
		public function test() {
			return 'I am testing on server';
		}
	}
	
	```
* Sự phụ thuộc nên thông qua abstraction chứ không nên thông qua concretion

	```
	// NG
	class PasswordReminder 
	{
		private $dbConnection;

		// Why we need concretion for Database connection
		public function __constructor(MySQLConnection $dbConnection) {
			$this->dbConnection = $dbConnection;
		}
	}

	// OK 
	interface DBConnectionInterface 
	{
		public function connect();
	}
	
	class MySQLConnection implements DBConnectionInterface 
	{
		public function connect() {
			return "MySQL connection";
		}
	}
	
	class OracleConnection implements DBConnectionInterface 
	{
		public function connect() {
			return "Oracle connection";
		}
	}

	class PasswordReminder 
	{
		private $dbConnection;
		
		public function __constructor (DBConnectionInterface $dbConnection) {
			$this->dbConnection = $dbConnection;
		}
	}
	// Use with mysql database
	$passwordReminder = new PasswordReminder(new MySQLConnection());
	
	// Use with oracle database
	$passwordReminder = new PasswordReminder(new OracleConnection());

	```


## API
* API có check input và fail fast không

	```
	// NG
	class UserController 
	{
		public function login($request) {
			// still connect with invalid comming request!!!
			$this->dbConnection->connect(); 
			if(valid($request)) {
				return $this->login($request->id, $request->password);
			}
			return ERROR_CODE;
		}
	}
	```

* Các API có check correct oauth scope / user permissions không
* Có bất kỳ thay đổi của API chưa được phản ánh trong API document không
* API có return đúng status code không

## Logging
* Log nên dễ để track
* Các log cần thiết phải có (i.e: error log)
* Các loại log không cần thiết thì không cần hiển thị
* debug log cũng ko cần hiển thị
* Không sử dụng ``print_r`` hoặc ``var_dump`` hoặc những hàm tương tự

## Security checking
* Đã check hết input chưa
* Handle invalid parametter (không sử dụng exception)
* Có thông tin bảo mật nào bị show ra bởi stacktrace or log hay không
* Có check origin header request không

    <div class="footer">
        <b>Copyright &copy;2018 Bravesoft Japan Inc
    </div>
