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

# Циклы

Цикл:

```rust
loop {
    // тело цикла
}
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

Передача по ссылке изменяемой переменной:

```rust
io::stdin().read_line(&mut guess).expect("Failed to read line");
```

# Диапазоны

Диапазон (включает в себя нижнюю и верхнюю границы):

```rust
let secret_number = rand::thread_rng().gen_range(1..=100);
```
