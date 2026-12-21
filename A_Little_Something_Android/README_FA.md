# A Little Something — پروژه اندروید

این پوشه پروژه Android Studio بازی است. بازی در WebView تمام‌صفحه و افقی اجرا می‌شود.

## ساخت APK
1. پوشه A_Little_Something_Android را در Android Studio باز کن.
2. Gradle Sync را کامل کن.
3. از مسیر Build > Build Bundle(s) / APK(s) > Build APK(s) خروجی بگیر.
4. خروجی معمولاً در app/build/outputs/apk/debug/app-debug.apk قرار می‌گیرد.

## ساخت خودکار با GitHub Actions
در مخزن، زبانه Actions را باز کن و workflow با نام Build A Little Something APK را اجرا کن. پس از پایان موفق، APK در بخش Artifacts قرار می‌گیرد.

نکته: بازی برای بارگذاری Three.js از CDN به اینترنت نیاز دارد. این پروژه سورس اندروید است، نه APK کامپایل‌شده.