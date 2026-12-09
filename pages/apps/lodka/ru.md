---
title: lodka
order: 12
tagline: Docker на маке с Apple silicon, запускается из терминала примерно за секунду.
blurb: Свободная замена Docker Desktop, OrbStack и Colima. Один бинарник на Rust запускает маленькую Linux-VM для Docker, с быстрыми общими папками и лёгкую в простое.
language: Rust
tags: [cli, macos]
repos:
  GitHub: https://github.com/vladkens/lodka
links:
  Релизы: https://github.com/vladkens/lodka/releases/latest
---

lodka запускает Docker на маке с Apple silicon. Контейнерам нужен Linux, поэтому любой Docker для мака запускает маленькую Linux-VM, и lodka — свободная и открытая такая VM. Она стартует из терминала примерно за секунду, быстро отдаёт твои папки контейнерам и в простое занимает около 1% одного ядра и 0,5 ГБ памяти.

Домашняя папка видна в VM по тому же пути, так что `docker run -v "$PWD:/app"` просто работает, но `~/Library` и скрытые папки в домашней (`~/.ssh`, `~/.aws`) от неё спрятаны. Порты контейнеров открываются на `localhost`, а образы x86-64 работают через Rosetta самого мака. Это один бинарник на Rust со своим монитором виртуальных машин на Hypervisor.framework, без QEMU.

Docker Desktop и OrbStack — приложения с окном, за которые платят при работе в компании, а Colima бесплатная, открытая и работает на виртуалках Lima. lodka открытая, как Colima, и быстрая, как OrbStack: `git status` в общей папке в ней в 5 раз быстрее, чем в OrbStack. Замеры и то, как она устроена внутри, описаны в [репозитории](https://github.com/vladkens/lodka).

## Установка

Нужен мак с Apple silicon и macOS 26 или новее. `docker` здесь — это Docker CLI, если его ещё нет:

```sh
brew install vladkens/tap/lodka docker
```

```sh
lodka start
docker run --rm -p 8080:80 nginx   # http://localhost:8080
lodka ssh                          # root-шелл в VM
lodka stop
```
