# 🚀 توثيق الميزات المتقدمة - CarAzan Launcher v1.0.0

## 📋 فهرس المحتويات

1. [Firebase Cloud Messaging](#firebase-cloud-messaging)
2. [تحسين الأداء (Proguard & R8)](#تحسين-الأداء)
3. [نظام تحديثات OTA](#نظام-تحديثات-ota)
4. [صفحة الإعدادات المتقدمة](#صفحة-الإعدادات)

---

## 🔔 Firebase Cloud Messaging

### الوصف

نظام إشعارات متقدم يسمح بإرسال إشعارات فورية للمستخدمين عند:
- دخول وقت الصلاة
- استحقاق موعد الصيانة
- انخفاض كفاءة الوقود
- توفر تحديثات جديدة

### الملفات المتعلقة

```
client/src/services/NotificationService.ts  # خدمة الإشعارات
client/src/components/NotificationManager.tsx # مكون إدارة الإشعارات
```

### الوظائف الرئيسية

#### 1. تهيئة Firebase
```typescript
import NotificationService from '@/services/NotificationService';

// تهيئة Firebase والإشعارات
await NotificationService.initializeNotifications();
```

#### 2. الحصول على FCM Token
```typescript
// الحصول على معرّف الجهاز الفريد
const token = await NotificationService.getFCMToken();
console.log('Device Token:', token);
```

#### 3. إعداد مستمع الإشعارات
```typescript
// الاستماع للإشعارات الواردة
NotificationService.setupNotificationListener((notification) => {
  console.log('Notification received:', notification);
  // تحديث واجهة المستخدم
});
```

#### 4. طلب إذن الإشعارات
```typescript
// طلب إذن المستخدم
const granted = await NotificationService.requestNotificationPermission();
if (granted) {
  console.log('Notifications enabled');
}
```

#### 5. الاشتراك في المواضيع
```typescript
// الاشتراك في موضوع معين
NotificationService.subscribeToTopic('prayer-times');
NotificationService.subscribeToTopic('maintenance');

// الحصول على قائمة المواضيع
const topics = NotificationService.getSubscribedTopics();
```

### المواضيع المتاحة

| الموضوع | الوصف |
|--------|-------|
| `prayer-times` | تنبيهات مواقيت الصلاة |
| `maintenance` | تنبيهات الصيانة والفحوصات |
| `fuel-efficiency` | تنبيهات كفاءة الوقود |
| `ramadan` | تنبيهات خاصة برمضان |
| `app-updates` | تحديثات التطبيق |

### إعدادات Firebase

أضف متغيرات البيئة التالية في ملف `.env`:

```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
VITE_FIREBASE_VAPID_KEY=your_vapid_key
```

---

## ⚡ تحسين الأداء

### الوصف

تفعيل Proguard و R8 لتقليل حجم APK وتحسين الأداء:
- تقليل حجم APK من 150MB إلى 50-80MB
- تحسين سرعة التطبيق
- إزالة الكود غير المستخدم
- تشفير الكود (Obfuscation)

### الملفات المتعلقة

```
android/app/build.gradle           # إعدادات البناء
android/app/proguard-rules.pro     # قواعل Proguard
```

### قواعل Proguard

#### الحفاظ على الفئات المهمة
```proguard
# حفظ جميع فئات التطبيق
-keep class com.carazan.launcher.** { *; }

# حفظ Capacitor
-keep class com.getcapacitor.** { *; }

# حفظ Firebase
-keep class com.google.firebase.** { *; }
```

#### إزالة الكود غير المستخدم
```proguard
# إزالة السجلات في Release
-assumenosideeffects class android.util.Log {
    public static *** d(...);
    public static *** v(...);
    public static *** i(...);
}
```

#### تحسين الأداء
```proguard
# عدد مرات التحسين
-optimizationpasses 5

# إعادة تسمية الفئات
-repackageclasses 'com.carazan.launcher.obf'
```

### بناء Release APK محسّن

```bash
cd android
./gradlew assembleRelease
```

### النتائج المتوقعة

| المقياس | قبل | بعد |
|--------|-----|-----|
| حجم APK | 150 MB | 60-80 MB |
| وقت البدء | 3-4 ثانية | 1-2 ثانية |
| استهلاك الذاكرة | 200 MB | 100-150 MB |

---

## 📦 نظام تحديثات OTA

### الوصف

نظام تحديثات عبر الإنترنت (Over-The-Air) يسمح بتحديث التطبيق بدون الحاجة لـ Google Play Store.

### الملفات المتعلقة

```
client/src/services/UpdateService.ts      # خدمة التحديثات
client/src/components/UpdateManager.tsx   # مكون إدارة التحديثات
```

### الوظائف الرئيسية

#### 1. فحص التحديثات
```typescript
import UpdateService from '@/services/UpdateService';

// فحص التحديثات
const update = await UpdateService.checkForUpdates();
if (update) {
  console.log('Update available:', update.version);
}
```

#### 2. تحميل التحديث
```typescript
// تحميل التحديث مع تتبع التقدم
const url = await UpdateService.downloadUpdate(update, (progress) => {
  console.log(`Downloaded: ${progress.percentage}%`);
});
```

#### 3. تطبيق التحديث
```typescript
// تطبيق التحديث
const success = await UpdateService.applyUpdate();
if (success) {
  // إعادة تشغيل التطبيق
  await UpdateService.restartApp();
}
```

#### 4. جدولة الفحص التلقائي
```typescript
// فحص التحديثات تلقائياً كل 24 ساعة
UpdateService.scheduleAutoCheck((update) => {
  if (update) {
    console.log('New update available!');
  }
});
```

### بنية معلومات التحديث

```typescript
interface UpdateInfo {
  version: string;           // الإصدار (مثل 1.0.1)
  buildNumber: number;       // رقم البناء
  releaseDate: string;       // تاريخ الإصدار
  changelog: string;         // ملخص التغييرات
  downloadUrl: string;       // رابط التحميل
  fileSize: number;          // حجم الملف بالبايت
  isRequired: boolean;       // هل التحديث إلزامي؟
  minVersion?: string;       // الحد الأدنى للإصدار
}
```

### إعدادات خادم التحديثات

أضف متغير البيئة التالي:

```env
VITE_UPDATE_SERVER=https://updates.carazan.app/api
```

### API Endpoints

#### فحص التحديثات
```
POST /api/check-updates
Body: {
  currentVersion: "1.0.0",
  currentBuild: 1,
  platform: "android",
  appId: "com.carazan.launcher"
}

Response: {
  updateAvailable: true,
  update: { ... }
}
```

---

## ⚙️ صفحة الإعدادات المتقدمة

### الوصف

صفحة إعدادات شاملة تتيح للمستخدم التحكم في:
- الإشعارات والمواضيع
- التحديثات التلقائية
- إعدادات الخصوصية
- معلومات التطبيق

### الملفات المتعلقة

```
client/src/pages/Settings.tsx  # صفحة الإعدادات
```

### التبويبات الرئيسية

#### 1. الإشعارات
- تفعيل/تعطيل الإشعارات
- الاشتراك في المواضيع
- اختبار الإشعارات
- عرض FCM Token

#### 2. التحديثات
- فحص التحديثات
- تحميل وتطبيق التحديثات
- عرض ملخص التغييرات
- إعادة تشغيل التطبيق

#### 3. الخصوصية
- سياسة الخصوصية
- إعدادات جمع البيانات
- خيارات المشاركة
- معلومات التشفير

#### 4. حول التطبيق
- رقم الإصدار
- قائمة الميزات
- معلومات الدعم
- الروابط المهمة

### الوصول إلى الصفحة

```typescript
import { useLocation } from 'wouter';

const [, setLocation] = useLocation();

// الانتقال إلى الإعدادات
setLocation('/settings');
```

---

## 🔧 التكامل والاستخدام

### تفعيل جميع الميزات في التطبيق

```typescript
import { useEffect } from 'react';
import NotificationService from '@/services/NotificationService';
import UpdateService from '@/services/UpdateService';

export default function App() {
  useEffect(() => {
    // تهيئة الإشعارات
    const setupNotifications = async () => {
      await NotificationService.initializeNotifications();
      const granted = await NotificationService.requestNotificationPermission();
      
      if (granted) {
        const token = await NotificationService.getFCMToken();
        console.log('FCM Token:', token);
        
        // إعداد مستمع الإشعارات
        NotificationService.setupNotificationListener((notif) => {
          console.log('Notification:', notif);
        });
      }
    };

    // تهيئة التحديثات
    const setupUpdates = () => {
      UpdateService.scheduleAutoCheck((update) => {
        if (update) {
          console.log('Update available:', update.version);
        }
      });
    };

    setupNotifications();
    setupUpdates();
  }, []);

  return <div>App</div>;
}
```

---

## 📊 الإحصائيات والمراقبة

### مقاييس الأداء

```typescript
// قياس أداء التحديثات
const startTime = performance.now();
await UpdateService.downloadUpdate(update);
const duration = performance.now() - startTime;
console.log(`Download time: ${duration}ms`);
```

### تتبع الأخطاء

```typescript
// تسجيل الأخطاء
try {
  await NotificationService.getFCMToken();
} catch (error) {
  console.error('Notification error:', error);
  // إرسال إلى خدمة تتبع الأخطاء
}
```

---

## 🐛 استكشاف الأخطاء

### مشكلة: الإشعارات لا تعمل

**الحل:**
1. تحقق من إذن الإشعارات
2. تأكد من تهيئة Firebase
3. تحقق من FCM Token

### مشكلة: التحديثات لا تحمل

**الحل:**
1. تحقق من اتصال الإنترنت
2. تحقق من رابط خادم التحديثات
3. تأكد من توفر التحديث على الخادم

### مشكلة: حجم APK كبير

**الحل:**
1. تأكد من تفعيل Proguard
2. استخدم Release Build بدلاً من Debug
3. أزل المكتبات غير المستخدمة

---

## 📚 المراجع والموارد

- [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging)
- [Android Proguard](https://developer.android.com/studio/build/shrink-code)
- [R8 Compiler](https://developer.android.com/studio/build/shrink-code#r8)
- [Capacitor Documentation](https://capacitorjs.com/docs)

---

**آخر تحديث:** 2026-03-04  
**الإصدار:** 1.0.0
