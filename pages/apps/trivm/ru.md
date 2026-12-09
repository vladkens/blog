---
title: trivm
order: 14
tagline: Виртуалки с macOS, Linux и Windows на одном маке, чтобы coding-агент тестировал десктопные приложения.
blurb: Запускает macOS, Linux и Windows 11 в виртуальных машинах на маке с Apple silicon, чтобы coding-агент из терминала ставил туда твоё приложение, нажимал кнопки по названию, печатал и делал скриншоты.
language: Rust
tags: [cli, macos, ai]
repos:
  GitHub: https://github.com/vladkens/trivm
links:
  Релизы: https://github.com/vladkens/trivm/releases/latest
---

trivm запускает macOS, Linux и Windows в виртуальных машинах на твоём маке, чтобы coding-агент тестировал десктопное приложение на всех трёх системах из терминала: ставил его, нажимал кнопки по названию, печатал текст и делал скриншоты. Каждая система берётся из официального образа производителя, закреплённого по SHA-256, и ставится без единого клика. Есть macOS 15, 26 и 27, Ubuntu, Debian и Fedora с разными рабочими столами и Windows 11.

Клики идут по названию элемента, а не по пикселям, на всех трёх системах, в том числе на Wayland. Ещё trivm без кликов выдаёт приложению разрешения macOS (Accessibility, Screen Recording), подаёт в микрофон гостевой системы аудиофайл для голосовых приложений и за секунду делает одноразовый клон, чтобы каждый тест начинался на чистой системе.

Lume и Tart тоже запускают виртуалки с macOS и Linux на Apple silicon (Lume для агентов, Tart для CI). trivm сделан для тестирования десктопных приложений, и Windows 11 в нём ставится рядом с macOS и Linux одной командой.

## Установка

Нужен мак с Apple silicon и macOS 27. Для гостевой Windows ещё нужен `brew install qemu swtpm wimlib`.

```sh
brew install vladkens/tap/trivm
```

```sh
trivm create macos-27                  # один раз скачивает 25 ГБ
trivm cp ./MyApp.dmg macos-27:/tmp/
trivm click macos-27 --name Settings
trivm shot macos-27 shot.png           # скриншот, чтобы агент на него посмотрел
```
