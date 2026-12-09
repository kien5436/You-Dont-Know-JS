# Bạn không hiểu JS: `this` và Nguyên mẫu Đối tượng
# Chương 3: Đối tượng

Trong Chương 1 và 2, chúng ta đã giải thích cách ràng buộc `this` trỏ đến các đối tượng khác nhau tùy thuộc vào nơi gọi của lời gọi hàm. Nhưng chính xác thì đối tượng là gì, và tại sao chúng ta cần trỏ đến chúng? Chúng ta sẽ khám phá đối tượng một cách chi tiết trong chương này.

## Cú pháp

Đối tượng có hai dạng: dạng khai báo (nguyên bản) và dạng khởi tạo.

Cú pháp nguyên bản của một đối tượng trông như thế này:

```js
var myObj = {
	key: value
	// ...
};
```

Dạng khởi tạo trông như thế này:

```js
var myObj = new Object();
myObj.key = value;
```

Dạng khởi tạo và dạng nguyên bản cho ra đúng cùng một loại đối tượng. Điểm khác biệt thực sự duy nhất là bạn có thể thêm một hoặc nhiều cặp khoá/giá trị vào khai báo nguyên bản, trong khi với đối tượng dạng khởi tạo, bạn phải thêm từng thuộc tính một.

**Lưu ý:** Việc dùng "dạng khởi tạo" để tạo đối tượng như vừa trình bày ở trên là cực kỳ hiếm. Bạn gần như luôn muốn dùng dạng cú pháp nguyên bản. Điều tương tự cũng đúng với hầu hết các đối tượng tích hợp sẵn (xem bên dưới).

## Kiểu

Đối tượng là khối xây dựng chung mà phần lớn JS được xây dựng dựa trên đó. Chúng là một trong 6 kiểu chính (được gọi là "kiểu ngôn ngữ" trong đặc tả) của JS:

* `string`
* `number`
* `boolean`
* `null`
* `undefined`
* `object`

Lưu ý rằng các *kiểu nguyên thuỷ đơn giản* (`string`, `number`, `boolean`, `null`, và `undefined`) bản thân chúng **không phải** là `object`. `null` đôi khi được gọi là một kiểu đối tượng, nhưng ngộ nhận này bắt nguồn từ một lỗi của ngôn ngữ khiến `typeof null` trả về chuỗi `"object"` một cách sai lầm (và gây hiểu lầm). Thực tế, `null` là kiểu nguyên thuỷ của chính nó.

**Một câu nói sai phổ biến là "mọi thứ trong JavaScript đều là đối tượng". Điều này rõ ràng là không đúng.**

Ngược lại, có một vài kiểu con đặc biệt của đối tượng mà ta có thể gọi là *nguyên thuỷ phức hợp*.

`function` là một kiểu con của object (về mặt kỹ thuật, là một "đối tượng có thể gọi được"). Hàm trong JS được cho là "thực thể hạng 1" ở chỗ chúng về cơ bản chỉ là các đối tượng bình thường (được gắn thêm hành vi có thể gọi được), và vì vậy chúng có thể được xử lý như bất kỳ đối tượng thuần túy nào khác.

Mảng cũng là một dạng đối tượng, với hành vi bổ sung. Cách tổ chức nội dung trong mảng có cấu trúc hơn một chút so với đối tượng thông thường.

### Các đối tượng tích hợp sẵn

Có một số kiểu đối tượng con khác, thường được gọi là các đối tượng tích hợp sẵn. Với một số trong chúng, tên gọi của chúng dường như ám chỉ chúng liên quan trực tiếp đến các dạng nguyên thuỷ đơn giản tương ứng, nhưng thực tế, mối quan hệ của chúng phức tạp hơn, chúng ta sẽ sớm khám phá điều này.

* `String`
* `Number`
* `Boolean`
* `Object`
* `Function`
* `Array`
* `Date`
* `RegExp`
* `Error`

Những thứ tích hợp sẵn này mang dáng vẻ như những kiểu thực sự, thậm chí là các lớp, nếu bạn dựa vào sự tương đồng với các ngôn ngữ khác như lớp `String` của Java.

Nhưng trong JS, chúng thực ra chỉ là các hàm tích hợp sẵn. Mỗi hàm tích hợp sẵn này đều có thể được dùng như một hàm khởi tạo (tức là một lời gọi hàm với toán tử `new` -- xem Chương 2), với kết quả là một đối tượng mới được *khởi tạo* thuộc kiểu con tương ứng. Ví dụ:

```js
var strPrimitive = "I am a string";
typeof strPrimitive;							// "string"
strPrimitive instanceof String;					// false

var strObject = new String( "I am a string" );
typeof strObject; 								// "object"
strObject instanceof String;					// true

// kiểm tra kiểu con của đối tượng
Object.prototype.toString.call( strObject );	// [object String]
```

Chúng ta sẽ thấy chi tiết trong chương sau về cách thức chính xác đoạn `Object.prototype.toString...` hoạt động, nhưng ngắn gọn thì, chúng ta có thể kiểm tra kiểu con nội tại bằng cách mượn phương thức `toString()` mặc định ở lớp cơ sở, và bạn có thể thấy nó cho thấy `strObject` là một đối tượng thực sự được tạo ra bởi hàm khởi tạo `String`.

Giá trị nguyên thuỷ `"I am a string"` không phải là một đối tượng, nó là một giá trị nguyên bản nguyên thuỷ và bất biến. Để thực hiện các thao tác trên nó, chẳng hạn như kiểm tra độ dài, truy cập từng ký tự nội dung của nó, v.v, một đối tượng `String` là bắt buộc.

May mắn thay, ngôn ngữ tự động ép kiểu một `"string"` nguyên thuỷ thành một đối tượng `String` khi cần thiết, nghĩa là bạn gần như không bao giờ cần tạo ra dạng Đối tượng một cách tường minh. Cộng đồng JS **khuyến khích mạnh mẽ** dùng dạng nguyên bản cho một giá trị, ở bất cứ đâu có thể, thay vì dạng đối tượng được khởi tạo.

Xét ví dụ:

```js
var strPrimitive = "I am a string";

console.log( strPrimitive.length );			// 13

console.log( strPrimitive.charAt( 3 ) );	// "m"
```

Trong cả hai trường hợp, chúng ta gọi một thuộc tính hay phương thức trên một nguyên thuỷ chuỗi, và bộ máy tự động ép kiểu nó thành một đối tượng `String`, để việc truy cập thuộc tính/phương thức hoạt động được.

Kiểu ép kiểu tương tự xảy ra giữa số `42` nguyên bản nguyên thuỷ và đối tượng bao bọc `new Number(42)`, khi dùng các phương thức như `42.359.toFixed(2)`. Tương tự với các đối tượng `Boolean` từ các `"boolean"` nguyên thuỷ.

`null` và `undefined` không có dạng bao bọc đối tượng, chỉ có các giá trị nguyên thuỷ của chúng. Ngược lại, các giá trị `Date` *chỉ có thể* được tạo ra với dạng đối tượng được khởi tạo của chúng, vì chúng không có dạng nguyên bản tương ứng.

`Object`, `Array`, `Function`, và `RegExp` (biểu thức có khuôn mẫu) đều là đối tượng bất kể dùng dạng nguyên bản hay dạng khởi tạo. Dạng khởi tạo trong một số trường hợp mang lại nhiều tùy chọn hơn trong việc tạo so với dạng nguyên bản tương ứng. Vì đối tượng được tạo ra theo cách nào cũng vậy, dạng nguyên bản đơn giản hơn gần như luôn được ưa chuộng. **Chỉ dùng dạng khởi tạo nếu bạn cần các tùy chọn bổ sung.**

Các đối tượng `Error` hiếm khi được tạo tường minh trong mã, mà thường được tạo tự động khi các ngoại lệ được ném ra. Chúng có thể được tạo với dạng khởi tạo `new Error(..)`, nhưng việc đó thường là không cần thiết.

## Nội dung

Như đã đề cập trước đó, nội dung của một đối tượng bao gồm các giá trị (thuộc bất kỳ kiểu nào) được lưu trữ tại các *vị trí* được đặt tên cụ thể, mà chúng ta gọi là thuộc tính.

Điều quan trọng cần lưu ý là trong khi chúng ta nói "nội dung" mang hàm ý rằng các giá trị này *thực sự* được lưu trữ bên trong đối tượng, đó chỉ là vẻ bề ngoài. Bộ máy lưu trữ các giá trị theo những cách phụ thuộc vào cách cài đặt, và rất có thể không lưu trữ chúng *trong* một vật chứa đối tượng nào đó. Thứ *được* lưu trữ trong vật chứa là các tên thuộc tính này, chúng đóng vai trò như các con trỏ (về mặt kỹ thuật là các *tham chiếu*) đến nơi các giá trị được lưu trữ.

Xét ví dụ:

```js
var myObject = {
	a: 2
};

myObject.a;		// 2

myObject["a"];	// 2
```

Để truy cập giá trị tại *vị trí* `a` trong `myObject`, chúng ta cần dùng toán tử `.` hoặc toán tử `[ ]`. Cú pháp `.a` thường được gọi là truy cập "thuộc tính", trong khi cú pháp `["a"]` thường được gọi là truy cập "khoá". Trong thực tế, cả hai đều truy cập cùng một *vị trí*, và sẽ lấy ra cùng một giá trị `2`, vì vậy các thuật ngữ này có thể dùng thay thế cho nhau. Từ đây trở đi chúng ta sẽ dùng thuật ngữ phổ biến nhất, "truy cập thuộc tính".

Điểm khác biệt chính giữa hai cú pháp là toán tử `.` yêu cầu một tên thuộc tính tương thích với `Identifier` đứng sau nó, trong khi cú pháp `[".."]` về cơ bản có thể nhận bất kỳ chuỗi tương thích UTF-8/unicode nào làm tên cho thuộc tính. Để tham chiếu đến một thuộc tính có tên "Super-Fun!", chẳng hạn, bạn sẽ phải dùng cú pháp truy cập `["Super-Fun!"]`, vì `Super-Fun!` không phải là một tên thuộc tính `Identifier` hợp lệ.

Ngoài ra, vì cú pháp `[".."]` dùng **giá trị** của một chuỗi để chỉ định vị trí, điều này có nghĩa là chương trình có thể xây dựng giá trị của chuỗi một cách lập trình, chẳng hạn như:

```js
var wantA = true;
var myObject = {
	a: 2
};

var idx;

if (wantA) {
	idx = "a";
}

// sau này

console.log( myObject[idx] ); // 2
```

Trong đối tượng, tên thuộc tính **luôn luôn** là chuỗi. Nếu bạn dùng bất kỳ giá trị nào khác ngoài `string` (nguyên thuỷ) làm thuộc tính, trước tiên nó sẽ được chuyển thành một chuỗi. Điều này thậm chí bao gồm cả số, vốn thường được dùng làm chỉ số mảng, vì vậy hãy cẩn thận đừng nhầm lẫn việc dùng số giữa đối tượng và mảng.

```js
var myObject = { };

myObject[true] = "foo";
myObject[3] = "bar";
myObject[myObject] = "baz";

myObject["true"];				// "foo"
myObject["3"];					// "bar"
myObject["[object Object]"];	// "baz"
```

### Tên thuộc tính được tính toán

Cú pháp truy cập thuộc tính `myObject[..]` mà chúng ta vừa mô tả rất hữu ích nếu bạn cần dùng một giá trị biểu thức được tính toán *làm* tên khoá, như `myObject[prefix + name]`. Nhưng nó không thực sự hữu ích khi khai báo đối tượng bằng cú pháp đối tượng-nguyên bản.

ES6 bổ sung *tên thuộc tính được tính toán*, nơi bạn có thể chỉ định một biểu thức, được bao trong cặp `[ ]`, ở vị trí tên khoá của một khai báo đối tượng-nguyên bản:

```js
var prefix = "foo";

var myObject = {
	[prefix + "bar"]: "hello",
	[prefix + "baz"]: "world"
};

myObject["foobar"]; // hello
myObject["foobaz"]; // world
```

Cách dùng phổ biến nhất của *tên thuộc tính được tính toán* có lẽ sẽ là cho các `Symbol` của ES6, mà chúng ta sẽ không bàn chi tiết trong cuốn sách này. Nói ngắn gọn, chúng là một kiểu dữ liệu nguyên thuỷ mới có giá trị mờ không thể đoán được (về mặt kỹ thuật là một giá trị `string`). Bạn sẽ được khuyến khích mạnh mẽ không làm việc với *giá trị thực* của một `Symbol` (về mặt lý thuyết có thể khác nhau giữa các bộ máy JS khác nhau), vì vậy tên của `Symbol`, như `Symbol.Something` (chỉ là một tên bịa ra!), sẽ là thứ bạn dùng:

```js
var myObject = {
	[Symbol.Something]: "hello world"
};
```

### Thuộc tính so với Phương thức

Một số lập trình viên thích tạo ra sự phân biệt khi nói về truy cập thuộc tính trên một đối tượng, nếu giá trị được truy cập tình cờ là một hàm. Vì thật hấp dẫn khi nghĩ hàm đó *thuộc về* đối tượng, và trong các ngôn ngữ khác, các hàm thuộc về đối tượng (hay còn gọi là "lớp") được gọi là "phương thức", không có gì lạ khi nghe đến "truy cập phương thức" thay vì "truy cập thuộc tính".

**Đặc tả cũng tạo ra sự phân biệt này**, một cách thú vị.

Về mặt kỹ thuật, các hàm không bao giờ "thuộc về" các đối tượng, vì vậy nói rằng một hàm tình cờ được truy cập trên một tham chiếu đối tượng tự động là một "phương thức" dường như hơi gượng ép về mặt ngữ nghĩa.

Đúng là một số hàm có tham chiếu `this` trong chúng, và *đôi khi* các tham chiếu `this` này trỏ đến tham chiếu đối tượng tại nơi gọi. Nhưng cách dùng này thực sự không làm cho hàm đó trở thành một "phương thức" hơn bất kỳ hàm nào khác, vì `this` được ràng buộc động tại thời điểm chạy, tại nơi gọi, và do đó mối quan hệ của nó với đối tượng là gián tiếp, ở mức tốt nhất.

Mỗi khi bạn truy cập một thuộc tính trên một đối tượng, đó là một **truy cập thuộc tính**, bất kể kiểu giá trị bạn nhận lại là gì. Nếu bạn *tình cờ* nhận được một hàm từ truy cập thuộc tính đó, nó không tự nhiên trở thành một "phương thức" tại thời điểm đó. Không có gì đặc biệt (ngoài khả năng ràng buộc `this` ngầm như đã giải thích trước đó) về một hàm đến từ một truy cập thuộc tính.

Ví dụ:

```js
function foo() {
	console.log( "foo" );
}

var someFoo = foo;	// tham chiếu biến đến `foo`

var myObject = {
	someFoo: foo
};

foo;				// function foo(){..}

someFoo;			// function foo(){..}

myObject.someFoo;	// function foo(){..}
```

`someFoo` và `myObject.someFoo` chỉ là hai tham chiếu riêng biệt đến cùng một hàm, và không hàm nào ngụ ý bất cứ điều gì về việc hàm đó đặc biệt hay được "sở hữu" bởi bất kỳ đối tượng nào khác. Nếu `foo()` ở trên được định nghĩa có một tham chiếu `this` bên trong nó, thì *ràng buộc ngầm* `myObject.someFoo` đó sẽ là điểm khác biệt có thể quan sát được **duy nhất** giữa hai tham chiếu. Không tham chiếu nào thực sự có ý nghĩa khi được gọi là một "phương thức".

**Có lẽ người ta có thể tranh luận** rằng một hàm *trở thành một phương thức*, không phải tại thời điểm định nghĩa, mà trong thời gian chạy chỉ cho đúng lần gọi đó, tùy thuộc vào cách nó được gọi tại nơi gọi của nó (có hay không có ngữ cảnh tham chiếu đối tượng -- xem Chương 2 để biết chi tiết). Ngay cả cách diễn giải này cũng hơi gượng ép.

Kết luận an toàn nhất có lẽ là "hàm" và "phương thức" có thể thay thế cho nhau trong JavaScript.

**Lưu ý:** ES6 bổ sung một tham chiếu `super`, thường sẽ được dùng với `class` (xem Phụ lục A). Cách `super` hoạt động (ràng buộc tĩnh thay vì ràng buộc muộn như `this`) càng củng cố thêm ý tưởng rằng một hàm được ràng buộc `super` ở đâu đó giống là một "phương thức" hơn là "hàm". Nhưng một lần nữa, đây chỉ là những sắc thái ngữ nghĩa (và cơ học) tinh tế.

Ngay cả khi bạn khai báo một biểu thức hàm như một phần của đối tượng-nguyên bản, hàm đó cũng không tự nhiên *thuộc về* đối tượng hơn -- vẫn chỉ là nhiều tham chiếu đến cùng một đối tượng hàm:

```js
var myObject = {
	foo: function foo() {
		console.log( "foo" );
	}
};

var someFoo = myObject.foo;

someFoo;		// function foo(){..}

myObject.foo;	// function foo(){..}
```

**Lưu ý:** Trong Chương 6, chúng ta sẽ bàn về cách viết tắt trong ES6 cho khai báo `foo: function foo(){ .. }` đó trong đối tượng-nguyên bản của chúng ta.

### Mảng

Mảng cũng dùng dạng truy cập `[ ]`, nhưng như đã đề cập ở trên, chúng có cách tổ chức việc lưu trữ giá trị và vị trí có cấu trúc hơn một chút (dù vẫn không có giới hạn nào về *kiểu* giá trị được lưu trữ). Mảng giả định *đánh chỉ số bằng số*, nghĩa là các giá trị được lưu trữ ở các vị trí, thường được gọi là *chỉ số*, tại các số nguyên không âm, chẳng hạn như `0` và `42`.

```js
var myArray = [ "foo", 42, "bar" ];

myArray.length;		// 3

myArray[0];			// "foo"

myArray[2];			// "bar"
```

Mảng *là* đối tượng, vì vậy dù mỗi chỉ số là một số nguyên dương, bạn *cũng có thể* thêm các thuộc tính lên mảng:

```js
var myArray = [ "foo", 42, "bar" ];

myArray.baz = "baz";

myArray.length;	// 3

myArray.baz;	// "baz"
```

Lưu ý rằng việc thêm các thuộc tính có tên (bất kể cú pháp toán tử `.` hay `[ ]`) không làm thay đổi `length` được báo cáo của mảng.

Bạn *có thể* dùng một mảng như một đối tượng khoá/giá trị thuần túy và không bao giờ thêm bất kỳ chỉ số số nào, nhưng đây là một ý tưởng tồi vì mảng có các hành vi và tối ưu hóa đặc thù cho mục đích sử dụng dự định của chúng, và tương tự với đối tượng thuần túy. Hãy dùng đối tượng để lưu các cặp khoá/giá trị và dùng mảng để lưu các giá trị tại các chỉ số số.

**Hãy cẩn thận:** Nếu bạn cố thêm một thuộc tính vào một mảng, nhưng tên thuộc tính *trông giống* một số, nó sẽ trở thành một chỉ số số (do đó làm thay đổi nội dung mảng):

```js
var myArray = [ "foo", 42, "bar" ];

myArray["3"] = "baz";

myArray.length;	// 4

myArray[3];		// "baz"
```

### Nhân bản Đối tượng

Một trong những tính năng được yêu cầu phổ biến nhất khi các lập trình viên mới tiếp cận ngôn ngữ JavaScript là làm sao để nhân bản một đối tượng. Có vẻ như nên có một phương thức `copy()` tích hợp sẵn, đúng không? Hóa ra nó phức tạp hơn một chút, vì thuật toán mặc định cho việc nhân bản nên là gì không hoàn toàn rõ ràng.

Ví dụ, xét đối tượng này:

```js
function anotherFunction() { /*..*/ }

var anotherObject = {
	c: true
};

var anotherArray = [];

var myObject = {
	a: 2,
	b: anotherObject,	// tham chiếu, không phải bản sao!
	c: anotherArray,	// một tham chiếu khác!
	d: anotherFunction
};

anotherArray.push( anotherObject, myObject );
```

Chính xác thì cái gì nên là biểu diễn của một *bản sao* của `myObject`?

Trước hết, chúng ta nên trả lời liệu nó nên là bản sao *nông* hay *sâu*. Một bản sao *nông* sẽ cho ra `a` trên đối tượng mới là bản sao của giá trị `2`, nhưng các thuộc tính `b`, `c`, và `d` chỉ là các tham chiếu đến cùng những nơi như các tham chiếu trong đối tượng gốc. Một bản sao *sâu* sẽ nhân bản không chỉ `myObject`, mà cả `anotherObject` và `anotherArray`. Nhưng sau đó chúng ta gặp vấn đề là `anotherArray` có các tham chiếu đến `anotherObject` và `myObject` trong nó, vì vậy *chúng* cũng nên được nhân bản thay vì giữ lại tham chiếu. Giờ chúng ta có một vấn đề nhân bản vòng tròn vô hạn vì tham chiếu vòng tròn.

Chúng ta có nên phát hiện tham chiếu vòng tròn và chỉ ngắt quá trình duyệt vòng tròn (để phần tử sâu không được nhân bản đầy đủ)? Chúng ta có nên báo lỗi hoàn toàn? Hay một cái gì đó ở giữa?

Hơn nữa, không thực sự rõ "nhân bản" một hàm nghĩa là gì? Có một số mẹo như lấy ra chuỗi `toString()` của mã nguồn của một hàm (vốn khác nhau giữa các cách cài đặt và thậm chí không đáng tin cậy trong mọi bộ máy tùy thuộc vào kiểu hàm được kiểm tra).

Vậy làm thế nào để giải quyết tất cả những câu hỏi hóc búa này? Các bộ khung JS khác nhau đã chọn cách diễn giải riêng và đưa ra quyết định riêng. Nhưng cái nào trong số đó (nếu có) nên được JS chọn làm tiêu chuẩn *duy nhất*? Trong một thời gian dài, không có câu trả lời rõ ràng.

Một tập con của giải pháp là các đối tượng an toàn JSON (tức là, có thể được tuần tự hóa thành một chuỗi JSON rồi phân tích lại thành một đối tượng có cùng cấu trúc và giá trị) có thể dễ dàng được *nhân bản* với:

```js
var newObj = JSON.parse( JSON.stringify( someObj ) );
```

Tất nhiên, điều đó đòi hỏi bạn phải đảm bảo đối tượng của mình an toàn JSON. Với một số tình huống, điều đó là bình thường. Với những tình huống khác, thế là chưa đủ.

Đồng thời, một bản sao nông khá dễ hiểu và có ít vấn đề hơn nhiều, vì vậy ES6 giờ đây đã định nghĩa `Object.assign(..)` cho tác vụ này. `Object.assign(..)` nhận một đối tượng *đích* làm tham số đầu tiên, và một hoặc nhiều đối tượng *nguồn* làm các tham số tiếp theo. Nó lặp qua tất cả các *khoá có thể liệt kê* (xem bên dưới), *được sở hữu* (**hiện diện trực tiếp**) trên đối tượng *nguồn* và sao chép chúng (chỉ bằng phép gán `=`) sang *đích*. Nó cũng, một cách hữu ích, trả về *đích*, như bạn có thể thấy bên dưới:

```js
var newObj = Object.assign( {}, myObject );

newObj.a;						// 2
newObj.b === anotherObject;		// true
newObj.c === anotherArray;		// true
newObj.d === anotherFunction;	// true
```

**Lưu ý:** Trong phần tiếp theo, chúng ta mô tả "bộ mô tả thuộc tính" (đặc tính thuộc tính) và trình bày cách dùng `Object.defineProperty(..)`. Việc nhân bản xảy ra đối với `Object.assign(..)` tuy nhiên hoàn toàn là phép gán kiểu `=`, vì vậy bất kỳ đặc tính đặc biệt nào của một thuộc tính (như `writable`) trên một đối tượng nguồn **đều không được giữ lại** trên đối tượng đích.

### Bộ mô tả thuộc tính

Trước ES5, ngôn ngữ JavaScript không cho mã của bạn cách trực tiếp nào để kiểm tra hay tạo ra bất kỳ sự phân biệt nào giữa các đặc tính của thuộc tính, chẳng hạn như liệu thuộc tính có phải là chỉ đọc hay không.

Nhưng kể từ ES5, mọi thuộc tính đều được mô tả dưới dạng một **bộ mô tả thuộc tính**.

Xét đoạn mã này:

```js
var myObject = {
	a: 2
};

Object.getOwnPropertyDescriptor( myObject, "a" );
// {
//    value: 2,
//    writable: true,
//    enumerable: true,
//    configurable: true
// }
```

Như bạn có thể thấy, bộ mô tả thuộc tính (được gọi là "bộ mô tả dữ liệu" vì nó chỉ dùng để giữ một giá trị dữ liệu) cho thuộc tính đối tượng bình thường `a` của chúng ta nhiều hơn là `value` `2` của nó. Nó bao gồm 3 đặc tính khác: `writable`, `enumerable`, và `configurable`.

Trong khi chúng ta có thể thấy các giá trị mặc định cho các đặc tính của bộ mô tả thuộc tính khi tạo một thuộc tính bình thường, chúng ta có thể dùng `Object.defineProperty(..)` để thêm một thuộc tính mới, hay sửa đổi một thuộc tính đã có (nếu nó `configurable`!), với các đặc tính mong muốn.

Ví dụ:

```js
var myObject = {};

Object.defineProperty( myObject, "a", {
	value: 2,
	writable: true,
	configurable: true,
	enumerable: true
} );

myObject.a; // 2
```

Dùng `defineProperty(..)`, chúng ta đã thêm thuộc tính `a` bình thường, đơn giản vào `myObject` theo cách thủ công tường minh. Tuy nhiên, bạn thường sẽ không dùng cách thủ công này trừ khi muốn sửa đổi một trong các đặc tính của bộ mô tả khỏi hành vi bình thường của nó.

#### Ghi được

Khả năng thay đổi giá trị của một thuộc tính được kiểm soát bởi `writable`.

Xét ví dụ:

```js
var myObject = {};

Object.defineProperty( myObject, "a", {
	value: 2,
	writable: false, // không ghi được!
	configurable: true,
	enumerable: true
} );

myObject.a = 3;

myObject.a; // 2
```

Như bạn có thể thấy, việc sửa đổi `value` của chúng ta đã thất bại trong im lặng. Nếu chúng ta thử trong `strict mode`, chúng ta nhận được một lỗi:

```js
"use strict";

var myObject = {};

Object.defineProperty( myObject, "a", {
	value: 2,
	writable: false, // không ghi được!
	configurable: true,
	enumerable: true
} );

myObject.a = 3; // TypeError
```

`TypeError` cho chúng ta biết chúng ta không thể thay đổi một thuộc tính không ghi được.

**Lưu ý:** Chúng ta sẽ sớm thảo luận về getter/setter, nhưng ngắn gọn thì, bạn có thể quan sát rằng `writable:false` nghĩa là một giá trị không thể thay đổi được, điều này hơi tương đương với việc bạn định nghĩa một setter rỗng. Thực ra, setter rỗng của bạn sẽ cần ném ra một `TypeError` khi được gọi, để thực sự tuân thủ `writable:false`.

#### Cấu hình được

Miễn là một thuộc tính hiện đang cấu hình được, chúng ta có thể sửa đổi định nghĩa bộ mô tả của nó, dùng cùng tiện ích `defineProperty(..)`.

```js
var myObject = {
	a: 2
};

myObject.a = 3;
myObject.a;					// 3

Object.defineProperty( myObject, "a", {
	value: 4,
	writable: true,
	configurable: false,	// không cấu hình được!
	enumerable: true
} );

myObject.a;					// 4
myObject.a = 5;
myObject.a;					// 5

Object.defineProperty( myObject, "a", {
	value: 6,
	writable: true,
	configurable: true,
	enumerable: true
} ); // TypeError
```

Lời gọi `defineProperty(..)` cuối cùng cho ra một TypeError, bất kể `strict mode` hay không, nếu bạn cố thay đổi định nghĩa bộ mô tả của một thuộc tính không cấu hình được. Hãy cẩn thận: như bạn có thể thấy, việc đổi `configurable` thành `false` là **hành động một chiều và không thể hoàn tác!**

**Lưu ý:** Có một ngoại lệ tinh tế cần lưu ý: ngay cả khi thuộc tính đã là `configurable:false`, `writable` luôn có thể được đổi từ `true` thành `false` mà không báo lỗi, nhưng không thể đổi ngược lại thành `true` nếu nó đã là `false`.

Một điều khác mà `configurable:false` ngăn cản là khả năng dùng toán tử `delete` để gỡ bỏ một thuộc tính đã có.

```js
var myObject = {
	a: 2
};

myObject.a;				// 2
delete myObject.a;
myObject.a;				// undefined

Object.defineProperty( myObject, "a", {
	value: 2,
	writable: true,
	configurable: false,
	enumerable: true
} );

myObject.a;				// 2
delete myObject.a;
myObject.a;				// 2
```

Như bạn có thể thấy, lời gọi `delete` cuối cùng đã thất bại (trong im lặng) vì chúng ta đã làm cho thuộc tính `a` không thể cấu hình.

`delete` chỉ được dùng để gỡ bỏ các thuộc tính đối tượng (vốn có thể gỡ được) trực tiếp khỏi đối tượng đang xét. Nếu một thuộc tính đối tượng là *tham chiếu* cuối cùng còn lại đến một đối tượng/hàm nào đó, và bạn `delete` nó, điều đó gỡ bỏ tham chiếu và giờ đối tượng/hàm không còn được tham chiếu đó có thể được thu gom rác. Nhưng, **không** đúng khi nghĩ về `delete` như một công cụ để giải phóng bộ nhớ đã cấp phát như trong các ngôn ngữ khác (như C/C++). `delete` chỉ là một thao tác gỡ bỏ thuộc tính đối tượng -- không hơn không kém.

#### Liệt kê được

Đặc tính bộ mô tả cuối cùng chúng ta sẽ đề cập ở đây (còn hai cái khác, chúng ta sẽ xử lý ngay sau khi bàn về getter/setter) là `enumerable`.

Cái tên có lẽ đã làm nó hiển nhiên, nhưng đặc tính này kiểm soát liệu một thuộc tính có xuất hiện trong một số phép liệt kê thuộc tính đối tượng nhất định hay không, chẳng hạn như vòng lặp `for..in`. Đặt thành `false` để giữ nó không xuất hiện trong các phép liệt kê như vậy, dù nó vẫn hoàn toàn có thể truy cập được. Đặt thành `true` để giữ nó hiện diện.

Mọi thuộc tính bình thường do người dùng định nghĩa đều mặc định là `enumerable`, vì đây thường là điều bạn muốn nhất. Nhưng nếu bạn có một thuộc tính đặc biệt muốn giấu khỏi phép liệt kê, hãy đặt nó thành `enumerable:false`.

Chúng ta sẽ minh họa tính liệt kê chi tiết hơn nhiều ngay sau đây, vì vậy hãy ghi nhớ chủ đề này trong đầu.

### Tính bất biến

Đôi khi người ta mong muốn tạo ra các thuộc tính hay đối tượng không thể thay đổi được (dù do vô tình hay cố ý). ES5 bổ sung hỗ trợ xử lý việc đó theo nhiều cách tinh tế khác nhau.

Điều quan trọng cần lưu ý là **tất cả** các cách tiếp cận này đều tạo ra tính bất biến nông. Tức là, chúng chỉ ảnh hưởng đến đối tượng và các đặc tính thuộc tính trực tiếp của nó. Nếu một đối tượng có tham chiếu đến một đối tượng khác (mảng, đối tượng, hàm, v.v), *nội dung* của đối tượng đó không bị ảnh hưởng và vẫn có thể thay đổi được.

```js
myImmutableObject.foo; // [1,2,3]
myImmutableObject.foo.push( 4 );
myImmutableObject.foo; // [1,2,3,4]
```

Chúng ta giả định trong đoạn mã này rằng `myImmutableObject` đã được tạo và bảo vệ như bất biến. Nhưng, để cũng bảo vệ nội dung của `myImmutableObject.foo` (vốn là đối tượng của chính nó -- mảng), bạn cũng cần làm cho `foo` bất biến, dùng một hoặc nhiều chức năng sau đây.

**Lưu ý:** Việc tạo ra các đối tượng bất biến ăn sâu một cách triệt để trong các chương trình JS là không quá phổ biến. Một số trường hợp đặc biệt chắc chắn có thể cần đến nó, nhưng như một mô hình thiết kế chung, nếu bạn thấy mình muốn *niêm phong* hay *đóng băng* mọi đối tượng của mình, bạn có thể muốn lùi lại một bước và xem xét lại thiết kế chương trình của mình để trở nên vững chắc hơn trước những thay đổi tiềm tàng trong giá trị của các đối tượng.

#### Hằng số đối tượng

Bằng cách kết hợp `writable:false` và `configurable:false`, về cơ bản bạn có thể tạo ra một *hằng số* (không thể thay đổi, định nghĩa lại hay xóa) như một thuộc tính đối tượng, như:

```js
var myObject = {};

Object.defineProperty( myObject, "FAVORITE_NUMBER", {
	value: 42,
	writable: false,
	configurable: false
} );
```

#### Ngăn mở rộng

Nếu bạn muốn ngăn một đối tượng có thêm thuộc tính mới vào nó, nhưng lại giữ nguyên phần còn lại của các thuộc tính của đối tượng, hãy gọi `Object.preventExtensions(..)`:

```js
var myObject = {
	a: 2
};

Object.preventExtensions( myObject );

myObject.b = 3;
myObject.b; // undefined
```

Trong `non-strict mode`, việc tạo `b` thất bại trong im lặng. Trong `strict mode`, nó ném ra một `TypeError`.

#### Niêm phong

`Object.seal(..)` tạo ra một đối tượng "đã niêm phong", nghĩa là nó lấy một đối tượng đã có và về cơ bản gọi `Object.preventExtensions(..)` trên nó, nhưng cũng đánh dấu mọi thuộc tính hiện có của nó là `configurable:false`.

Vì vậy, bạn không chỉ không thể thêm bất kỳ thuộc tính nào nữa, mà cũng không thể cấu hình lại hay xóa bất kỳ thuộc tính hiện có nào (dù bạn *vẫn có thể* sửa đổi giá trị của chúng).

#### Đóng băng

`Object.freeze(..)` tạo ra một đối tượng bị đóng băng, nghĩa là nó lấy một đối tượng đã có và về cơ bản gọi `Object.seal(..)` trên nó, nhưng nó cũng đánh dấu mọi thuộc tính "truy cập dữ liệu" là `writable:false`, để giá trị của chúng không thể thay đổi được.

Cách tiếp cận này là mức cao nhất của tính bất biến mà bạn có thể đạt được cho bản thân một đối tượng, vì nó ngăn mọi thay đổi đối với đối tượng hay bất kỳ thuộc tính trực tiếp nào của nó (dù như đã đề cập ở trên, nội dung của bất kỳ đối tượng khác nào được tham chiếu đều không bị ảnh hưởng).

Bạn có thể "đóng băng sâu" một đối tượng bằng cách gọi `Object.freeze(..)` trên đối tượng, rồi duyệt đệ quy qua mọi đối tượng mà nó tham chiếu (vốn chưa bị ảnh hưởng cho đến nay), và gọi `Object.freeze(..)` trên chúng nữa. Tuy nhiên hãy cẩn thận, vì điều đó có thể ảnh hưởng đến các đối tượng (được chia sẻ) khác mà bạn không định tác động.


### `[[Get]]`

Có một chi tiết tinh tế, nhưng quan trọng, về cách các truy cập thuộc tính được thực hiện.

Xét ví dụ:

```js
var myObject = {
	a: 2
};

myObject.a; // 2
```

`myObject.a` là một truy cập thuộc tính, nhưng nó không *chỉ* tìm trong `myObject` một thuộc tính có tên `a`, như thoạt nhìn có vẻ vậy.

Theo đặc tả, đoạn mã trên thực ra thực hiện một thao tác `[[Get]]` (hơi giống một lời gọi hàm: `[[Get]]()`) trên `myObject`. Thao tác `[[Get]]` mặc định tích hợp sẵn cho một đối tượng *trước tiên* kiểm tra đối tượng để tìm một thuộc tính có tên được yêu cầu, và nếu tìm thấy, nó sẽ trả về giá trị tương ứng.

Tuy nhiên, thuật toán `[[Get]]` định nghĩa hành vi quan trọng khác nếu nó *không* tìm thấy thuộc tính có tên được yêu cầu. Chúng ta sẽ xem xét trong Chương 5 điều gì xảy ra *tiếp theo* (duyệt chuỗi `[[Prototype]]`, nếu có).

Nhưng một kết quả quan trọng của thao tác `[[Get]]` này là nếu nó không bằng cách nào tìm ra được một giá trị cho thuộc tính được yêu cầu, thay vào đó nó trả về giá trị `undefined`.

```js
var myObject = {
	a: 2
};

myObject.b; // undefined
```

Hành vi này khác với khi bạn tham chiếu *biến* bằng tên định danh của chúng. Nếu bạn tham chiếu một biến không thể phân giải được trong phạm vi từ vựng hiện hành, kết quả không phải là `undefined` như với thuộc tính đối tượng, mà thay vào đó một `ReferenceError` được ném ra.

```js
var myObject = {
	a: undefined
};

myObject.a; // undefined

myObject.b; // undefined
```

Từ góc độ *giá trị*, không có sự khác biệt giữa hai tham chiếu này -- cả hai đều cho ra `undefined`. Tuy nhiên, thao tác `[[Get]]` bên dưới, dù tinh vi khi nhìn thoáng qua, có khả năng đã thực hiện nhiều "công việc" hơn một chút cho tham chiếu `myObject.b` so với tham chiếu `myObject.a`.

Chỉ kiểm tra kết quả giá trị, bạn không thể phân biệt liệu một thuộc tính tồn tại và giữ giá trị `undefined` tường minh, hay thuộc tính *không* tồn tại và `undefined` là giá trị trả về mặc định sau khi `[[Get]]` không trả về được thứ gì tường minh. Tuy nhiên, chúng ta sẽ sớm thấy cách bạn *có thể* phân biệt hai kịch bản này.

### `[[Put]]`

Vì có một thao tác `[[Get]]` được định nghĩa bên trong để lấy một giá trị từ một thuộc tính, hiển nhiên cũng có một thao tác `[[Put]]` mặc định.

Có thể bạn sẽ muốn nghĩ rằng một phép gán đến một thuộc tính trên một đối tượng sẽ chỉ gọi `[[Put]]` để đặt hay tạo thuộc tính đó trên đối tượng đang xét. Nhưng tình huống tinh tế hơn thế.

Khi gọi `[[Put]]`, cách nó hoạt động khác nhau dựa trên một số yếu tố, bao gồm (ảnh hưởng nhất) liệu thuộc tính đã hiện diện trên đối tượng hay chưa.

Nếu thuộc tính đã hiện diện, thuật toán `[[Put]]` sẽ đại khái kiểm tra:

1. Thuộc tính có phải là hàm truy cập bộ mô tả (xem phần "Getter & Setter" bên dưới)? **Nếu vậy, gọi setter, nếu có.**
2. Thuộc tính có phải là bộ mô tả dữ liệu với `writable` là `false`? **Nếu vậy, thất bại trong im lặng ở `non-strict mode`, hoặc ném `TypeError` ở `strict mode`.**
3. Nếu không, đặt giá trị cho thuộc tính đã có như bình thường.

Nếu thuộc tính chưa hiện diện trên đối tượng đang xét, thao tác `[[Put]]` còn tinh vi và phức tạp hơn. Chúng ta sẽ quay lại kịch bản này trong Chương 5 khi bàn về `[[Prototype]]` để làm nó rõ ràng hơn.

### Getter & Setter

Các thao tác `[[Put]]` và `[[Get]]` mặc định cho đối tượng hoàn toàn kiểm soát cách các giá trị được đặt vào các thuộc tính đã có hay thêm mới, hay được lấy ra từ các thuộc tính đã có tương ứng.

**Lưu ý:** Dùng các khả năng tương lai/tân tiến của ngôn ngữ, có thể ghi đè các thao tác `[[Get]]` hay `[[Put]]` mặc định cho toàn bộ một đối tượng (không chỉ từng thuộc tính). Điều này nằm ngoài phạm vi thảo luận của chúng ta trong cuốn sách này, nhưng sẽ được bàn sau trong loạt sách "Bạn Không Hiểu JS".

ES5 giới thiệu một cách để ghi đè một phần các thao tác mặc định này, không phải ở cấp đối tượng mà ở cấp từng thuộc tính, thông qua việc dùng getter và setter. Getter thực ra là các thuộc tính gọi một hàm ẩn để lấy về một giá trị. Setter thực ra là các thuộc tính gọi một hàm ẩn để đặt một giá trị.

Khi bạn định nghĩa một thuộc tính có hoặc getter hoặc setter hoặc cả hai, định nghĩa của nó trở thành một "hàm truy cập bộ mô tả" (trái với một "bộ mô tả dữ liệu"). Đối với hàm truy cập-bộ mô tả, các đặc tính `value` và `writable` của bộ mô tả là vô nghĩa và bị bỏ qua, và thay vào đó JS xét các đặc tính `set` và `get` của thuộc tính (cũng như `configurable` và `enumerable`).

Xét ví dụ:

```js
var myObject = {
	// định nghĩa một getter cho `a`
	get a() {
		return 2;
	}
};

Object.defineProperty(
	myObject,	// đích
	"b",		// tên thuộc tính
	{			// bộ mô tả
		// định nghĩa một getter cho `b`
		get: function(){ return this.a * 2 },

		// đảm bảo `b` xuất hiện như một thuộc tính đối tượng
		enumerable: true
	}
);

myObject.a; // 2

myObject.b; // 4
```

Dù qua cú pháp đối tượng-nguyên bản với `get a() { .. }` hay qua định nghĩa tường minh với `defineProperty(..)`, trong cả hai trường hợp chúng ta đã tạo ra một thuộc tính trên đối tượng thực ra không giữ một giá trị nào, mà việc truy cập nó tự động dẫn đến một lời gọi hàm ẩn đến hàm getter, với bất cứ giá trị nào nó trả về sẽ là kết quả của truy cập thuộc tính.

```js
var myObject = {
	// định nghĩa một getter cho `a`
	get a() {
		return 2;
	}
};

myObject.a = 3;

myObject.a; // 2
```

Vì chúng ta chỉ định nghĩa một getter cho `a`, nếu chúng ta cố đặt giá trị của `a` sau đó, thao tác đặt sẽ không ném lỗi mà chỉ lặng lẽ vứt bỏ phép gán. Ngay cả khi có một setter hợp lệ, getter tùy chỉnh của chúng ta được mã hóa cứng để chỉ trả về `2`, vì vậy thao tác đặt sẽ là vô nghĩa.

Để làm cho kịch bản này hợp lý hơn, các thuộc tính cũng nên được định nghĩa với setter, vốn ghi đè thao tác `[[Put]]` mặc định (hay còn gọi là phép gán), theo từng thuộc tính, đúng như bạn mong đợi. Bạn gần như chắc chắn sẽ luôn muốn khai báo cả getter và setter (chỉ có một trong hai thường dẫn đến hành vi bất ngờ/đáng ngạc nhiên):

```js
var myObject = {
	// định nghĩa một getter cho `a`
	get a() {
		return this._a_;
	},

	// định nghĩa một setter cho `a`
	set a(val) {
		this._a_ = val * 2;
	}
};

myObject.a = 2;

myObject.a; // 4
```

**Lưu ý:** Trong ví dụ này, chúng ta thực ra lưu giá trị được chỉ định `2` của phép gán (thao tác `[[Put]]`) vào một biến`_a_` khác. Tên `_a_` hoàn toàn chỉ là quy ước cho ví dụ này và không ngụ ý gì đặc biệt về hành vi của nó -- nó là một thuộc tính bình thường như bất kỳ thuộc tính nào khác.

### Sự tồn tại

Chúng ta đã trình bày trước đó rằng một truy cập thuộc tính như `myObject.a` có thể cho ra giá trị `undefined` nếu `undefined` tường minh được lưu ở đó hoặc thuộc tính `a` hoàn toàn không tồn tại. Vậy, nếu giá trị giống nhau trong cả hai trường hợp, làm sao chúng ta phân biệt chúng?

Chúng ta có thể hỏi một đối tượng liệu nó có một thuộc tính nhất định hay không *mà không cần* hỏi để lấy giá trị của thuộc tính đó:

```js
var myObject = {
	a: 2
};

("a" in myObject);				// true
("b" in myObject);				// false

myObject.hasOwnProperty( "a" );	// true
myObject.hasOwnProperty( "b" );	// false
```

Toán tử `in` sẽ kiểm tra xem liệu thuộc tính có *trong* đối tượng, hay nó tồn tại ở bất kỳ cấp cao hơn nào của quá trình duyệt đối tượng qua chuỗi `[[Prototype]]` (xem Chương 5) hay không. Ngược lại, `hasOwnProperty(..)` kiểm tra xem liệu *chỉ* `myObject` có thuộc tính đó hay không, và sẽ *không* tham vấn chuỗi `[[Prototype]]`. Chúng ta sẽ quay lại những khác biệt quan trọng giữa hai thao tác này trong Chương 5 khi khám phá `[[Prototype]]` một cách chi tiết.

`hasOwnProperty(..)` có thể truy cập được cho mọi đối tượng bình thường thông qua ủy quyền đến `Object.prototype` (xem Chương 5). Nhưng có thể tạo ra một đối tượng không liên kết đến `Object.prototype` (qua `Object.create(null)` -- xem Chương 5). Trong trường hợp này, một lời gọi phương thức như `myObject.hasOwnProperty(..)` sẽ thất bại.

Trong kịch bản đó, một cách mạnh mẽ hơn để thực hiện kiểm tra như vậy là `Object.prototype.hasOwnProperty.call(myObject,"a")`, vốn mượn phương thức `hasOwnProperty(..)` ở lớp cơ sở và dùng *ràng buộc `this` tường minh* (xem Chương 2) để áp dụng nó lên `myObject` của chúng ta.

**Lưu ý:** Toán tử `in` mang dáng vẻ rằng nó sẽ kiểm tra sự tồn tại của một *giá trị* bên trong một vật chứa, nhưng thực ra nó kiểm tra sự tồn tại của một tên thuộc tính. Sự khác biệt này rất quan trọng cần lưu ý đối với mảng, vì sự cám dỗ thử một kiểm tra như `4 in [2, 4, 6]` là rất lớn, nhưng điều này sẽ không hoạt động như mong đợi.

#### Sự liệt kê

Trước đó, chúng ta đã giải thích ngắn gọn ý tưởng về "tính liệt kê" khi xem xét đặc tính bộ mô tả thuộc tính `enumerable`. Hãy quay lại và xem xét nó chi tiết hơn một chút.

```js
var myObject = { };

Object.defineProperty(
	myObject,
	"a",
	// làm cho `a` liệt kê được, như bình thường
	{ enumerable: true, value: 2 }
);

Object.defineProperty(
	myObject,
	"b",
	// làm cho `b` KHÔNG liệt kê được
	{ enumerable: false, value: 3 }
);

myObject.b; // 3
("b" in myObject); // true
myObject.hasOwnProperty( "b" ); // true

// .......

for (var k in myObject) {
	console.log( k, myObject[k] );
}
// "a" 2
```

Bạn sẽ để ý rằng `myObject.b` trên thực tế **tồn tại** và có một giá trị có thể truy cập được, nhưng nó không xuất hiện trong vòng lặp `for..in` (dù, đáng ngạc nhiên, nó **vẫn** được tiết lộ bởi kiểm tra tồn tại của toán tử `in`). Đó là vì "liệt kê được" về cơ bản nghĩa là "sẽ được bao gồm nếu các thuộc tính của đối tượng được duyệt qua".

**Lưu ý:** Vòng lặp `for..in` áp dụng cho mảng có thể cho kết quả hơi bất ngờ ở chỗ phép liệt kê của một mảng sẽ bao gồm không chỉ mọi chỉ số số, mà còn bất kỳ thuộc tính liệt kê được nào. Tốt nhất là *chỉ* dùng vòng lặp `for..in` trên đối tượng và dùng vòng lặp `for` truyền thống với lặp chỉ số số cho các giá trị lưu trong mảng.

Một cách khác để phân biệt thuộc tính liệt kê được và không liệt kê được:

```js
var myObject = { };

Object.defineProperty(
	myObject,
	"a",
	// làm cho `a` liệt kê được, như bình thường
	{ enumerable: true, value: 2 }
);

Object.defineProperty(
	myObject,
	"b",
	// làm cho `b` không liệt kê được
	{ enumerable: false, value: 3 }
);

myObject.propertyIsEnumerable( "a" ); // true
myObject.propertyIsEnumerable( "b" ); // false

Object.keys( myObject ); // ["a"]
Object.getOwnPropertyNames( myObject ); // ["a", "b"]
```

`propertyIsEnumerable(..)` kiểm tra liệu tên thuộc tính cho trước có tồn tại *trực tiếp* trên đối tượng và cũng là `enumerable:true` hay không.

`Object.keys(..)` trả về một mảng gồm mọi thuộc tính liệt kê được, trong khi `Object.getOwnPropertyNames(..)` trả về một mảng gồm *mọi* thuộc tính dù liệt kê được hay không.

Trong khi `in` so với `hasOwnProperty(..)` khác nhau ở việc chúng có tham vấn chuỗi `[[Prototype]]` hay không, `Object.keys(..)` và `Object.getOwnPropertyNames(..)` đều chỉ kiểm tra đối tượng trực tiếp được chỉ định.

(Hiện tại) không có cách tích hợp sẵn nào để lấy danh sách **mọi thuộc tính** tương đương với những gì phép kiểm tra của toán tử `in` sẽ tham vấn (duyệt mọi thuộc tính trên toàn bộ chuỗi `[[Prototype]]`, như giải thích trong Chương 5). Bạn có thể gần như đạt được một tiện ích như vậy bằng cách duyệt đệ quy chuỗi `[[Prototype]]` của một đối tượng, và với mỗi cấp, thu lấy danh sách từ `Object.keys(..)` -- chỉ các thuộc tính liệt kê được.

## Lặp

Vòng lặp `for..in` lặp qua danh sách các thuộc tính liệt kê được trên một đối tượng (bao gồm cả chuỗi `[[Prototype]]` của nó). Nhưng nếu bạn muốn lặp qua các giá trị thì sao?

Với mảng được đánh chỉ số bằng số, việc lặp qua các giá trị thường được làm với vòng lặp `for` tiêu chuẩn, như:

```js
var myArray = [1, 2, 3];

for (var i = 0; i < myArray.length; i++) {
	console.log( myArray[i] );
}
// 1 2 3
```

Điều này thực ra không phải đang lặp qua các giá trị, mà đang lặp qua các chỉ số, nơi sau đó bạn dùng chỉ số để tham chiếu đến giá trị, như `myArray[i]`.

ES5 cũng bổ sung một số hàm trợ giúp lặp cho mảng, bao gồm `forEach(..)`, `every(..)`, và `some(..)`. Mỗi hàm trợ giúp này nhận một hàm gọi lại để áp dụng cho mỗi phần tử trong mảng, chỉ khác nhau ở cách chúng lần lượt phản ứng với giá trị trả về từ hàm gọi lại.

`forEach(..)` sẽ lặp qua mọi giá trị trong mảng, và bỏ qua bất kỳ giá trị trả về nào của hàm gọi lại. `every(..)` tiếp tục cho đến hết *hoặc* hàm gọi lại trả về một giá trị `false` (hay "coi như sai"), trong khi `some(..)` tiếp tục cho đến hết *hoặc* hàm gọi lại trả về một giá trị `true` (hay "coi như đúng").

Các giá trị trả về đặc biệt bên trong `every(..)` và `some(..)` hoạt động hơi giống câu lệnh `break` bên trong vòng lặp `for` bình thường ở chỗ chúng dừng việc lặp sớm trước khi đến cuối.

Nếu bạn lặp trên một đối tượng với vòng lặp `for..in`, bạn cũng chỉ đang chạm đến các giá trị một cách gián tiếp, vì thực ra nó chỉ đang lặp trên các thuộc tính liệt kê được của đối tượng, để bạn tự truy cập các thuộc tính để lấy giá trị.

**Lưu ý:** Trái với việc lặp qua các chỉ số của một mảng theo cách có thứ tự số (vòng lặp `for` hay các phép lặp khác), thứ tự lặp qua các thuộc tính của một đối tượng **không được đảm bảo** và có thể khác nhau giữa các bộ máy JS khác nhau. **Đừng dựa vào** bất kỳ thứ tự quan sát được nào cho bất cứ thứ gì đòi hỏi tính nhất quán giữa các môi trường, vì bất kỳ sự trùng hợp nào quan sát được đều không đáng tin cậy.

Nhưng nếu bạn muốn lặp trực tiếp qua các giá trị thay vì các chỉ số mảng (hay thuộc tính đối tượng) thì sao? Thật hữu ích, ES6 bổ sung cú pháp vòng lặp `for..of` để lặp qua mảng (và đối tượng, nếu đối tượng định nghĩa phép lặp tùy chỉnh của chính nó):

```js
var myArray = [ 1, 2, 3 ];

for (var v of myArray) {
	console.log( v );
}
// 1
// 2
// 3
```

Vòng lặp `for..of` yêu cầu một đối tượng lặp (từ một hàm nội tại mặc định được gọi là `@@iterator` theo ngôn ngữ đặc tả) của *thứ* được lặp, và vòng lặp sau đó lặp qua các giá trị trả về liên tiếp từ việc gọi phương thức `next()` của đối tượng lặp đó, một lần cho mỗi lần lặp.

Mảng có `@@iterator` tích hợp sẵn, vì vậy `for..of` hoạt động dễ dàng trên chúng, như đã trình bày ở trên. Nhưng hãy lặp mảng một cách thủ công, dùng `@@iterator` tích hợp sẵn, để xem nó hoạt động thế nào:

```js
var myArray = [ 1, 2, 3 ];
var it = myArray[Symbol.iterator]();

it.next(); // { value:1, done:false }
it.next(); // { value:2, done:false }
it.next(); // { value:3, done:false }
it.next(); // { done:true }
```

**Lưu ý:** Chúng ta chạm đến thuộc tính *nội tại* `@@iterator` của một đối tượng dùng một `Symbol` của ES6: `Symbol.iterator`. Chúng ta đã đề cập ngắn gọn ngữ nghĩa `Symbol` trước đó trong chương (xem "Tên thuộc tính được tính toán"), vì vậy cùng lý luận đó áp dụng ở đây. Bạn sẽ luôn muốn tham chiếu đến các thuộc tính đặc biệt như vậy bằng tham chiếu tên `Symbol` thay vì bằng giá trị đặc biệt mà nó có thể giữ. Ngoài ra, bất chấp hàm ý của cái tên, `@@iterator` **không phải chính đối tượng lặp**, mà là một **hàm trả về** đối tượng lặp -- một chi tiết tinh tế nhưng quan trọng!

Như đoạn mã trên cho thấy, giá trị trả về từ lời gọi `next()` của một đối tượng lặp là một đối tượng có dạng `{ value: .. , done: .. }`, nơi `value` là giá trị lặp hiện tại, và `done` là một `boolean` cho biết liệu còn gì để lặp hay không.

Lưu ý giá trị `3` được trả về với `done:false`, thoạt nhìn có vẻ lạ. Bạn phải gọi `next()` lần thứ tư (điều mà vòng lặp `for..of` trong đoạn mã trước tự động làm) để nhận được `done:true` và biết bạn thực sự đã lặp xong. Lý do cho điểm kỳ quặc này nằm ngoài phạm vi những gì chúng ta sẽ bàn ở đây, nhưng nó đến từ ngữ nghĩa của hàm generator trong ES6.

Trong khi mảng tự động lặp trong vòng lặp `for..of`, các đối tượng thông thường **không có `@@iterator` tích hợp sẵn**. Những lý do cho việc cố ý bỏ sót này phức tạp hơn những gì chúng ta sẽ xem xét ở đây, nhưng nhìn chung tốt hơn là không đưa vào triển khai nào đó có thể chứng tỏ rắc rối cho các kiểu đối tượng trong tương lai.

Hoàn toàn *có thể* định nghĩa `@@iterator` mặc định của riêng bạn cho bất kỳ đối tượng nào mà bạn muốn lặp qua. Ví dụ:

```js
var myObject = {
	a: 2,
	b: 3
};

Object.defineProperty( myObject, Symbol.iterator, {
	enumerable: false,
	writable: false,
	configurable: true,
	value: function() {
		var o = this;
		var idx = 0;
		var ks = Object.keys( o );
		return {
			next: function() {
				return {
					value: o[ks[idx++]],
					done: (idx > ks.length)
				};
			}
		};
	}
} );

// lặp `myObject` thủ công
var it = myObject[Symbol.iterator]();
it.next(); // { value:2, done:false }
it.next(); // { value:3, done:false }
it.next(); // { value:undefined, done:true }

// lặp `myObject` với `for..of`
for (var v of myObject) {
	console.log( v );
}
// 2
// 3
```

**Lưu ý:** Chúng ta đã dùng `Object.defineProperty(..)` để định nghĩa `@@iterator` tùy chỉnh của mình (chủ yếu để có thể làm cho nó không-liệt kê được), nhưng dùng `Symbol` như một *tên thuộc tính được tính toán* (đã bàn trước đó trong chương này), chúng ta có thể đã khai báo nó trực tiếp, như `var myObject = { a:2, b:3, [Symbol.iterator]: function(){ /* .. */ } }`.

Mỗi lần vòng lặp `for..of` gọi `next()` trên đối tượng lặp của `myObject`, con trỏ nội tại sẽ tiến lên và trả về giá trị tiếp theo từ danh sách thuộc tính của đối tượng (xem ghi chú trước đó về thứ tự lặp trên thuộc tính/giá trị đối tượng).

Phép lặp chúng ta vừa minh họa là một phép lặp từng giá trị đơn giản, nhưng tất nhiên bạn có thể định nghĩa các phép lặp phức tạp tùy ý cho các cấu trúc dữ liệu tùy chỉnh của mình theo ý muốn. Các đối tượng lặp tùy chỉnh kết hợp với vòng lặp `for..of` của ES6 là một công cụ cú pháp mới mạnh mẽ để thao tác các đối tượng do người dùng định nghĩa.

Ví dụ, một danh sách các đối tượng `Pixel` (với các giá trị tọa độ `x` và `y`) có thể quyết định sắp xếp phép lặp của nó dựa trên khoảng cách tuyến tính từ gốc `(0,0)`, hay lọc ra các điểm "quá xa", v.v. Miễn là đối tượng lặp của bạn trả về các giá trị trả về `{ value: .. }` như mong đợi từ các lời gọi `next()`, và một `{ done: true }` sau khi phép lặp hoàn tất, `for..of` của ES6 có thể lặp qua nó.

Thực tế, bạn thậm chí có thể tạo ra các đối tượng lặp "vô hạn" không bao giờ "kết thúc" và luôn trả về một giá trị mới (như một số ngẫu nhiên, một giá trị tăng dần, một định danh duy nhất, v.v), dù bạn có lẽ sẽ không dùng các đối tượng lặp như vậy với một vòng lặp `for..of` không giới hạn, vì nó sẽ không bao giờ kết thúc và sẽ treo chương trình của bạn.

```js
var randoms = {
	[Symbol.iterator]: function() {
		return {
			next: function() {
				return { value: Math.random() };
			}
		};
	}
};

var randoms_pool = [];
for (var n of randoms) {
	randoms_pool.push( n );

	// đừng tiến hành không giới hạn!
	if (randoms_pool.length === 100) break;
}
```

Đối tượng lặp này sẽ tạo ra các số ngẫu nhiên "mãi mãi", vì vậy chúng ta cẩn thận chỉ lấy ra 100 giá trị để chương trình của mình không bị treo.

## Tổng kết

Đối tượng trong JS có cả dạng nguyên bản (như `var a = { .. }`) và dạng khởi tạo (như `var a = new Array(..)`). Dạng nguyên bản gần như luôn được ưa chuộng, nhưng dạng khởi tạo trong một số trường hợp mang lại nhiều tùy chọn tạo hơn.

Nhiều người lầm tưởng "mọi thứ trong JavaScript đều là đối tượng", nhưng điều này không đúng. Đối tượng là một trong 6 (hay 7, tùy góc nhìn của bạn) kiểu nguyên thuỷ. Đối tượng có các kiểu con, bao gồm `function`, và cũng có thể được chuyên biệt hóa hành vi, như `[object Array]` là nhãn nội tại đại diện cho kiểu con đối tượng mảng.

Đối tượng là các tập hợp của các cặp khoá/giá trị. Các giá trị có thể được truy cập như thuộc tính, qua cú pháp `.propName` hay `["propName"]`. Bất cứ khi nào một thuộc tính được truy cập, bộ máy thực ra gọi thao tác `[[Get]]` mặc định nội tại (và `[[Put]]` để đặt giá trị), vốn không chỉ tìm thuộc tính trực tiếp trên đối tượng, mà sẽ duyệt chuỗi `[[Prototype]]` (xem Chương 5) nếu không tìm thấy.

Thuộc tính có một số đặc tính nhất định có thể được kiểm soát thông qua các bộ mô tả thuộc tính, như `writable` và `configurable`. Ngoài ra, đối tượng có thể có tính thay đổi được của chúng (và của các thuộc tính của chúng) được kiểm soát ở nhiều mức độ bất biến khác nhau dùng `Object.preventExtensions(..)`, `Object.seal(..)`, và `Object.freeze(..)`.

Thuộc tính không nhất thiết phải chứa giá trị -- chúng cũng có thể là "thuộc tính truy cập", với getter/setter. Chúng cũng có thể *liệt kê được* hoặc không, điều này kiểm soát liệu chúng có xuất hiện trong các lần lặp của vòng lặp `for..in` chẳng hạn.

Bạn cũng có thể lặp qua **các giá trị** trong các cấu trúc dữ liệu (mảng, đối tượng, v.v) dùng cú pháp `for..of` của ES6, vốn tìm kiếm một `@@iterator` tích hợp sẵn hay tùy chỉnh gồm một phương thức `next()` để tiến qua các giá trị dữ liệu từng cái một.
