# DZ Chat — সম্পূর্ণ গাইড (বাংলা)

## কী কী তৈরি হয়েছে

| ফাইল | বর্ণনা |
|---|---|
| `DZ-Chat.apk` | এখনই ইনস্টল করার মতো তৈরি APK — নাম **DZ Chat**, Telegram v13.4.6 ভিত্তিক |
| `DZ-Chat-source.zip` | Telegram-Android সোর্স কোড, নাম বদলে **DZ Chat** + GitHub Actions বিল্ড ওয়ার্কফ্লো |
| `DZ-Chat-signing.keystore` | APK সাইন করার key (পাসওয়ার্ড নিচে) |
| `dz-chat-backend-source.zip` | Enzonic Deploy-এ চলমান backend-এর সোর্স কোড |

## ১. APK ইনস্টল করা

1. `DZ-Chat.apk` ফোনে নিন ও ইনস্টল করুন (Unknown sources চালু লাগবে)।
2. প্যাকেজ: `org.telegram.messenger.web` — Google Play-এর Telegram **বা** অফিসিয়াল APK-র পাশাপাশি ইনস্টল থাকতে পারবে।
3. লঞ্চারে নাম দেখাবে **DZ Chat**; ভেতরের সব ফিচার Telegram v13.4.6-এর মতোই কাজ করবে (আইকন এখনো Telegram-এর — শুধু নাম বদলানোর নির্দেশ ছিল)।

**সাইনিং তথ্য** (ভবিষ্যতে আপডেট দিলে একই key দিয়ে সাইন করতে হবে, নাহলে পুরনোটার উপর ইনস্টল হবে না):
- Keystore: `DZ-Chat-signing.keystore`, alias `dzchat`
- Store/Key পাসওয়ার্ড: `dzchat2026`

## ২. Backend (deploy.enzonic.com) — চালু আছে

- **URL:** https://dz-chat-backend.enzonic.dev
- API: `/api/health`, `/api/info`, `/api/auth/register`, `/api/auth/login`, `/api/auth/me`, `/api/messages` (POST/GET)
- সব endpoint টেস্ট করা হয়েছে — register, login, token auth, message send/read সব পাস।
- কনসোল: https://deploy.enzonic.com (আপনার অ্যাকাউন্ট, project: `dz-chat-backend`)
- ডেটা মেমোরিতে থাকে (ডেমো); স্থায়ী স্টোরেজের জন্য Enzonic-এ libSQL/Postgres ডাটাবেস যোগ করলে হবে।
- আপনার API key কোনো ফাইলে রাখা হয়নি — শুধু ডিপ্লয়ের সময় ব্যবহার হয়েছে।

## ৩. Login / OTP সমস্যা — গুরুত্বপূর্ণ ব্যাখ্যা

**Email OTP-তে login বদলানো সম্ভব নয়, এবং SMS verification "সরানো"ও যায় না।** কারণ:
- OTP কোড Telegram-এর **server** বানায় ও যাচাই করে; app শুধু তা দেখায়। Client (app) কতগুলো patch করলেই server-এর নিয়ম বদলায় না।
- Telegram-এর server-এ **email OTP দিয়ে অ্যাকাউন্ট verify করার কোনো ব্যবস্থাই নেই** — email শুধু 2-step verification-এর recovery-তে ব্যবহার হয়।
- App-এর UI পাল্টে email চাওয়ালে server তবু SMS কোডই চাইবে — login ভেঙে যাবে।

**যেটা করা যায় এবং কাজ করে:** নিজের `api_id` দিয়ে সোর্স থেকে বিল্ড করলে Telegram server থেকে **SMS OTP স্বাভাবিকভাবেই আসবে**। Re-signed APK আর official `api_id` (4) মেলে না বলেই server আটকে দিচ্ছিল — সোর্স কোডের `BuildVars.java`-তে সরাসরি লেখা আছে: *"works only on official app ids, disable on your forks"*।

### ধাপে ধাপে: নিজের api_id নেওয়া (ফ্রি, ৫ মিনিট)

1. ব্রাউজারে যান: **https://my.telegram.org** → আপনার ফোন নম্বর দিন → Telegram-এ যে login code আসবে সেটা দিয়ে ঢুকুন।
2. **API development tools** এ ক্লিক করুন।
3. App title: `DZ Chat`, Short name: `dzchat`, URL: খালি বা `https://dz-chat-backend.enzonic.dev`, Platform: Android, Description: যা খুশি → **Create application**.
4. যে **App api_id** (সংখ্যা) আর **App api_hash** (৩২ অক্ষরের স্ট্রিং) দেখাবে সেগুলো সংরক্ষণ করুন।

### ধাপে ধাপে: বিল্ড করা

**পথ ১ — GitHub Secrets দিয়ে (নিরাপদ):**
1. আপনার GitHub repo → Settings → Secrets and variables → Actions → New repository secret:
   - Name: `TELEGRAM_API_ID`, Value: আপনার api_id
   - Name: `TELEGRAM_API_HASH`, Value: আপনার api_hash
2. Actions ট্যাব → "Build DZ Chat APK" → Run workflow।
   (Workflow নিজে থেকেই BuildVars.java-তে credentials বসিয়ে নেবে।)

**পথ ২ — আমাকে দিলে quick APK ঠিক করে দেব:**
আপনার api_id/api_hash এখানে (চ্যাটে) পাঠালে আমি এখনকার `DZ-Chat.apk`-এর ভেতরের credentials পাল্টে rebuild + re-sign করে নতুন APK দিয়ে দেব। (api_id/api_hash অ্যাপ থেকে যে কেউ বের করতে পারে, তবু সতর্ক থাকতে চাইলে পথ ১ ব্যবহার করুন।)

## ৪. নিজের সোর্স থেকে আসল fork APK বিল্ড (GitHub Actions)

স্যান্ডবক্সে (2 CPU / 4GB RAM) পুরো Telegram-Android native বিল্ড সম্ভব নয় — তাই সোর্স থেকে আসল fork APK-র জন্য GitHub Actions ওয়ার্কফ্লো দেওয়া আছে:

1. `DZ-Chat-source.zip` খুলে GitHub-এ নতুন private/public repo-তে push করুন (submodule ফোল্ডারগুলো খালি — `git push` করলেই `.gitmodules` অনুযায়ী CI নিজে নামাবে)।
2. Repo-র **Actions** ট্যাবে গিয়ে "Build DZ Chat APK" workflow চালান (বা main/master-এ push করলেই চলবে)।
3. ২-৩ ঘণ্টা পর **Artifacts**-এ `DZ-Chat-APK` পাবেন — এটাই আপনার সোর্স থেকে বিল্ড হওয়া আসল DZ Chat APK (সাইন করা, release ভ্যারিয়েন্ট)।

> ওয়ার্কফ্লো ফাইল: `.github/workflows/build-apk.yml` (JDK 21, NDK 27.2.12479018, `assembleAfatRelease`)।
> প্যাকেজ নাম বদলাতে চাইলে `gradle.properties`-এ `APP_PACKAGE=com.dzchat.app` করুন (তখন নিজের Firebase প্রজেক্ট লাগবে, নইলে push notification কাজ করবে না)।

## ৫. কী কী বদলানো হয়েছে

- সোর্স: `TMessagesProj/src/main/res/values*/strings.xml` — `AppName` → **DZ Chat**, `AppNameBeta` → **DZ Chat Beta** (১০ ভাষা ফাইল)
- APK: `resources.arsc`-এর AppName মান বদল + নতুন key দিয়ে v1+v2 সাইন
- নতুন GitHub Actions ওয়ার্কফ্লো যোগ হয়েছে
- বাকি সবকিছু অপরিবর্তিত (শুধু নাম বদলানোর নির্দেশ ছিল)
