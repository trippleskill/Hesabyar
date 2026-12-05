# حساب‌یار | Hesabyar

**مدیریت ساده حساب‌ها، سفارش‌ها، کارها و دخل‌وخرج بانک — به‌صورت محلی روی ویندوز**  
A lightweight local Windows workspace for orders, receivables, payables, tasks, and bank-ledger tracking.

**Windows 10/11 (64-bit)** · **Portable** · **Local encrypted storage** · **Public beta**

### [⬇ دانلود حساب‌یار / Download for Windows](https://github.com/trippleskill/Hesabyar/releases)

> **نسخه آزمایشی / Public beta:** این برنامه هنوز ممیزی مستقل امنیتی و آزمون جامع روی سخت‌افزار واقعی را نگذرانده است. پیش از هر ارتقا بکاپ جداگانه تهیه کنید.  
> This is a beta release. Keep an external backup; it has not received an independent security audit.

## نمای نرم‌افزار | Screenshots

**سفارش‌ها و رنگ‌بندی پرونده‌ها / Orders & custom colors**

![نمای آزمایشی کارت‌ها](docs/screenshots/orders-demo.png)

**بانک و دخل‌وخرج / Bank ledger**

![نمای آزمایشی بخش بانک](docs/screenshots/bank-demo.png)

**انتخاب رنگ پرونده / Card color selection**

![پنجره تنظیم رنگ](docs/screenshots/palette-demo.png)

*همه تصاویر با داده‌های ساختگی تهیه شده‌اند. / All screenshots use synthetic demo data.*

## امکانات | Features

- **حساب‌ها:** بدهی و طلب، تراکنش‌های متعدد، واریزی، وضعیت تسویه و بایگانی
- **سفارش‌ها:** فاکتور، رسید، پرداخت تأییدشده/در انتظار بررسی و مانده سفارش
- **بانک:** چند حساب، موجودی، هزینه‌های روزمره، دریافت و انتقال داخلی
- **کارهای من:** تسک مرتبط با پرونده، اولویت و سررسید
- **پرونده‌ها:** گفت‌وگو، یادداشت، عکس و PDF، رنگ دلخواه و جست‌وجو
- **اطلاعات:** ذخیره رمزگذاری‌شده محلی، بکاپ و بازیابی، زباله‌دان
- **زبان‌ها:** فارسی، English، العربية، Русский و 简体中文 (برخی متن‌های فرعی ممکن است هنوز ترجمه کامل نداشته باشند)

## نصب و به‌روزرسانی | Install & Update

1. از قسمت **[Releases](https://github.com/trippleskill/Hesabyar/releases)** فایل ZIP ویندوز را دریافت کنید؛ **Source code (zip)** خودکار GitHub فایل قابل اجرای ویندوز نیست.
2. ZIP را کامل استخراج کنید و `Hesabyar.exe` را از یک پوشه ثابت اجرا کنید.
3. در اولین اجرا رمز ایجاد کنید. رابط در مرورگر Edge یا Chrome باز می‌شود.
4. **برای ارتقا:** برنامه را کاملاً ببندید، از پوشه موجود بکاپ بگیرید و فقط `Hesabyar.exe` را جایگزین کنید. هرگز `Data` و `Backups` را پاک نکنید.

**English:** Download the Windows ZIP from Releases, extract it, and run `Hesabyar.exe`. The application opens in a browser on your local PC. Before updating, back up your installation, close Hesabyar, and replace only the executable. Keep the existing `Data/` and `Backups/` folders.

## نکات امنیتی | Data & Security

- نرم‌افزار برای استفاده محلی طراحی شده و به حساب بانکی واقعی متصل نمی‌شود.
- اطلاعات مالی و رسیدها در `Data/` رمزگذاری می‌شوند. بکاپ‌ها در `Backups/` کنار برنامه‌اند؛ از آن‌ها روی یک درایو جدا هم نسخه نگه دارید.
- **هرگز** پوشه‌های `Data/` و `Backups/`، فایل `vault.json`، رمز عبور یا اسناد مشتری را در مخزن عمومی منتشر نکنید.
- این نرم‌افزار جایگزین سامانه حسابداری رسمی/حسابرسی نیست و هیچ تضمینی در برابر همه خرابی‌های سخت‌افزاری وجود ندارد.
- جزئیات بیشتر: [SECURITY.md](SECURITY.md).

## آخرین اصلاحات | What's new

نسخه **v1.0.1-beta**: اعمال صحیح رنگ‌های انتخابی کارت‌ها، دکمه‌های خوانای بخش بانک، اصلاح چند رنگ CSS نامعتبر؛ بدون تغییر در قالب ذخیره‌سازی و رمزگذاری. [تاریخچه تغییرات](CHANGELOG.md)

> **Source code note:** The GitHub-generated source archives represent files committed to this repository; they are not a complete rebuildable Windows application unless the backend/launcher source is also published. The Windows application is distributed under **Releases**. No open-source software license is declared at present.
