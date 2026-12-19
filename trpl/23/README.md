# 23. Appendix

## Introduction

In this file, I'm keeping notes on the [Appendix](https://rust-book.cs.brown.edu/appendix-00.html) of the [Cognitive Engineering Lab fork](https://rust-book.cs.brown.edu/) of [The Rust Programming Language (TRPL) book](https://doc.rust-lang.org/book/).

Refer to the [parent folder](..) for an overview of all the chapters I've processed.

## 23.4 Useful development tools

### Code formatting

Do you remember the tabs vs. spaces war?
Or the endless debates about the number of spaces used for indenting code?
Perhaps you had a computer science teacher who insisted on putting curly braces on new lines or avoiding them altogether for single-line scopes? 

By now, it seems most programming communities have become fed up with arguing about code formatting and style.
Among other tools, Python programmers use [Black](https://pypi.org/project/black/), which automatically applies [PEP 8](https://peps.python.org/pep-0008/), a Python enhancement proposal fixing code conventions.
[Prettier](https://prettier.io/) is a code formatter commonly used for JavaScript code.
Still, these are tools you have to look for and install yourself.

Rust comes with `rustfmt`, a command-line tool for formatting Rust code.
On its own, this tool can be applied to single Rust files:

```shell
rustfmt file.rs
```
To invoke it for a Cargo project, use Cargo's subcommand `fmt`:

```shell
cargo fmt
```

## License

Copyright © 2026 Maurits Silvis

This source code package is subject to the terms and conditions defined in the [GNU General Public License v3.0](../../LICENSE.md) or later.