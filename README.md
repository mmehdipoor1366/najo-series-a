# ساعت خودکار ناژو — سری A

اولین محصول برند **eau**؛ نسخهٔ **۱٫۱٫۱**، رایگان برای Windows 10 و Windows 11.

در بعضی نرم‌افزارها، ساعت و منطقهٔ زمانی دستگاه باید با کشور آی‌پی عمومی هماهنگ باشند. ناژو برای کاهش خطاهای تنظیم دستی و اختلال‌های ناشی از فراموش‌کردن این تنظیم ساخته شده است.

## دانلود

**[دانلود مستقیم آخرین نسخه](https://github.com/mmehdipoor1366/najo-series-a/releases/latest/download/Najo-Series-A.zip)**

فایل دانلودی هر انتشار، بستهٔ `Najo-Series-A.zip` است. جزئیات هر نسخه و آمار دانلود فایل‌ها در [صفحهٔ Releases](https://github.com/mmehdipoor1366/najo-series-a/releases) قرار دارد.

## نصب

1. فایل ZIP را کامل Extract کنید؛ برنامه را از داخل ZIP اجرا نکنید.
2. فایل `SETUP-NAJO-Series-A.cmd` را اجرا کنید.
3. درخواست دسترسی مدیر ویندوز را تأیید کنید.
4. میان‌بر «ساعت خودکار ناژو» روی دسکتاپ ساخته می‌شود و پایش خودکار شروع می‌شود.

## قابلیت‌ها

- بررسی هم‌زمان IP از چند سرویس مستقل HTTPS و تأیید نتیجه با حداقل دو منبع.
- سنجش جداگانهٔ درصد و ثبات IPv4 و IPv6، بدون حذف درصد تأییدشده به‌دلیل تک‌منبعی‌بودن آدرس دیگر.
- حفظ آخرین نتیجهٔ تأییدشده هنگام خطای موقت و نمایش صریح وضعیت تلاش مجدد.
- حفظ تاریخچهٔ پایداری و موقعیت آفلاین هنگام ارتقا، با کنترل هش و راه‌اندازی مجدد پنجرهٔ باز.
- هنگام اتصال VPN: اعمال ساعت و منطقهٔ زمانی متناسب با IP و خاموش‌کردن Location.
- هنگام قطع VPN: روشن‌کردن Location و فعال‌کردن تشخیص خودکار منطقهٔ زمانی ویندوز.
- تشخیص محلی کشور، شهر تقریبی ثبت‌شده برای IP و منطقهٔ زمانی، همراه با نقشهٔ تقریبی شهر.
- اجرای خودکار هنگام ورود به ویندوز و دسترسی به برنامه از طریق آیکون آن.

## حریم خصوصی و سازگاری

- PowerShell 5.1 یا جدیدتر، اینترنت و دسترسی مدیر هنگام نصب لازم است.
- IP عمومی برای سرویس‌های مستقل تشخیص IP ارسال می‌شود. کشور، شهر و منطقهٔ زمانی سپس به‌صورت محلی تعیین می‌شوند و IP برای این مرحله به سرویس موقعیت‌یاب وب ارسال نمی‌شود.
- تاریخچهٔ پایداری فقط هش SHA-256 آی‌پی را ذخیره می‌کند؛ رابط فقط IP پنهان‌شده را نمایش می‌دهد.
- ابزار اختیاری Google Flow تضمین دسترسی حساب یا عبور از محدودیت‌های سرویس نیست.
- این نسخه با Karing و Windows فعلی آزمایش شده است؛ سازگاری با همهٔ VPNها یا نرم‌افزارها تضمین نمی‌شود.
- ناژو ساعت، منطقهٔ زمانی و Location ویندوز را تغییر می‌دهد. نصب‌کننده امضای دیجیتال ندارد و ویندوز ممکن است هشدار ناشناس‌بودن ناشر را نمایش دهد.
- بستهٔ نسخهٔ ۱٫۱٫۱ با Windows Defender بررسی شده و تست واقعی ۱۲ مشاهدهٔ مستقل IP را گذرانده است.

SHA-256 نسخهٔ ۱٫۱٫۱: `8cf9e70c5fe64c24a37cf0a2f3ba20a0bfb4325b1a39b5a46a5dc3d31cb21ddd`

---

# Najo Automatic Time — Series A

The first product from **eau**; **v1.1.1** is free for Windows 10 and Windows 11.

Some applications require the device clock and time zone to match the country of the public IP address. Najo helps reduce manual configuration mistakes and disruptions caused by forgotten settings.

## Download

**[Download the latest version directly](https://github.com/mmehdipoor1366/najo-series-a/releases/latest/download/Najo-Series-A.zip)**

Each release provides `Najo-Series-A.zip`. See [Releases](https://github.com/mmehdipoor1366/najo-series-a/releases) for release notes and per-file download counts.

## Installation

1. Extract the ZIP completely; do not run the app from inside the archive.
2. Run `SETUP-NAJO-Series-A.cmd`.
3. Approve the Windows administrator prompt.
4. The “ساعت خودکار ناژو” desktop shortcut is created and background monitoring starts.

## Features

- Concurrent public-IP checks through independent HTTPS services, with at least two matching sources required.
- Separate IPv4 and IPv6 stability percentages; a single-source secondary address does not erase a confirmed result.
- The last confirmed measurement is preserved during temporary network errors and explicitly marked as retrying.
- Upgrades preserve stability history and offline location, verify history hashes and restart an open application window.
- VPN On applies the IP-derived clock/time zone and turns Location off.
- VPN Off restores Location and automatic Windows time-zone detection.
- Local country, approximate registered-IP city and time-zone lookup, plus an approximate city map.
- Automatic startup at sign-in and easy access through the application icon.

## Privacy and compatibility

- PowerShell 5.1 or later, internet access and administrator approval during installation are required.
- The public IP is sent to independent IP-echo services. Country, city and time-zone resolution then run locally; the IP is not sent to a web geolocation API for this stage.
- Stability history stores only SHA-256 hashes of IP addresses, and the UI displays masked addresses only.
- The optional Google Flow helper does not guarantee account access or bypass service restrictions.
- Tested with Karing on the current Windows system; compatibility with every VPN or application is not guaranteed.
- Najo changes Windows clock, time-zone and Location settings. The installer is not digitally signed, so Windows may show an “Unknown publisher” warning.
- The v1.1.1 package passed Windows Defender scanning and a real twelve-observation independent-IP test.

v1.1.1 SHA-256: `8cf9e70c5fe64c24a37cf0a2f3ba20a0bfb4325b1a39b5a46a5dc3d31cb21ddd`