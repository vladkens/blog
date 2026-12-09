---
title: cargo-solo
order: 15
tagline: Кросс-компиляция Rust через clang, без Zig и Docker.
blurb: Подкоманда cargo, которая собирает проект на Rust вместе с зависимостями на C и C++ под Linux, Windows и macOS с любой из этих систем. Она скачивает только libc целевой платформы, несколько мегабайт на таргет.
language: Rust
tags: [cli]
repos:
  GitHub: https://github.com/vladkens/cargo-solo
links:
  crates.io: https://crates.io/crates/cargo-solo
  Релизы: https://github.com/vladkens/cargo-solo/releases/latest
---

`cargo solo build --target <target>` собирает проект на Rust под Linux (glibc и musl), Windows и macOS с любой из этих систем, вместе с зависимостями на C и C++ вроде `ring`, SQLite или крейтов, которые собираются через cmake. Для этого он запускает clang с libc целевой платформы, которую скачивает при первом использовании и кладёт в кэш. Это несколько мегабайт на таргет, закреплённых по SHA-256.

`rustup target add` даёт стандартную библиотеку Rust для другой ОС, но не даёт для неё компилятора C, линкера и libc, а в большинстве проектов внутри есть C. Поэтому для кросс-компиляции обычно берут Zig (cargo-zigbuild), Docker (cross) или отдельный CI-раннер под каждую ОС. clang, в отличие от gcc, собирает под все платформы из одной установки, так что cargo-solo добавляет к нему только libc. Бинарникам для Linux нужна glibc 2.28, поэтому они работают на Debian 10, RHEL 8 и новее.

cargo и rustc он не меняет, а только задаёт для cargo несколько переменных окружения, и твои `RUSTFLAGS` и `CFLAGS` работают так же, как без него.

## Установка

Нужны rustup и clang (для таргетов macOS версии 18 или новее).

```sh
cargo install --locked cargo-solo
cargo solo build --release --target x86_64-unknown-linux-gnu --target x86_64-pc-windows-gnu
```
