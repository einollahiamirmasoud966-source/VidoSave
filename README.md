# VidoSave

## فارسی

اپلیکیشن اندرویدی دانلود ویدیو، بدون نیاز به سرور و کاملاً رایگان؛ استخراج لینک روی خود گوشی انجام می‌شود.

### تاریخچه نسخه‌ها
- **نسخه ۱.۰** (۲۷ دسامبر ۲۰۲۶) — `vidosave-debug.apk` (حدود ۲۳ مگابایت): لینک‌های مستقیم مدیا بدون سرور دانلود می‌شوند؛ برای پلتفرم‌هایی مثل یوتیوب و اینستاگرام در این نسخه باید یک سرویس استخراج (Extraction Service) در تنظیمات وارد می‌شد.
- **نسخه ۱.۱** (۲۷ دسامبر ۲۰۲۶) — `vidosave-v1.1-debug.apk` (حدود ۴۲ مگابایت، فقط arm64): yt-dlp داخل خود اپ قرار گرفت؛ اگر آدرس سرویس استخراج خالی باشد، استخراج روی گوشی انجام می‌شود. یوتیوب در این نسخه به 360p به‌همراه صدا محدود بود.
- **نسخه ۱.۲** (۲۷ دسامبر ۲۰۲۶) — `vidosave-v1.2-debug.apk` (حدود ۷۶ مگابایت، فقط arm64): ffmpeg هم داخل اپ آمد تا ویدیو و صدای جدا روی گوشی ادغام شوند و سقف 360p برداشته شود؛ برای ویدیوهای معمول یوتیوب کیفیت‌های 480p تا 1080p انتظار می‌رود.
- **بک‌اند پشتیبان** — `vidosave-backend.zip` (۱۴ کیلوبایت): یک بک‌اند yt-dlp که ساخته و تست شد ولی هیچ‌وقت روی سروری نصب نشد. فقط برای بایگانی است و لازم نیست کاری با آن انجام دهید.

### نصب
- فایل‌ها APK دیباگ هستند؛ مستقیم روی گوشی نصب می‌شوند و برای گوگل‌پلی آماده نیستند.
- هر نسخه روی نسخه قبلی مستقیم نصب می‌شود.
- نسخه‌های ۱.۱ و ۱.۲ فقط روی گوشی‌های arm64 (بیشتر گوشی‌های امروزی) نصب می‌شوند.

---

## English

An Android video-downloader app that needs no server and is completely free; link extraction happens on the phone itself.

### Version history
- **v1.0** (27 Dec 2026) — `vidosave-debug.apk` (~23 MB): direct media links download without a server; platform links (YouTube, Instagram, etc.) required a configured Extraction Service endpoint in Settings.
- **v1.1** (27 Dec 2026) — `vidosave-v1.1-debug.apk` (~42 MB, arm64 only): yt-dlp embedded in the app; with the endpoint left blank, extraction runs on-device. YouTube was limited to 360p plus audio.
- **v1.2** (27 Dec 2026) — `vidosave-v1.2-debug.apk` (~76 MB, arm64 only): ffmpeg embedded so separate video/audio streams merge on-device, removing the 360p ceiling; 480p–1080p expected for typical YouTube videos.
- **Backup backend** — `vidosave-backend.zip` (14 KB): a yt-dlp backend that was built and tested but never deployed. Kept only as a backup; you need to do nothing with it.

### Install notes
- Debug-signed APKs for direct install; not Play Store ready.
- Each version update-installs directly over the previous one.
- v1.1 and v1.2 install only on arm64 phones (most modern phones).
