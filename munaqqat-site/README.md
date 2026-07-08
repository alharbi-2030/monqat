# منقّط — أداة الألوان وفلاتر الصور

أداة مجانية للاستخدام العام: عجلة ألوان تفاعلية لتوليد لوحات متناغمة، وصانع فلاتر صور (VSCO-style) قابل للتنزيل كملف XMP أو صورة نهائية. تعمل بالكامل داخل المتصفح بدون خادم أو قاعدة بيانات.

## النشر على GitHub Pages (خطوة بخطوة)

### 1) إنشاء المستودع
1. سجّل الدخول إلى GitHub وأنشئ مستودعًا جديدًا (New repository)، مثلاً باسم `munaqqat`.
2. اجعله **Public** (مطلوب لـ GitHub Pages المجاني).

### 2) رفع الملفات
ارفع ملفي هذا المجلد (`index.html` و `.nojekyll`) إلى جذر المستودع، إما عبر:

**الطريقة السهلة (بدون Git):**
- من صفحة المستودع في GitHub اضغط **Add file → Upload files**، ثم اسحب الملفين وارفعهما، ثم **Commit changes**.

**أو عبر Git من جهازك:**
```bash
git init
git add .
git commit -m "نشر أداة منقّط"
git branch -M main
git remote add origin https://github.com/USERNAME/munaqqat.git
git push -u origin main
```

### 3) تفعيل GitHub Pages
1. من صفحة المستودع: **Settings → Pages**.
2. تحت **Build and deployment → Source** اختر **Deploy from a branch**.
3. اختر الفرع **main** والمجلد **/ (root)**، ثم **Save**.
4. انتظر دقيقة أو اثنتين، وسيظهر رابط الموقع أعلى الصفحة بالشكل:
   `https://USERNAME.github.io/munaqqat/`

### ملاحظات
- ملف `.nojekyll` موجود لمنع GitHub من معالجة الموقع عبر Jekyll (غير ضروري لملف HTML واحد لكنه ممارسة آمنة).
- الأداة ملف واحد (`index.html`) بدون أي اعتمادات خارجية تحتاج بناء (build)، لذلك لا حاجة لأي إعداد إضافي أو GitHub Actions.
- إن أردت ربط نطاق مخصص لاحقًا، أضف ملف `CNAME` في الجذر يحتوي على اسم النطاق فقط، ثم اضبط DNS لديك.
