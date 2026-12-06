# PersianStudio

<div dir="rtl" align="right">

## طراح گرافیکی رابط کاربری برای نمایشگرهای جاسازی‌شده مبتنی بر LVGL

**PersianStudio** یک محیط دسکتاپ برای طراحی گرافیکی رابط کاربری نمایشگرهای کوچک و embedded است. با این نرم‌افزار می‌توانید رابط‌های کاربری را به‌صورت پیکسلی طراحی کنید، فونت‌ها و تصاویر را مدیریت کنید، انیمیشن و رویداد بسازید و در نهایت کد آماده‌ی استفاده برای **LVGL 9.5 و 9.6** دریافت کنید.

PersianStudio از نمایشگرهای مونوکروم OLED/LCD، نمایشگرهای رنگی TFT و شیشه‌های سگمنت پشتیبانی می‌کند. رابط برنامه به زبان فارسی و انگلیسی قابل استفاده است و در حالت فارسی، چیدمان راست‌به‌چپ ارائه می‌شود.

نسخه‌ی ویندوز ۶۴ بیتی به‌صورت بسته‌ی آماده‌ی اجرا ارائه می‌شود و برای اجرای آن نیازی به نصب ابزارهای برنامه‌نویسی نیست.

</div>

---

<div dir="rtl" align="right">

## امکانات اصلی

- طراحی پیکسلی رابط کاربری با بزرگ‌نمایی از ۰٫۲۵ تا ۲۴ برابر، شبکه و قابلیت Snap
- پشتیبانی از بیش از ۴۰ نوع ویجت در LVGL 9.5 و 9.6
- پشتیبانی از بیش از ۲۰ نوع نمایشگر آماده و اندازه‌های سفارشی
- پشتیبانی از بوردهای ESP32، بورد STM32F746G-DISCO و بورد MODERA
- تبدیل فونت‌های TTF، OTF و WOFF به فونت‌های LVGL با پشتیبانی از فارسی و لاتین
- تبدیل تصاویر به بیت‌مپ‌های LVGL برای نمایشگرهای مونوکروم و رنگی
- ابزار مستقل طراحی و تولید انیمیشن
- سیستم رویدادها، تریگرها، اکشن‌ها و کالبک‌های قابل استفاده‌ی مجدد
- پشتیبانی از استایل، تم، Flex و Grid
- کتابخانه‌ی کامپوننت‌های قابل استفاده‌ی مجدد
- دستیار هوشمند آفلاین و آنلاین برای ایجاد چیدمان با دستور متنی
- تولید کد کامل رابط کاربری به همراه فایل‌های فونت، تصاویر، تم‌ها و کامپوننت‌ها
- پشتیبانی از پروژه‌های چندزبانه
- محیط کاربری فارسی و انگلیسی با چیدمان RTL در زبان فارسی

</div>

---

<div dir="rtl" align="right">

## بوم طراحی

بوم طراحی، نمایشگر هدف را با ابعاد واقعی آن شبیه‌سازی می‌کند و امکانات زیر را در اختیار شما قرار می‌دهد:

- بزرگ‌نمایی با ماوس، دکمه‌ها و کلیدهای میان‌بر
- جابه‌جایی بوم با ماوس و اسکرول افقی و عمودی
- شبکه‌ی پیکسلی با گام‌های ۱، ۲، ۴ و ۸ پیکسل
- قابلیت Snap برای قرارگیری دقیق ویجت‌ها
- جابه‌جایی و تغییر اندازه‌ی ویجت‌ها با ماوس
- تنظیم دقیق موقعیت با کلیدهای جهت‌دار
- انتخاب ویجت از بوم، فهرست لایه‌ها یا پنل ویژگی‌ها
- حالت‌های نمایش دقیق LVGL، نرم و پیکسلی
- پیش‌نمایش انیمیشن‌های داخلی ویجت‌ها
- حالت اجرا (Play) برای آزمایش تعاملی صفحه بدون تغییر پروژه

</div>

<div dir="rtl" align="right">

## ویجت‌های پشتیبانی‌شده

### ویجت‌های پایه

Label، Button، Panel، Rectangle، Circle، Line، Image، Tabview، Text Area و Window

### ویجت‌های کنترلی

Checkbox، Dropdown، Roller، Slider، Switch، Spinbox، Keyboard، Button Matrix، Calendar، List، Menu، Message Box، Tileview، Table و Image Button

### ویجت‌های نمایش داده

Bar، Chart، Spinner، LED، Scale، Arc Label، Span Group، QR Code و Barcode

### ویجت‌های ویژه و رسانه‌ای

Anim Image، GIF، Lottie، 3D Texture و Pinyin IME

### ابزارهای ترسیمی

Circle، Line و Canvas

برای هر ویجت، پنل ویژگی‌ها گزینه‌های مرتبط با ساختار LVGL را نمایش می‌دهد؛ از جمله متن، فونت، تراز، مقدار، محدوده، رنگ، قاب، گوشه‌های گرد، وضعیت‌ها، پرچم‌ها و تنظیمات اختصاصی ویجت.

</div>

<div dir="rtl" align="right">

## صفحات، لایه‌ها و کامپوننت‌ها

- ساخت چند صفحه در یک پروژه و مشاهده‌ی پیش‌نمایش زنده
- افزودن، تکثیر، تغییر نام و حذف صفحات
- مدیریت لایه‌ها به‌صورت درختی
- جابه‌جایی لایه‌ها و تغییر والد با Drag & Drop
- مخفی‌سازی و قفل کردن لایه‌ها یا کل صفحه
- نام‌گذاری خودکار و یکتای ویجت‌ها
- ساخت کامپوننت از مجموعه‌ی ویجت‌های انتخاب‌شده
- ایجاد چند نمونه از کامپوننت با مقادیر مستقل
- ویرایش و حذف کامپوننت‌ها و بررسی ارجاع‌های نامعتبر
- ورود و خروجی کتابخانه‌ی کامپوننت با فرمت `pslib.json`
- تولید کد مجزا برای هر کامپوننت

</div>

<div dir="rtl" align="right">

## استایل، تم و چیدمان

PersianStudio امکانات استایل‌دهی و چیدمان استاندارد LVGL را ارائه می‌دهد:

- استایل‌دهی بر اساس Part و State
- تنظیم رنگ، قاب، گوشه‌ها، سایه، فاصله، Padding، فونت و تراز
- تعریف Transition برای تغییر نرم بین حالت‌ها
- ایجاد چند تم در یک پروژه
- استفاده از متغیرهای نام‌دار رنگ و تصویر در استایل‌ها
- پیش‌نمایش تم روی بوم و در حالت اجرا
- چیدمان Flex به‌صورت ردیفی یا ستونی
- چیدمان Grid با تنظیم فاصله‌ی ردیف‌ها و ستون‌ها
- اندازه‌گذاری بر اساس پیکسل یا محتوا (Content)
- تنظیم Grow، تراز نسبت به والد و قابلیت اسکرول
- پشتیبانی از پرچم‌ها و وضعیت‌های استاندارد اشیای LVGL

</div>

<div dir="rtl" align="right">

## فونت فارسی و لاتین

- وارد کردن فونت‌های TTF، OTF و WOFF از پوشه‌ی دارایی‌های پروژه
- تعیین اندازه‌ی فونت تا ۲۰۰ پیکسل
- انتخاب عمق بیت ۱، ۲، ۴ یا ۸
- پشتیبانی از بازه‌های ASCII، Latin-1 و فارسی
- تعریف بازه‌های سفارشی و انتخاب نویسه‌های دلخواه
- پیش‌نمایش زنده‌ی فونت با متن نمونه
- شکل‌دهی و اتصال حروف فارسی
- تنظیم خودکار گزینه‌های Bidi و Arabic/Persian در `lv_conf.h` هنگام استفاده از فونت فارسی
- ابزار مستقل تبدیل فونت، بدون نیاز به ساخت پروژه
- فونت‌های آماده‌ی Unscii و Montserrat
- تولید فونت در پس‌زمینه بدون قفل شدن رابط برنامه

</div>

<div dir="rtl" align="right">

## مدیریت تصاویر

- وارد کردن فایل‌های PNG، JPG، JPEG، BMP و GIF
- تبدیل تصاویر به بیت‌مپ ۱ بیتی برای نمایشگرهای مونوکروم
- تنظیم آستانه‌ی تبدیل تصویر
- پشتیبانی از روش‌های Dithering شامل Simple Threshold، Floyd–Steinberg و Ordered
- تبدیل تصاویر رنگی با عمق ۸، ۱۶ یا ۲۴ بیت
- تولید Image Descriptor و کد C سازگار با LVGL
- پیش‌نمایش و مدیریت دارایی‌های تصویری پروژه
- انتخاب خروجی به‌صورت Source یا Binary
- گزینه‌های بهینه‌سازی و خروجی تصاویر موقت
- امکان افزودن Attribute به آرایه‌ی بایت‌های تصویر برای مدیریت حافظه

</div>

<div dir="rtl" align="right">

## طراحی انیمیشن

کارگاه انیمیشن PersianStudio به‌صورت مستقل از ویرایشگر اصلی در دسترس است.

- انیمیشن موقعیت افقی و عمودی
- تغییر عرض، ارتفاع و مقدار ویجت
- مسیرهای Linear، Ease-in، Ease-out، Ease-in-out و Bounce
- تنظیم مدت، تأخیر و زمان‌بندی انیمیشن
- پیش‌نمایش و آزمایش انیمیشن بدون تغییر پروژه
- تولید ساختار انیمیشن LVGL در فایل C صفحه‌ی مربوطه

</div>

<div dir="rtl" align="right">

## سیستم رویدادها

سیستم رویدادها امکان تعریف رفتار تعاملی ویجت‌ها و صفحات را فراهم می‌کند.

- تریگرهای ورودی، رسم، مقدار، چرخه‌ی عمر اشیا و صفحات
- تعریف رویدادهای سفارشی
- انتقال بین صفحات با ۱۵ نوع Transition
- تنظیم مقدار و وضعیت ویجت‌ها
- اجرا و توقف انیمیشن
- تغییر ویژگی‌های استایل
- نمایش و مخفی‌سازی ویجت‌ها
- فراخوانی Callback و تابع دلخواه
- تعریف Callbackهای قابل استفاده‌ی مجدد
- تعیین ترتیب اجرای رویدادها
- اعتبارسنجی رویدادها پیش از تولید کد
- ادغام فایل رویدادهای تولیدشده با کد سفارشی، بدون حذف کدهای نوشته‌شده‌ی کاربر

</div>

<div dir="rtl" align="right">

## دستیار هوشمند

دستیار هوشمند می‌تواند دستور متنی شما را به یک نقشه‌ی عملیاتی برای ساخت رابط کاربری تبدیل کند.

### حالت آفلاین

- بدون نیاز به اینترنت
- پردازش عبارت‌های فارسی و انگلیسی
- استفاده از موتور قاعده‌محور
- قالب‌های آماده مانند داشبورد، صفحه‌ی تنظیمات، ورود با PIN، منو و نمایشگر سنسور
- پیش‌نمایش Plan پیش از اعمال
- امکان Undo و بازگردانی تغییرات

### حالت آنلاین

- اتصال به سرویس‌های سازگار با OpenAI API
- تنظیم Base URL، مدل و API Key
- ذخیره‌ی رمزنگاری‌شده‌ی کلید API در سیستم
- عدم ذخیره‌ی API Key در فایل پروژه
- اعتبارسنجی Plan پیش از اعمال تغییرات

</div>

<div dir="rtl" align="right">

## نمایشگرهای پشتیبانی‌شده

PersianStudio دارای مجموعه‌ای از نمایشگرهای آماده است. همچنین می‌توانید ابعاد نمایشگر دلخواه خود را تعریف کنید.

### نمایشگرهای مونوکروم

- SSD1306 — ابعاد ۱۲۸×۶۴ و ۱۲۸×۳۲، رابط I²C/SPI
- Nokia 5110 — ابعاد ۹۶×۶۸، کنترلر PCD8544، رابط SPI
- ST7565 — ابعاد ۱۲۸×۶۴، رابط SPI
- ST7567 — ابعاد ۱۳۲×۶۴، رابط SPI
- EDC160 — ابعاد ۱۲۸×۶۴

### نمایشگرهای رنگی TFT

- GC9A01 و ER-TFT1.28 — ابعاد ۲۴۰×۲۴۰
- ST7735 — ابعاد ۱۶۰×۸۰ و ۱۲۸×۱۲۸
- ILI9341 — ابعاد ۳۲۰×۲۴۰
- ILI9488 — ابعاد ۴۸۰×۳۲۰
- ST7796S — ابعاد ۴۸۰×۳۲۰
- SSD1289 — ابعاد ۲۴۰×۳۲۰
- SSD1963 — ابعاد ۴۸۰×۲۷۲ و ۸۰۰×۴۸۰
- T6963 — ابعاد ۲۴۰×۱۲۸ و ۱۲۸×۶۴

### شیشه‌های سگمنت

- EDC190 — چهار رقم، یک دونقطه‌ی ساعت و دو نقطه‌ی اعشار
- EDC139 — شش رقم، دو دونقطه و سه نقطه‌ی اعشار

### نمایشگرهای روی بورد

- STM32F746G-DISCO — نمایشگر ۴٫۳ اینچ با وضوح ۴۸۰×۲۷۲
- MODERA — نمایشگر ۴ اینچ با وضوح ۳۲۰×۴۸۰

برای هر نمایشگر، اطلاعاتی مانند تصویر، کنترلر، رابط، ابعاد و مشخصات فنی در کارت مشخصات نمایش داده می‌شود.

</div>

<div dir="rtl" align="right">

## بوردهای توسعه

- ESP32-S3-WROOM-1 با PSRAM
- ESP32-WROOM
- STM32F746G-DISCO با پردازنده‌ی Cortex-M7، فرکانس ۲۱۶ مگاهرتز، فلش ۱ مگابایت، RAM داخلی و SDRAM خارجی
- بورد MODERA مبتنی بر ESP32-S3-WROOM-1، نمایشگر ۴ اینچ ۳۲۰×۴۸۰، درایور ST7796، رابط موازی ۸ بیتی و تاچ GT911

در مرحله‌ی ساخت پروژه می‌توانید بورد هدف را انتخاب کنید. در بوردهایی که نمایشگر روی آن‌ها نصب شده است، نمایشگر به‌صورت خودکار انتخاب و قفل می‌شود.

</div>

<div dir="rtl" align="right">

## طراحی شیشه‌های سگمنت

- طراحی متن برای صفحات شیشه‌ی هفت‌بخشی
- پیش‌نمایش روی تصویر واقعی شیشه
- نمایش زنده‌ی سگمنت‌های روشن، دونقطه‌ها و اعشار
- بررسی نویسه‌های پشتیبانی‌نشده و متن بیش از ظرفیت
- بررسی جای‌گیری نادرست متن
- اجرای نمونه‌ی ساعت در حالت Play

**توجه:** در نسخه‌ی فعلی، طراحی و پیش‌نمایش شیشه‌های سگمنت ارائه شده است؛ خروجی کد برای این بخش هنوز در دسترس نیست.

</div>

<div dir="rtl" align="right">

## خروجی کد LVGL

PersianStudio کد رابط کاربری را برای LVGL 9.5 و 9.6 تولید می‌کند.

امکانات خروجی:

- تولید فایل‌های رابط کاربری و Header
- تولید فایل‌های C و H جداگانه برای صفحات
- تولید فایل رویدادها، تم‌ها و کامپوننت‌ها
- خروجی تصاویر و فونت‌ها در پوشه‌های مجزا
- تولید فایل CMake، فهرست فایل‌ها و اطلاعات پروژه
- تولید نمونه‌ی کامل بورد و فایل تنظیمات LVGL
- فعال‌سازی فونت‌ها و ویجت‌های موردنیاز در تنظیمات LVGL
- فعال‌سازی تنظیمات Bidi و Arabic/Persian برای متن فارسی
- تعیین Prefix نمادها و متغیرها
- انتخاب پسوند C یا C++ برای فایل رویدادها
- خروجی تخت یا ساختاریافته
- انتخاب مسیرهای خروجی Studio، POSIX، Win32 و FatFS
- خروجی خودکار هنگام ذخیره‌ی پروژه، به‌صورت اختیاری
- پیش‌نمایش کد و کپی فایل‌ها از پنجره‌ی خروجی
- جلوگیری از خروجی در صورت وجود نام تکراری یا رویداد نامعتبر
- خروجی تصویر PNG از صفحه‌ی جاری
- پشتیبانی از جدول ترجمه و تغییر زبان در کد تولیدشده

</div>

<div dir="rtl" align="right">

## مدیریت پروژه

- فرمت پروژه‌ی `psproj` مبتنی بر JSON
- ساختار پوشه‌ای شامل `assets`، `backup`، `cache`، `components`، `fonts`، `images` و `screens`
- ذخیره و Save As
- هشدار تغییرات ذخیره‌نشده
- فهرست پروژه‌های اخیر
- Undo و Redo تا ۱۰۰ مرحله
- پنل بررسی پروژه برای شناسایی خطاها و موارد غیرعادی
- مدیریت تصاویر و فونت‌های پروژه
- کنسول گزارش ذخیره، خروجی و خطاها
- تنظیمات کامل نمایشگر، نسخه‌ی LVGL، زبان، چرخش، عمق رنگ و خروجی

</div>

<div dir="rtl" align="right">

## محیط برنامه

- پوسته‌ی تیره، روشن و هماهنگ با سیستم
- پالت‌های رنگی متنوع
- رابط فارسی و انگلیسی
- چیدمان RTL در حالت فارسی
- پنل‌های قابل تغییر اندازه و ذخیره‌ی چیدمان
- نوار ابزار دسترسی سریع
- نوار وضعیت شامل صفحه، نمایشگر و میزان بزرگ‌نمایی
- مدیریت نسخه‌های LVGL با دریافت و نصب نسخه‌ها از GitHub
- بررسی به‌روزرسانی برنامه
- کلیدهای میان‌بر برای مدیریت پروژه، ویرایش، خروجی و بوم طراحی
- صفحه‌ی شروع شامل پروژه‌های اخیر، ساخت پروژه و نمونه‌های آماده

</div>

<div dir="rtl" align="right">

## نمونه پروژه‌ها

نمونه‌های آماده برای آشنایی با امکانات برنامه:

- ترموستات اتاق با نمایشگر SSD1306
- پخش‌کننده‌ی موسیقی با نمایشگر ST7567
- نمایشگر باتری با نمایشگر SSD1306
- منوی سه‌گزینه‌ای برای Nokia 5110
- صفحه‌ی تنظیمات با نمایشگر ST7565
- ساعت سگمنت شش‌رقمی با EDC139
- خوشه‌ی نمایشی خودروی برقی
- نمایشگر شارژر خودروی برقی

</div>

<div dir="rtl" align="right">

## شروع سریع

۱. برنامه را اجرا کنید و از صفحه‌ی شروع، گزینه‌ی ساخت پروژه را انتخاب کنید.

۲. بورد یا ماژول هدف، مانند ESP32 یا یکی از بوردهای توسعه، را انتخاب کنید.

۳. نمایشگر موردنظر را از فهرست انتخاب کنید.

۴. نام پروژه و مسیر ذخیره‌سازی را تعیین کنید.

۵. ویجت‌ها را به بوم طراحی اضافه کنید و ویژگی‌های آن‌ها را تنظیم کنید.

۶. با حالت Play، رابط کاربری را آزمایش کنید.

۷. از بخش خروجی، کد LVGL را تولید کنید.

</div>

<div dir="rtl" align="right">

## استفاده از کد تولیدشده

۱. از منوی کد، گزینه‌ی خروجی LVGL را انتخاب کنید.

۲. Prefix نمادها و بورد هدف را مشخص کنید.

۳. فایل‌های خروجی را در پوشه‌ی پروژه‌ی خود یا پروژه‌ی PlatformIO قرار دهید.

۴. مسیر فایل‌های رابط کاربری را به Include Path پروژه اضافه کنید و فایل تنظیمات LVGL را بررسی کنید.

۵. پس از راه‌اندازی LVGL و درایور نمایشگر، تابع راه‌اندازی رابط کاربری تولیدشده را فراخوانی کنید.

۶. حلقه‌ی پردازش تایمر LVGL را مطابق ساختار پروژه‌ی خود اجرا کنید.

</div>

---

<div dir="rtl" align="right">

## وضعیت پروژه

PersianStudio با هدف ساده‌سازی طراحی رابط‌های کاربری LVGL برای نمایشگرهای جاسازی‌شده توسعه داده شده است. این ابزار طراحی گرافیکی، مدیریت دارایی‌ها، تنظیم رویدادها و تولید کد را در یک محیط یکپارچه فراهم می‌کند.

</div>

---

<div dir="ltr" align="left">

## English

**PersianStudio** is a desktop graphical UI designer for embedded displays powered by LVGL. It supports monochrome OLED/LCD panels, color TFT displays, and segment glass displays.

Design pixel-perfect interfaces, configure widgets and styles, manage fonts and images, create animations and events, preview your UI interactively, and generate ready-to-use code for **LVGL 9.5 and 9.6**.

The application provides Persian and English UI languages, including right-to-left layout for Persian. The Windows 64-bit release is distributed as a ready-to-run package and does not require installing development tools.

### Highlights

- Pixel-perfect canvas with zoom, grid, snapping, and mouse-based editing
- 40+ LVGL widget types
- 20+ predefined display profiles and custom display dimensions
- ESP32, STM32F746G-DISCO, and MODERA board profiles
- Persian and Latin font conversion from TTF, OTF, and WOFF
- Image conversion for monochrome and color displays
- Animation editor with LVGL code generation
- Event system with triggers, actions, and reusable callbacks
- Themes, styles, Flex, and Grid layouts
- Reusable component library
- Offline and online AI-assisted layout generation
- Complete LVGL code export, including screens, events, components, fonts, images, and configuration
- Multilingual project support

### Quick Start

1. Launch PersianStudio and create a new project.
2. Select your target board or ESP32 module.
3. Choose a display profile.
4. Set the project name and location.
5. Add widgets to the canvas and configure their properties.
6. Use Play mode to test the interface.
7. Generate the LVGL code from the export menu.

### Generated Code

PersianStudio generates code for LVGL 9.5 and 9.6. The output can include UI source and header files, screen files, event handlers, themes, components, images, fonts, and LVGL configuration.

Place the generated files in your embedded project, configure the include paths, initialize LVGL and your display driver, and call the generated UI initialization function.

</div>


</div>

## English

**PersianStudio** is a desktop application for Windows (and also for Linux and macOS) that lets you design an LVGL user interface for small embedded displays graphically, pixel by pixel, and export ready‑to‑compile code. Layout, fonts, images, animation and events all live in one place, and the result runs directly on the microcontroller.

The Windows 64-bit release is provided as a ready-to-run package; no development tools need to be installed to use it.

### Features at a glance

- Pixel-exact canvas with 0.25×–24× zoom, grid, snap and mouse panning
- More than 40 LVGL 9.5/9.6 widgets, from labels and buttons to calendars, charts, tables, keyboards, QR codes and barcodes
- More than 20 ready displays: monochrome OLED/LCD, colour TFT, segment glass and custom sizes
- Development boards with onboard displays: ESP32-S3-WROOM-1, ESP32-WROOM, STM32F746G-DISCO and MODERA
- Persian and Latin fonts, converting TTF/OTF into 1–8 bpp LVGL fonts with a live preview
- Image conversion to LVGL bitmaps with thresholding and three dithering methods
- A separate animation bench that exports `lv_anim_t`
- An event system with dozens of triggers, actions, reusable callbacks and custom events
- Style themes with named colour and image variables
- Flex and Grid layout, content sizes and grid cells
- A reusable Component Library with file import and export
- A Smart Assistant (offline and online) that builds a layout from one sentence
- Complete LVGL code export with fonts, images, themes, components, a board example and `lv_conf.h`
- English and Persian interfaces with a full right-to-left layout

### Canvas

- A virtual display at the exact panel size, including its bezel and viewing area
- Zoom from 0.25× to 24× with buttons, shortcuts and the mouse wheel; wheel zoom keeps the point under the pointer fixed
- Panning with the mouse plus horizontal and vertical scrollbars
- Pixel grid with a step of 1, 2, 4 or 8 pixels and a snap toggle
- Drag to move, corner handles to resize, arrow keys to nudge
- Select a widget on the canvas, in the layer tree or in the properties panel
- Three canvas looks: exact LVGL, smooth and pixel
- LVGL's built-in widget animations on the canvas (spinner, cursor blink, value changes), switchable
- Play mode: the screen runs live, buttons press, switches toggle, the keyboard and text area accept input, and the project is never modified

### Widgets

**Basic:** Label, Button, Panel, Rectangle, Circle, Line, Image, Tabview, Text area, Window

**Controller:** Checkbox, Dropdown, Roller, Slider, Switch, Spinbox, Keyboard, Button matrix, Calendar, List, Menu, Message box, Tileview, Table, Image button

**Visualiser:** Bar, Chart, Spinner, LED, Scale, Arc label, Span group, QR code, Barcode

**Media and special:** Anim image, GIF, Lottie, 3D texture, Pinyin IME

**Shapes:** Circle, Line and Canvas

The properties panel exposes the options that matter in LVGL: text, font, alignment, value and range, light-on-dark for monochrome panels, border, radius, options, label long modes, flags and states. Charts support two series, a secondary axis and cursors; scales support coloured sections and value labels; calendars support arrow or dropdown headers and highlighted days.

### Screens, layers and components

- Several screens per project, each with a live thumbnail
- Add, duplicate, rename and delete screens (with confirmation)
- A layer tree: drag to reorder, move between parents, show/hide, lock/unlock
- Screen lock to prevent accidental edits
- Automatic unique widget names, with duplicate-name checks before export
- Component Library: create a component from the selection, place instances with independent overrides, edit the definition, delete it, and see warnings for missing references
- Import and export of the component library as a `pslib.json` file
- Separate generated code for every component

### Style, themes and layout

- Styling per LVGL part and state with colour, border, radius, shadow, spacing, padding, font and alignment
- Smooth transitions between states with a configurable duration
- Any number of themes per project, with named colour and image values referenced by styles
- Preview any theme on the canvas before choosing it; the same theme is used in Play mode and in the export
- Flex (row and column) and Grid layout with row/column gaps, main/cross alignment and cell alignment
- Pixel or content sizing, grow inside a layout, alignment to the parent, scrolling
- LVGL object flags and states (clickable, scrollable, hidden, transparent and more)

### Persian and Latin fonts

- Build project fonts from TTF, OTF and WOFF files in the project's `assets` folder
- Choose a size (up to 200 px) and 1, 2, 4 or 8 bpp depth
- Ready letter ranges: ASCII, Latin-1 and Persian (including the presentation forms LVGL shapes letters into)
- Custom ranges, a list of individual characters, and extra converter arguments
- Live font preview on the display with sample text at the real size
- Persian letter shaping, with Bidi and Arabic/Persian flags set automatically in `lv_conf.h` when a Persian font is used
- A standalone font converter under Tools, usable without creating a project
- Built-in LVGL fonts (Unscii 8/16 and Montserrat 8–48) for monochrome panels
- Font building runs in the background, so the window never freezes

### Images

- Import PNG, JPG, JPEG, BMP and GIF from the project's `assets` folder or from anywhere on disk
- 1-bit bitmap conversion for monochrome panels with a manual threshold
- Three dithering methods: simple threshold, Floyd–Steinberg and ordered
- Colour image conversion for TFT panels at 8, 16 or 24-bit depth
- LVGL image descriptors with ready-to-use C source
- Pick an image from the project assets with a thumbnail, and refresh the list automatically as the folder changes
- Image export options: source or binary mode, optimisation, forced re-export of all images, and temporary images
- An optional attribute placed before every image byte array, for example a memory section

### Animation

- A separate animation bench listing every motion of a widget
- Position X/Y, width/height and value motions (bar and slider values)
- Linear, ease-in, ease-out, ease-in-out and bounce paths
- Duration, delay and timing per motion
- A test button that runs the animation on the display without changing the project
- `lv_anim_t` generated in the screen's C file

### Events

- LVGL triggers grouped as input, drawing/advanced, value and special, object lifecycle, screen lifecycle and custom events
- Actions: open another screen with 15 transitions (fade, slide, cover and out variants) and a duration, set a value, add/remove/toggle a state, play and stop animations, change a style property, show or hide, call a reusable callback, send a custom event, and call your own function
- Reusable callbacks with a name, user data and a body shared by several widgets
- Custom events with a name and an int32 payload
- Reordering of a widget's events
- Full validation before export, with an error list that blocks invalid code generation
- The events file is merged with your own code on export and never overwritten

### Smart Assistant

- An in-app assistant that turns a sentence into an action plan
- Offline mode: a deterministic rule-based engine that needs no internet and understands English and Persian phrasing
- Ready templates: Settings, Dashboard, Login/PIN, Menu and Sensor gauge
- Plan preview before applying; a plan is applied as one undo step and can be undone
- Online mode: any OpenAI-compatible endpoint, with base URL, model name and API key
- The API key is stored encrypted on the system and never written into the project file
- Plans are validated again before applying, so a changed project cannot be corrupted
- Docked beside the editor or shown as a floating window

### Displays

**Monochrome:**

- SSD1306 128×64 and 128×32 OLED, I²C/SPI
- Nokia 5110 96×68 LCD with the PCD8544 controller, SPI
- ST7565 128×64 and ST7567 132×64 LCD, SPI
- EDC160 128×64 LCD

**Colour TFT:**

- GC9A01 240×240 round IPS and ER-TFT1.28 240×240
- ST7735 160×80 and 128×128 TFT
- ILI9341 320×240, ILI9488 480×320 and ST7796S 480×320 TFT
- SSD1289 240×320, SSD1963 480×272, 800×480 (5") and 800×480 (7")
- T6963 240×128 and 128×64 LCD

**Segment glass:**

- EDC190, four digits with a clock colon and two decimal points
- EDC139, six digits with two colons and three decimal points

**Other:**

- A custom profile with any width and height
- Displays built into development boards (STM32F746G-DISCO 4.3" 480×272 and MODERA 4" 320×480)

Every display opens a specification card with a product picture, controller, display RAM, interface, typical size and the manufacturer's data, so the right panel is chosen before anything is drawn.

### Development boards

- **ESP32-S3-WROOM-1** with PSRAM and **ESP32-WROOM** as the default modules
- **STM32F746G-DISCO**: Cortex-M7 at 216 MHz, 1 MB flash, 340 KB RAM plus 8 MB SDRAM, a 4.3" 480×272 touch LCD and an onboard ST-LINK
- **MODERA** (educational board): ESP32-S3-WROOM-1 with PSRAM, 74×94 mm, a 4" 320×480 LCD on an ST7796 driver over an 8-bit parallel bus and a GT911 capacitive touch controller, with its datasheet PDF
- Board selection on the first step of the project wizard; an onboard display is selected and locked automatically
- Board specifications shown on the card and used by the generated PlatformIO configuration

### Segment display design

- Text per screen for seven-segment glass, previewed photo-realistically on the real glass picture
- Lit segments, colons and decimal points drawn exactly where they sit on the panel
- Automatic text checks: unsupported characters, text longer than the glass, and misplaced content
- The clock example runs in Play mode
- Code export for these glasses is not offered yet; design and preview are complete

### Code export

- Output for LVGL 9.5 and 9.6
- File layout: `ui.c` and `ui.h`, `ui_helpers.c/h`, one C and H file per screen under `screens/`, the events file, theme files when themes are used, one pair per component under `components/`, images under `images/` and fonts under `fonts/`
- Companion files: `CMakeLists.txt`, `filelist.txt` and `project.info`
- A complete board example: `example/main.cpp`, `example/platformio.ini`, `example/lv_conf.h`, plus `example/partitions.csv` when needed
- `lv_conf.h` enables only the fonts and widgets you used, and turns on Bidi and Arabic/Persian for Persian text
- A configurable symbol prefix and custom-variable prefix
- Comments included or omitted in the generated code
- Target board selection among ESP32-S3-BOX, ESP32-S3-WROOM-1, ESP32-WROOM-32D, ESP-WROVER-KIT, Freenove ESP32-WROVER, M5Stack Core2 and uPesy ESP32 Wrover
- Flat export (all files in one folder) or a structured export with subfolders
- Lower-case symbol names, reversed event order, and a `.c` or `.cpp` events file
- Export roots for Studio, POSIX, Win32 and FatFS paths
- Optional automatic re-export into the project folder on every save
- One-click quick export, and an export dialog with a live code preview and copy button
- Export is blocked on duplicate names or invalid events, with the exact problem shown
- PNG export of the current screen (4× scale on monochrome panels)
- Multilanguage projects: a translation table and a language switch function in the generated code

### Projects and files

- `.psproj` project files based on JSON, readable and version-control friendly
- A project folder with `assets/`, `backup/`, `cache/`, `components/`, `fonts/`, `images/` and `screens/`
- Save, Save As, and an unsaved-changes guard when closing or opening another project
- The 10 most recent projects in the File menu and in Settings
- Undo/Redo up to 100 steps, with a history panel you can jump back through
- Project checks: duplicate names, widgets outside the display, clipped widgets, empty labels, images without a file, hidden widgets and segment glass errors
- Project assets: a live list of images and fonts in `assets`, add files or a folder, copy, delete and open the folder
- An application console that reports saves, exports and errors at the bottom of the window
- Project settings: rotation 0/90/180/270, X/Y offset, rectangle or round shape, 1/8/16/24-bit colour depth, LVGL version, multilanguage mode, pixel aspect, hierarchy state, widget type in defines, and all export options

### Application and preferences

- Dark theme by default, plus light and follow-system
- Several accent colour palettes
- English and Persian interfaces; Persian turns the whole application right-to-left
- Resizable panels with a saved layout, and window size and position restored on the next run
- A toolbar with the main tools: files, grid, snap, animations, assistant, canvas look, Play and Export
- A status bar with the current screen, display and zoom level
- LVGL manager: fetch the release list from GitHub, download and extract any version next to the app, and flag the latest one
- Update check at startup (can be turned off)
- Shortcuts: `Ctrl+N` new project, `Ctrl+O` open, `Ctrl+S` save, `Ctrl+Shift+S` save as, `Ctrl+E` export code, `Ctrl+Z` undo, `Ctrl+Y` redo, `Ctrl+D` duplicate, `Ctrl++`/`Ctrl+-` zoom, `Ctrl+0` default zoom, `Ctrl+G` grid, `Ctrl+Shift+A` assistant, `Delete` remove, arrow keys to nudge
- A start screen with three tabs: recent projects, create a new project, and built-in examples

### Example projects

Built-in examples on the start screen, to explore the feature set and start quickly:

- Room thermostat with an arc gauge, target slider and heating switch (SSD1306 128×64)
- Music player with a progress bar and transport buttons (ST7567 132×64)
- Battery monitor with a voltage label and charge bar (SSD1306 128×32)
- A simple three-item menu (Nokia 5110)
- Settings screen with checkboxes, a switch and a brightness slider (ST7565)
- Six-digit segment clock "12:34:56" (EDC139)
- EV motor cluster, large and compact
- EV car cluster, large and compact
- EV charger dispenser, large and compact

### Quick start

1. Open the application and choose **Create** on the start screen.
2. Step 1: pick an ESP32 module or one of the development boards.
3. Step 2: pick a display and read its picture and specifications.
4. Step 3: set the project name and save folder.
5. Drag widgets from the left palette (or click to insert them in the centre) and adjust them in the properties panel.
6. Press Play to run the screen, then export the code.

### Using the generated code

1. Open **Code → Export LVGL** and choose the symbol prefix and your board.
2. Export to a folder, or straight into a PlatformIO project.
3. Add the UI files to your include path, copy `example/lv_conf.h` next to your project, and call `ui_init()` once `lv_init()` and the display driver are ready.
4. Keep running `lv_timer_handler()` as usual. `example/main.cpp` is a complete sketch for an SSD1306 over I²C.

---

**PERSIAN ELECTRONIC POYA** · © 2026 PEPOYA · MIT License
