<p align="center"><strong>مدیریت ساده حساب‌ها، سفارش‌ها، کارها و بانک — روی ویندوز شما</strong><br>
A lightweight local workspace for accounts, orders, tasks, and bank-ledger tracking.</p>

<p align="center">
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?style=flat-square&logo=windows" />
  <img alt="64-bit" src="https://img.shields.io/badge/Platform-x64-536271?style=flat-square" />
  <img alt="Beta" src="https://img.shields.io/badge/Status-Public%20Beta-D18B35?style=flat-square" />
  <img alt="Local data" src="https://img.shields.io/badge/Data-Local%20%26%20encrypted-21796B?style=flat-square" />
</p>

<p align="center">
<a href="https://github.com/trippleskill/Hesabyar/releases/tag/v1.0.0-beta"><strong>⬇️ دانلود نسخه ویندوز / Download for Windows</strong></a>
&nbsp;·&nbsp;
<a href="#fa-guide">راهنمای فارسی</a>
&nbsp;·&nbsp;
<a href="#en-guide">English guide</a>
</p>

> [!IMPORTANT]
> **Public beta / نسخه آزمایشی:** Hesabyar is distributed as a Windows executable. It has not undergone an independent security audit. **Back up your data before upgrading or relying on it for important financial records.**
>
> حساب‌یار فعلاً نسخه آزمایشی است و ممیزی امنیتی مستقل ندارد. پیش از استفاده با اطلاعات مهم یا نصب نسخه جدید، نسخه پشتیبان تهیه کنید.

## 🖥️ نمای برنامه | Screenshots

> تصاویر زیر از محیط آزمایشی با داده‌های نمونه تهیه شده‌اند و ممکن است جزئیات ظاهری در نسخه‌های مختلف کمی تفاوت داشته باشد.  
> Screenshots use illustrative demo records, not real customer data.

**سفارش‌ها و مانده‌ها · Orders and balances**

![Hesabyar orders dashboard showing example balances, status filters and cards](docs/screenshots/orders-demo.png)

**تاریخچه پرونده · Case history, receipts and notes**

![Hesabyar two-column case history with example invoices, payments and messages](docs/screenshots/case-history-demo.png)

<details>
<summary><strong>نمایش تنظیمات و رنگ‌بندی / View settings and themes</strong></summary>

![Hesabyar personal settings and interface color choices](docs/screenshots/settings-demo.png)

</details>

---

<a id="fa-guide"></a>
## 🇮🇷 راهنمای فارسی

**حساب‌یار چیست؟**  
حساب‌یار یک نرم‌افزار شخصی و قابل‌حمل برای مدیریت امور روزمره یک فروشگاه کوچک یا کسب‌وکار است. پرونده مشتری‌ها، حساب‌ها، واریزی‌ها، فاکتورها، رسیدها، کارهای پیگیری و دخل‌وخرج بانک را در یک محیط جمع‌وجور نگه می‌دارد. برنامه روی رایانه شما اجرا می‌شود و رابط آن در مرورگر محلی باز می‌شود؛ به هاست یا حساب کاربری آنلاین نیاز ندارد.

### امکانات

- **حساب‌ها:** بدهی و طلب، گردش پرداخت و دریافت، مانده پرونده و بایگانی.
- **سفارش‌ها:** فاکتور، وضعیت ارسال فاکتور، ثبت و تأیید واریزی و نمایش مبلغ باقی‌مانده.
- **کارهای من:** اولویت‌های فوری، مهم و عادی، موعد، یادآوری و پیوند مستقیم هر کار به پرونده مربوط.
- **پیام و مستندات:** یادداشت‌های پرونده، تصویر رسید، PDF، پیش‌نمایش و رنگ‌بندی رویدادها.
- **بانک (دفتر دستی):** تعریف چند حساب، ثبت درآمد و هزینه، انتقال بین حساب‌ها و مشاهده مانده. این قسمت به سامانه بانکی واقعی متصل نیست.
- **مدیریت اطلاعات:** جست‌وجو، فیلتر، بایگانی، زباله‌دان، ذخیره محلی رمزگذاری‌شده و بکاپ/بازیابی.
- **شخصی‌سازی:** نام فروشگاه، رنگ پنل، متن‌های آماده و زبان‌های فارسی، انگلیسی، عربی، روسی و چینی (پوشش ترجمه در بعضی بخش‌ها هنوز کامل نیست).

### دانلود و اجرای اولیه

1. از صفحه [انتشار نسخه آزمایشی](https://github.com/trippleskill/Hesabyar/releases/tag/v1.0.0-beta)، فایل `Hesabyar_Public_GitHub_Windows_x64.zip` را دریافت کنید.
2. فایل ZIP را با **Extract All** از حالت فشرده خارج کنید. برنامه را مستقیم از داخل ZIP اجرا نکنید.
3. پوشه برنامه را در یک مسیر ثابت با دسترسی نوشتن قرار دهید؛ مثلاً پوشه Documents، نه `Program Files`.
4. روی `Hesabyar.exe` دوبار کلیک کنید. برنامه محیط خود را در مرورگر باز می‌کند.
5. در اولین اجرا یک رمز قوی و اختصاصی تعریف کنید.

در کنار فایل اجرایی، پوشه‌های `Data/` برای اطلاعات و `Backups/` برای نسخه‌های پشتیبان ساخته می‌شوند. **اطلاعات و رسیدها داخل ZIP عمومی GitHub قرار ندارند.**

### ارتقای امن به نسخه جدید

1. از تنظیمات حساب‌یار **یک بکاپ بگیرید** و نسخه‌ای را روی فلش یا درایو دیگری ذخیره کنید.
2. از کل پوشه فعلی حساب‌یار یک کپی نگه دارید.
3. برنامه را کاملاً ببندید؛ اگر لازم شد، پردازش `Hesabyar.exe` را در Task Manager پایان دهید.
4. **فقط `Hesabyar.exe` را جایگزین کنید.** هرگز پوشه‌های `Data/` و `Backups/` را پاک یا بازنویسی نکنید.
5. پس از ورود، چند پرونده، تراکنش، تصویر و رسید قدیمی را بررسی کنید.

### امنیت و محدودیت‌ها

- اطلاعات برنامه به‌صورت محلی و رمزگذاری‌شده نگهداری می‌شوند؛ بااین‌حال **هیچ راهکاری بدون ریسک نیست**.
- بکاپ روی همان هارد در برابر خرابی هارد کافی نیست؛ دست‌کم یک بکاپ در محل دیگری داشته باشید.
- رمز دوم، CVV2، PIN و سایر اسرار بانکی را در متن‌های آماده یا یادداشت‌ها نگه ندارید.
- دفتر بانک، **ثبت دستی** است؛ اتصال مستقیم به بانک یا تأیید خودکار تراکنش بانکی ندارد.
- اجرای فایل نهایی روی همه نسخه‌های ویندوز و ارزیابی نفوذ امنیتی توسط شخص ثالث هنوز به‌طور کامل انجام نشده است.
- برخی فونت‌ها ممکن است هنگام دسترسی به اینترنت از Google Fonts بارگذاری شوند. عملکرد اصلی برنامه وابسته به سرویس حسابداری ابری نیست.

برای گزارش اشکال بدون اطلاعات محرمانه از [Issues](https://github.com/trippleskill/Hesabyar/issues) استفاده کنید؛ برای موارد حساس، راهنمای [SECURITY.md](SECURITY.md) را بخوانید. **رمز، تصویر رسید واقعی، شماره حساب، نام یا شماره تماس مشتری را در Issue عمومی قرار ندهید.**

---

<a id="en-guide"></a>
## 🇬🇧 English guide

**What is Hesabyar?**  
Hesabyar is a lightweight, portable workspace for day-to-day operations of a small business. Manage supplier accounts, customer orders, invoices, payment checks, follow-up tasks, receipts, and a manual bank ledger in one place. The application runs locally on your PC and opens its interface in your browser—no cloud account or web hosting required.

### Features

- **Accounts:** Track amounts owed and receivable, payments, balances, settlements and archives.
- **Orders:** Register invoices, mark invoice delivery status, record customer payments and verify pending deposits.
- **Tasks:** Prioritize urgent, important and normal work, set due dates, and open linked records directly.
- **History and attachments:** Notes, receipt images, PDF files, previews and per-entry colors.
- **Manual bank ledger:** Multiple accounts, opening balances, income, expenses and transfers. **No live banking integration.**
- **Data management:** Search, filters, archive, recycle bin, encrypted local storage, backup and restore.
- **Personalization:** Store title, accent colors, saved messages and five interface languages (some translations remain incomplete).

### Installation — Windows 10/11 (64-bit)

1. Download `Hesabyar_Public_GitHub_Windows_x64.zip` from the [latest published beta release](https://github.com/trippleskill/Hesabyar/releases/tag/v1.0.0-beta).
2. Extract the ZIP. **Do not run the executable from inside the ZIP.**
3. Place the extracted application folder somewhere writable, e.g. Documents, rather than Program Files.
4. Launch `Hesabyar.exe`. Its local interface opens in a browser.
5. Choose a strong, unique password on first launch.

Your records and local backups are created beside the executable in `Data/` and `Backups/`. Those folders are **not included** in the public download.

### Updating without losing records

1. Export a backup and keep a copy on a separate drive.
2. Back up the entire current Hesabyar directory.
3. Fully exit Hesabyar, including any remaining `Hesabyar.exe` process.
4. Replace **only** `Hesabyar.exe`; preserve `Data/` and `Backups/` exactly as they are.
5. Reopen the app and verify a few existing records and attachments.

### Privacy, security, and limitations

- Records are stored locally in encrypted form, but **no software can guarantee zero risk of data loss**.
- Keep an off-device backup; local backups alone will not survive every hardware failure.
- Never place customer data, passwords, PINs, CVV2, or other sensitive banking credentials in public repositories or issues.
- The bank section is a manual ledger and is **not connected to banks or payment gateways**.
- This beta has **not** undergone a complete independent security assessment or exhaustive compatibility testing on real Windows machines.
- Some interface fonts may load from Google Fonts when online; core record-keeping does not require an online account.

To report non-sensitive bugs, use [GitHub Issues](https://github.com/trippleskill/Hesabyar/issues). For sensitive concerns, see [SECURITY.md](SECURITY.md). Please do not attach real customer files or secrets to public issues.

---

## ℹ️ Distribution and license / انتشار و مجوز

This repository currently distributes a **Windows binary release**. GitHub’s automatically generated “Source code (zip)” files contain only what is committed to this repository; they **do not contain the full native executable source** unless it is published separately.

این مخزن فعلاً فایل اجرایی ویندوز را منتشر می‌کند. فایل‌های خودکار `Source code` در GitHub به معنی انتشار سورس کامل نرم‌افزار نیستند. **تا زمان انتخاب و انتشار مجوز، حق استفاده مجدد از کد یا بازتوزیع با مجوز متن‌باز اعلام نشده است.**

**Release:** [`v1.0.0-beta`](https://github.com/trippleskill/Hesabyar/releases/tag/v1.0.0-beta) · **Platform:** Windows 10/11 x64 · **Status:** Public beta
