# Installing rustup on Linux or macOS

We’ll download Rust through rustup, a command line tool for managing Rust versions and associated tools. 

`curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh`

You will also need a linker, which is a program that Rust uses to join its compiled outputs into one file. It is likely you already have one. If you get linker errors, you should install a C compiler, which will typically include a linker. A C compiler is also useful because some common Rust packages depend on C code and will need a C compiler.

On macOS, you can get a C compiler by running:

`$ xcode-select --install`

[🔗](https://doc.rust-lang.org/stable/book/ch01-01-installation.html#installing-rustup-on-linux-or-macos)

# Troubleshooting

To check whether you have Rust installed correctly, open a shell and enter this line:

`$ rustc --version`

If you see this information, you have installed Rust successfully! If you don’t see this information, check that Rust is in your %PATH% system variable as follows.
In Linux and macOS, use:

`$ echo $PATH`

[🔗](https://doc.rust-lang.org/stable/book/ch01-01-installation.html#troubleshooting)

# Updating

`$ rustup update`

[🔗](https://doc.rust-lang.org/stable/book/ch01-01-installation.html#updating-and-uninstalling)

# Uninstalling

`$ rustup self uninstall`

[🔗](https://doc.rust-lang.org/stable/book/ch01-01-installation.html#updating-and-uninstalling)
