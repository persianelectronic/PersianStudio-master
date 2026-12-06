# PersianStudio

**A free, open-source LVGL GUI designer for monochrome displays** — SSD1306, Nokia 5110, ST7565/ST7567 and more.

[![Build](https://github.com/persianelectronic/PersianStudio/actions/workflows/build.yml/badge.svg)](https://github.com/persianelectronic/PersianStudio/actions/workflows/build.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![LVGL](https://img.shields.io/badge/LVGL-9.5%20%7C%209.6-green.svg)](https://lvgl.io)

[English](#english) · [فارسی](#فارسی)

The dark studio below is the visual basis for the app. A light theme is available from View, with the same layout.

![Persian Studio dark studio](docs/mockups/studio-dark.png)

---

## English

PersianStudio is a Windows desktop application (also builds for Linux and macOS) that lets you lay out an LVGL user interface for small 1-bit OLED/LCD panels and export ready-to-compile C code, in the same `ui.h` / `ui.c` / `ui_<Screen>.c` layout that SquareLine Studio users already know.

### Features (v26)

| Area | What you get |
| --- | --- |
| Canvas | Pixel-exact virtual LCD, zoom 0.25–24×, pixel grid, snap, drag to move, handle to resize, arrow keys to nudge |
| Widgets | Every core widget in stable LVGL 9.6: Label, Button, Rectangle, Circle, Line, Bar, Slider, Arc, Switch, Checkbox, Image, Dropdown, Roller, Spinner, LED, Textarea, Keyboard, Button matrix, Calendar, Chart, Table, List, Scale, Spinbox, Tabview, Window, Message box, Menu, Tileview, Canvas, Image button, Animated image, Arc label, Span group, GIF, Lottie, 3D texture, Pinyin IME |
| Fonts | Import TTF/OTF, pick a size and ASCII / Latin-1 / Persian ranges, preview on the LCD, export a 1 bpp LVGL font |
| Animation | A separate Animation bench: position, size, and value motions with linear, ease-in, ease-out, ease-in-out, and bounce paths, an on-canvas test that does not change the project, and `lv_anim_t` in the screen's C file |
| Events | Click a widget to open another screen, with fade, move or cover transitions |
| Displays | SSD1306 128×64 / 128×32, Nokia 5110 96×68, ST7565 128×64, ST7567 132×64, custom size |
| Screens | Multiple screens with live thumbnails, duplicate / rename / delete, layer ordering |
| Images | Import PNG/JPG/BMP → 1-bit bitmap with threshold, Floyd-Steinberg or ordered dithering, exported as a 1 bpp LVGL image descriptor |
| Export | LVGL 9 API (targets LVGL 9.5/9.6), `ui.h`, `ui.c`, one file per screen, `ui_events.c`, 1 bpp fonts and images, Arduino `main.cpp` with an SSD1306 flush callback, `platformio.ini`, a 1 bpp `lv_conf.h` enabling only the fonts/widgets you used (and bidi when a Persian font is used), README |
| PlatformIO | "Export to PlatformIO project" finds `platformio.ini` and writes into `src/ui/`. The same folder can be rewritten automatically on every save |
| LVGL manager | Lists releases from GitHub, downloads and extracts any version next to the app, flags the latest |
| Project files | `.psproj` JSON, recent files, unsaved-changes guard, 100-step undo/redo |
| Preferences | Dark studio by default, optional light theme, RTL toggle, grid step, update check switch |

Every push to `main` and every tag `v*` runs the analyze/test jobs and the Windows build; a tag `v*` also attaches the Windows zip to a GitHub release.

### Using the generated code

1. **File → Export LVGL code…**, choose the symbol prefix and your board.
2. Export to a folder, or straight into a PlatformIO project (`src/ui/`).
3. In your firmware:
   - add `-I src/ui` to `build_flags`,
   - copy `example/lv_conf.h` to `src/lv_conf.h`,
   - call `ui_init()` after `lv_init()` and the display driver are ready.

`example/main.cpp` in the export is a complete Arduino sketch for an SSD1306 over I²C; swap the driver class for other supported boards.

### Windows application

Download the ready-to-run Windows x64 package:
[PersianStudio-Windows-x64.zip](distribution/PersianStudio-Windows-x64.zip).
Extract the complete archive, then open `persian_studio.exe`. The executable
requires the bundled runtime files and must stay beside them. See the
[Windows installation and usage guide](distribution/windows/README.md) for
requirements, detailed instructions, and troubleshooting.

The editor UI is available in English and Persian (Settings → Interface
language).

### Project layout

```
lib/
├── main.dart, app.dart          # bootstrap, theme
├── assistant/                   # assistant helpers
├── l10n/                       # English/Persian strings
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

**پرشین استودیو** یک نرم‌افزار دسکتاپ رایگان و متن‌باز برای طراحی رابط کاربری LVGL روی نمایشگرهای مونوکروم (تک‌رنگ) است: SSD1306، Nokia 5110، ST7565 و ST7567 و اندازه‌های سفارشی.

### امکانات نسخه 26

- بوم پیکسلی دقیق با بزرگ‌نمایی ۰٫۲۵ تا ۲۴×، شبکه، چسبندگی، جابه‌جایی با ماوس و کلیدهای جهت‌دار
- ویجت‌های هستهٔ LVGL 9.6: Label, Button, Rectangle, Circle, Line, Bar, Slider, Arc, Switch, Checkbox, Image, Dropdown, Roller, Spinner, LED, Textarea, Keyboard, Button matrix, Calendar, Chart, Table, List, Scale, Spinbox, Tabview, Window, Message box, Menu, Tileview, Canvas, Image button, Animated image, Arc label, Span group, GIF, Lottie, 3D texture, Pinyin IME
- بخش فونت: وارد کردن فونت TTF/OTF، انتخاب اندازه و بازه‌های ASCII / Latin-1 / فارسی، پیش‌نمایش روی نمایشگر، خروجی فونت ۱ بیتی LVGL
- بخش انیمیشن: بخش جداگانه با حرکت، اندازه و مقدار (مسیرهای linear و ease در/out/in-out و bounce)، دکمهٔ تست روی نمایشگر، و `lv_anim_t` در فایل C هر صفحه
- رویداد: کلیک روی یک ویجت برای باز کردن صفحه دیگر با انیمیشن محو یا جابه‌جایی
- نمایشگرها: SSD1306 ۱۲۸×۶۴ / ۱۲۸×۳۲، Nokia 5110 ۹۶×۶۸، ST7565 ۱۲۸×۶۴، ST7567 ۱۳۲×۶۴، اندازه‌های سفارشی
- چند صفحه با پیش‌نمایش زنده، لایه‌ها، Undo/Redo
- وارد کردن تصویر و تبدیل به بیت‌مپ ۱ بیتی با Dithering
- خروجی کد C برای LVGL 9 (targets LVGL 9.5/9.6) با ساختار مشابه Persian Studio (`ui.h`, `ui.c`, `ui_Screen.c`, `ui_events.c`) به‌همراه نمونه Arduino و `platformio.ini`
- خروجی خودکار به همان پوشه با هر بار ذخیره پروژه
- مدیریت نسخه LVGL: دریافت فهرست نسخه‌ها از GitHub و دانلود نسخه دلخواه کنار برنامه
- استودیو تیره به‌عنوان ظاهر اصلی، تم روشن اختیاری، و رابط کامل فارسی با چیدمان راست‌به‌چپ (تنظیمات → زبان رابط کاربری)

### استفاده از کد تولید شده

1. **File → Export LVGL code…**، انتخاب پیشوند سمبل و بورد.
2. خروجی به پوشه یا مستقیم به پوشه `src/ui` پروژه PlatformIO.
3. در فرویریخته:
   - افزودن `-I src/ui` به `build_flags`
   - کپی `example/lv_conf.h` به `src/lv_conf.h`
   - فراخوانی `ui_init()` بعد از `lv_init()` و آماده بودن راننده نمایشگر

`example/main.cpp` در خروجی یک اسکچ آماتوری کامل برای SSD1306 از طریق I²C است؛ راننده را برای نمایشگرهای دیگر تغییر دهید.

### دانلوی ویندوز

بستهٔ آمادهٔ ویندوز ۶۴ بیتی را از [PersianStudio-Windows-x64.zip](distribution/PersianStudio-Windows-x64.zip) دریافت و استخراج کنید؛ سپس `persian_studio.exe` را اجرا کنید. فایل اجرایی برای اجرا به فایل‌های همراه و پوشهٔ `data` نیاز دارد؛ همهٔ محتویات بسته را کنار هم نگه دارید. راهنمای [نصب، استفاده و رفع اشکال](distribution/windows/README.md) جزئیات بیشتری دارد.

### پوشهٔ پروژه

```
lib/
├── main.dart, app.dart          # bootstrap, theme
├── assistant/                   # assistant helpers
├── l10n/                       # English/Persian strings
├── models/                      # Project, UiScreen, UiWidget, DisplayProfile
├── render/                      # 1-bit rasterizer + preview font
├── services/                    # code generator, project IO, image converter, LVGL manager
├── state/                       # EditorState (undo/redo), AppSettings
└── ui/                          # editor shell, canvas, panels, dialogs
test/                            # unit + widget tests
.github/workflows/build.yml      # CI: analyze, test, Windows build
```

### نقشه راه

مبدا فایل [TODO.md](TODO.md) آمده است. رابط کاربری به انگلیسی و فارسی (تنظیمات → زبان رابط کاربری) در دسترس است. هنوز پیش: دستیارهای ماشین حسگر (swipe)، حرکت‌های opacity و rotation، و تایمر keyframe.

---

## License

MIT © 2026 PEPOYA — see [LICENSE](LICENSE).
