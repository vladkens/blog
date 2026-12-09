---
title: cargo-solo
order: 15
tagline: Cross-compile Rust with clang, without Zig or Docker.
blurb: A cargo subcommand that builds a Rust project, C and C++ dependencies included, for Linux, Windows and macOS from any of them. It fetches only the target's libc, a few MB per target.
language: Rust
tags: [cli]
repos:
  GitHub: https://github.com/vladkens/cargo-solo
links:
  crates.io: https://crates.io/crates/cargo-solo
  Releases: https://github.com/vladkens/cargo-solo/releases/latest
---

`cargo solo build --target <target>` builds your Rust project for Linux (glibc and musl), Windows and macOS from any of them, with C and C++ dependencies such as `ring`, SQLite or crates built with cmake. It runs clang with the target's libc, which it fetches on first use and caches: a few MB per target, pinned by SHA-256.

`rustup target add` gives you Rust's std for another OS, but no C compiler, linker or libc for it, and most projects have C inside. So cross-compiling usually takes Zig (cargo-zigbuild), Docker (cross) or a CI runner per OS. clang, unlike gcc, compiles for every target from one install, so cargo-solo adds only the target's libc. Linux binaries need glibc 2.28, so they run on Debian 10, RHEL 8 and newer.

It doesn't change cargo or rustc: it only sets a few environment variables for cargo, and your `RUSTFLAGS` and `CFLAGS` work as they do without it.

## Install

It needs rustup and clang, 18 or newer for macOS targets.

```sh
cargo install --locked cargo-solo
cargo solo build --release --target x86_64-unknown-linux-gnu --target x86_64-pc-windows-gnu
```
