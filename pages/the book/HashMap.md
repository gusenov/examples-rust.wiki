## Hash Map

### Create

Creating a new hash map and inserting some keys and values
```rust
use std::collections::HashMap;

let mut scores = HashMap::new();

scores.insert(String::from("Blue"), 10);
scores.insert(String::from("Yellow"), 50);
```

Showing that keys and values are owned by the hash map once they’re inserted
```rust
use std::collections::HashMap;

let field_name = String::from("Favorite color");
let field_value = String::from("Blue");

let mut map = HashMap::new();
map.insert(field_name, field_value);
// field_name and field_value are invalid at this point, try using them and
// see what compiler error you get!
```

Using the `entry` method to only insert if the key does not already have a value
```rust
scores.entry(String::from("Yellow")).or_insert(50);
scores.entry(String::from("Blue")).or_insert(50);
```

### Read

Accessing the score for the Blue team stored in the hash map
```rust
let team_name = String::from("Blue");
let score = scores.get(&team_name).copied().unwrap_or(0);
```

iterate over each key-value pair in a hash map
```rust
for (key, value) in &scores {
    println!("{key}: {value}");
}
```

### Update

Replacing a value stored with a particular key
```rust
scores.insert(String::from("Blue"), 10);
scores.insert(String::from("Blue"), 25);

println!("{scores:?}");
```

Counting occurrences of words using a hash map that stores words and counts
```rust
use std::collections::HashMap;

let text = "hello world wonderful world";

let mut map = HashMap::new();

for word in text.split_whitespace() {
    let count = map.entry(word).or_insert(0);
    *count += 1;
}

println!("{map:?}");
```
