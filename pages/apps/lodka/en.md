---
title: lodka
order: 12
tagline: Docker on an Apple silicon Mac, up in about a second from the terminal.
blurb: A free, open alternative to Docker Desktop, OrbStack and Colima. One Rust binary runs a small Linux VM for Docker, with fast shared folders and light when idle.
language: Rust
tags: [cli, macos]
repos:
  GitHub: https://github.com/vladkens/lodka
links:
  Releases: https://github.com/vladkens/lodka/releases/latest
---

lodka runs Docker on an Apple silicon Mac. Containers need Linux, so every Docker for Mac runs a small Linux VM, and lodka is a free, open one: it starts from the terminal in about a second, shares your folders fast and takes about 1% of one core and 0.5 GB of memory when idle.

Your home folder is in the VM at the same path, so `docker run -v "$PWD:/app"` just works, but `~/Library` and the dot folders in your home (`~/.ssh`, `~/.aws`) stay hidden from it. Containers' ports are on `localhost`, and x86-64 images run through the Mac's own Rosetta. It's one Rust binary with its own virtual machine monitor on Hypervisor.framework, without QEMU.

Docker Desktop and OrbStack are apps with a window that you pay for at work in a company, and Colima is free and open, on Lima's VMs. lodka is free and open as Colima is and as fast as OrbStack: `git status` in a shared folder runs 5× faster than in OrbStack. The benchmarks and how it works inside are in [the repo](https://github.com/vladkens/lodka).

## Install

It needs a Mac with Apple silicon on macOS 26 or later. `docker` here is the Docker CLI, if you have none yet:

```sh
brew install vladkens/tap/lodka docker
```

```sh
lodka start
docker run --rm -p 8080:80 nginx   # http://localhost:8080
lodka ssh                          # a root shell in the VM
lodka stop
```
