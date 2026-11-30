# عقاب (OQAB)

متصفح أندرويد عربي خفيف، فيه مساعد ذكاء اصطناعي (Gemini) يفهم الأوامر بالعربي وينفّذها داخل الصفحة خطوة بخطوة، وتصدير نص الصفحة إلى ملف TXT.

- **الإصدار:** 0.4.70-side (versionCode 89)
- **اسم الحزمة:** `com.ahmadgad.naqi.side` (نسخة جانبية تُثبَّت بجانب تطبيق OQAB الأساسي)
- **أندرويد:** 8.0 وأحدث (minSdk 26، targetSdk 36)
- **حجم الـAPK:** 3,101,327 بايت (نحو 3.1 ميجابايت)
- **التحميل:** ملف APK موقّع من صفحة Releases في هذا المستودع
- **الكود المصدري:** غير منشور

## المميزات

### التصفح
- واجهة عربية كاملة من اليمين لليسار، بخط عربي مدمج، ومظهر فاتح أو داكن أو حسب إعدادات الهاتف.
- شريط العنوان أعلى الشاشة أو أسفلها، واختيارك محفوظ.
- HTTPS فقط: أي رابط `http://` غير مشفّر يظهر صفحة حجب واضحة بدل فتحه.
- حتى 20 تبويبًا مفتوحًا، وتثبيت حتى 12 تبويبًا لترجع بعد إغلاق التطبيق، وقائمة تبويبات محفوظة.
- شريط عنوان ذكي يفرّق بين الرابط والبحث، ويقترح من سجل الزيارات المحلي، واقتراحات Google اختيارية (مقفولة افتراضيًا).
- صفحة بداية فيها مربع بحث واختصارات سريعة (ChatGPT، X، Google، Colab) وطقس محلي بدون تحديد الموقع الجغرافي، تكتب اسم المدينة بنفسك.
- المفضلة (حتى 100 صفحة)، سجل زيارات محلي، بحث داخل الصفحة، مشاركة رابط الصفحة، ومسح بيانات التصفح.

### القراءة والتصدير
- وضع قراءة هادئة: يعرض محتوى الصفحة في عمود أضيق بتباعد أوسع للفقرات.
- توحيد الخط العربي داخل المواقع، وتلوين فاتح أو داكن للصفحات، مع استثناء الأيقونات والرموز.
- تصدير نص الصفحة إلى TXT: كل الصفحة، أو من موضع التمرير إلى الأسفل، أو من أسفل الصفحة إلى أعلاها، مع إمكانية تحديد عبارة بداية وعبارة توقف.
- الحفظ يتم على دفعات، والملف الناقص لا يُعتمد: إما تحصل على ملف كامل، أو رسالة توضح السبب.
- تنظيم المستند بـGemini اختياري وبموافقتك: يصنّف المستند وينسّقه، مع فحص أن النص الأصلي لم يتغيّر.
- لقطة شاشة PNG بجودة كاملة.

### مساعد Gemini
- تكتب المهمة بالعربي، والمساعد يقرأ عناصر الصفحة وينفّذ خطوة بخطوة، ويتحقق من أثر كل خطوة قبل الانتقال لغيرها.
- لا يعتبر المهمة ناجحة قبل وجود فعل متحقق منه، ويرفض إعلان الاكتمال بدونه.
- الإرسال والحذف والنشر تحتاج تأكيدك قبل التنفيذ.
- لا يكتب داخل حقول كلمات المرور أو حقول التحقق والبيانات الحساسة، تكملها بنفسك.
- ينبّهك لو كانت الصفحة تحتوي نصًا يحاول توجيه المساعد لخطوة حساسة.
- يمكنك إرفاق مستند نصي من الجهاز ليعمل عليه المساعد (حتى 1.5 مليون حرف).
- مفتاح API يُحفظ مشفّرًا على الجهاز عبر Android Keystore، وقائمة النماذج قابلة للتحديث من الإعدادات، والنموذج الافتراضي `gemini-3.5-flash-lite`.

### الحماية
- فلتر DNS داخل المتصفح عبر DNS-over-HTTPS، بمزوّدين معروفين: AdGuard، Mullvad، Cloudflare Family، CleanBrowsing Adult، CleanBrowsing Family، AdGuard Family، Mullvad Family، OpenDNS FamilyShield.
- صفحة حجب واضحة عند حجب الموقع، وكاش 10 دقائق لتقليل الطلبات، وفشل مفتوح 15 ثانية لو تعطّل المزود حتى لا يتوقف التصفح.
- زر لنسخ اسم المضيف وفتح إعدادات Private DNS في أندرويد.
- بحث آمن مفروض في Google وBing وDuckDuckGo.

### أدوات إضافية
- مدير تنزيلات: متابعة التقدم، إعادة التنزيل، حذف التنزيل والملف، فتح الملف، ونسخ رابط المصدر.
- عارض أكواد SVG مع تنقية الكود قبل المعاينة.

## الخصوصية والأذونات
- إذن واحد فقط: الإنترنت. لا موقع جغرافي، لا جهات اتصال، لا كاميرا، لا ميكروفون، ولا صلاحية تخزين. اختيار ملف للإرفاق أو للحفظ يكون من منتقي ملفات أندرويد نفسه وبموافقتك.
- لا حسابات، لا تحليلات، لا تتبّع، ولا إعلانات.
- النسخ الاحتياطي معطّل، فبيانات المتصفح لا تُرفع إلى Google.
- لا يحفظ كلمات المرور ولا يملأها.
- السجل والمفضلة والتبويبات محفوظة على الجهاز فقط.
- نص الصفحة لا يُرسل إلى Gemini إلا بعد موافقتك، ويمكنك الحفظ بدون أي اتصال بالخدمة.

## التثبيت
1. نزّل ملف APK من صفحة Releases.
2. افتح الملف، وإذا ظهرت رسالة "تثبيت من مصدر غير معروف" اسمح بها للمرة الواحدة.
3. افتح OQAB.
4. للمساعد فقط: افتح الإعدادات، ألصق مفتاح Gemini API، اضغط حفظ. المفتاح اختياري، والمتصفح يعمل بدونه.

كل الإصدارات تُوقّع بنفس مفتاح النشر، فالتحديث الجديد يثبت فوق القديم بدون حذف التطبيق. النسخة الجانبية (`side`) بحزمة مختلفة، فتُثبَّت بجانب التطبيق الأساسي وتُحدَّث فوق النسخ الجانبية السابقة.

## التحقق من التوقيع
شهادة التوقيع SHA-256:

```
023e7d007b36a84dd2244c0b15e2dfc6e1bd0ec444b64926611a9c6e48f038bb
```

للفحص على جهاز كمبيوتر:

```
apksigner verify --print-certs OQAB-0.4.70-side_0_o619.apk
```

## ملاحظات وحدود
- فلتر DNS يحجب طلبات المتصفح فقط، ولا يغيّر إعداد DNS في النظام. يوجد زر ينقلك لإعداد Private DNS لو أردت الحجب على مستوى الجهاز.
- الحجب قائم على رد مزوّد DNS، وليس محرك قواعد تجميلية، وقد تظهر بعض العناصر من ذاكرة التخزين المؤقت.
- بعض المواقع تقاوم تغيير الخط أو الألوان، خصوصًا التي تعتمد على أنماط داخلية صارمة.
- تصدير النص يمرّ على الصفحة ويجمع المحتوى أثناء التمرير، والصفحات التي تحمّل محتواها عند النزول تُجمع وهي تُحمَّل.
- الحد الأقصى لنص الصفحة 20 مليون حرف، وللملف 50 ميجابايت.

## آخر تحديث: 0.4.70-side
- نسخة جانبية بحزمة `com.ahmadgad.naqi.side`، تُثبَّت بجانب تطبيق OQAB الأساسي. موقّعة بنفس مفتاح النشر مثل 0.4.69.

## آخر تحديث: 0.4.69
- إزالة صفحة محاكي X من التطبيق، وبلاطتها من صفحة البداية. الباقي زي 0.4.68 بالحرف.
- 0.4.68 كان فيه قسم DNS وحجب المواقع بثمانية مزودين، ومحاكي X، وتحسين لقطة عناصر الصفحة للمساعد.

---

# OQAB (English)

A lightweight Arabic-first Android browser with a built-in Gemini assistant that follows Arabic instructions inside the page, step by step, and exports page text to TXT.

- **Version:** 0.4.70-side (versionCode 89)
- **Package:** `com.ahmadgad.naqi.side` (side variant, installs alongside the main OQAB app)
- **Android:** 8.0 and newer (minSdk 26, targetSdk 36)
- **APK size:** about 3.1 MB
- **Download:** signed APK from the Releases page of this repository
- **Source code:** not published

## Features
- Full right-to-left Arabic interface, bundled Arabic font, light, dark or system theme, address bar at the top or bottom.
- HTTPS only: plain `http://` links show a blocked page instead of loading.
- Up to 20 tabs, 12 pinnable tabs that return after restart, and a saved tabs list.
- Smart address bar: URL or search, local history suggestions, optional Google suggestions (off by default).
- Start page with search, quick shortcuts and local weather by city name, no geolocation.
- Bookmarks (up to 100), local history, find in page, share link, clear browsing data.
- Quiet reading mode, unified Arabic typography and light or dark page theming.
- Page text export to TXT: whole page, from the current scroll position down, or bottom to top, with optional start and stop phrases. Chunked writes, never a partial file.
- Optional Gemini document formatting that checks the original text is preserved.
- Full quality PNG screenshot.
- Gemini assistant: Arabic task input, step-by-step page actions with local verification of each step's effect, confirmation before send, delete or publish, refuses to type into password and verification fields, warns about page text that tries to direct the agent, and can work on an attached text document (up to 1.5M characters). API key stored encrypted with Android Keystore; default model `gemini-3.5-flash-lite`.
- DNS filter over DNS-over-HTTPS with eight providers (AdGuard, Mullvad, Cloudflare Family, CleanBrowsing Adult, CleanBrowsing Family, AdGuard Family, Mullvad Family, OpenDNS FamilyShield), a blocked page, 10 minute cache and 15 second fail-open.
- Enforced SafeSearch on Google, Bing and DuckDuckGo.
- Download manager and SVG code viewer with sanitizing.

## Privacy
- One permission only: internet. No location, contacts, camera, microphone or storage permission. Picking a file to attach or save uses Android's own file picker with your approval.
- No accounts, analytics, tracking or ads.
- Backup disabled, so browser data is not uploaded to Google.
- No password saving or autofill.
- History, bookmarks and tabs stay on the device.
- Page text is sent to Gemini only after your approval.

## Install
1. Download the APK from Releases.
2. Open it and allow install from unknown sources once.
3. Open OQAB.
4. For the assistant only: open Settings, paste a Gemini API key, save. The browser works without a key.

All releases are signed with the same key, so updates install over the previous version. The side variant uses a different package, so it installs alongside the main app and updates over previous side installs.

## Signature
Certificate SHA-256:

```
023e7d007b36a84dd2244c0b15e2dfc6e1bd0ec444b64926611a9c6e48f038bb
```

## Notes
- The DNS filter blocks browser requests only and does not change the system DNS. A button opens Android's Private DNS settings if you want device-wide blocking.
- Blocking relies on the DNS provider's answer, not a cosmetic filter engine.
- Some sites resist font and color changes.
- Page text limit is 20 million characters, file limit 50 MB.
