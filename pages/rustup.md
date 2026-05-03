```
# By default, you’ll have stable Rust installed. To install nightly, for example:
rustup toolchain install nightly

# You can see all of the toolchains (releases of Rust and associated components) you have installed
rustup toolchain list

# every time you call rustc or cargo inside of ~/projects/needs-nightly, rustup will make sure that you are using nightly Rust, rather than your default of stable Rust. 
cd ~/projects/needs-nightly
rustup override set nightly

rustup update

rustup doc --book

rustup self uninstall

# install both a nightly version of Rust and the Miri tool
rustup +nightly component add miri
```

🔗

- [The Rust Programming Language](https://doc.rust-lang.org/stable/book/title-page.html)
- [Installation](https://doc.rust-lang.org/stable/book/ch01-01-installation.html)
- [Using Miri to Check Unsafe Code](https://doc.rust-lang.org/stable/book/ch20-01-unsafe-rust.html#using-miri-to-check-unsafe-code)
