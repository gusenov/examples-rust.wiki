# [Packages, Crates, and Modules](https://doc.rust-lang.org/stable/book/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html)

As you write large programs, organizing your code will become increasingly important. 
By grouping related functionality and separating code with distinct features, you’ll clarify 

- where to find code that implements a particular feature 
- and where to go to change how a feature works.

…

As a project grows, you should organize code by splitting it into 

- multiple modules 
- and then multiple files. 

**A package can contain multiple binary crates and optionally one library crate.**
As a package grows, you can extract parts into separate crates that become external dependencies.

…

encapsulating implementation details, which lets you reuse code at a higher level: Once you’ve implemented an operation, other code can call your code via its public interface without having to know how the implementation works. The way you write code defines which parts are public for other code to use and which parts are private implementation details that you reserve the right to change. This is another way to limit the amount of detail you have to keep in your head.

A related concept is scope: The nested context in which code is written has a set of names that are defined as “in scope.” When reading, writing, and compiling code, programmers and compilers need to know whether a particular name at a particular spot refers to a variable, function, struct, enum, module, constant, or other item and what that item means. You can create scopes and change which names are in or out of scope. You can’t have two items with the same name in the same scope; tools are available to resolve name conflicts.

Rust has a number of features that allow you to manage your code’s organization, including which details are exposed, which details are private, and what names are in each scope in your programs. These features, sometimes collectively referred to as the *module system*, include:

- Packages: A Cargo feature that lets you build, test, and share crates
- Crates: A tree of modules that produces a library or executable
- Modules and use: Let you control the organization, scope, and privacy of paths
- Paths: A way of naming an item, such as a struct, function, or module

# [Packages and Crates](https://doc.rust-lang.org/stable/book/ch07-01-packages-and-crates.html)

A *crate* is the smallest amount of code that the Rust compiler considers at a time. 
Even if you run `rustc` rather than `cargo` and pass a single source code file, the compiler considers that file to be a crate. 
**Crates can contain modules, and the modules may be defined in other files that get compiled with the crate.**

A crate can come in one of two forms: a binary crate or a library crate. 

- *Binary crates* are programs you can compile to an executable that you can run, such as a command line program or a server. Each must have a function called `main` that defines what happens when the executable runs.
- *Library crates* don’t have a `main` function, and they don’t compile to an executable. Instead, they define functionality intended to be shared with multiple projects. Most of the time when Rustaceans say “crate,” they mean library crate, and they use “crate” interchangeably with the general programming concept of a “library.”

The *crate root* is a source file that the Rust compiler starts from and makes up the root module of your crate.

A *package* is a bundle of one or more crates that provides a set of functionality. 
A package contains a *Cargo.toml* file that describes how to build those crates. 

Cargo is actually a package that contains the binary crate for the command line tool you’ve been using to build your code. 
The Cargo package also contains a library crate that the binary crate depends on. 
Other projects can depend on the Cargo library crate to use the same logic the Cargo command line tool uses.

**A package can contain as many binary crates as you like, but at most only one library crate.**
**A package must contain at least one crate, whether that’s a library or binary crate.**

- *Cargo.toml* file, giving us a package. 
- There’s also a *src* directory that contains *main.rs*. Cargo follows a convention that *src/main.rs* is the crate root of a binary crate with the same name as the package. 
- Likewise, Cargo knows that if the package directory contains *src/lib.rs*, the package contains a library crate with the same name as the package, and *src/lib.rs* is its crate root. 

Cargo passes the crate root files to `rustc` to build the library or binary.

If a package contains *src/main.rs* and *src/lib.rs*, it has two crates: a binary and a library, both with the same name as the package. 
A package can have multiple binary crates by placing files in the *src/bin* directory: Each file will be a separate binary crate.

# [Control Scope and Privacy with Modules](https://doc.rust-lang.org/stable/book/ch07-02-defining-modules-to-control-scope-and-privacy.html)

- *paths*, which allow you to name items; 
- the `use` keyword that brings a path into scope; 
- and the `pub` keyword to make items public. 
- `as` keyword, 
- external packages, 
- and the glob operator.

[Modules Cheat Sheet](https://doc.rust-lang.org/stable/book/ch07-02-defining-modules-to-control-scope-and-privacy.html#modules-cheat-sheet)

## [Grouping Related Code in Modules](https://doc.rust-lang.org/stable/book/ch07-02-defining-modules-to-control-scope-and-privacy.html#grouping-related-code-in-modules)

*Modules* let us organize code within a crate for readability and easy reuse. 

Modules also allow us to control the *privacy* of items because code within a module is private by default. 
Private items are internal implementation details not available for outside use. 
We can choose to make modules and the items within them public, which exposes them to allow external code to use and depend on them.

…

By using modules, we can group related definitions together and name why they’re related. Programmers using this code can navigate the code based on the groups rather than having to read through all the definitions, making it easier to find the definitions relevant to them. Programmers adding new functionality to this code would know where to place the code to keep the program organized.

*src/main.rs* and *src/lib.rs* are called *crate roots*. 
The reason for their name is that the contents of either of these two files form a module named `crate` at the root of the crate’s module structure, known as the *module tree*.

```rust
mod front_of_house {
    mod hosting {
        fn add_to_waitlist() {}

        fn seat_at_table() {}
    }

    mod serving {
        fn take_order() {}

        fn serve_order() {}

        fn take_payment() {}
    }
}
```

```
crate
 └── front_of_house
     ├── hosting
     │   ├── add_to_waitlist
     │   └── seat_at_table
     └── serving
         ├── take_order
         ├── serve_order
         └── take_payment
```

- This tree shows how some of the modules nest inside other modules; for example, `hosting` nests inside `front_of_house`. 
- The tree also shows that some modules are *siblings*, meaning they’re defined in the same module; `hosting` and `serving` are siblings defined within `front_of_house`. 
- If module A is contained inside module B, we say that module A is the *child* of module B and that module B is the *parent* of module A. 
- Notice that the entire module tree is rooted under the implicit module named `crate`.

# [Paths for Referring to an Item in the Module Tree](https://doc.rust-lang.org/stable/book/ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html)

To show Rust where to find an item in a module tree, we use a path in the same way we use a path when navigating a filesystem. To call a function, we need to know its path.

A path can take two forms:

- An *absolute path* is the full path starting from a crate root; for code from an external crate, the absolute path begins with the crate name, and for code from the current crate, it starts with the literal crate.
- A *relative path* starts from the current module and uses `self`, `super`, or an identifier in the current module.

Both absolute and relative paths are followed by one or more identifiers separated by double colons (`::`).

…

In Rust, all items (functions, methods, structs, enums, modules, and constants) are private to parent modules by default. If you want to make an item like a function or struct private, you put it in a module.

Items in a parent module can’t use the private items inside child modules, but items in child modules can use the items in their ancestor modules. This is because child modules wrap and hide their implementation details, but the child modules can see the context in which they’re defined. To continue with our metaphor, think of the privacy rules as being like the back office of a restaurant: What goes on in there is private to restaurant customers, but office managers can see and do everything in the restaurant they operate.

Rust chose to have the module system function this way so that hiding inner implementation details is the default. That way, you know which parts of the inner code you can change without breaking the outer code. However, Rust does give you the option to expose inner parts of child modules’ code to outer ancestor modules by using the `pub` keyword to make an item public.

## [Exposing Paths with the pub Keyword](https://doc.rust-lang.org/stable/book/ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html#exposing-paths-with-the-pub-keyword)

If you plan to share your library crate so that other projects can use your code, your public API is your contract with users of your crate that determines how they can interact with your code. There are many considerations around managing changes to your public API to make it easier for people to depend on your crate. These considerations are beyond the scope of this book; if you’re interested in this topic, see [the Rust API Guidelines](https://rust-lang.github.io/api-guidelines/).

## Best Practices for Packages with a Binary and a Library

We mentioned that a package can contain both a *src/main.rs* binary crate root as well as a *src/lib.rs* library crate root, and both crates will have the package name by default. Typically, packages with this pattern of containing both a library and a binary crate will have just enough code in the binary crate to start an executable that calls code defined in the library crate. This lets other projects benefit from the most functionality that the package provides because the library crate’s code can be shared.

The module tree should be defined in *src/lib.rs*. Then, any public items can be used in the binary crate by starting paths with the name of the package. The binary crate becomes a user of the library crate just like a completely external crate would use the library crate: It can only use the public API. This helps you design a good API; not only are you the author, but you’re also a client!

🔗
