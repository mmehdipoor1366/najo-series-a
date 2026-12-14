# ساعت خودکار ناژو — سری A

اولین محصول برند **eau**؛ نسخهٔ ۱، رایگان برای Windows 10 و Windows 11.

در بعضی نرم‌افزارها، ساعت و منطقهٔ زمانی دستگاه باید با کشور آی‌پی هماهنگ باشد. ناژو برای کاهش خطاهای تنظیم دستی و اختلال‌ها یا خسارت‌های احتمالی ناشی از فراموش‌کردن این تنظیم ساخته شده است.

## دانلود

**[دانلود مستقیم ساعت خودکار ناژو — نسخهٔ ۱](https://github.com/mmehdipoor1366/najo-series-a/releases/latest/download/Najo-Series-A.zip)**

تنها فایل دانلودی انتشار، بستهٔ `Najo-Series-A.zip` است.

## روش نصب

1. فایل ZIP را کامل Extract کنید؛ برنامه را از داخل خود ZIP اجرا نکنید.
2. فایل `SETUP-NAJO-Series-A.cmd` را اجرا کنید.
3. درخواست دسترسی مدیر ویندوز را تأیید کنید.
4. میان‌بر «ساعت خودکار ناژو» روی دسکتاپ ساخته می‌شود و پایش خودکار شروع می‌شود.

## عملکرد

- هنگام تشخیص VPN: کشور آی‌پی بررسی می‌شود، ساعت و منطقهٔ زمانی ویندوز تنظیم می‌شوند و Location خاموش می‌شود.
- پس از قطع VPN: Location روشن و تنظیم خودکار منطقهٔ زمانی ویندوز فعال می‌شود.
- برنامه هنگام ورود به ویندوز اجرا می‌شود و وضعیت آن از طریق آیکون برنامه قابل مشاهده است.
- برای حذف، فایل `Uninstall-Najo.cmd` داخل بسته را اجرا کنید.

## سازگاری و حریم خصوصی

- PowerShell 5.1 یا جدیدتر، اتصال اینترنت و دسترسی مدیر هنگام نصب لازم است.
- این نسخه با پروکسی سیستم Karing آزمایش شده است؛ سازگاری با همهٔ VPNها یا همهٔ نرم‌افزارها تضمین نمی‌شود. ابتدا روی سیستم خود آزمایش کنید.
- برای تشخیص کشور و منطقهٔ زمانی، آی‌پی عمومی دستگاه به `ipwho.is` و در صورت خطا به `ipinfo.io` ارسال می‌شود.
- برنامه تنظیمات ساعت، منطقهٔ زمانی و Location ویندوز را تغییر می‌دهد؛ پیش از نصب این مورد را بپذیرید.
- بسته با Windows Defender بررسی شده و تست‌های سلامت نصب و رابط را گذرانده است؛ اما فایل نصب امضای دیجیتال ندارد و ویندوز ممکن است هشدار ناشناس‌بودن ناشر را نمایش دهد.

---

# Najo Automatic Time — Series A

The first product from **eau**; Version 1 is free for Windows 10 and Windows 11.

Some applications require the device clock and time zone to match the country of the public IP address. Najo helps reduce manual configuration mistakes and potential errors, disruptions, or financial losses caused by forgetting these settings.

## Download

**[Download Najo Automatic Time — Version 1](https://github.com/mmehdipoor1366/najo-series-a/releases/latest/download/Najo-Series-A.zip)**

The only downloadable release file is `Najo-Series-A.zip`.

## Installation

1. Extract the ZIP file completely; do not run the application from inside the ZIP archive.
2. Run `SETUP-NAJO-Series-A.cmd`.
3. Approve the Windows administrator prompt.
4. A “ساعت خودکار ناژو” shortcut will appear on the desktop and background monitoring will start.

## How it works

- When a supported VPN connection is detected, Najo checks the country of the public IP address, sets the Windows clock and time zone accordingly, and turns off Location.
- When the VPN is disconnected, Location is turned on and automatic Windows time-zone detection is enabled.
- Najo starts when you sign in to Windows, and its status can be viewed through the application icon.
- To remove it, run `Uninstall-Najo.cmd` included in the package.

## Compatibility and privacy

- PowerShell 5.1 or later, an internet connection, and administrator access during installation are required.
- This version has been tested with the Karing system proxy. Compatibility with every VPN or application is not guaranteed; test it on your own system first.
- To determine the country and time zone, the device's public IP address is sent to `ipwho.is`, or to `ipinfo.io` if the first provider fails.
- Najo changes Windows clock, time-zone, and Location settings. Install it only if you accept these changes.
- The package has passed Windows Defender scanning and installation/UI health checks. The installer is not digitally signed, so Windows may display an “Unknown publisher” warning.
