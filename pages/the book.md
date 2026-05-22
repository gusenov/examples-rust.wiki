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




# Константы

```rust
const THREE_HOURS_IN_SECONDS: u32 = 60 * 60 * 3;
```




# Переменные

Неизменяемая (immutable) переменная:

```rust
let apples = 5;
```

Изменяемые (mutable) переменные:

```rust
let mut bananas = 5;
let mut guess = String::new();
```

Затенение (shadowing) переменных:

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

Неиспользуемая (unused) переменная:

```rust
fn main() {
    // Starting a variable name with an underscore to avoid getting unused variable warnings
    let _x = 5;

    let y = 10;
}
```




# Ссылки

Using the dereference operator to follow a reference to an `i32` value

```rust
fn main() {
    let x = 5;
    let y = &x;

    assert_eq!(5, x);
    assert_eq!(5, *y);
}
```

Ссылка допускающая изменение (`mut`) данных:

```rust
fn main() {
    let mut s = String::from("hello");
    change(&mut s);
}

fn change(some_string: &mut String) {
    some_string.push_str(", world");
}
```


At any given time, you can have 

- either one mutable reference 
- or any number of immutable references. 

[🔗](https://doc.rust-lang.org/stable/book/ch04-02-references-and-borrowing.html#the-rules-of-references)

```rust
let mut s = String::from("hello");

{
    let r1 = &mut s;
} // r1 goes out of scope here, so we can make a new reference with no problems.

let r2 = &mut s;
```


Whew! We also CANNOT have a mutable reference while we have an immutable one to the same value.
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

### `bool` (1 байт)

```rust
let t = true;
let f: bool = false;  // with explicit type annotation
```

### Целые числа

Целочисленные типы:

| Length	             | Signed  | Unsigned |
| ---------------------- | ------- | -------- |
| 8-bit                  | `i8`	   | `u8`     |
| 16-bit	             | `i16`   | `u16`    |
| 32-bit	             | `i32`   | `u32`    |
| 64-bit	             | `i64`   | `u64`    |
| 128-bit	             | `i128`  | `u128`   |
| Architecture-dependent | `isize` | `usize`  |

По умолчанию `i32`.

Целочисленные литералы:

| Number literals | Example            |
| --------------- | ------------------ |
| Decimal         | `98_222`           |
| Hex	          | `0xff`             |
| Octal	          | `0o77`             |
| Binary          | `0b1111_0000`      |
| Byte (u8 only)  | `b'A'`             |

### Числа с плавающей точкой

Типы с плавающей точкой:

| Length | Signed |
| ------ | ------ |
| 32-bit | `f32`  |
| 64-bit | `f64`  |

По умолчанию `f64`.

### `char` - represents a Unicode scalar value (4 байта)

```rust
let c = 'z';
let z: char = 'ℤ';  // with explicit type annotation
let heart_eyed_cat = '😻';
```

can represent:

- ASCII
- Accented letters
- Chinese, Japanese, and Korean characters
- emojis
- zero-width spaces

Unicode scalar values range from `U+0000` to `U+D7FF` and `U+E000` to `U+10FFFF` inclusive.


## Составные (compound) типы

### Кортеж (tuple)

```rust
let tup: (i32, f64, u8) = (500, 6.4, 1);
```

Доступ к элементам кортежа:

```rust
let x: (i32, f64, u8) = (500, 6.4, 1);
let five_hundred = x.0;
let six_point_four = x.1;
let one = x.2;
```

#### *unit*

The tuple without any values has a special name, *unit*. 
This value and its corresponding type are both written `()` and represent an empty value or an empty return type. 
Expressions implicitly return the unit value if they don’t return any other value.

#### Распаковка кортежа

```rust
let tup = (500, 6.4, 1);
let (x, y, z) = tup;  // destructuring
```

Using a pattern to destructure a tuple and create three variables at once

```rust
let (x, y, z) = (1, 2, 3);
```

The following example shows a complicated destructure where we nest structs and tuples inside a tuple and destructure all the primitive values out:

```rust
    let ((feet, inches), Point { x, y }) = ((3, 10), Point { x: 3, y: -10 });
```

#### Tuple как параметр функции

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

A function with parameters that destructure a tuple

```rust
fn print_coordinates(&(x, y): &(i32, i32)) {
    println!("Current location: ({x}, {y})");
}

fn main() {
    let point = (3, 5);
    print_coordinates(&point);
}
```

#### `match` кортежа

Ignoring multiple parts of a tuple

```rust
    let numbers = (2, 4, 8, 16, 32);

    match numbers {
        (first, _, third, _, fifth) => {
            println!("Some numbers: {first}, {third}, {fifth}");
        }
    }
```

Matching only the first and last values in a tuple and ignoring all other values

```rust
fn main() {
    let numbers = (2, 4, 8, 16, 32);

    match numbers {
        (first, .., last) => {
            println!("Some numbers: {first}, {last}");
        }
    }
}
```

### Массив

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




# Error Handling

## `eprintln!`

[Redirecting Errors to Standard Error](https://doc.rust-lang.org/stable/book/ch12-06-writing-to-stderr-instead-of-stdout.html#redirecting-errors-to-standard-error)

```rust
fn main() {
    let args: Vec<String> = env::args().collect();

    let config = Config::build(&args).unwrap_or_else(|err| {
        eprintln!("Problem parsing arguments: {err}");
        process::exit(1);
    });

    if let Err(e) = run(config) {
        eprintln!("Application error: {e}");
        process::exit(1);
    }
}
```

## `panic!`

`panic!` macro that stops execution when the program encounters an unrecoverable error

```rust
fn main() {
    panic!("crash and burn");
}
```

Custom Types for Validation

```rust
pub struct Guess {
    value: i32,
}

impl Guess {
    pub fn new(value: i32) -> Guess {
        if value < 1 || value > 100 {
            panic!("Guess value must be between 1 and 100, got {value}.");
        }

        Guess { value }
    }

    pub fn value(&self) -> i32 {
        self.value
    }
}
```

## `Result<T, E>`

`Result` enum is defined as having two variants, `Ok` and `Err`, as follows:

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

### `match` результата

Using a `match` expression to handle the `Result` variants that might be returned

```rust
use std::fs::File;

fn main() {
    let greeting_file_result = File::open("hello.txt");

    let greeting_file = match greeting_file_result {
        Ok(file) => file,
        Err(error) => panic!("Problem opening the file: {error:?}"),
    };
}
```

Handling different kinds of errors in different ways

```rust
use std::fs::File;
use std::io::ErrorKind;

fn main() {
    let greeting_file_result = File::open("hello.txt");

    let greeting_file = match greeting_file_result {
        Ok(file) => file,
        Err(error) => match error.kind() {
            ErrorKind::NotFound => match File::create("hello.txt") {
                Ok(fc) => fc,
                Err(e) => panic!("Problem creating the file: {e:?}"),
            },
            _ => {
                panic!("Problem opening the file: {error:?}");
            }
        },
    };
}
```

Alternatives to Using `match` with `Result<T, E>`

using closures and the `unwrap_or_else` method:

```rust
use std::fs::File;
use std::io::ErrorKind;

fn main() {
    let greeting_file = File::open("hello.txt").unwrap_or_else(|error| {
        if error.kind() == ErrorKind::NotFound {
            File::create("hello.txt").unwrap_or_else(|error| {
                panic!("Problem creating the file: {error:?}");
            })
        } else {
            panic!("Problem opening the file: {error:?}");
        }
    });
}
```

### Shortcuts for Panic on Error

```rust
use std::fs::File;

fn main() {
    let greeting_file = File::open("hello.txt").unwrap();
}
```

```rust
use std::fs::File;

fn main() {
    let greeting_file = File::open("hello.txt")
        .expect("hello.txt should be included in this project");
}
```

### Propagating Errors

A function that returns errors to the calling code using `match`

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_from_file() -> Result<String, io::Error> {
    let username_file_result = File::open("hello.txt");

    let mut username_file = match username_file_result {
        Ok(file) => file,
        Err(e) => return Err(e),
    };

    let mut username = String::new();

    match username_file.read_to_string(&mut username) {
        Ok(_) => Ok(username),
        Err(e) => Err(e),
    }
}
```

#### `?` operator

A function that returns errors to the calling code using the `?` operator

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_from_file() -> Result<String, io::Error> {
    let mut username_file = File::open("hello.txt")?;
    let mut username = String::new();
    username_file.read_to_string(&mut username)?;
    Ok(username)
}
```

Chaining method calls after the `?` operator

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_from_file() -> Result<String, io::Error> {
    let mut username = String::new();

    File::open("hello.txt")?.read_to_string(&mut username)?;

    Ok(username)
}
```

Using `fs::read_to_string` instead of opening and then reading the file

```rust
use std::fs;
use std::io;

fn read_username_from_file() -> Result<String, io::Error> {
    fs::read_to_string("hello.txt")
}
```

Changing main to return `Result<(), E>` allows the use of the `?` operator on `Result` values.

```rust
use std::error::Error;
use std::fs::File;

fn main() -> Result<(), Box<dyn Error>> {
    let greeting_file = File::open("hello.txt")?;

    Ok(())
}
```

## `Option<T>`

Using the `?` operator on an `Option<T>` value

```rust
fn last_char_of_first_line(text: &str) -> Option<char> {
    text.lines().next()?.chars().last()
}
```