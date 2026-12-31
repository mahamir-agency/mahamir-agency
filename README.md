<div align="center">

<img src="https://avatars.githubusercontent.com/u/312844111?v=4" width="110" alt="Mahamir Agency logo" />

# Mahamir Agency

**Open-source tools for Persian and English speakers — offline-first utilities, local publishing workflows, and WordPress plugins for Persian → English translation and login. Built to work locally and respect your privacy.**

[![Website](https://img.shields.io/badge/Website-mahamir.com-071A2B)](https://mahamir.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mahamir-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/company/mahamir)
[![Instagram](https://img.shields.io/badge/Instagram-mahamiragency-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/mahamiragency)
[![Email](https://img.shields.io/badge/Email-mahamiragency%40gmail.com-22E5E8)](mailto:mahamiragency@gmail.com)

[English](#english) · [فارسی](#فارسی)

</div>

---

## English

We are a small studio in Yazd, Iran. We build desktop utilities, voice input, publishing tools and WordPress plugins — and we publish the useful parts as open source. Each project states clearly what runs locally, what is optional and what is still a preview.

### Open-source projects

| Project | What it does | Try it | License & checks |
| --- | --- | --- | --- |
| **[MahaKey](https://github.com/mahamir-agency/MahaKey)** | Offline voice typing in Persian & English — Android keyboard + floating Windows dictation widget, powered by TinyASR | [Download preview 1](https://github.com/mahamir-agency/MahaKey/releases/tag/preview-1) (APK + EXE) | [![License](https://img.shields.io/github/license/mahamir-agency/MahaKey)](https://github.com/mahamir-agency/MahaKey/blob/main/LICENSE) |
| **[Mahamir Translate](https://github.com/mahamir-agency/MahamirTranslate)** | Automatic Persian → English translation for WordPress posts, pages and Elementor layouts — segment reuse, glossary, review workflow, SEO and `/en/` routing. Uses Google Gemini or a local Ollama model | [Download v1.2.0](https://github.com/mahamir-agency/MahamirTranslate/releases/latest) (WordPress plugin ZIP) · [Docs](https://github.com/mahamir-agency/MahamirTranslate#readme) | [![Checks](https://img.shields.io/github/actions/workflow/status/mahamir-agency/MahamirTranslate/checks.yml?label=checks)](https://github.com/mahamir-agency/MahamirTranslate/actions) [![License](https://img.shields.io/github/license/mahamir-agency/MahamirTranslate)](https://github.com/mahamir-agency/MahamirTranslate/blob/main/LICENSE) |
| **[MahaLogin](https://github.com/mahamir-agency/MahaLogin)** | Google sign-in and sign-up for WordPress — right-to-left account page, account linking, WooCommerce checkout login and header account control | [Download v1.4.1](https://github.com/mahamir-agency/MahaLogin/releases/latest) (WordPress plugin ZIP) · [Docs](https://github.com/mahamir-agency/MahaLogin#readme) | [![Checks](https://img.shields.io/github/actions/workflow/status/mahamir-agency/MahaLogin/checks.yml?label=checks)](https://github.com/mahamir-agency/MahaLogin/actions) [![License](https://img.shields.io/github/license/mahamir-agency/MahaLogin)](https://github.com/mahamir-agency/MahaLogin/blob/main/LICENSE) |
| **[Mahamir Power](https://github.com/mahamir-agency/MahamirPower)** | Offline Windows battery reminders with configurable thresholds and tray controls | [Build the tray app](https://github.com/mahamir-agency/MahamirPower#build-and-run) | [![Checks](https://img.shields.io/github/actions/workflow/status/mahamir-agency/MahamirPower/checks.yml?label=checks)](https://github.com/mahamir-agency/MahamirPower/actions) [![License](https://img.shields.io/github/license/mahamir-agency/MahamirPower)](https://github.com/mahamir-agency/MahamirPower/blob/main/LICENSE) |
| **[Mahamir Publisher Core](https://github.com/mahamir-agency/MahamirPublisherCore)** | Local SQLite job queue for publishing workflows — retries, scheduling, revision tracking | [Run the demo](https://github.com/mahamir-agency/MahamirPublisherCore#develop) with simulated jobs | [![Checks](https://img.shields.io/github/actions/workflow/status/mahamir-agency/MahamirPublisherCore/checks.yml?label=checks)](https://github.com/mahamir-agency/MahamirPublisherCore/actions) [![License](https://img.shields.io/github/license/mahamir-agency/MahamirPublisherCore)](https://github.com/mahamir-agency/MahamirPublisherCore/blob/main/LICENSE) |

### How we work

- **Local first.** Offline tools work in airplane mode. Network features are opt-in, documented and HTTPS-only. API keys are encrypted at rest and never written to logs.
- **Honest status.** Previews are labeled as previews. What is not tested on a real device or site is stated in each repository, not hidden.
- **Bilingual by default.** English and Persian guides, RTL support, and issue trackers where you can write in either language.
- **Reviewable releases.** Releases include SHA-256 checksums or source tags and a plain-language changelog. CI runs on every push.

### Licenses, fonts and release signatures

- **Code license per repository.** WordPress plugins are GPL-2.0-or-later. This profile and the tools are Apache-2.0 unless their LICENSE says otherwise.
- **Fonts are not redistributed.** IranYekan is a commercial font and is not included in any repository. Our sites load it from their own server; no repository includes font files, and the plugins use the site font.
- **Brand assets.** The Mahamir name and logo are not covered by the code license; forks should replace them. The trademark registration is in progress, so we do not use the ® symbol.
- **Release signatures.** Every release asset ships with a SHA-256 checksum (`SHA256SUMS.txt`) built from the tagged commit. Signed distributions use a detached signature whose public key fingerprint is listed in the [full assets policy](https://github.com/mahamir-agency/.github/blob/main/ASSETS.md).

Beyond open source, we build WordPress and WooCommerce sites, mobile apps and AI-assisted workflows for clients — see [mahamir.com](https://mahamir.com) and our [agency overview](https://github.com/mahamir-agency/mahamiragency-oss).

### Get involved

Found a bug or have an idea? Open an issue in the relevant repository — English or Persian, both welcome. Device-test reports for MahaKey and WordPress compatibility reports for Mahamir Translate are especially valuable right now.

---

## فارسی

<div dir="rtl" lang="fa">

ما یک استودیوی کوچک در یزد هستیم. ابزارهای دسکتاپ، ورودی صوتی، ابزارهای انتشار و افزونه‌های وردپرس (ترجمه و ورود کاربر) می‌سازیم و بخش‌های کاربردی را به‌صورت متن‌باز منتشر می‌کنیم. هر پروژه روشن می‌گوید چه چیزی روی دستگاه خودتان اجرا می‌شود، چه چیزی اختیاری است و چه چیزی هنوز پیش‌نمایش است.

### پروژه‌های متن‌باز

| پروژه | کارکرد | شروع |
| --- | --- | --- |
| **[مهاکی (MahaKey)](https://github.com/mahamir-agency/MahaKey)** | تایپ صوتی آفلاین فارسی و انگلیسی — کیبورد اندروید + ویجت شناور دیکته در ویندوز، با موتور TinyASR | [دانلود پیش‌نمایش ۱](https://github.com/mahamir-agency/MahaKey/releases/tag/preview-1) (APK + EXE) · [راهنمای فارسی](https://github.com/mahamir-agency/MahaKey/blob/main/README.fa.md) |
| **[مهامیر ترجمه (Mahamir Translate)](https://github.com/mahamir-agency/MahamirTranslate)** | ترجمهٔ خودکار فارسی ← انگلیسی نوشته‌ها، برگه‌ها و صفحات المنتور وردپرس — بازاستفاده بخش‌به‌بخش، واژه‌نامه، بازبینی، سئو و مسیر `/en/`. با گوگل جمینای یا مدل محلی Ollama | [دانلود نسخهٔ ۱٫۲٫۰](https://github.com/mahamir-agency/MahamirTranslate/releases/latest) (افزونه وردپرس) · [راهنمای فارسی](https://github.com/mahamir-agency/MahamirTranslate/blob/main/README.fa.md) |
| **[مهالاگین (MahaLogin)](https://github.com/mahamir-agency/MahaLogin)** | ورود و ثبت‌نام با گوگل برای وردپرس — برگهٔ حساب راست‌چین، اتصال حساب، ورود در تسویه‌حساب ووکامرس و دکمهٔ حساب در هدر | [دانلود نسخهٔ ۱٫۴٫۱](https://github.com/mahamir-agency/MahaLogin/releases/latest) (افزونه وردپرس) · [راهنمای فارسی](https://github.com/mahamir-agency/MahaLogin/blob/main/README.fa.md) |
| **[هستهٔ انتشار مهامیر](https://github.com/mahamir-agency/MahamirPublisherCore)** | صف کار محلی SQLite برای جریان‌های انتشار — تلاش مجدد، زمان‌بندی، پیگیری نسخه | [اجرای دمو](https://github.com/mahamir-agency/MahamirPublisherCore/blob/main/README.fa.md) با کارهای شبیه‌سازی‌شده |
| **[مهامیر پاور](https://github.com/mahamir-agency/MahamirPower)** | هشدار باتری ویندوز به‌صورت آفلاین با آستانه‌های قابل تنظیم و کنترل از tray | [ساخت اپ](https://github.com/mahamir-agency/MahamirPower/blob/main/README.fa.md) |

### اصول ما

- **اول محلی.** ابزارهای آفلاین در حالت هواپیما کار می‌کنند. قابلیت‌های شبکه اختیاری، مستند و فقط HTTPS هستند. کلید API رمزنگاری‌شده ذخیره می‌شود و هرگز در لاگ نوشته نمی‌شود.
- **وضعیت صادقانه.** پیش‌نمایش‌ها برچسب پیش‌نمایش دارند. هرچه روی دستگاه یا سایت واقعی آزمایش نشده، در همان مخزن صریح نوشته شده است.
- **دوزبانه از پایه.** راهنمای فارسی و انگلیسی، پشتیبانی RTL و امکان گزارش ایراد به هر دو زبان.
- **انتشارهای قابل بازبینی.** هر انتشار چک‌سام SHA-256 یا تگ سورس و تاریخچهٔ تغییرات به زبان ساده دارد. CI روی هر push اجرا می‌شود.

### مجوزها، فونت‌ها و امضای انتشارها

- **مجوز کد هر مخزن.** افزونه‌های وردپرس GPL-2.0-or-later هستند. این پروفایل و ابزارها Apache-2.0 هستند مگر این‌که فایل LICENSE خودشان چیز دیگری بگوید.
- **فونت‌ها توزیع نمی‌شوند.** ایران‌یکان فونت تجاری است و در هیچ مخزنی نیست. سایت‌های ما آن را از سرور خودشان بارگذاری می‌کنند؛ هیچ مخزنی فایل فونت ندارد و افزونه‌ها از فونت سایت استفاده می‌کنند.
- **دارایی‌های برند.** نام و لوگوی مهامیر مشمول مجوز کد نیست؛ کپی‌های تغییر‌یافته باید آن‌ها را عوض کنند. ثبت علامت تجاری در جریان است، برای همین از ® استفاده نمی‌کنیم.
- **امضای انتشارها.** هر فایل انتشار چک‌سام SHA-256 (`SHA256SUMS.txt`) دارد و از کامیت تگ‌شده ساخته می‌شود. برای انتشار امضادار، امضای جداگانه با کلید عمومی ثبت‌شده در [سیاست کامل دارایی‌ها](https://github.com/mahamir-agency/.github/blob/main/ASSETS.md) استفاده می‌شود.

برای گزارش ایراد یا پیشنهاد، در بخش Issues همان پروژه بنویسید — فارسی یا انگلیسی. گزارش‌های آزمون روی دستگاه واقعی برای مهاکی و گزارش سازگاری وردپرس برای مهامیر ترجمه و مهالاگین الان از همه ارزشمندترند.

</div>

---

<div align="center">

[Website](https://mahamir.com) · [LinkedIn](https://www.linkedin.com/company/mahamir) · [Instagram](https://www.instagram.com/mahamiragency) · [Email](mailto:mahamiragency@gmail.com)

</div>
