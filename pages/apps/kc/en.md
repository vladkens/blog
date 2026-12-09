---
title: kc
order: 13
tagline: API keys in the macOS Keychain instead of .env files.
blurb: Saves tokens and keys in the Mac's login Keychain, per project folder or for every folder, and runs commands with them as environment variables. No secret sits in a file or your shell history.
language: Rust
tags: [cli, macos, ai]
repos:
  GitHub: https://github.com/vladkens/kc
links:
  Releases: https://github.com/vladkens/kc/releases/latest
---

kc keeps API tokens and keys in your Mac's login Keychain instead of plain `.env` files and runs commands with them as environment variables. A key is saved for a project folder, where its subfolders and Git worktrees find it too, or globally for every folder. `.env` files keep `kc://` references instead of values, and `kc import` moves an existing file's values into the Keychain.

No secret sits in a file or your shell history. When a command prints a key to a pipe or a file rather than a terminal, it shows `<kc:NAME>` instead, so the key doesn't end up in logs or in a coding agent's chat.

The Keychain does the encryption, and kc has no crypto of its own. It can also ask for Touch ID before it reads a key, keeps a log of when and by which programs each key was read or changed (never its value), and moves keys to another Mac over ssh with `kc dump` and `kc load`.

## Install

It needs macOS.

```sh
brew install vladkens/tap/kc
```

```sh
kc set OPENAI_API_KEY    # asks for the value, saves it for this folder
kc run -- npm run dev    # this folder's keys in the environment
kc ls                    # the keys visible here
```
