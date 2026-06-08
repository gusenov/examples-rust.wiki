# About Rust

Rust is a systems programming language that 

- runs blazingly fast, 
- prevents segfaults, 
- and guarantees thread safety. 

It aims to bring 

- modern language design 
- and an advanced type system 

to systems programming. 

Rust does not use a garbage collector, using advanced static analysis to provide deterministic drops instead. 
It accomplishes this via the concept of [ownership](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html).

Rust's core and the standard library are intentionally minimal; batteries are not included. 
Rustaceans are instead encouraged to add libraries, called *crates*, to the language by sharing them on [crates.io](https://crates.io/).

Rust is most frequently used for applications where 

- speed, 
- performance 
- and stability 

are essential. 
Regardless of what you build in Rust, it will be fast and memory safe!




# Key Features of Rust

- **Performance** Rust is blazingly fast and memory-efficient; it has no runtime or garbage collector.
- **Reliability** Rust’s rich type system and ownership model guarantee memory-safety and thread-safety.
- **Productivity** Rust has great documentation, a friendly compiler with useful error messages, and top-notch tooling.
- **Cargo** Rust's package manager and build tool is best-in-class.
- **Write Once, Run Anywhere** Rust compiles by default to a single static executable, and cross-compilation is easy.
- **❤︎** Stack Overflow's most-loved language every year since 2016.




# How to debug

You can write to standard out using `println!`:

```rust
println!("Debug message");
```

Use braces `{}` to print the value of a variable or expression:

```rust
let secret_number = 4321;
println!("My banking password is {}, which is better than {}.", secret_number, 1200 + 34);
```

Note that not all types can be printed this way, only the ones that can be presented to users unambiguously. 
For example, vectors (lists) cannot be printed like this, because it's not clear how a vector should be displayed to users! 
For these other types, you can tell the `println!` macro to use *debug-formatting* with: `{:?}`. 

```rust
let words = vec!["hello", "world"];
println!("words that are often combined: {:?}", words);
```

`dbg!` macro, which can be used to debug large expressions inline, without having to pick it apart into separate variable declarations.

```rust
// Assume we have the following expression:
"hello world".split(' ').collect::<Vec<_>>().join("-")

// Now we would like to see what the call to collect returns. 
// We could do the following:
let my_temporary_debug_variable = "hello world".split(' ').collect::<Vec<_>>();
println!("{:?}", my_temporary_debug_variable);
my_temporary_debug_variable.join("-")

// You can wrap any expression in dbg!(), which will print that value (with debug-formatting). 
// Afterwards you can keep using the value in a larger expression, as if the dbg! wasn't even there.
dbg!(
    "hello world".split(' ').collect::<Vec<_>>()
).join("-")
```




# XP

- Исследовать какие есть конструкторы/фабричные методы, функции, операторы у используемых типов.
- Учитывать возможные ошибки при вызове любой функции, например overflow.
- Можно ли решить задачу отсортировав данные?

Темы:

- Строки: Unicode, reverse, anagram
- Время: модульная (часовая) арифметика
