# অনলাইন খেলা চালু করা (একবারই করতে হবে, ১৫ মিনিটের মতো)

অনলাইন খেলায় বন্ধুদের ফোনগুলো Google-এর ফ্রি **Firebase** ডেটাবেস দিয়ে একে অপরের সাথে যুক্ত হয়। ফ্রি প্ল্যানেই চলে (Spark প্ল্যান), কোনো কার্ড লাগে না।

## ধাপ ১: Firebase প্রজেক্ট বানাও
1. https://console.firebase.google.com খুলে নিজের Google অ্যাকাউন্ট দিয়ে ঢোকো।
2. **Create a project** চাপো। নাম দাও `adda-games`। Google Analytics বন্ধ রাখতে পারো। তারপর **Create project** চাপো।

## ধাপ ২: Anonymous লগইন চালু করো
1. বাঁয়ের মেনুতে **Build → Authentication → Get started** চাপো।
2. **Sign-in method** ট্যাব থেকে **Anonymous** বেছে **Enable** চালু করে **Save** চাপো।

## ধাপ ৩: Realtime Database বানাও
1. **Build → Realtime Database → Create Database** চাপো।
2. Location হিসেবে **Singapore (asia-southeast1)** বেছে নাও।
3. **Start in locked mode** বেছে **Enable** চাপো।
4. **Rules** ট্যাবে যা লেখা আছে সব মুছে `firebase/database.rules.json` ফাইলের পুরো লেখাটা পেস্ট করে **Publish** চাপো।

## ধাপ ৪: ওয়েব অ্যাপ যোগ করো, সেটিং কপি করো
1. ⚙️ → **Project settings → General** → নিচে **Your apps** → **Web** (`</>`) আইকন।
2. App nickname `adda-web` দিয়ে **Register app** চাপো।
3. যে `firebaseConfig = { ... }` দেখাবে, **সেটা কপি করে Claude-কে পাঠাও** (অথবা `online-config.js`-এ `window.JODA_FIREBASE = { ... };` হিসেবে বসাও)।

## ধাপ ৫: নিজের সাইটের ঠিকানা যোগ করো
**Authentication → Settings → Authorized domains → Add domain** চাপো, দাও `aniknawshadbinafsad-rgb.github.io`।

## প্রশ্ন
**এই সেটিং কি গোপন রাখতে হবে?** না। রুমের সুরক্ষা আসে ধাপ ৩-এর Rules থেকে।

**ফ্রি-তে কতটা চলবে?** একসাথে ১০০টা সংযোগ, ১ GB জমা আর মাসে প্রায় ১০ GB ডাউনলোড ফ্রি। একটা খেলায় কয়েক কিলোবাইট লাগে।
