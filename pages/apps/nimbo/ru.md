---
title: nimbo
order: 17
tagline: Маленький и быстрый UI-тулкит для десктопа на Rust, который всё рисует сам.
blurb: Рисует каждый виджет на CPU поверх тонкого нативного слоя для окна, ввода и текста и выглядит одинаково на macOS, Windows и Linux. Окно настроек, приложение в трее или HUD занимают несколько сотен строк.
language: Rust
tags: [libs]
repos:
  GitHub: https://github.com/vladkens/nimbo
links:
  crates.io: https://crates.io/crates/nimbo
  API docs: https://docs.rs/nimbo
  Релизы: https://github.com/vladkens/nimbo/releases/latest
posts:
  - wavo-agents
---

nimbo рисует каждый виджет сам, на CPU, поверх тонкого нативного слоя для окна, ввода и текста. Внешне он повторяет System Settings из macOS на всех трёх системах, в светлой и тёмной теме. Текст рисует сама система (CoreText, DirectWrite, FreeType с HarfBuzz), и работают экранные чтецы: VoiceOver на macOS, Narrator и NVDA на Windows.

Он сделан для небольших приложений: окно настроек, приложение в трее или HUD занимают несколько сотен строк и собираются с нуля примерно за 11 секунд. Для таких приложений в нём есть меню в трее, глобальные горячие клавиши и автозапуск, а для их тестов есть headless-обвязка, которая кликает и проверяет пиксели без окна. Он тянет 14 крейтов на macOS, 2 на Windows и ни одного на Linux, где GTK подгружается при запуске. Одно и то же окно со счётчиком занимает 18 МБ памяти на nimbo, 51 МБ на iced и 56 МБ на Tauri.

nimbo вырос из [Wavo](/apps/wavo/), приложения для диктовки, которому нужны были мало памяти и один процесс.

## Установка

Нужна macOS 11, Windows 10 или Linux с GTK 3.

```sh
cargo add nimbo
```

```rust
use nimbo::{App, AppInfo, Config, Font, Main, Style, TextStyle, Ui};

#[derive(Default)]
struct Counter {
  count: i64,
}

impl App for Counter {
  fn view(&mut self, ui: &mut Ui) {
    let t = ui.theme();
    ui.col(Style::new().grow().center().gap(16.0).bg(t.bg()), |ui| {
      ui.text(self.count, TextStyle::new(Font::ui(48.0), t.text()));
      if ui.button("Add one").clicked {
        self.count += 1;
      }
    });
  }
}

fn main() {
  nimbo::app(AppInfo::new("com.example.counter", "Counter"), |main| {
    let cfg = Config::new("Counter", 320.0, 240.0);
    main.open(&cfg, Counter::default()).on_close(Main::quit);
  });
}
```
