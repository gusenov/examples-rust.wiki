```
cargo --version

cargo new --help

cargo new hello_cargo
cargo new restaurant --lib

cargo new --vcs=git

cargo init

# add the trpl crate as a dependency
cargo add trpl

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

# we can specify which package in the workspace we want to run by using the -p argument and the package name
cargo run -p adder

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

# We can also run tests for one particular crate in a workspace from the top-level directory by using the -p flag and specifying the name of the crate we want to test:
cargo test -p add_one

# This command will inform Cargo of your API token and store it locally in ~/.cargo/credentials.toml.
cargo login

cargo publish

# Yanking a version prevents new projects from depending on that version while allowing all existing projects that depend on it to continue. 
# Essentially, a yank means that all projects with a Cargo.lock will not break, and any future Cargo.lock files generated will not use the yanked version.
cargo yank --vers 1.0.1
cargo yank --vers 1.0.1 --undo

# The cargo install command allows you to install and use binary crates locally.
# 
# Note that you can only install packages that have binary targets.
# A binary target is the runnable program that is created if the crate has a src/main.rs file or another file specified as a binary, as opposed to a library target that isn’t runnable on its own but is suitable for including within other programs.
#
# All binaries installed with cargo install are stored in the installation root’s bin folder. 
# If you installed Rust using rustup.rs and don’t have any custom configurations, this directory will be $HOME/.cargo/bin.
cargo install ripgrep

# Cargo is designed so that you can extend it with new subcommands without having to modify it. 
# If a binary in your $PATH is named cargo-something, you can run it as if it were a Cargo subcommand by running
cargo something
# Custom commands like this are also listed when you run 
cargo --list

# run Miri on a project
cargo +nightly miri run
cargo +nightly miri test

# To format any Cargo project, enter the following:
cargo fmt

# automatically fix compiler warnings that have a clear way to correct the problem that’s likely what you want.
# You can also use the cargo fix command to transition your code between different Rust editions.
cargo fix

# The Clippy tool is a collection of lints to analyze your code so that you can catch common mistakes and improve your Rust code.
cargo clippy
```

*Cargo.toml*

```toml
[package]
name = "guessing_game"
version = "0.1.0"
edition = "2024"
description = "A fun game where you guess what number the computer has chosen."
license = "MIT"

[profile.dev]
opt-level = 0

[profile.release]
opt-level = 3
```

For the `license` field, you need to give a *license identifier value*. 
The [Linux Foundation’s Software Package Data Exchange (SPDX)](https://spdx.org/licenses/) lists the identifiers you can use for this value.
If you want to use a license that doesn’t appear in the SPDX, you need to place the text of that license in a file, include the file in your project, and then use `license-file` to specify the name of that file instead of using the `license` key.
Many people in the Rust community license their projects in the same way as Rust by using a dual license of `MIT OR Apache-2.0`. 
This practice demonstrates that you can also specify multiple license identifiers separated by `OR` to have multiple licenses for your project.

Use the [Semantic Versioning rules](https://semver.org/) to decide what an appropriate next version number is, based on the kinds of changes you’ve made.

🔗

- [Hello, Cargo!](https://doc.rust-lang.org/stable/book/ch01-03-hello-cargo.html)
