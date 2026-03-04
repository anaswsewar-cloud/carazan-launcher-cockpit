# 📱 CarAzan Launcher - تعليمات البناء والنشر

## المتطلبات

### قبل البدء
- **Android Studio** (آخر إصدار)
- **Java Development Kit (JDK)** 11 أو أحدث
- **Android SDK** مع API Level 31 أو أعلى
- **Gradle** 7.0 أو أحدث

### التثبيت على Windows/Mac/Linux

1. **تحميل Android Studio**
   - انتقل إلى https://developer.android.com/studio
   - حمّل وثبّت Android Studio

2. **تثبيت SDK**
   - افتح Android Studio
   - اذهب إلى Tools → SDK Manager
   - ثبّت:
     - Android SDK Platform 31+
     - Android SDK Build-Tools 34.0.0+
     - Android Emulator

---

## خطوات البناء

### 1️⃣ تحضير المشروع

```bash
# انسخ مجلد المشروع إلى جهازك
cd carazan-launcher-cockpit

# تثبيت المتطلبات
npm install
# أو
pnpm install
```

### 2️⃣ فتح المشروع في Android Studio

```bash
# افتح مجلد android في Android Studio
# File → Open → اختر مجلد android
```

### 3️⃣ بناء ملف APK

#### الخيار الأول: من Android Studio (الأسهل)
1. انقر على **Build** في الشريط العلوي
2. اختر **Build Bundle(s) / APK(s)** → **Build APK(s)**
3. سيتم حفظ APK في: `android/app/build/outputs/apk/debug/app-debug.apk`

#### الخيار الثاني: من سطر الأوامر
```bash
cd android
./gradlew assembleDebug
# أو للإصدار النهائي
./gradlew assembleRelease
```

---

## 🔐 التوقيع والنشر

### إنشاء شهادة توقيع (Keystore)

```bash
# من مجلد android
keytool -genkey -v -keystore carazan-launcher.keystore \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -alias carazan-launcher
```

**ملء البيانات:**
- Password: أدخل كلمة مرور قوية
- First and Last Name: CarAzan Launcher
- Organization: Your Company
- City: Your City
- State: Your State
- Country Code: SA (للسعودية)

### بناء APK موقّع

1. **من Android Studio:**
   - Build → Generate Signed Bundle / APK
   - اختر APK
   - اختر الـ keystore الذي أنشأته
   - أدخل كلمة المرور
   - اختر Release

2. **من سطر الأوامر:**
```bash
cd android
./gradlew assembleRelease \
  -Pandroid.injected.signing.store.file=path/to/carazan-launcher.keystore \
  -Pandroid.injected.signing.store.password=your_password \
  -Pandroid.injected.signing.key.alias=carazan-launcher \
  -Pandroid.injected.signing.key.password=your_password
```

---

## 📦 ملفات APK

### مواقع الملفات

| النوع | المسار |
|------|--------|
| Debug APK | `android/app/build/outputs/apk/debug/app-debug.apk` |
| Release APK | `android/app/build/outputs/apk/release/app-release.apk` |
| Bundle | `android/app/build/outputs/bundle/release/app-release.aab` |

### حجم الملفات
- Debug APK: ~150 MB
- Release APK: ~80-100 MB
- Bundle: ~60 MB

---

## 🧪 الاختبار

### على محاكي Android
```bash
# من مجلد android
./gradlew installDebug
```

### على جهاز حقيقي
1. فعّل Developer Mode على الجهاز
2. وصّل الجهاز بـ USB
3. من Android Studio: Run → Run 'app'

---

## 📤 النشر على Google Play Store

### المتطلبات
- حساب Google Play Developer ($25)
- شهادة توقيع (Keystore)
- ملف Bundle (.aab)

### خطوات النشر
1. انتقل إلى https://play.google.com/console
2. أنشئ تطبيق جديد
3. ملء التفاصيل (الاسم، الوصف، الصور)
4. ارفع ملف Bundle
5. اختبر الإصدار
6. انشر على الإنتاج

---

## 🔧 استكشاف الأخطاء

### المشكلة: فشل البناء
**الحل:**
```bash
cd android
./gradlew clean
./gradlew assembleDebug
```

### المشكلة: Gradle Sync Failed
**الحل:**
- File → Sync Now
- أو: `./gradlew sync`

### المشكلة: SDK Not Found
**الحل:**
- Tools → SDK Manager
- ثبّت Android SDK 31+

### المشكلة: Permission Denied
**الحل:**
```bash
chmod +x android/gradlew
```

---

## 📋 ملخص الملفات المهمة

| الملف | الوصف |
|------|-------|
| `capacitor.config.ts` | إعدادات Capacitor |
| `android/app/build.gradle` | إعدادات البناء |
| `android/app/src/main/AndroidManifest.xml` | الإذن والإعدادات |
| `android/app/src/main/res/` | الموارد (الأيقونات، الألوان) |

---

## 🎨 تخصيص الأيقونة والألوان

### تغيير أيقونة التطبيق
```
android/app/src/main/res/mipmap-*/ic_launcher.png
android/app/src/main/res/mipmap-*/ic_launcher_round.png
```

### تغيير الألوان
```
android/app/src/main/res/values/colors.xml
android/app/src/main/res/values-night/colors.xml
```

---

## 📞 الدعم والمساعدة

- **Capacitor Docs**: https://capacitorjs.com/docs
- **Android Docs**: https://developer.android.com/docs
- **Google Play Console**: https://play.google.com/console

---

**آخر تحديث**: 2026-03-03  
**الإصدار**: 1.0.0
