# Real Tractor Simulator 4K — پروژه اندروید

## محتویات
- `www/index.html`: نسخه وب بازی سه‌بعدی ساده با کنترل لمسی
- تنظیمات Capacitor برای بسته‌بندی اندروید
- GitHub Actions برای ساخت فایل AAB امضاشده

## نکات مهم
این پروژه یک نمونه اولیه/پایه قابل توسعه است، نه بازی 4K واقعی یا محصول تست‌شده و آماده انتشار. مدل‌های تراکتور ساده‌اند، فیزیک واقعی و محتوای حرفه‌ای ندارد و برای بارگذاری Three.js به اینترنت متصل می‌شود. پیش از انتشار باید روی دستگاه‌های مختلف آزمایش، رابط کاربری و ترجمه کامل، حریم خصوصی، دارایی‌های فروشگاه و الزامات Google Play تکمیل شوند.

## ساخت AAB
1. پروژه را در یک مخزن خصوصی GitHub بارگذاری کنید.
2. یک upload keystore بسازید و آن را امن نگه دارید:
   `keytool -genkeypair -v -keystore upload-keystore.jks -alias upload -keyalg RSA -keysize 4096 -validity 10000`
3. آن را به Base64 تبدیل کنید:
   `base64 -w 0 upload-keystore.jks`
4. در GitHub > Settings > Secrets and variables > Actions این Secrets را اضافه کنید:
   - `ANDROID_KEYSTORE_BASE64`
   - `ANDROID_KEYSTORE_PASSWORD`
   - `ANDROID_KEY_ALIAS` (معمولاً `upload`)
   - `ANDROID_KEY_PASSWORD`
5. در Actions، workflow با نام Build Android Release AAB را از طریق Run workflow اجرا کنید.
6. فایل AAB را از artifact دانلود کنید.

این workflow ممکن است بسته به نسخه Capacitor/Gradle نیازمند اصلاح باشد؛ خروجی آن هنوز در این محیط اجرا و تأیید نشده است.
