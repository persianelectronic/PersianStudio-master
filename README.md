# PersianStudio

**A free, open-source LVGL GUI designer for monochrome displays** — SSD1306, SH1106, Nokia 5110, ST7565/ST7567 and custom panels.

[![Build](https://github.com/persianelectronic/PersianStudio/actions/workflows/build.yml/badge.svg)](https://github.com/persianelectronic/PersianStudio/actions/workflows/build.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Flutter](https://img.shields.io/badge/Flutter-3.27-blue.svg)](https://flutter.dev)
[![LVGL](https://img.shields.io/badge/LVGL-8.x%20%7C%209.x-green.svg)](https://lvgl.io)

[English](#english) · [فارسی](#فارسی)

The dark studio below is the visual basis for the app. A light theme is available from View, with the same layout.

![Persian Studio dark studio](docs/mockups/studio-dark.png)

---

## English

Persian Studio is a Windows desktop application (also builds for Linux and macOS) that lets you lay out an LVGL user interface for small 1-bit OLED/LCD panels and export ready-to-compile C code, in the same `ui.h` / `ui.c` / `ui_<Screen>.c` layout that SquareLine Studio users already know.

### Features (v0.1 alpha)

| Area | What you get |
| --- | --- |
| Canvas | Pixel-exact virtual LCD, zoom 1–24×, pixel grid, snap, drag to move, handle to resize, arrow keys to nudge |
| Widgets | Every core widget in stable LVGL 9.6: Label, Button, Rectangle, Circle, Line, Bar, Slider, Arc, Switch, Checkbox, Image, Dropdown, Roller, Spinner, LED, Textarea, Keyboard, Button matrix, Calendar, Chart, Table, List, Scale, Spinbox, Tabview, Window, Message box, Menu, Tileview, Canvas, Image button, Animated image, Arc label, Span group, GIF, Lottie, 3D texture, Pinyin IME |
| Fonts | Import TTF/OTF, pick a size and ASCII / Latin-1 / Persian ranges, preview on the LCD, export a 1 bpp LVGL font |
| Animation | A separate Animation bench: position, size, and value motions with linear, ease-in, ease-out, ease-in-out, and bounce paths, an on-canvas test that does not change the project, and `lv_anim_t` in the screen's C file |
| Events | Click a widget to open another screen, with fade, move or cover transitions |
| Displays | SSD1306 128×64 / 128×32, SH1106 132×64, Nokia 5110 84×48, ST7565 128×64, ST7567 132×64, custom size |
| Screens | Multiple screens with live thumbnails, duplicate / rename / delete, layer ordering |
| Images | Import PNG/JPG/BMP → 1-bit bitmap with threshold, Floyd-Steinberg or ordered dithering, exported as a 1 bpp LVGL image descriptor |
| Export | LVGL 9 or LVGL 8 API, `ui.h`, `ui.c`, one file per screen, `ui_events.c`, 1 bpp fonts and images, Arduino `main.cpp` with an SSD1306 flush callback, `platformio.ini`, a 1 bpp `lv_conf.h` enabling only the fonts/widgets you used (and bidi when a Persian font is used), README |
| PlatformIO | "Export to PlatformIO project" finds `platformio.ini` and writes into `src/ui/`. The same folder can be rewritten automatically on every save |
| LVGL manager | Lists releases from GitHub, downloads and extracts any version next to the app, flags the latest |
| Project files | `.psproj` JSON, recent files, unsaved-changes guard, 100-step undo/redo |
| Preferences | Dark studio by default, optional light theme, RTL toggle, grid step, update check switch |


Every push to `main` also runs the tests and builds a Windows zip in [GitHub Actions](https://github.com/persianelectronic/PersianStudio/actions); pushing a tag `v*` attaches it to a GitHub release.

### Using the generated code

1. **File → Export LVGL code…**, choose LVGL 8 or 9, the symbol prefix and your board.
2. Export to a folder, or straight into a PlatformIO project (`src/ui/`).
3. In your firmware:
   - add `-I src/ui` to `build_flags`,
   - copy `example/lv_conf.h` to `src/lv_conf.h`,
   - call `ui_init()` after `lv_init()` and the display driver are ready.

`example/main.cpp` in the export is a complete Arduino sketch for an SSD1306 over I²C; swap the driver class for SH1106 / PCD8544 / ST7565 boards.

### Project layout

```
lib/
├── main.dart, app.dart          # bootstrap, theme
├── models/                      # Project, UiScreen, UiWidget, DisplayProfile
├── render/                      # 1-bit rasterizer + preview font
├── services/                    # code generator, project IO, image converter, LVGL manager
├── state/                       # EditorState (undo/redo), AppSettings
└── ui/                          # editor shell, canvas, panels, dialogs
test/                            # unit + widget tests
.github/workflows/build.yml      # CI: analyze, test, Windows build
```

### Roadmap

See [TODO.md](TODO.md). The editor UI is available in English and Persian (Settings → Interface language). Still ahead: swipe gestures, opacity and rotation motions, and a keyframe timeline.

### Contributing

Issues and pull requests are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## فارسی

**پرشین استودیو** یک نرم‌افزار دسکتاپ رایگان و متن‌باز برای طراحی رابط کاربری LVGL روی نمایشگرهای مونوکروم (تک‌رنگ) است: SSD1306، SH1106، Nokia 5110، ST7565 و اندازه‌های سفارشی.

### امکانات نسخه 0.1 (آلفا)

- بوم پیکسلی دقیق با بزرگ‌نمایی، شبکه، چسبندگی، جابه‌جایی با ماوس و کلیدهای جهت‌دار
- ویجت‌های هستهٔ LVGL 9.6: Label، Button، Rectangle، Circle، Line، Bar، Slider، Arc، Switch، Checkbox، Image، Dropdown، Roller، Spinner، چراغ، متن‌نما، صفحه‌کلید، ماتریس دکمه، تقویم، نمودار، جدول، لیست، درجه، عدد، زبانه، پنجره، پیام، منو، کاشی، بوم، دکمهٔ تصویر، تصویر متحرک، متن کمانی، متن غنی، گیف، لاتی، بافت سه‌بعدی و ورودی پین‌یین
- بخش جداگانهٔ انیمیشن: حرکت، اندازه و مقدار، با مسیر خطی و نرم و پرش، دکمهٔ تست روی نمایشگر، و خروجی `lv_anim_t`
- چند صفحه با پیش‌نمایش زنده، لایه‌ها، Undo/Redo
- وارد کردن تصویر و تبدیل به بیت‌مپ ۱ بیتی با Dithering
- وارد کردن فونت TTF با بازه ASCII، لاتین و فارسی و پیش‌نمایش روی نمایشگر؛ خروجی فونت ۱ بیتی LVGL
- رویداد کلیک برای باز کردن صفحه دیگر با انیمیشن محو یا جابه‌جایی
- خروجی کد C برای LVGL 8 و 9 با ساختار مشابه SquareLine (`ui.h`, `ui.c`, `ui_Screen.c`, `ui_events.c`) به‌همراه نمونه Arduino و `platformio.ini`
- خروجی خودکار به همان پوشه با هر بار ذخیره پروژه
- خروجی مستقیم به پوشه `src/ui` پروژه PlatformIO
- مدیریت نسخه LVGL: دریافت فهرست نسخه‌ها از GitHub و دانلود نسخه دلخواه کنار برنامه
- استودیو تیره به‌عنوان ظاهر اصلی، تم روشن اختیاری، و رابط کامل فارسی با چیدمان راست‌به‌چپ (تنظیمات → زبان رابط کاربری)

### نقشه راه

مبدل فونت TTF به فونت LVGL، ویجت‌های بیشتر، پیش‌نمایش انیمیشن و خروجی خودکار به VS Code / PlatformIO در [TODO.md](TODO.md) آمده است.

---

## License

MIT © 2026 Saeed Kolivand — see [LICENSE](LICENSE).
