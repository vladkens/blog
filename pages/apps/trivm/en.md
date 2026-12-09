---
title: trivm
order: 14
tagline: macOS, Linux and Windows VMs on one Mac, for coding agents that test desktop apps.
blurb: Runs macOS, Linux and Windows 11 in VMs on an Apple silicon Mac, so a coding agent can install your app, click its buttons by name, type and take screenshots from the terminal.
language: Rust
tags: [cli, macos, ai]
repos:
  GitHub: https://github.com/vladkens/trivm
links:
  Releases: https://github.com/vladkens/trivm/releases/latest
---

trivm runs macOS, Linux and Windows in VMs on your Mac, so a coding agent can test your desktop app on all three from the terminal: install it, click its buttons by name, type and take screenshots. Each system comes from its vendor's own image, pinned by SHA-256, and is set up with no clicks: macOS 15, 26 and 27, Ubuntu, Debian and Fedora with different desktops, and Windows 11.

Clicks go by an element's name, not by pixels, on all three systems and on Wayland too. trivm also grants your app the macOS permissions (Accessibility, Screen Recording) with no clicks, feeds the guest's microphone from an audio file for voice apps, and makes a throwaway clone in a second, so every test starts on a clean system.

Lume and Tart run macOS and Linux VMs on Apple silicon too (Lume for agents, Tart for CI). trivm is made for testing desktop apps, and it runs Windows 11 beside macOS and Linux, each with one command.

## Install

It needs a Mac with Apple silicon on macOS 27. Windows guests also need `brew install qemu swtpm wimlib`.

```sh
brew install vladkens/tap/trivm
```

```sh
trivm create macos-27                  # downloads 25 GB once
trivm cp ./MyApp.dmg macos-27:/tmp/
trivm click macos-27 --name Settings
trivm shot macos-27 shot.png           # a screenshot, for the agent to look at
```
