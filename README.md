# القرآن الكريم TV — مستودع التطبيقات المفيدة (`Quran-Alkarim-TV`)

هذا المستودع هو مصدر المحتوى لقسم **«تطبيقات مفيدة»** داخل تطبيق **القرآن الكريم TV**.

## بنية المستودع
```
Quran-Alkarim-TV/
├── catalog.json
└── apps/
    └── app-1/
        ├── icon.png
        ├── banner.jpg
        └── details.txt
```

## كيفية إضافة تطبيق جديد
1. أنشئ مجلداً داخل `apps/` باسم إنجليزي قصير للتطبيق (مثل `apps/app-2/`).
2. ضع داخله:
   - `icon.png` (أيقونة التطبيق)
   - `banner.jpg` (صورة البانر العريض، اختيارية للتطبيقات المميزة)
   - `details.txt` (تفاصيل التطبيق بحرية تامة)
3. ارفع ملف `app.apk` عبر **GitHub Releases** (أو داخل نفس المجلد إن كان صغيراً) وانسخ رابط التنزيل المباشر (`https://github.com/ahmed-remox/Quran-Alkarim-TV/releases/download/.../app.apk`).
4. أضف بيانات التطبيق داخل `catalog.json` واضبط `order` و`featured` و`visible`.
5. اختياري للأمان: أضف بصمة `sha256` لملف APK (في ويندوز: `certutil -hashfile app.apk SHA256`) ليتم التحقق منها تلقائياً قبل التثبيت.
