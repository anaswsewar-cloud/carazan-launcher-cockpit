# 🤖 دليل بناء APK عبر GitHub Actions

## ما هو GitHub Actions؟

GitHub Actions هي خدمة **بناء تلقائي مجانية** توفرها GitHub. تسمح لك ببناء تطبيق أندرويد تلقائياً عند كل push أو pull request.

**المميزات:**
- ✅ بناء تلقائي بدون الحاجة لـ Android Studio
- ✅ مجاني تماماً
- ✅ ملف APK جاهز للتحميل
- ✅ لا تحتاج لتثبيت أي شيء على جهازك

---

## 📋 الخطوات (10 دقائق)

### 1️⃣ إنشاء حساب GitHub
- انتقل إلى https://github.com
- اضغط Sign Up
- أكمل البيانات

### 2️⃣ إنشاء Repository
- اضغط New Repository
- اسم المشروع: `carazan-launcher-cockpit`
- اختر Public (للحصول على بناء مجاني)
- اضغط Create Repository

### 3️⃣ رفع المشروع
```bash
cd /path/to/carazan-launcher-cockpit

# إضافة remote
git remote add origin https://github.com/YOUR_USERNAME/carazan-launcher-cockpit.git

# رفع الملفات
git branch -M main
git push -u origin main
```

### 4️⃣ تفعيل GitHub Actions
- انتقل إلى repository على GitHub
- اضغط على تبويب **Actions**
- يجب أن ترى workflow باسم "Build APK"

### 5️⃣ بناء APK
**الطريقة 1: تلقائياً**
- اضغط على أي ملف وعدّله
- اضغط Commit
- سيبدأ البناء تلقائياً

**الطريقة 2: يدويّاً**
- انتقل إلى Actions
- اختر "Build APK"
- اضغط "Run workflow"

### 6️⃣ تحميل APK
- انتظر انتهاء البناء (2-3 دقائق)
- اضغط على Build job
- اسحب لأسفل إلى "Artifacts"
- اضغط "app-debug" لتحميل APK

---

## 📁 ملف الإعدادات

ملف GitHub Actions موجود في:
```
.github/workflows/build-apk.yml
```

### محتوى الملف:
```yaml
name: Build APK
on:
  push:
    branches: [ main, master, develop ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - uses: actions/setup-java@v3
      - run: npm install
      - run: npm run build
      - run: cd android && ./gradlew assembleDebug
```

---

## 🎯 حالات الاستخدام

### بناء عند كل push
```yaml
on:
  push:
    branches: [ main ]
```

### بناء عند كل pull request
```yaml
on:
  pull_request:
    branches: [ main ]
```

### بناء يدوي فقط
```yaml
on:
  workflow_dispatch:
```

### بناء عند إنشاء release
```yaml
on:
  release:
    types: [created]
```

---

## 🔐 الأمان والسرية

إذا أردت بناء Release APK (موقّع)، تحتاج لـ Keystore:

### إضافة Keystore إلى GitHub Secrets
1. انتقل إلى Settings → Secrets and variables → Actions
2. اضغط "New repository secret"
3. أضف:
   - `KEYSTORE_FILE`: محتوى ملف keystore (base64)
   - `KEYSTORE_PASSWORD`: كلمة المرور
   - `KEY_ALIAS`: اسم المفتاح

### استخدام في Workflow
```yaml
- name: Build Release APK
  run: |
    cd android
    echo "${{ secrets.KEYSTORE_FILE }}" | base64 -d > keystore.jks
    ./gradlew assembleRelease \
      -Pandroid.injected.signing.store.file=keystore.jks \
      -Pandroid.injected.signing.store.password=${{ secrets.KEYSTORE_PASSWORD }} \
      -Pandroid.injected.signing.key.alias=${{ secrets.KEY_ALIAS }} \
      -Pandroid.injected.signing.key.password=${{ secrets.KEYSTORE_PASSWORD }}
```

---

## 📊 مراقبة البناء

### عرض السجلات
- انتقل إلى Actions
- اختر آخر workflow
- اضغط على Build job
- شاهد السجلات الكاملة

### حالات البناء
- ✅ **Success**: البناء نجح، APK جاهز
- ❌ **Failed**: حدث خطأ، شاهد السجلات
- ⏳ **In Progress**: البناء جاري

---

## 🐛 استكشاف الأخطاء

### "Gradle build failed"
- تحقق من ملف `android/build.gradle`
- تأكد من أن `minSdkVersion` = 21 أو أعلى

### "Node modules not found"
```yaml
- run: npm ci  # بدلاً من npm install
```

### "Permission denied"
```yaml
- run: chmod +x android/gradlew
```

### "Out of memory"
```yaml
- run: export _JAVA_OPTIONS="-Xmx2048m"
```

---

## 💡 نصائح متقدمة

### 1. إرسال APK تلقائياً إلى Telegram
```yaml
- name: Send to Telegram
  run: |
    curl -F "chat_id=YOUR_CHAT_ID" \
         -F "document=@android/app/build/outputs/apk/debug/app-debug.apk" \
         https://api.telegram.org/botYOUR_BOT_TOKEN/sendDocument
```

### 2. إنشاء Release تلقائياً
```yaml
- name: Create Release
  uses: actions/create-release@v1
  with:
    tag_name: v1.0.${{ github.run_number }}
    release_name: Release v1.0.${{ github.run_number }}
```

### 3. إرسال البريد الإلكتروني
```yaml
- name: Send Email
  uses: dawidd6/action-send-mail@v3
  with:
    server_address: smtp.gmail.com
    server_port: 465
    username: ${{ secrets.EMAIL }}
    password: ${{ secrets.EMAIL_PASSWORD }}
    subject: APK Built Successfully
    body: Download from Actions
```

---

## 📱 اختبار APK

### على جهاز فعلي
```bash
adb install app-debug.apk
```

### على محاكي
```bash
emulator -avd MyEmulator &
adb install app-debug.apk
```

---

## 🎉 الخطوة التالية

بعد بناء APK بنجاح:
1. **اختبره على جهازك**
2. **أضف Keystore للبناء الموقّع**
3. **أنشئ Release على GitHub**
4. **انشر على Google Play Store**

---

## 📚 موارد إضافية

- **GitHub Actions Docs**: https://docs.github.com/en/actions
- **Android Gradle Plugin**: https://developer.android.com/build
- **Capacitor Docs**: https://capacitorjs.com/docs

---

**تم الإنشاء بـ ❤️ لتسهيل بناء التطبيقات**

آخر تحديث: 2026-03-04
