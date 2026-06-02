# Building the `rat` Binary from Source

> Prebuilt `rat` binaries are not distributed (aws-samples policy). Build the
> CLI from source by following the steps below.

## Prerequisites

Install the Rust toolchain via [rustup](https://rustup.rs/). It manages
`rustc`, `cargo`, and toolchain versions.

**macOS / Linux**

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Follow the prompts (the default installation is fine), then reload your shell or
run:

```sh
source "$HOME/.cargo/env"
```

**Windows**

Download and run [`rustup-init.exe`](https://rustup.rs/), or build inside Docker
(see [Build with Docker (Windows)](#build-with-docker-windows)).

Verify the installation:

```sh
rustc --version
cargo --version
```

## Build

All commands run from the `packages/rat` workspace root. The CLI lives in the
`rat-cli` package and produces a binary named `rat`.

```sh
cd packages/rat

# Run directly without installing (handy during development)
cargo run -p rat-cli -- --help

# Build a release binary
cargo build --release -p rat-cli
# binary: target/release/rat
```

## Install

Install the `rat` binary into Cargo's bin directory (`~/.cargo/bin`, already on
your `PATH` after rustup) so you can run `rat` from anywhere.

```sh
cd packages/rat
cargo install --path crates/rat-cli
```

Verify:

```sh
rat --help
```

To update after pulling new changes, rerun the same command (add `--force` to
overwrite an existing install).

## Build with Docker (Windows)

Windows users can build a native `rat.exe` inside a Docker container without
installing Rust on the host — only Docker Desktop is required. The build
cross-compiles to the `x86_64-pc-windows-gnu` target using `mingw-w64`.

Run the following from the `packages/rat` directory (PowerShell):

```powershell
docker run --rm -v ${PWD}:/app -w /app rust:latest bash -c "`
  rustup target add x86_64-pc-windows-gnu && `
  apt-get update && apt-get install -y mingw-w64 && `
  cargo build --release -p rat-cli --target x86_64-pc-windows-gnu"
```

The binary is written back to the host at:

```
target/x86_64-pc-windows-gnu/release/rat.exe
```

Move `rat.exe` to a directory on your `PATH` to run it from anywhere.