# ساعت خودکار ناژو — سری A

اولین محصول برند **eau**؛ نسخهٔ ۱٫۱، رایگان برای Windows 10 و Windows 11.

در بعضی نرم‌افزارها، ساعت و منطقهٔ زمانی دستگاه باید با کشور آی‌پی هماهنگ باشد. ناژو برای کاهش خطاهای تنظیم دستی و اختلال‌ها یا خسارت‌های احتمالی ناشی از فراموش‌کردن این تنظیم ساخته شده است.

## دانلود

**[دانلود مستقیم ساعت خودکار ناژو — نسخهٔ ۱٫۱](https://github.com/mmehdipoor1366/najo-series-a/releases/latest/download/Najo-Series-A.zip)**

تنها فایل دانلودی انتشار، بستهٔ `Najo-Series-A.zip` است.

## روش نصب

1. فایل ZIP را کامل Extract کنید؛ برنامه را از داخل خود ZIP اجرا نکنید.
2. فایل `SETUP-NAJO-Series-A.cmd` را اجرا کنید.
3. درخواست دسترسی مدیر ویندوز را تأیید کنید.
4. میان‌بر «ساعت خودکار ناژو» روی دسکتاپ ساخته می‌شود و پایش خودکار شروع می‌شود.

## عملکرد و پایداری آی‌پی

- هنگام تشخیص VPN: کشور آی‌پی بررسی می‌شود، ساعت و منطقهٔ زمانی ویندوز تنظیم می‌شوند و Location خاموش می‌شود.
- پس از قطع VPN: Location روشن و تنظیم خودکار منطقهٔ زمانی ویندوز فعال می‌شود.
- در حالت VPN، نمونه‌برداری از `ipdata.free` هر ۲ دقیقه و هنگام تغییر VPN یا بررسی دستی انجام می‌شود.
- درصد پایداری، نسبت انتقال‌های بدون تغییر آی‌پی بین نمونه‌های متوالی در حداکثر ۳۰ نمونهٔ اخیر همان کشور و حالت VPN است. فلش روند، کم یا زیاد شدن درصد را نسبت به نمونهٔ قبلی نشان می‌دهد.
- با کمتر از ۳ نمونه، وضعیت «در حال جمع‌آوری نمونه» است و درصدی نمایش داده نمی‌شود. عنوان «آی‌پی پایدار در نمونه‌های اخیر» پس از حداقل ۱۰ نمونهٔ متوالی با آی‌پی یکسان ظاهر می‌شود.
- این درصد معیار سرعت یا کیفیت کلی VPN نیست و ثابت‌بودن دائمی آی‌پی را تضمین نمی‌کند؛ فقط نتیجهٔ نمونه‌های واقعی اخیر را گزارش می‌کند.
- برنامه هنگام ورود به ویندوز اجرا می‌شود و وضعیت آن از طریق آیکون برنامه قابل مشاهده است.
- برای حذف، فایل `Uninstall-Najo.cmd` داخل بسته را اجرا کنید.

## سازگاری و حریم خصوصی

- PowerShell 5.1 یا جدیدتر، اتصال اینترنت و دسترسی مدیر هنگام نصب لازم است.
- این نسخه با پروکسی سیستم Karing آزمایش شده است؛ سازگاری با همهٔ VPNها یا همهٔ نرم‌افزارها تضمین نمی‌شود. ابتدا روی سیستم خود آزمایش کنید.
- برای تشخیص کشور و منطقهٔ زمانی، درخواست به `ipdata.free` ارسال می‌شود و آی‌پی عمومی دستگاه در دسترس این سرویس قرار می‌گیرد. سرویس جایگزین دیگری استفاده نمی‌شود.
- تاریخچهٔ محلی فقط شامل هش SHA-256 آی‌پی، زمان نمونه، کشور و حالت اتصال است؛ آی‌پی کامل در تاریخچه ذخیره نمی‌شود و رابط فقط بخشی از آن را نمایش می‌دهد.
- سهمیهٔ رایگان ipdata محدود است و ممکن است تغییر کند؛ در زمان انتشار این نسخه، سقف آن ۱٬۰۰۰ درخواست در روز اعلام شده است. اگر سهمیه تمام شود و منطقهٔ زمانی بازگردانده نشود، پایش آی‌پی ادامه می‌یابد ولی منطقهٔ زمانی جدیدی از آن پاسخ اعمال نمی‌شود. [شرایط سرویس رایگان ipdata](https://ipdata.co/free)
- برنامه تنظیمات ساعت، منطقهٔ زمانی و Location ویندوز را تغییر می‌دهد؛ پیش از نصب این مورد را بپذیرید.
- بسته با Windows Defender بررسی شده و تست‌های سلامت نصب و رابط را گذرانده است؛ اما فایل نصب امضای دیجیتال ندارد و ویندوز ممکن است هشدار ناشناس‌بودن ناشر را نمایش دهد.

[IP data by ipdata.co](https://ipdata.co/)

---

# Najo Automatic Time — Series A

The first product from **eau**; Version 1.1 is free for Windows 10 and Windows 11.

Some applications require the device clock and time zone to match the country of the public IP address. Najo helps reduce manual configuration mistakes and potential errors, disruptions, or financial losses caused by forgetting these settings.

## Download

**[Download Najo Automatic Time — Version 1.1](https://github.com/mmehdipoor1366/najo-series-a/releases/latest/download/Najo-Series-A.zip)**

The only downloadable release file is `Najo-Series-A.zip`.

## Installation

1. Extract the ZIP file completely; do not run the application from inside the ZIP archive.
2. Run `SETUP-NAJO-Series-A.cmd`.
3. Approve the Windows administrator prompt.
4. A “ساعت خودکار ناژو” shortcut will appear on the desktop and background monitoring will start.

## How it works and IP stability

- When a supported VPN connection is detected, Najo checks the country of the public IP address, sets the Windows clock and time zone accordingly, and turns off Location.
- When the VPN is disconnected, Location is turned on and automatic Windows time-zone detection is enabled.
- While the VPN is connected, Najo samples `ipdata.free` every 2 minutes and whenever the VPN state changes or a manual check is requested.
- The stability percentage is the proportion of consecutive samples with the same IP address across up to 30 recent samples for the current country and VPN mode. The trend arrow shows whether the percentage rose or fell since the preceding sample.
- With fewer than 3 samples, the app displays “Collecting” and no percentage. “Stable in recent samples” appears only after at least 10 consecutive observations of the same IP address.
- This percentage does not measure overall VPN speed or quality and does not guarantee a permanently static IP address; it only reports recent observed samples.
- Najo starts when you sign in to Windows, and its status can be viewed through the application icon.
- To remove it, run `Uninstall-Najo.cmd` included in the package.

## Compatibility and privacy

- PowerShell 5.1 or later, an internet connection, and administrator access during installation are required.
- This version has been tested with the Karing system proxy. Compatibility with every VPN or application is not guaranteed; test it on your own system first.
- To determine the country and time zone, Najo sends a request to `ipdata.free`, which receives the device's public IP address. No alternative IP-data provider is used.
- Local history stores only a SHA-256 hash of the IP address, the sample time, country, and connection mode. The complete IP address is not saved in the history, and the interface displays only a masked address.
- ipdata's free quota is limited and may change; at this release, the stated limit is 1,000 requests per day. If the quota is exhausted and the response omits the time zone, IP monitoring continues but no new time zone is applied from that response. [ipdata free service terms](https://ipdata.co/free)
- Najo changes Windows clock, time-zone, and Location settings. Install it only if you accept these changes.
- The package has passed Windows Defender scanning and installation/UI health checks. The installer is not digitally signed, so Windows may display an “Unknown publisher” warning.

[IP data by ipdata.co](https://ipdata.co/)
