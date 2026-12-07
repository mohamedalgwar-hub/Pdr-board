خطوات الحصول على ملف APK (بدون تثبيت أي برنامج)
=================================================
1) أنشئ حسابًا مجانيًا على github.com ثم اضغط New repository، سمّه PdfBoard، واختر Private، ثم Create.
2) فك ضغط هذا الملف على الكمبيوتر.
3) في صفحة المستودع اضغط "uploading an existing file"، واسحب كل محتويات مجلد PdfBoard
   (المجلد app والملفات build.gradle.kts و settings.gradle.kts و gradle.properties والمجلد .github)
   ثم اضغط Commit changes.
   تنبيه: إن لم يظهر المجلد .github بعد الرفع، أنشئه يدويًا:
   Add file > Create new file، واكتب الاسم  .github/workflows/build.yml  والصق فيه محتوى الملف الموجود في هذا المجلد.
4) افتح تبويب Actions. سيبدأ البناء تلقائيًا (5 إلى 10 دقائق). إن لم يبدأ: اختر Build APK ثم Run workflow.
5) بعد ظهور علامة ✓ خضراء، افتح العملية ونزّل من أسفل الصفحة (Artifacts) الملف PdfBoard-APK.
6) فك ضغطه، انقل app-debug.apk على فلاش USB وثبّته على اللوحة.

إن ظهرت علامة ✗ حمراء: افتح العملية، انسخ آخر 30 سطرًا من رسالة الخطأ وأرسلها لي.
