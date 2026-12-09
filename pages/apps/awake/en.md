---
title: Awake
order: 18
tagline: Keeps your Mac awake from the menu bar.
blurb: A menu bar app in Rust. Click the cup, pick how long, and the Mac stays awake through a build, a download or a long call. Scripts and agents keep it awake from the command line.
language: Rust
tags: [apps, cli, macos]
repos:
  GitHub: https://github.com/vladkens/awake
links:
  Releases: https://github.com/vladkens/awake/releases/latest
---

Click the cup in the menu bar, pick how long, and your Mac stays awake through a build, a download or a long call. Awake turns off when the time is up or, if you choose, when the screen locks or the battery runs low. Only the Mac stays awake, and the display still sleeps.

Scripts and agents keep the Mac awake from the command line with named holds: `awake -- make release` holds it while the command runs, and an agent's hold never ends what you turned on. The repo has hooks that keep the Mac awake while Claude Code works.

## Why

Awake does what [KeepingYouAwake](https://github.com/newmarcel/KeepingYouAwake) does, with what I missed in it. A click on KeepingYouAwake's icon toggles it, so a missed click turns it off, and a click on Awake's cup only opens the menu. It's in Rust, which I write every day, with no Swift or Xcode project, and its UI is drawn by [nimbo](/apps/nimbo/), which Awake helps test. With only its icon in the menu bar, it takes 13 MB of memory, as KeepingYouAwake does.

## Install

It needs macOS 13 or later, on Apple silicon or Intel.

```sh
brew install --cask vladkens/tap/awake
```

Or download the DMG from the [latest release](https://github.com/vladkens/awake/releases/latest), open it and drag Awake into Applications. It's signed and notarized by Apple and updates itself.

```sh
awake on 1h               # keep awake for an hour
awake -- make release     # keep awake while the command runs
awake status              # what keeps the Mac awake
```
