# نظام إدارة وسطاء الأراضي

تطبيق Flutter مخصص لإدارة إدخالات قطع الأراضي بين الوكلاء والمدير. الفكرة الأساسية هي استبدال ملف Excel بتطبيق عملي: الوكيل يدخل بيانات الأرض من الهاتف، والمدير يستقبل الإدخالات، يراجعها، يغير حالتها، ويصدرها إلى ملف Excel عند الحاجة.

## لقطات الشاشة

| تسجيل الدخول | إدخال أرض | لوحة المسؤول |
|---|---|---|
| ![تسجيل الدخول](mobile_app/play_store/screenshots/01-login.png) | ![إدخال أرض](mobile_app/play_store/screenshots/02-InsertForm.png) | ![لوحة المسؤول](mobile_app/play_store/screenshots/03-ManagerForm.png) |

| اختيار المحافظة | اختيار المنطقة | اختيار الموقع |
|---|---|---|
| ![اختيار المحافظة](mobile_app/play_store/screenshots/04-Cites.png) | ![اختيار المنطقة](mobile_app/play_store/screenshots/05-Regions.png) | ![اختيار الموقع](mobile_app/play_store/screenshots/06-Maps.png) |

## المزايا

- تسجيل دخول بالبريد وكلمة المرور.
- تسجيل دخول باستخدام Google Sign-In.
- إنشاء حساب مدير أو وكيل.
- ربط الوكلاء بالمدير من خلال كود مدير قابل للنسخ.
- إدخال بيانات قطع الأراضي: المحافظة، المنطقة، الحوض، رقم القطعة، المساحة، وحدة المساحة، السعر، العملة، بيانات صاحب الأرض، رابط الموقع، والملاحظات.
- اختيار موقع الأرض من الخريطة أو استخدام الموقع الحالي.
- لوحة مسؤول لعرض الإدخالات التابعة للوكلاء المرتبطين به.
- فلترة وبحث في بيانات الأراضي حسب النص والحالة.
- حالات مخصصة يستطيع المدير إضافتها وتعديلها واستخدامها لتصنيف الأراضي.
- شاشة للوكيل لعرض إدخالاته.
- تعديل وحذف الإدخال من قبل الوكيل قبل تغيير الحالة من المدير.
- تصدير بيانات الأراضي إلى ملف Excel.
- حفظ ملف Excel على Android داخل مجلد Downloads.
- إشعار Android بعد انتهاء التصدير، وفتح الملف عند الضغط على الإشعار.
- شاشة إعدادات الحساب: تعديل الاسم، تغيير كلمة المرور، إرسال رابط إعادة تعيين كلمة المرور، وحذف الحساب.
- رسائل عربية مخصصة عند أخطاء Firebase أو حدود الخطة المجانية.

## آلية العمل

1. ينشئ المدير حساباً داخل التطبيق.
2. يحصل المدير على كود خاص به.
3. يرسل المدير الكود إلى الوكلاء التابعين له.
4. ينشئ الوكيل حساباً ويستخدم كود المدير للارتباط به.
5. يدخل الوكيل بيانات قطعة الأرض.
6. تظهر البيانات لدى المدير مباشرة في لوحة المسؤول.
7. يراجع المدير الإدخال ويغير حالته حسب مراحل العمل.
8. يستطيع المدير تصدير البيانات إلى Excel عند الحاجة.

## الصلاحيات

- المدير يرى بيانات الوكلاء المرتبطين به فقط.
- الوكيل يرى الإدخالات التي أنشأها فقط.
- الوكيل يستطيع تعديل أو حذف الإدخال قبل تغيير حالته من المدير.
- بعد تغيير الحالة، تصبح إدارة الإدخال من صلاحية المدير.

## هيكلية المشروع

```text
LandBrokerMS/
|-- mobile_app/
|   |-- lib/
|   |   |-- main.dart                 # واجهات التطبيق والمنطق الرئيسي
|   |   |-- firebase_options.dart     # إعدادات Firebase
|   |   |-- location_data.dart        # بيانات المحافظات والمناطق
|   |   |-- csv_download_stub.dart    # تصدير الملفات على Android
|   |   `-- csv_download_web.dart     # تصدير الملفات على Web
|   |-- android/
|   |   `-- app/src/main/kotlin/.../MainActivity.kt
|   |                                      # حفظ Excel في Downloads وإظهار الإشعار
|   |-- assets/icons/app_icon.png
|   |-- play_store/
|   |   |-- screenshots/              # لقطات شاشة Google Play و README
|   |   `-- assets/                   # أيقونة و Feature Graphic
|   |-- firestore.rules               # قواعد Firestore
|   `-- pubspec.yaml
|-- cities_and_regions_data.sql       # مصدر بيانات المحافظات والمناطق
|-- Privacy Policy.html
|-- delete_my_data.html
`-- run_mobile_app_chrome.bat
```

## التقنيات

- Flutter
- Firebase Authentication
- Google Sign-In
- Cloud Firestore
- Firebase Cloud Messaging
- Flutter Map
- Geolocator
- Android Native MethodChannel لحفظ ملفات Excel وإظهار إشعار التصدير

## تشغيل التطبيق محلياً

```bash
cd mobile_app
flutter pub get
flutter run
```

لتشغيل نسخة Chrome من Windows يمكن استخدام:

```bat
run_mobile_app_chrome.bat
```

## بناء نسخة Android

بناء APK للتجربة المباشرة على الهاتف:

```bash
cd mobile_app
flutter build apk --release
```

ينتج الملف هنا:

```text
mobile_app/build/app/outputs/flutter-apk/app-release.apk
```

بناء AAB للرفع على Google Play:

```bash
cd mobile_app
flutter build appbundle --release
```

ينتج الملف هنا:

```text
mobile_app/build/app/outputs/bundle/release/app-release.aab
```

## إعداد Firebase

يحتاج التطبيق إلى مشروع Firebase يحتوي على:

- Firebase Authentication مع Email/Password و Google Sign-In.
- Cloud Firestore.
- Android app package:

```text
com.hamzehj.landbrokerms
```

عند النشر على Google Play يجب إضافة SHA-1 الخاص بتوقيع Google Play داخل Firebase، ثم تنزيل ملف `google-services.json` الجديد ووضعه في:

```text
mobile_app/android/app/google-services.json
```

## ملاحظات أمنية قبل الرفع إلى GitHub

لا ترفع هذه الملفات إلى GitHub:

- `mobile_app/android/key.properties`
- `mobile_app/android/keystore/`
- `mobile_app/android/app/google-services.json`
- ملفات APK/AAB الناتجة من البناء

هذه الملفات تحتوي مفاتيح أو إعدادات خاصة بالمشروع، ويجب الاحتفاظ بها محلياً أو في GitHub Secrets عند الحاجة.

## حالة المشروع

النسخة الحالية:

```text
0.1.5+6
```

المشروع في مرحلة MVP جاهز للتجربة المغلقة، مع قابلية التوسع لاحقاً لإضافة لوحة ويب، إشعارات أعمق، تقارير، وصلاحيات أكثر تفصيلاً.
