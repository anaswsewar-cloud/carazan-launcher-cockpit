# 🚀 دليل رفع المشروع على GitHub وبناء APK

## الخطوة 1: إنشاء حساب GitHub (إن لم تكن لديك واحد)

1. انتقل إلى https://github.com
2. اضغط **Sign Up**
3. أدخل البريد الإلكتروني وكلمة المرور
4. تحقق من بريدك الإلكتروني

---

## الخطوة 2: إنشاء Repository جديد

1. بعد تسجيل الدخول، انقر على **+** في الزاوية العلوية اليمين
2. اختر **New repository**
3. أدخل البيانات:
   - **Repository name**: `carazan-launcher-cockpit`
   - **Description**: `CarAzan Launcher - Digital Cockpit Edition`
   - **Public**: ✓ (مهم للحصول على بناء مجاني)
   - **Initialize with README**: ✗ (لا تختر هذا)
4. اضغط **Create repository**

---

## الخطوة 3: رفع المشروع من جهازك

### على Windows/Mac/Linux:

#### الطريقة الأولى: استخدام Git Command Line

```bash
# انتقل إلى مجلد المشروع
cd /path/to/carazan-launcher-cockpit

# إذا لم تكن قد هيأت git بعد
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# أضف GitHub كـ remote
git remote add origin https://github.com/YOUR_USERNAME/carazan-launcher-cockpit.git

# أعد تسمية الفرع الرئيسي
git branch -M main

# ادفع المشروع
git push -u origin main
```

#### الطريقة الثانية: استخدام GitHub Desktop

1. حمّل GitHub Desktop من https://desktop.github.com
2. ثبّته وسجّل الدخول
3. اضغط **File** → **Clone repository**
4. اختر المشروع الجديد
5. اضغط **Publish repository**

---

## الخطوة 4: التحقق من رفع المشروع

1. انتقل إلى https://github.com/YOUR_USERNAME/carazan-launcher-cockpit
2. تأكد من رؤية جميع الملفات
3. انقر على تبويب **Actions**
4. يجب أن ترى workflow باسم **"Build APK"**

---

## الخطوة 5: بناء APK الأول

### الطريقة 1: بناء تلقائي (الأسهل)

```bash
# عدّل أي ملف (مثلاً أضف مسافة)
# ثم احفظ وادفع التغييرات

git add .
git commit -m "Trigger APK build"
git push
```

### الطريقة 2: بناء يدوي

1. انتقل إلى https://github.com/YOUR_USERNAME/carazan-launcher-cockpit
2. اضغط على تبويب **Actions**
3. اختر **Build APK** من القائمة اليسرى
4. اضغط **Run workflow** → **Run workflow**
5. انتظر 2-3 دقائق

---

## الخطوة 6: تحميل APK

1. انتقل إلى **Actions**
2. اضغط على آخر build (يجب أن يكون أخضر ✓)
3. اسحب لأسفل إلى قسم **Artifacts**
4. اضغط على **app-debug** لتحميل APK
5. احفظ الملف على جهازك

---

## الخطوة 7: تثبيت APK على جهازك

### على هاتف أندرويد:

#### الطريقة 1: عبر USB
```bash
adb install app-debug.apk
```

#### الطريقة 2: نقل مباشر
1. انسخ ملف APK إلى هاتفك
2. افتح File Manager
3. انقر على APK
4. اضغط Install

#### الطريقة 3: عبر البريد الإلكتروني
1. أرسل APK لنفسك
2. افتح البريد على الهاتف
3. اضغط على الملف
4. اضغط Install

---

## 🔄 التحديثات المستقبلية

كل مرة تريد تحديث التطبيق:

```bash
# عدّل الملفات
# ثم ادفع التغييرات

git add .
git commit -m "Update features"
git push

# سيتم بناء APK جديد تلقائياً
```

---

## 📊 مراقبة البناء

### شاهد السجلات
1. انتقل إلى **Actions**
2. اضغط على آخر build
3. اضغط على **build** job
4. شاهد السجلات الكاملة

### حالات البناء
- ✅ **Success**: البناء نجح
- ❌ **Failure**: حدث خطأ (شاهد السجلات)
- ⏳ **In progress**: البناء جاري

---

## 🔐 إضافة Keystore للبناء الموقّع (اختياري)

إذا أردت نشر التطبيق على Google Play Store:

### 1. إنشاء Keystore

```bash
keytool -genkey -v -keystore carazan-launcher.keystore \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -alias carazan-launcher
```

### 2. تحويل إلى Base64

```bash
# Windows
certutil -encode carazan-launcher.keystore carazan-launcher.keystore.b64

# Mac/Linux
base64 carazan-launcher.keystore > carazan-launcher.keystore.b64
```

### 3. إضافة إلى GitHub Secrets

1. انتقل إلى **Settings** → **Secrets and variables** → **Actions**
2. اضغط **New repository secret**
3. أضف:
   - Name: `KEYSTORE_FILE`
   - Value: محتوى ملف `.b64` (انسخ كل شيء)
4. اضغط **Add secret**

4. أضف سرية أخرى:
   - Name: `KEYSTORE_PASSWORD`
   - Value: كلمة المرور التي استخدمتها

---

## 💡 نصائح مهمة

1. **احفظ Keystore في مكان آمن** - لا تفقده أبداً
2. **لا تشارك كلمة المرور** - احفظها في GitHub Secrets فقط
3. **اختبر APK قبل النشر** - تأكد من عمل جميع الميزات
4. **حافظ على النسخ الاحتياطية** - احفظ نسخة من المشروع

---

## 🆘 استكشاف الأخطاء

### "Repository not found"
- تأكد من اسم المستخدم والـ repository
- تحقق من الإنترنت

### "Permission denied"
```bash
# أعد إنشاء SSH key
ssh-keygen -t rsa -b 4096 -C "your.email@example.com"
```

### "Build failed"
- شاهد السجلات في Actions
- تحقق من الأخطاء في الملفات

---

## 📞 الدعم

- **GitHub Help**: https://docs.github.com
- **GitHub Actions**: https://docs.github.com/en/actions
- **Android Docs**: https://developer.android.com

---

**تم الإنشاء بـ ❤️ لتسهيل عملية البناء والنشر**

آخر تحديث: 2026-03-04
