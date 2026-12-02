ORBIT — بناء ملف APK عبر GitHub (نفس التطبيق بدون أي تغيير)

1) انشئ مستودع جديد على GitHub (Public) وارفع كل محتويات هذا المجلد مع الحفاظ على المجلدات (icons و android-res).
   المجلد المخفي .github: أنشئه من Add file > Create new file واكتب في الاسم:  .github/workflows/build-apk.yml
   ثم الصق محتوى الملف build-apk.yml.
2) أضف السرّين من ملف ORBIT_signing_secrets_PRIVATE.txt:
   Settings > Secrets and variables > Actions > New repository secret
3) من تبويب Actions شغّل Build ORBIT APK (Run workflow). ينتظر 8 إلى 15 دقيقة حتى يظهر علامة صح خضراء.
4) من الصفحة الرئيسية للمستودع افتح Releases ثم أحدث إصدار ونزّل ORBIT.apk على جوال الأندرويد.
5) افتح الملف، واسمح بالتثبيت من هذا المصدر، ثم ثبّت.

عند أي تحديث: ارفع النسخة الجديدة من index.html وسيُبنى APK جديد تلقائيا ويتثبت فوق القديم.
لا ترفع ملف مولّد الأكواد ولا ملف المفاتيح على GitHub أبدا.
