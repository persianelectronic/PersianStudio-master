# PersianStudio

**طراح رابط کاربری LVGL برای نمایشگرهای جاسازی‌شده** — نمایشگرهای مونوکروم OLED/LCD، نمایشگرهای رنگی TFT و شیشه‌های سگمنت هفت‌بخشی.

[فارسی](#فارسی) · [English](#english)

<div dir="rtl" align="right">

## فارسی

**پرشین استودیو (PersianStudio)** یک برنامهٔ دسکتاپ برای ویندوز (و همچنین لینوکس و مک) است که به شما اجازه می‌دهد رابط کاربری LVGL را برای نمایشگرهای کوچک جاسازی‌شده به‌صورت گرافیکی و پیکسل‌به‌پیکسل طراحی کنید و در پایان، کد آمادهٔ کامپایل بگیرید. کل کار طراحی، چیدمان، فونت، تصویر، انیمیشن و رویدادها در یک محیط دیده می‌شود و نتیجهٔ آن مستقیماً روی میکروکنترلر قابل استفاده است.

نسخهٔ ویندوز ۶۴ بیتی به‌صورت بستهٔ آمادهٔ اجرا ارائه می‌شود؛ برای اجرا نیازی به نصب هیچ ابزار برنامه‌نویسی نیست.

### امکانات در یک نگاه

- بوم طراحی پیکسلی با بزرگ‌نمایی ۰٫۲۵ تا ۲۴ برابر، شبکه، چسبندگی و جابه‌جایی با ماوس
- بیش از ۴۰ ویجت LVGL نسخهٔ ۹٫۵ و ۹٫۶، از برچسب و دکمه تا تقویم، نمودار، جدول، کیبورد، کد QR و بارکد
- بیش از ۲۰ نمایشگر آماده: OLED و LCD مونوکروم، TFT رنگی، شیشهٔ سگمنت و اندازهٔ سفارشی
- بوردهای توسعه با نمایشگر روی‌برد: ماژول‌های ESP32، بورد STM32F746G-DISCO و بورد MODERA
- فونت فارسی و لاتین با تبدیل فایل TTF/OTF به فونت ۱ تا ۸ بیتی LVGL و پیش‌نمایش زنده
- تبدیل تصویر به بیت‌مپ LVGL با آستانه‌گذاری و سه روش Dithering
- کارگاه انیمیشن مستقل با خروجی کد انیمیشن LVGL
- سامانهٔ رویدادها با ده‌ها تریگر، اکشن، کالبک قابل استفادهٔ مجدد و رویداد سفارشی
- تم‌ها و استایل‌های نام‌دار با متغیرهای رنگ و تصویر
- چیدمان Flex و Grid، اندازه‌های نسبی و سلول‌های شبکه
- کتابخانهٔ کامپوننت‌های قابل استفادهٔ مجدد با ورود و خروجی فایل
- دستیار هوشمند (آفلاین و آنلاین) برای ساخت چیدمان با یک جمله
- خروجی کد کامل LVGL همراه با فونت، تصویر، تم، کامپوننت، نمونهٔ برد و فایل تنظیمات LVGL
- رابط کاربری انگلیسی و فارسی با چیدمان کامل راست‌به‌چپ

### بوم طراحی

- نمایشگر مجازی دقیق با همان اندازهٔ واقعی پنل و قاب و حاشیهٔ آن
- بزرگ‌نمایی از ۰٫۲۵ تا ۲۴ برابر با دکمه‌های زوم، کلیدهای میان‌بر و چرخ ماوس؛ بزرگ‌نمایی با چرخ ماوس حول همان نقطه‌ای که نشانگر است انجام می‌شود
- جابه‌جایی (Pan) با ماوس روی بوم، همراه با نوارهای اسکرول افقی و عمودی
- شبکهٔ پیکسلی با گام ۱، ۲، ۴ یا ۸ پیکسل و چسبندگی (Snap) قابل روشن و خاموش کردن
- جابه‌جایی ویجت با کشیدن، تغییر اندازه با دستگیره‌های گوشه، و جابه‌جایی دقیق با کلیدهای جهت‌دار
- انتخاب ویجت از بوم، از فهرست لایه‌ها یا از پنل ویژگی‌ها
- سه حالت نمایش بوم: دقیق LVGL، نرم و پیکسلی
- نمایش انیمیشن‌های داخلی LVGL روی بوم (اسپینر، چشمک‌زدن نشانگر، تغییر مقدار) با امکان خاموش کردن
- حالت اجرا (Play): صفحه به‌صورت زنده اجرا می‌شود؛ دکمه‌ها فشرده می‌شوند، سوییچ‌ها تغییر حالت می‌دهند، کیبورد و ناحیهٔ متن ورودی می‌گیرند و هیچ تغییری در پروژه ثبت نمی‌شود

### ویجت‌ها

**گروه پایه:** برچسب (Label)، دکمه (Button)، پنل (Panel)، مستطیل (Rectangle)، دایره (Circle)، خط (Line)، تصویر (Image)، تب‌ویو (Tabview)، ناحیهٔ متن (Text area)، پنجره (Window)

**گروه کنترل:** چک‌باکس (Checkbox)، دراپ‌داون (Dropdown)، رولر (Roller)، اسلایدر (Slider)، سوییچ (Switch)، اسپین‌باکس (Spinbox)، کیبورد (Keyboard)، ماتریس دکمه (Button matrix)، تقویم (Calendar)، لیست (List)، منو (Menu)، پیام‌باکس (Message box)، تایل‌ویو (Tileview)، جدول (Table)، دکمهٔ تصویر (Image button)

**گروه نمایش داده:** نوار (Bar)، نمودار (Chart)، اسپینر (Spinner)، چراغ (LED)، درجه (Scale)، متن کمانی (Arc label)، متن چندبخشی (Span group)، کد QR، بارکد (Barcode)

**ویجت‌های ویژه و رسانه‌ای:** تصویر متحرک (Anim image)، گیف (GIF)، لاتی (Lottie)، بافت سه‌بعدی (3D texture)، ورودی پین‌یین (Pinyin IME)

**گروه شکل‌ها:** دایره، خط و بوم (Canvas)

برای هر ویجت، پنل ویژگی‌ها همان گزینه‌هایی را نشان می‌دهد که در LVGL معنا دارند: متن، فونت، تراز متن، مقدار و بازه، رنگ روشن/خاموش در پنل تک‌رنگ، قاب، گوشهٔ گرد، گزینه‌ها، حالت‌های شکستن متن، پرچم‌ها و وضعیت‌ها. نمودار می‌تواند دو سری داده، محور دوم، و نشانگر (Cursor) داشته باشد؛ درجه بخش‌های رنگی و برچسب مقدار دارد؛ تقویم هدر فلش یا منوی کشویی و روزهای هایلایت دارد.

### صفحه‌ها، لایه‌ها و کامپوننت‌ها

- چند صفحه در یک پروژه، با پیش‌نمایش زندهٔ هر صفحه
- افزودن، تکرار (Duplicate)، تغییر نام و حذف صفحه با تأیید
- فهرست لایه‌ها به‌صورت درختی: جابه‌جایی با کشیدن برای تغییر ترتیب، جابه‌جایی بین والدها، نمایش/پنهان کردن و قفل کردن
- قفل کردن کل صفحه برای جلوگیری از تغییر ناخواسته
- نام‌گذاری خودکار و یکتا برای ویجت‌ها، با بررسی نام‌های تکراری پیش از خروجی
- کتابخانهٔ کامپوننت: ساخت کامپوننت از انتخاب فعلی، تعریف چند نمونه از آن در صفحه‌ها با بازنویسی مقادیر مستقل، ویرایش تعریف، حذف، و نمایش هشدار ارجاع‌های گم‌شده
- ورود و خروجی کتابخانهٔ کامپوننت در قالب فایل pslib.json
- خروجی کد جداگانه برای هر کامپوننت

### استایل، تم و چیدمان

- استایل‌دهی به ویجت‌ها بر اساس بخش (Part) و حالت (State) استاندارد LVGL، با رنگ، قاب، گوشه، سایه، فاصله، پدینگ، فونت و تراز
- انتقال نرم بین حالت‌ها با تعیین مدت زمان (Transition)
- هر تعداد تم در یک پروژه، با مقادیر نام‌دار رنگ و تصویر که در استایل‌ها ارجاع داده می‌شوند
- پیش‌نمایش هر تم روی بوم پیش از انتخاب نهایی؛ همین تم در حالت اجرا و خروجی هم استفاده می‌شود
- چیدمان Flex (ردیفی و ستونی) و Grid با فاصلهٔ ردیف و ستون، تراز محورها و تراز سلول‌ها
- اندازهٔ ویجت بر اساس پیکسل یا محتوا (Content)، رشد (Grow) در چیدمان، تراز نسبت به والد و اسکرول
- پشتیبانی از پرچم‌ها و وضعیت‌های شیء LVGL (قابل کلیک، قابل اسکرول، پنهان، شفاف و…)

### فونت فارسی و لاتین

- ساخت فونت پروژه از فایل‌های TTF، OTF و WOFF موجود در پوشهٔ assets پروژه
- انتخاب اندازه (تا ۲۰۰ پیکسل) و عمق بیت ۱، ۲، ۴ یا ۸
- بازه‌های آمادهٔ حروف: ASCII، Latin-1 و فارسی (شامل حروف و شکل‌های نمایشی که LVGL برای اتصال حروف می‌سازد)
- تعریف بازهٔ سفارشی و فهرست نویسه‌های دلخواه، همراه با آرگومان‌های اضافی مبدل فونت
- پیش‌نمایش زندهٔ فونت روی نمایشگر، با متن نمونه و اندازهٔ واقعی
- شکل‌دهی و اتصال حروف فارسی و تنظیم خودکار پرچم‌های Bidi و Arabic/Persian در فایل lv_conf.h هنگام استفاده از فونت فارسی
- مبدل فونت مستقل در منوی ابزارها برای ساخت فونت بدون ساخت پروژه
- فونت‌های آمادهٔ LVGL برای پنل‌های تک‌رنگ: فونت Unscii در اندازهٔ ۸ و ۱۶ و فونت Montserrat از اندازهٔ ۸ تا ۴۸
- ساخت فونت در پس‌زمینه، بدون قفل شدن پنجرهٔ برنامه

### تصاویر

- ورود PNG، JPG، JPEG، BMP و GIF از پوشهٔ assets پروژه یا از هر جای دیسک
- تبدیل به بیت‌مپ ۱ بیتی برای پنل‌های تک‌رنگ، با آستانه‌گذاری دستی
- سه روش Dithering: آستانهٔ ساده، Floyd–Steinberg و Ordered
- تبدیل تصویر رنگی برای پنل‌های TFT با عمق رنگ ۸، ۱۶ یا ۲۴ بیت
- تولید توصیف‌گر تصویر LVGL به‌همراه کد C آمادهٔ استفاده
- انتخاب تصویر از فهرست دارایی‌های پروژه با پیش‌نمایش، و به‌روزرسانی خودکار فهرست هنگام تغییر پوشه
- گزینه‌های خروجی تصویر: حالت منبع یا باینری، بهینه‌سازی، خروجی اجباری همهٔ تصاویر و خروجی تصاویر موقت
- امکان قرار دادن ویژگی (Attribute) پیش از هر آرایهٔ بایتی تصویر، مثلاً برای بخش‌بندی حافظه

### انیمیشن

- کارگاه انیمیشن جدا از ویرایشگر، با فهرست حرکت‌های هر ویجت
- حرکت موقعیت افقی و عمودی، تغییر عرض و ارتفاع، و تغییر مقدار (مثل مقدار نوار و اسلایدر)
- مسیرهای خطی، ease-in، ease-out، ease-in-out و پرش (Bounce)
- تعیین مدت، تأخیر و زمان‌بندی هر حرکت
- دکمهٔ تست روی نمایشگر، بدون اینکه پروژه تغییر کند
- خروجی ساختار انیمیشن LVGL در فایل C همان صفحه

### رویدادها

- تریگرهای LVGL در گروه‌های ورودی، رسم و پیشرفته، مقدار و رویدادهای ویژه، چرخهٔ عمر شیء، چرخهٔ عمر صفحه و رویدادهای سفارشی
- اکشن‌ها: رفتن به صفحهٔ دیگر با ۱۵ نوع انتقال (محو، لغزش، پوشش و خروج از جهت‌های مختلف) و مدت دلخواه، تنظیم مقدار، افزودن/حذف/تغییر وضعیت، اجرا و توقف انیمیشن، تغییر ویژگی استایل، نمایش و پنهان کردن، فراخوانی کالبک، ارسال رویداد سفارشی و فراخوانی تابع دلخواه
- کالبک‌های قابل استفادهٔ مجدد با نام، دادهٔ کاربری و بدنهٔ مشترک بین چند ویجت
- تعریف رویداد سفارشی با نام و مقدار همراه (Payload)
- امکان تغییر ترتیب اجرای رویدادها
- اعتبارسنجی کامل رویدادها پیش از خروجی، با نمایش فهرست خطاها و جلوگیری از تولید کد ناسازگار
- فایل رویدادها هنگام خروجی با کد نوشته‌شدهٔ خود شما ادغام می‌شود و هرگز آن را پاک نمی‌کند

### دستیار هوشمند

- دستیار درون برنامه‌ای که جملهٔ شما را به یک نقشهٔ عملیاتی (Plan) تبدیل می‌کند
- حالت آفلاین: موتور قاعده‌محور و قطعی، بدون نیاز به اینترنت، که عبارت‌های فارسی و انگلیسی را می‌فهمد
- قالب‌های آماده: صفحهٔ تنظیمات، داشبورد، ورود با کد PIN، منو و نمایشگر سنسور
- پیش‌نمایش نقشه پیش از اعمال؛ اعمال نقشه به‌صورت یک مرحلهٔ Undo و امکان بازگردانی آن
- حالت آنلاین: اتصال به سرویس‌های سازگار با OpenAI، با تعیین آدرس پایه، نام مدل و کلید API
- کلید API به‌صورت رمزنگاری‌شده روی سیستم ذخیره می‌شود و در فایل پروژه نوشته نمی‌شود
- اعتبارسنجی دوبارهٔ نقشه پیش از اعمال، تا اگر پروژه تغییر کرده باشد چیزی خراب نشود
- نمایش به‌صورت پنل کنار ویرایشگر یا پنجرهٔ شناور

### نمایشگرها

**مونوکروم:**

- نمایشگر OLED مدل SSD1306 در ابعاد ۱۲۸×۶۴ و ۱۲۸×۳۲ با رابط I²C/SPI
- نمایشگر LCD مدل Nokia 5110 در ابعاد ۹۶×۶۸ با کنترلر PCD8544 و رابط SPI
- نمایشگر LCD مدل ST7565 در ابعاد ۱۲۸×۶۴ و مدل ST7567 در ابعاد ۱۳۲×۶۴، هر دو با رابط SPI
- نمایشگر LCD مدل EDC160 در ابعاد ۱۲۸×۶۴

**رنگی TFT:**

- نمایشگر IPS گرد مدل GC9A01 و مدل ER-TFT1.28، هر دو در ابعاد ۲۴۰×۲۴۰
- نمایشگر TFT مدل ST7735 در ابعاد ۱۶۰×۸۰ و ۱۲۸×۱۲۸
- نمایشگر TFT مدل ILI9341 در ابعاد ۳۲۰×۲۴۰، مدل ILI9488 در ابعاد ۴۸۰×۳۲۰ و مدل ST7796S در ابعاد ۴۸۰×۳۲۰
- نمایشگر TFT مدل SSD1289 در ابعاد ۲۴۰×۳۲۰ و مدل SSD1963 در ابعاد ۴۸۰×۲۷۲، ۸۰۰×۴۸۰ (۵ اینچ) و ۸۰۰×۴۸۰ (۷ اینچ)
- نمایشگر LCD مدل T6963 در ابعاد ۲۴۰×۱۲۸ و ۱۲۸×۶۴

**شیشهٔ سگمنت:**

- شیشهٔ سگمنت مدل EDC190 با چهار رقم، یک دونقطهٔ ساعت و دو نقطهٔ اعشار
- شیشهٔ سگمنت مدل EDC139 با شش رقم، دو دونقطه و سه نقطهٔ اعشار

**سایر:**

- اندازهٔ سفارشی با تعیین عرض و ارتفاع برای هر پنل دلخواه
- نمایشگرهای روی‌برد بوردهای توسعه: بورد STM32F746G-DISCO با نمایشگر ۴٫۳ اینچ ۴۸۰×۲۷۲ و بورد MODERA با نمایشگر ۴ اینچ ۳۲۰×۴۸۰

برای هر نمایشگر، کارت مشخصات با تصویر محصول، کنترلر، اندازهٔ حافظهٔ نمایش، رابط، اندازهٔ رایج و مشخصات سازنده نمایش داده می‌شود تا پیش از انتخاب، پنل درست را بشناسید.

### بوردهای توسعه

- ماژول ESP32-S3-WROOM-1 با حافظهٔ PSRAM و ماژول ESP32-WROOM به‌عنوان گزینه‌های پیش‌فرض
- بورد STM32F746G-DISCO با پردازندهٔ Cortex-M7 در فرکانس ۲۱۶ مگاهرتز، ۱ مگابایت حافظهٔ فلش، ۳۴۰ کیلوبایت حافظهٔ RAM به‌همراه ۸ مگابایت SDRAM، نمایشگر لمسی ۴٫۳ اینچ ۴۸۰×۲۷۲ و برنامه‌ریز ST-LINK روی‌برد
- بورد آموزشی MODERA: ماژول ESP32-S3-WROOM-1 با PSRAM، ابعاد ۷۴×۹۴ میلی‌متر، نمایشگر ۴ اینچ ۳۲۰×۴۸۰ با درایور ST7796 روی گذرگاه موازی ۸ بیتی و تاچ خازنی GT911، همراه با برگهٔ مشخصات PDF
- انتخاب بورد در گام اول ساخت پروژه؛ نمایشگر روی‌برد به‌صورت خودکار انتخاب و قفل می‌شود
- مشخصات فنی هر بورد روی کارت آن نمایش داده می‌شود و در تنظیمات خروجی برد هم استفاده می‌شود

### طراحی نمایشگر سگمنت

- طراحی متن هر صفحه برای شیشه‌های هفت‌بخشی، با پیش‌نمایش فوتورئال روی تصویر واقعی شیشه
- نمایش زندهٔ بخش‌های روشن، دونقطه‌ها و نقطه‌های اعشار دقیقاً در جای خود
- بررسی خودکار متن: نویسهٔ پشتیبانی‌نشده، متن بلندتر از ظرفیت شیشه و جای‌گیری نادرست
- اجرای نمونهٔ ساعت در حالت اجرا
- خروجی کد برای این شیشه‌ها هنوز ارائه نمی‌شود؛ طراحی و پیش‌نمایش کامل است

### خروجی کد

- خروجی برای LVGL نسخهٔ ۹٫۵ و ۹٫۶
- ساختار فایل‌ها: فایل اصلی رابط کاربری و هدر آن، فایل کمکی، یک فایل C و H برای هر صفحه در پوشهٔ screens، فایل رویدادها، فایل تم‌ها در صورت استفاده، فایل هر کامپوننت در پوشهٔ components، تصاویر در پوشهٔ images و فونت‌ها در پوشهٔ fonts
- فایل‌های همراه: فایل ساخت CMake، فهرست فایل‌ها و فایل اطلاعات پروژه
- نمونهٔ کامل برد: فایل اصلی نمونه، فایل تنظیمات برد، فایل تنظیمات LVGL و در صورت نیاز فایل جدول پارتیشن
- فایل تنظیمات LVGL فقط فونت‌ها و ویجت‌های استفاده‌شده را فعال می‌کند و برای متن فارسی، Bidi و Arabic/Persian را روشن می‌کند
- انتخاب پیشوند نمادها (Prefix) و پیشوند متغیر سفارشی
- امکان افزودن یا حذف توضیحات در کد تولیدشده
- انتخاب برد هدف از میان بردهای ESP32-S3-BOX، ESP32-S3-WROOM-1، ESP32-WROOM-32D، ESP-WROVER-KIT، Freenove ESP32-WROVER، M5Stack Core2 و uPesy ESP32 Wrover
- خروجی تخت (همهٔ فایل‌ها در یک پوشه) یا خروجی ساختاریافته با پوشه‌های جدا
- نام‌گذاری با حروف کوچک، معکوس کردن ترتیب رویدادها، و انتخاب پسوند C یا C++ برای فایل رویدادها
- تعریف مسیرهای خروجی برای Studio، POSIX، Win32 و FatFS
- خروجی خودکار کد در پوشهٔ پروژه با هر بار ذخیره، به‌صورت اختیاری
- خروجی سریع با یک دکمه، و پنجرهٔ خروجی با پیش‌نمایش زندهٔ کد و امکان کپی هر فایل
- جلوگیری از خروجی در صورت وجود نام تکراری یا رویداد نامعتبر، با نمایش دقیق محل خطا
- خروجی تصویر PNG از صفحهٔ جاری، برای پنل تک‌رنگ با بزرگ‌نمایی ۴ برابر
- پشتیبانی از پروژهٔ چندزبانه: جدول ترجمه و تابع تغییر زبان در کد تولیدشده

### پروژه و فایل‌ها

- قالب پروژهٔ psproj بر پایهٔ JSON، خوانا و قابل کنترل نسخه
- ساخت پوشهٔ پروژه با پوشه‌های assets، backup، cache، components، fonts، images و screens
- ذخیره، ذخیره با نام دیگر و هشدار تغییرات ذخیره‌نشده هنگام بستن یا باز کردن پروژه
- فهرست ۱۰ پروژهٔ اخیر در منوی فایل و در تنظیمات
- تاریخچهٔ واگرد و ازنو (Undo/Redo) تا ۱۰۰ مرحله، همراه با پنل تاریخچه که می‌توانید به هر مرحله برگردید
- پنل بررسی پروژه: نام تکراری، ویجت خارج از نمایشگر، ویجت بریده‌شده، برچسب خالی، تصویر بدون فایل، ویجت پنهان و خطاهای شیشهٔ سگمنت
- دارایی‌های پروژه: فهرست زندهٔ تصویرها و فونت‌های پوشهٔ assets، افزودن فایل یا پوشه، کپی، حذف و باز کردن پوشه
- کنسول برنامه: گزارش ذخیره، خروجی و خطاها در یک پنجرهٔ پایین
- پنجرهٔ تنظیمات پروژه: چرخش ۰، ۹۰، ۱۸۰ یا ۲۷۰ درجه، جابه‌جایی افقی و عمودی، شکل مستطیل یا گرد، عمق رنگ ۱، ۸، ۱۶ یا ۲۴ بیت، نسخهٔ LVGL، حالت چندزبانه، نسبت پیکسل، نگه‌داشتن وضعیت سلسله‌مراتب، افزودن نوع ویجت به Define و تنظیمات کامل خروجی

### محیط برنامه و تنظیمات

- تم تیره (پیش‌فرض)، روشن و هماهنگ با سیستم
- چند پالت رنگ برای لهجهٔ رابط کاربری
- رابط کاربری انگلیسی و فارسی؛ در حالت فارسی، کل برنامه راست‌به‌چپ می‌شود
- پنل‌های قابل تغییر اندازه با ذخیرهٔ چیدمان، و بازیابی اندازه و موقعیت پنجره در اجرای بعدی
- نوار ابزار با ابزارهای اصلی: فایل، شبکه، چسبندگی، انیمیشن، دستیار، حالت بوم، اجرا و خروجی
- نوار وضعیت با اطلاعات صفحه، نمایشگر و بزرگ‌نمایی
- مدیریت LVGL: دریافت فهرست نسخه‌ها از GitHub، دانلود و استخراج نسخهٔ دلخواه کنار برنامه و نشانه‌گذاری آخرین نسخه
- بررسی به‌روزرسانی در شروع برنامه (قابل خاموش کردن)
- کلیدهای میان‌بر: کلید N با Ctrl برای پروژهٔ جدید، کلید O با Ctrl برای باز کردن، کلید S با Ctrl برای ذخیره، کلید S با Ctrl و Shift برای ذخیره با نام دیگر، کلید E با Ctrl برای خروجی کد، کلید Z با Ctrl برای واگرد، کلید Y با Ctrl برای ازنو، کلید D با Ctrl برای تکرار، کلید + و − با Ctrl برای بزرگ‌نمایی، کلید ۰ با Ctrl برای بزرگ‌نمایی پیش‌فرض، کلید G با Ctrl برای شبکه، کلید A با Ctrl و Shift برای دستیار، کلید Delete برای حذف و کلیدهای جهت‌دار برای جابه‌جایی دقیق
- صفحهٔ شروع با سه بخش: پروژه‌های اخیر، ساخت پروژهٔ جدید و نمونه‌های آماده

### نمونه پروژه‌ها

نمونه‌های آماده در صفحهٔ شروع، برای دیدن امکانات و شروع سریع:

- ترموستات اتاق با گیج کمانی، اسلایدر هدف و سوییچ گرمایش، روی نمایشگر OLED مدل SSD1306 با ابعاد ۱۲۸×۶۴
- پخش‌کنندهٔ موسیقی با نوار پیشرفت و دکمه‌های کنترل، روی نمایشگر LCD مدل ST7567 با ابعاد ۱۳۲×۶۴
- نمایشگر باتری با برچسب ولتاژ و نوار شارژ، روی نمایشگر OLED مدل SSD1306 با ابعاد ۱۲۸×۳۲
- منوی سه‌گزینه‌ای ساده روی نمایشگر LCD مدل Nokia 5110
- صفحهٔ تنظیمات با چک‌باکس، سوییچ و اسلایدر روشنایی، روی نمایشگر LCD مدل ST7565
- ساعت سگمنت شش‌رقمی با نمایش «12:34:56» روی شیشهٔ سگمنت مدل EDC139
- خوشهٔ نمایشی موتور خودروی برقی، نسخهٔ بزرگ و فشرده
- خوشهٔ نمایشی خودروی برقی، نسخهٔ بزرگ و فشرده
- نمایشگر شارژر خودروی برقی، نسخهٔ بزرگ و فشرده

### شروع سریع

1. برنامه را باز کنید و از صفحهٔ شروع، گزینهٔ ساخت پروژه را انتخاب کنید.
2. گام اول: ماژول ESP32 یا یکی از بوردهای توسعه را انتخاب کنید.
3. گام دوم: نمایشگر را از فهرست انتخاب کنید؛ مشخصات و تصویر آن را ببینید.
4. گام سوم: نام پروژه و پوشهٔ ذخیره را تعیین کنید.
5. ویجت‌ها را از پنل سمت چپ بکشید یا کلیک کنید تا در مرکز نمایشگر قرار بگیرند، سپس در پنل ویژگی‌ها تنظیمشان کنید.
6. با دکمهٔ اجرا صفحه را زنده اجرا کنید و با دکمهٔ خروجی، کد را بگیرید.

### استفاده از کد تولیدشده

1. از منوی «کد» گزینهٔ «خروجی LVGL» را بزنید و پیشوند نمادها و برد خود را انتخاب کنید.
2. خروجی را در یک پوشه بریزید، یا مستقیماً در پوشهٔ پروژهٔ PlatformIO قرار دهید.
3. در پروژهٔ خود مسیر فایل‌های رابط کاربری را به فهرست Include اضافه کنید، فایل تنظیمات LVGL نمونه را کنار پروژه بگذارید و پس از آماده شدن راه‌اندازی LVGL و درایور نمایشگر، تابع راه‌اندازی رابط کاربری را صدا بزنید.
4. حلقهٔ پردازش تایمر LVGL را مثل همیشه اجرا کنید. فایل نمونهٔ برد یک نمونهٔ کامل برای نمایشگر SSD1306 روی I2C است.

---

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
