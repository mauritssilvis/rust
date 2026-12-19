# 1. Getting started

## Introduction

In this file, I'm keeping notes on [Chapter 1](https://rust-book.cs.brown.edu/ch01-00-getting-started.html) of the [Cognitive Engineering Lab fork](https://rust-book.cs.brown.edu/) of [The Rust Programming Language (TRPL) book](https://doc.rust-lang.org/book/).

Refer to the [parent folder](..) for an overview of all the chapters I've processed.

## 1.1 Installation

### Rust

The Rust Programming Language book recommends installing Rust using `rustup`.

On macOS, the following command will do so:

```shell
curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
```

On Windows, you can, for example, install `rustup` using [Scoop](https://scoop.sh/):

```shell
scoop bucket add main
scoop install main/rustup
```

### Toolchain

To make use of C libraries, or create executable binaries or dynamic libraries, Rust needs an operating-system-specific toolchain.

On macOS, the required components can be installed using:

```shell
xcode-select --install
```

On Windows, execute the following steps after installing `rustup` using Scoop:

- Download and start the installation of [Visual Studio Community](https://visualstudio.microsoft.com/downloads/).
- During the installation, select the package “Desktop development with C++.”

### Troubleshooting

Invoke the Rust compiler to check the Rust installation:

```shell
rustc --version
```

If you're experiencing issues, refer to the [Troubleshooting](https://rust-book.cs.brown.edu/ch01-01-installation.html#troubleshooting) section of the Rust book.

## License

Copyright © 2026 Maurits Silvis

This source code package is subject to the terms and conditions defined in the [GNU General Public License v3.0](../../LICENSE.md) or later.