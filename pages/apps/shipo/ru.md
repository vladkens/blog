---
title: shipo
order: 16
tagline: Релизы и обновления десктопных приложений на Rust, все установщики с одной машины.
blurb: Команда shipo собирает из бинарников приложения подписанный DMG, установщик для Windows, AppImage и .deb на Linux, маке или Windows. Крейт shipo внутри приложения обновляет его на месте по подписанному фиду.
language: Rust
tags: [cli, libs]
repos:
  GitHub: https://github.com/vladkens/shipo
links:
  crates.io: https://crates.io/crates/shipo
  API docs: https://docs.rs/shipo
  Релизы: https://github.com/vladkens/shipo/releases/latest
posts:
  - wavo-agents
---

shipo состоит из двух частей. Команда `shipo` превращает собранные бинарники приложения в установщики для macOS, Windows и Linux и в подписанный фид обновлений. Установщики для всех платформ собираются на одной любой машине, и даже DMG shipo собирает, подписывает и нотаризует на Linux, так что мак не обязателен. Крейт `shipo` работает внутри приложения: проверяет этот фид, ставит обновление после выхода из приложения и перезапускает его.

Фид — это один подписанный текстовый файл `update.txt`, который можно положить куда угодно (например, в релиз на GitHub), и сервер обновлений не нужен. Обновления подписаны Ed25519, а в приложении лежит запасной ключ на случай, если рабочий утечёт. Сам апдейтер маленький: одна зависимость на Linux, три на Windows и восемь на macOS.

shipo сделан, чтобы упаковывать [Wavo](/apps/wavo/) для трёх систем на одной машине. Сначала он задумывался частью [nimbo](/apps/nimbo/), но это отдельная программа, поэтому он вынесен в отдельный крейт.

## Установка

```sh
cargo install --locked shipo
```

```sh
shipo keygen update.key update-spare.key   # ключи фида
shipo release dist                          # установщики dev-сборки
shipo release dist --tag v1.2.0             # релиз: подписанный, нотаризованный, с update.txt
```
