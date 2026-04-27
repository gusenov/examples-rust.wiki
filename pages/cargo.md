```
cargo --version

cargo new --help

cargo new hello_cargo
cargo new restaurant --lib

cargo new --vcs=git

cargo init

cargo update

# build documentation provided by all your dependencies locally and open it in your browser
cargo doc --open

cargo check

cargo build
cargo build --release

cargo run
RUST_BACKTRACE=1 cargo run
cargo run --release

# two hyphens to indicate the following arguments are for our program rather than for cargo
cargo run -- searchstring example-filename.txt

cargo test

# displays the options you can use with cargo test
cargo test --help

# displays the options you can use after the separator
cargo test -- --help

cargo test -- --test-threads=1
cargo test -- --show-output

# Only the test with the name one_hundred ran
cargo test one_hundred

# This command ran all tests with add in the name
cargo test add

# Also note that the module in which a test appears becomes part of the test’s name, so we can run all the tests in a module by filtering on the module’s name.

# run only the ignored tests
cargo test -- --ignored

# run all tests whether they’re ignored or not
cargo test -- --include-ignored

# run all the tests in a particular integration test file
cargo test --test integration_test
```

🔗

- [Hello, Cargo!](https://doc.rust-lang.org/stable/book/ch01-03-hello-cargo.html)
