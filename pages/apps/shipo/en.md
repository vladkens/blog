---
title: shipo
order: 16
tagline: Releases and updates for Rust desktop apps, every installer from one machine.
blurb: The shipo command packs an app's binaries into a signed DMG, a Windows setup, an AppImage and a .deb on Linux, a Mac or Windows. The shipo crate inside the app updates it in place from a signed feed.
language: Rust
tags: [cli, libs]
repos:
  GitHub: https://github.com/vladkens/shipo
links:
  crates.io: https://crates.io/crates/shipo
  API docs: https://docs.rs/shipo
  Releases: https://github.com/vladkens/shipo/releases/latest
posts:
  - wavo-agents
---

shipo comes in two parts. The `shipo` command turns your app's built binaries into installers for macOS, Windows and Linux, plus a signed update feed. Any one machine packs every platform: shipo builds, signs and notarizes the DMG on Linux too, so a Mac is optional. The `shipo` crate runs inside the app, checks that feed, installs the update after the app quits and restarts it.

The feed is one signed text file, `update.txt`, that you host anywhere (a GitHub release, say), with no update server. Updates are signed with Ed25519, and the app holds a spare key to replace a leaked one. The updater itself is small: 1 dependency on Linux, 3 on Windows and 8 on macOS.

shipo was made to package [Wavo](/apps/wavo/) for three systems on one machine. At first it was meant to be part of [nimbo](/apps/nimbo/), but it's a separate program, so it got a crate of its own.

## Install

```sh
cargo install --locked shipo
```

```sh
shipo keygen update.key update-spare.key   # the feed's keys
shipo release dist                          # the installers of a dev build
shipo release dist --tag v1.2.0             # a release: signed, notarized, with update.txt
```
