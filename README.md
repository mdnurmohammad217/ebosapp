# EbosBD Android App

https://ebosbd.com সাইটের Android অ্যাপ (WebView)।

**সর্বশেষ APK ডাউনলোড (মোবাইল থেকে সরাসরি):**
https://github.com/mdnurmohammad217/ebosapp/releases/latest/download/EbosBD.apk

`main` branch-এ কিছু push করলেই নতুন APK নিজে থেকে তৈরি হয়ে নতুন Release-এ যোগ হয়।

## APK বানানোর সহজ উপায়: GitHub (কম্পিউটারে কিছু install করা লাগবে না)

1. GitHub-এ একটা **Private** repository খুলুন (যেমন `ebosbd-app`)।
2. এই ফোল্ডারের সব ফাইল সেখানে upload করুন। লুকানো `.github` ফোল্ডারটাও যেন যায়।
   - সহজ উপায়: `git init && git add . && git commit -m init && git remote add origin <repo-url> && git push -u origin main`
3. Repo-র **Actions** ট্যাবে যান। "Build APK" নিজে থেকেই চালু হবে (৩–৫ মিনিট লাগে)।
4. কাজ শেষ হলে নিচে **Artifacts → EbosBD-APK** ডাউনলোড করুন। zip খুললে `EbosBD-1.0-release.apk` পাবেন।

## Android Studio দিয়ে

ফোল্ডারটা Android Studio-তে Open করুন → **Build → Build App Bundle(s) / APK(s) → Build APK(s)**।
বা টার্মিনালে: `./gradlew assembleRelease`
APK পাবেন এখানে: `app/build/outputs/apk/release/`

## মোবাইলে install

APK ফাইলটা ফোনে পাঠিয়ে ট্যাপ করুন। "Unknown sources / Install unknown apps" অনুমতি চাইলে Allow দিন।

## জরুরি: signing key

Signing key (`.jks`) এই repo-তে **রাখা হয়নি**, কারণ repo-টা public। কখনো repo-তে commit করবেন না।
Key সেট না থাকলে GitHub একটা অস্থায়ী key দিয়ে sign করে, তাই পরের build install করতে আগের অ্যাপ uninstall করতে হতে পারে।
স্থায়ী key ব্যবহার করতে: repo → Settings → Secrets and variables → Actions → New repository secret:
- `KEYSTORE_BASE64` = `.jks` ফাইলের base64 (`base64 -w0 ebosbd-release.jks`)
- `KEYSTORE_PASSWORD` = key-এর password (key alias `ebosbd` হতে হবে)

## নতুন version দিতে

`app/build.gradle`-এ `versionCode` ১ বাড়ান (1 → 2) আর `versionName` বদলান (1.0 → 1.1), তারপর আবার build করুন।

## কী কী আছে

- ebosbd.com অ্যাপের ভেতরেই খোলে; login/cart মনে থাকে (cookies)
- Facebook, WhatsApp, YouTube, ফোন নম্বর (tel:), email লিংক আলাদা অ্যাপে খোলে
- ফাইল/ছবি upload, ফাইল download
- Back বাটনে আগের পেজ; হোমে দুবার Back চাপলে বের হয়
- ইন্টারনেট না থাকলে "আবার চেষ্টা করুন" স্ক্রিন
- লোডিং প্রোগ্রেস বার (কমলা)
- ebosbd.com লিংক ক্লিক করলে অ্যাপে খোলার অপশন

## পরিবর্তন করতে চাইলে

- সাইটের URL: `MainActivity.java` → `HOME_URL`
- কোন সাইট বাইরে খুলবে: `MainActivity.java` → `EXTERNAL_HOSTS`
- অ্যাপের নাম: `res/values/strings.xml`
- রং: `res/values/colors.xml`
