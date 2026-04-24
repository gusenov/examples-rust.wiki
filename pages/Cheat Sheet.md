# Области видимости

Занести библиотеку в области видимости:

```
use std::io;
```

Явно занести тип в области видимости:

```rust
use std::cmp::Ordering;
```

# Переменные

Неизменяемая переменная:

```rust
let apples = 5; // immutable
```

Изменяемая переменная:

```rust
let mut bananas = 5; // mutable
let mut guess = String::new();
```

Указание типа переменной и сравнение:

```rust
let guess: u32 = match guess.trim().parse() {
    Ok(num) => num,
    Err(_) => continue,
};
```

Затенение (shadowing):

```rust
let x = 5;
let x = x + 1;
{
    let x = x * 2;
}
```

```rust
let spaces = "   ";  // string type
let spaces = spaces.len();  // number type
```

# Константы

```rust
const THREE_HOURS_IN_SECONDS: u32 = 60 * 60 * 3;
```

# Ссылки

Изменяемые ссылки:

```rust
fn main() {
    let mut s = String::from("hello");
    change(&mut s);
}

fn change(some_string: &mut String) {
    some_string.push_str(", world");
}
```

At any given time, you can have either one mutable reference or any number of immutable references. [🔗](https://doc.rust-lang.org/stable/book/ch04-02-references-and-borrowing.html#the-rules-of-references)

```rust
let mut s = String::from("hello");

{
    let r1 = &mut s;
} // r1 goes out of scope here, so we can make a new reference with no problems.

let r2 = &mut s;
```

Whew! We also cannot have a mutable reference while we have an immutable one to the same value.
Users of an immutable reference don’t expect the value to suddenly change out from under them! 
However, multiple immutable references are allowed because no one who is just reading the data has the ability to affect anyone else’s reading of the data.
Note that a reference’s scope starts from where it is introduced and continues through the last time that reference is used.
[🔗](https://doc.rust-lang.org/stable/book/ch04-02-references-and-borrowing.html#mutable-references)

```rust
let mut s = String::from("hello");

let r1 = &s; // no problem
let r2 = &s; // no problem
println!("{r1} and {r2}");
// Variables r1 and r2 will not be used after this point.

let r3 = &mut s; // no problem
println!("{r3}");
```

# Типы данных

## Скалярные типы

Целочисленные типы:

| Length	| Signed	| Unsigned |
| - | - | - |
| 8-bit	| i8	| u8 |
| 16-bit	| i16	| u16 |
| 32-bit	| i32	| u32 |
| 64-bit	| i64	| u64 |
| 128-bit	| i128	| u128 |
| Architecture-dependent	| isize	| usize |

По умолчанию `i32`.

Целочисленные литералы:

| Number | literals	Example |
| Decimal	| 98_222 |
| Hex	| 0xff |
| Octal	| 0o77 |
| Binary	| 0b1111_0000 |
| Byte (u8 only)	| b'A' |

Типы с плавающей точкой:

| Length	| Signed	|
| - | - |
| 32-bit	| f32	|
| 64-bit	| f64	|

По умолчанию `f64`.

Булев тип (1 байт):

```rust
let t = true;
let f: bool = false; // with explicit type annotation
```

Символьный тип (4 байта, Unicode):

```rust
let c = 'z';
let z: char = 'ℤ'; // with explicit type annotation
let heart_eyed_cat = '😻';
```

- ASCII
- Accented letters
- Chinese, Japanese, and Korean characters
- emojis
- zero-width spaces

Unicode scalar values range from `U+0000` to `U+D7FF` and `U+E000` to `U+10FFFF` inclusive.

## Составные типы

Tuple:

```rust
let tup: (i32, f64, u8) = (500, 6.4, 1);
```

```rust
let tup = (500, 6.4, 1);
let (x, y, z) = tup;  // destructuring
```

```rust
let x: (i32, f64, u8) = (500, 6.4, 1);
let five_hundred = x.0;
let six_point_four = x.1;
let one = x.2;
```

The tuple without any values has a special name, *unit*. 
This value and its corresponding type are both written `()` and represent an empty value or an empty return type. 
Expressions implicitly return the unit value if they don’t return any other value.

Tuple как параметр функции:

```rust
fn main() {
    let rect1 = (30, 50);
    println!(
        "The area of the rectangle is {} square pixels.",
        area(rect1)
    );
}

fn area(dimensions: (u32, u32)) -> u32 {
    dimensions.0 * dimensions.1
}
```

Массивы:

```rust
let a = [1, 2, 3, 4, 5];
```

```rust
let months = ["January", "February", "March", "April", "May", "June", "July",
              "August", "September", "October", "November", "December"];
```

```rust
let a: [i32; 5] = [1, 2, 3, 4, 5];
```

```rust
let a = [3; 5];  // same as writing let a = [3, 3, 3, 3, 3];
```

```rust
let a = [1, 2, 3, 4, 5];
let first = a[0];
let second = a[1];
```

# Числовые операции

```rust
// addition
let sum = 5 + 10;

// subtraction
let difference = 95.5 - 4.3;

// multiplication
let product = 4 * 30;

// division
let quotient = 56.7 / 32.2;
let truncated = -5 / 3; // Results in -1

// remainder
let remainder = 43 % 5;
```

# Control Flow

## if

if выражения:

```rust
let number = 3;
if number < 5 {  // arm
    println!("condition was true");
} else {  // arm
    println!("condition was false");
}
```

```rust
let number = 3;
if number != 0 {
    println!("number was something other than zero");
}
```

Обработка множества условий:

```rust
let number = 6;
if number % 4 == 0 {
    println!("number is divisible by 4");
} else if number % 3 == 0 {
    println!("number is divisible by 3");
} else if number % 2 == 0 {
    println!("number is divisible by 2");
} else {
    println!("number is not divisible by 4, 3, or 2");
}
```

if выражение в let инструкции:

```rust
let condition = true;
let number = if condition { 5 } else { 6 };
println!("The value of number is: {number}");
```

## Циклы

Цикл:

```rust
loop {
    println!("again!");
}
```

Возврат значения из цикла:

```rust
let mut counter = 0;
let result = loop {
    counter += 1;
    if counter == 10 {
        break counter * 2;
    }
};
println!("The result is {result}");
```

Метки:

```rust
fn main() {
    let mut count = 0;
    'counting_up: loop {
        println!("count = {count}");
        let mut remaining = 10;

        loop {
            println!("remaining = {remaining}");
            if remaining == 9 {
                break;
            }
            if count == 2 {
                break 'counting_up;
            }
            remaining -= 1;
        }

        count += 1;
    }
    println!("End count = {count}");
}
```

while:

```rust
let mut number = 3;
while number != 0 {
    println!("{number}!");
    number -= 1;
}
println!("LIFTOFF!!!");
```

```rust
let a = [10, 20, 30, 40, 50];
let mut index = 0;
while index < 5 {
    println!("the value is: {}", a[index]);
    index += 1;
}
```

for:

```rust
let a = [10, 20, 30, 40, 50];
for element in a {
    println!("the value is: {element}");
}
```

```rust
for number in (1..4).rev() {
    println!("{number}!");
}
println!("LIFTOFF!!!");
```

# Сравнение

Сравнение и выход из цикла (если тип guess задан явно, а тип secret_number не задан, то у него станет тип такой же как у guess):

```rust
match guess.cmp(&secret_number) {
    Ordering::Less => println!("Too small!"),
    Ordering::Greater => println!("Too big!"),
    Ordering::Equal => {
        println!("You win!");
        break;
    }
}
```

# Функции

Функция:

```rust
fn main() {
}
```

Вызов макроса:

```rust
println!("Hello, world!")
```

Вызов функции:

```rust
println("Hello, world!")
```

```rust
fn main() {
    another_function();
}

fn another_function() {
    println!("Another function.");
}
```

Параметры:

```rust
fn main() {
    another_function(5);
}

fn another_function(x: i32) {
    println!("The value of x is: {x}");
}
```

```rust
fn main() {
    print_labeled_measurement(5, 'h');
}

fn print_labeled_measurement(value: i32, unit_label: char) {
    println!("The measurement is: {value}{unit_label}");
}
```

Передача по ссылке изменяемой переменной:

```rust
io::stdin().read_line(&mut guess).expect("Failed to read line");
```

Возврат значения:

```rust
fn five() -> i32 {
    5
}

fn main() {
    let x = five();
    println!("The value of x is: {x}");
}
```

```rust
fn main() {
    let x = plus_one(5);
    println!("The value of x is: {x}");
}

fn plus_one(x: i32) -> i32 {
    x + 1
}
```

# Методы

```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn width(&self) -> bool {
        self.width > 0
    }

    fn area(&self) -> u32 {
        self.width * self.height
    }

    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }
}

impl Rectangle {
    fn square(size: u32) -> Self {
        Self {
            width: size,
            height: size,
        }
    }
}

fn main() {
    let rect1 = Rectangle {
        width: 30,
        height: 50,
    };

    if rect1.width() {
        println!("The rectangle has a nonzero width; it is {}", rect1.width);
    }

    println!(
        "The area of the rectangle is {} square pixels.",
        rect1.area()
    );

    let rect2 = Rectangle {
        width: 10,
        height: 40,
    };
    let rect3 = Rectangle {
        width: 60,
        height: 45,
    };
    println!("Can rect1 hold rect2? {}", rect1.can_hold(&rect2));
    println!("Can rect1 hold rect3? {}", rect1.can_hold(&rect3));

    let sq = Rectangle::square(3);
}
```

# Диапазоны

Диапазон (включает в себя нижнюю и верхнюю границы):

```rust
let secret_number = rand::thread_rng().gen_range(1..=100);
```

# Комментарии

```rust
// hello, world
```

```rust
// So we're doing something complicated here, long enough that we need
// multiple lines of comments to do it! Whew! Hopefully, this comment will
// explain what's going on.
```

```rust
fn main() {
    let lucky_number = 7; // I'm feeling lucky today
}
```

```rust
// I'm feeling lucky today
let lucky_number = 7;
```

# Строки

Создание hardcoded строки из литерала:

```rust
let s = "hello";
```

The type of `s` here is `&str`: It’s a slice pointing to that specific point of the binary. 
This is also why string literals are immutable; `&str` is an immutable reference.

Создание строки в heap из литерала:

```rust
let s = String::from("hello");
```

Добавление к строке:

```rust
let mut s = String::from("hello");
s.push_str(", world!"); // push_str() appends a literal to a String
println!("{s}"); // this will print `hello, world!`
```

Клонирование строк:

```rust
let s1 = String::from("hello");
let s2 = s1.clone();
println!("s1 = {s1}, s2 = {s2}");
```

Длина строки:

```rust
fn main() {
    let s1 = String::from("hello");
    let (s2, len) = calculate_length(s1);
    println!("The length of '{s2}' is {len}.");
}

fn calculate_length(s: String) -> (String, usize) {
    let length = s.len(); // len() returns the length of a String
    (s, length)
}
```

```rust
fn main() {
    let s1 = String::from("hello");
    let len = calculate_length(&s1);
    println!("The length of '{s1}' is {len}.");
}

fn calculate_length(s: &String) -> usize {
    s.len()
}
```

Обход символов строки:

```rust
fn first_word(s: &String) -> usize {
    let bytes = s.as_bytes();

    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return i;
        }
    }

    s.len()
}
```

# String Slices

We create slices using a range within square brackets by specifying `[starting_index..ending_index]`, where `starting_index` is the first position in the slice and `ending_index` is one more than the last position in the slice. Internally, the slice data structure stores the starting position and the length of the slice, which corresponds to `ending_index` minus `starting_index`.

```rust
let s = String::from("hello world");
let hello = &s[0..5];
let world = &s[6..11];
```

With Rust’s .. range syntax, if you want to start at index 0, you can drop the value before the two periods. In other words, these are equal:

```rust
let s = String::from("hello");
let slice = &s[0..2];
let slice = &s[..2];
```

By the same token, if your slice includes the last byte of the String, you can drop the trailing number. That means these are equal:

```rust
let s = String::from("hello");
let len = s.len();
let slice = &s[3..len];
let slice = &s[3..];
```

You can also drop both values to take a slice of the entire string. So, these are equal:

```rust
let s = String::from("hello");
let len = s.len();
let slice = &s[0..len];
let slice = &s[..];
```

Возврат String Slices:

```rust
fn first_word(s: &String) -> &str {
    let bytes = s.as_bytes();

    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }

    &s[..]
}
```

String Slices как параметры:

```rust
fn first_word(s: &str) -> &str {
```

# Other Slices

This slice has the type `&[i32]`. 
It works the same way as string slices do, by storing a reference to the first element and a length.

```rust
let a = [1, 2, 3, 4, 5];
let slice = &a[1..3];
assert_eq!(slice, &[2, 3]);
```

# Структуры

struct definition:

```rust
struct User {
    active: bool,
    username: String,
    email: String,
    sign_in_count: u64,
}
```

Instance:

```rust
let user1 = User {
    active: true,
    username: String::from("someusername123"),
    email: String::from("someone@example.com"),
    sign_in_count: 1,
};
```

Доступ к значению и изменение:

```rust
user1.email = String::from("anotheremail@example.com");
```

Using the Field Init Shorthand:

```rust
fn build_user(email: String, username: String) -> User {
    User {
        active: true,
        username,
        email,
        sign_in_count: 1,
    }
}
```

Creating Instances with Struct Update Syntax:

```rust
let user2 = User {
    email: String::from("another@example.com"),
    ..user1
};
```

Creating Different Types with Tuple Structs:

```rust
struct Color(i32, i32, i32);
struct Point(i32, i32, i32);

fn main() {
    let black = Color(0, 0, 0);
    let origin = Point(0, 0, 0);
}
```

destructure the values:

```rust
let Point(x, y, z) = origin;
```

Defining Unit-Like Structs:

```rust
struct AlwaysEqual;

fn main() {
    let subject = AlwaysEqual;
}
```

struct как параметр функции:

```rust
struct Rectangle {
    width: u32,
    height: u32,
}

fn main() {
    let rect1 = Rectangle {
        width: 30,
        height: 50,
    };

    println!(
        "The area of the rectangle is {} square pixels.",
        area(&rect1)
    );
}

fn area(rectangle: &Rectangle) -> u32 {
    rectangle.width * rectangle.height
}
```

Отладочный вывод структуры с помощью println:

```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

fn main() {
    let rect1 = Rectangle {
        width: 30,
        height: 50,
    };
    println!("rect1 is {rect1:?}");
}
```

It’s not the prettiest output, but it shows the values of all the fields for this instance, which would definitely help during debugging. 
When we have larger structs, it’s useful to have output that’s a bit easier to read; in those cases, we can use `{:#?}` instead of `{:?}` in the println! string. 

Отладочный вывод структуры с помощью dbg! macro:

Another way to print out a value using the `Debug` format is to use the [dbg! macro](https://doc.rust-lang.org/stable/std/macro.dbg.html), which takes ownership of an expression (as opposed to `println!`, which takes a reference), prints the file and line number of where that `dbg!` macro call occurs in your code along with the resultant value of that expression, and returns ownership of the value.

Note: Calling the `dbg!` macro prints to the standard error console stream (`stderr`), as opposed to `println!`, which prints to the standard output console stream (`stdout`)

```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

fn main() {
    let scale = 2;
    let rect1 = Rectangle {
        width: dbg!(30 * scale),
        height: 50,
    };

    dbg!(&rect1);
}
```

# Enumerations

```rust
enum IpAddrKind {
    V4,
    V6,
}

struct IpAddr {
    kind: IpAddrKind,
    address: String,
}

fn route(ip_kind: IpAddrKind) {}

fn main() {
    let four = IpAddrKind::V4;
    let six = IpAddrKind::V6;

    route(IpAddrKind::V4);
    route(IpAddrKind::V6);

    let home = IpAddr {
        kind: IpAddrKind::V4,
        address: String::from("127.0.0.1"),
    };

    let loopback = IpAddr {
        kind: IpAddrKind::V6,
        address: String::from("::1"),
    };
}
```

```rust
enum IpAddr {
    V4(String),
    V6(String),
}

fn main() {
    let home = IpAddr::V4(String::from("127.0.0.1"));
    let loopback = IpAddr::V6(String::from("::1"));
}
```

```rust
enum IpAddr {
    V4(u8, u8, u8, u8),
    V6(String),
}

fn main() {
    let home = IpAddr::V4(127, 0, 0, 1);
    let loopback = IpAddr::V6(String::from("::1"));
}
```

```rust
struct Ipv4Addr {
    // --snip--
}

struct Ipv6Addr {
    // --snip--
}

enum IpAddr {
    V4(Ipv4Addr),
    V6(Ipv6Addr),
}
```

```rust
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(i32, i32, i32),
}

struct QuitMessage; // unit struct
struct MoveMessage {
    x: i32,
    y: i32,
}
struct WriteMessage(String); // tuple struct
struct ChangeColorMessage(i32, i32, i32); // tuple struct

impl Message {
    fn call(&self) {
        // method body would be defined here
    }
}

fn main() {
    let m = Message::Write(String::from("hello"));
    m.call();
}
```

Option Enum:

```rust
enum Option<T> {
    None,
    Some(T),
}
```

```rust
let some_number = Some(5);
let some_char = Some('e');
let absent_number: Option<i32> = None;
let x: i8 = 5;
let y: Option<i8> = Some(5);
```
