# হিসাবযন্ত্র — বাংলা ৩ডি ক্যালকুলেটর (মোবাইল থেকে APK তৈরির গাইড)

এই ফোল্ডারটি **১০০% অফলাইন** ও কোনো বাইরের ইন্টারনেট/CDN ছাড়াই Android অ্যাপ (APK) ও PWA হিসেবে চলার জন্য তৈরি।

## ফাইল তালিকা
- `index.html` — সম্পূর্ণ ৩ডি বাংলা ক্যালকুলেটর (Pure CSS + JS)
- `manifest.json` — বাংলা নাম, আইকন ও অ্যাপ তথ্য
- `sw.js` — অফলাইন Service Worker
- `icon-192.png`, `icon-512.png` — অ্যাপ আইকন
- `.github/workflows/build-apk.yml` — GitHub ক্লাউড থেকে অটোমেটিক APK বিল্ড ফাইল

---

## পদ্ধতি ১: সবচেয়ে সহজ (GitHub + PWABuilder — মোবাইল ব্রাউজার দিয়ে)
1. ফোনের ব্রাউজার থেকে **github.com**-এ গিয়ে একটি ফ্রি **Public Repository** তৈরি করুন (যেমন: `hisabjontro`)।
2. **Add file → Upload files** থেকে `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png` আপলোড করে **Commit changes** দিন।
3. Repository-এর **Settings → Pages**-এ গিয়ে **Branch: `main`** সিলেক্ট করে **Save** দিন। ১–২ মিনিট পর আপনার একটি লাইভ লিঙ্ক তৈরি হবে।
4. **pwabuilder.com**-এ গিয়ে ওই লিঙ্কটি বসান → **Package for stores → Android → Generate Package** ক্লিক করে ফোনে `.zip` ডাউনলোড করুন। ভেতরেই পাবেন রেডি **APK** ও **AAB**!

---

## পদ্ধতি ২: সরাসরি অফলাইন Capacitor APK (GitHub Actions দিয়ে)
1. GitHub-এ **`.github/workflows/build-apk.yml`** ফাইলটিও আপলোড করুন।
2. Repository-এর **Actions** ট্যাবে যান → **Build Android APK** চলবে (প্রায় ৩–৫ মিনিট)।
3. সবুজ টিক চিহ্ন এলে নিচে **Artifacts** থেকে `hisabjontro-bangla-3d-calculator-apk` ডাউনলোড করে `.zip` আনজিপ করলেই পাবেন **`app-debug.apk`**।
4. ফোনে ট্যাপ করে ইনস্টল করুন!
