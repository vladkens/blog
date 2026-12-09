---
title: nimbo
order: 17
tagline: A small, fast desktop UI toolkit for Rust that draws everything itself.
blurb: Draws every widget on the CPU over a thin native layer for the window, input and text, with one look on macOS, Windows and Linux. A settings window, a tray app or a HUD takes a few hundred lines.
language: Rust
tags: [libs]
repos:
  GitHub: https://github.com/vladkens/nimbo
links:
  crates.io: https://crates.io/crates/nimbo
  API docs: https://docs.rs/nimbo
  Releases: https://github.com/vladkens/nimbo/releases/latest
posts:
  - wavo-agents
---

nimbo draws every widget itself, on the CPU, over a thin native layer for the window, the input and the text. The look follows macOS System Settings on all three systems, in light and dark. The text is the system's own (CoreText, DirectWrite, FreeType with HarfBuzz), and screen readers work: VoiceOver on macOS, Narrator and NVDA on Windows.

It's made for small apps: a settings window, a tray app or a HUD takes a few hundred lines and builds from scratch in about 11 seconds. For such apps it has a tray menu, global hotkeys and launch at login, and for their tests a headless harness that clicks and checks pixels without a window. It pulls in 14 crates on macOS, 2 on Windows and none on Linux, where GTK is loaded at run time. The same counter window takes 18 MB of memory on nimbo, 51 MB on iced and 56 MB on Tauri.

nimbo grew out of [Wavo](/apps/wavo/), a dictation app that wanted little memory and one process.

## Install

It needs macOS 11, Windows 10 or Linux with GTK 3.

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
