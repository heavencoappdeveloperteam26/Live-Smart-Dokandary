# Live Smart Dokandary — GitHub ও Install নির্দেশিকা

এই রিপোজিটরিতে তিন ধরনের বিল্ডের ব্যবস্থা আছে:

1. **Web/PWA:** `www/` ফোল্ডার — HTTPS ওয়েব লিংক থেকে Android, Windows, macOS ও সমর্থিত ব্রাউজারে Install/Add to Home Screen।
2. **Android:** `android/` ফোল্ডার — GitHub Actions থেকে APK artifact।
3. **Windows:** `desktop/` ফোল্ডার — GitHub Actions থেকে Windows `.exe` installer artifact।

## GitHub-এ প্রকাশ (প্রথমবার)

1. GitHub-এ লগইন করে **New repository** তৈরি করো। নাম দিতে পারো `live-smart-dokandary`।
2. ZIP ফাইলটি Extract করো।
3. Extract করা সব ফাইল ও ফোল্ডার রিপোজিটরির মূল (root) ফোল্ডারে Upload করো। ZIP ফাইলটিকে নিজে Upload করলে ওয়েবসাইট চালু হবে না।
4. Commit changes করো এবং নিশ্চিত করো ডিফল্ট branch-এর নাম `main`।
5. Repository → **Settings → Pages → Build and deployment → Source**-এ **GitHub Actions** নির্বাচন করো।
6. **Actions** ট্যাবে `Deploy installable web app to GitHub Pages` workflow সফল হওয়া পর্যন্ত অপেক্ষা করো।
7. Repository → Settings → Pages-এ প্রকাশিত ওয়েব ঠিকানা পাওয়া যাবে। সাধারণত:
   `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`

## ব্যবহারকারীরা কীভাবে Install করবে

- **Android Chrome:** ওয়েব লিংক খোলো → ব্রাউজারের মেনুতে `Install app` বা `Add to Home screen` চাপো।
- **Windows/কম্পিউটার Chrome বা Edge:** ওয়েব লিংক খোলো → address bar-এর Install আইকন বা browser menu → `Install`।
- **iPhone/iPad:** Safari-তে লিংক খোলো → Share → `Add to Home Screen`।
- **Facebook/WhatsApp:** পোস্টে বা মেসেজে প্রকাশিত ওয়েব লিংকটি শেয়ার করো। ছবিতে চাপলেই অ্যাপ ইনস্টল হয় না; ব্যবহারকারীকে ওয়েব লিংক খুলে Install করতে হবে।

## Android APK ও Windows EXE তৈরি

- Repository → **Actions**-এ গিয়ে `Build Android APK` workflow চালাও। সফল হলে workflow run-এর নিচে **Artifacts** থেকে APK নামাও।
- `Build Windows installer` workflow চালাও। সফল হলে **Artifacts** থেকে Windows installer ZIP নামাও; সেটি Extract করে `.exe` চালাতে হবে।
- Push to `main` করলেও এই দুই workflow স্বয়ংক্রিয়ভাবে চলে।

## গুরুত্বপূর্ণ

- PWA Install-এর জন্য সাইটটি HTTPS-এ প্রকাশিত হতে হবে।
- Android APK ও Windows EXE ব্যবহারকারীর ডিভাইসে আলাদাভাবে ইনস্টল করতে হয়; এগুলো Facebook পোস্টের ছবির ভেতরে এমবেড করা যায় না।
- APK বিতরণের আগে release signing, package ID, অ্যাপের নিরাপত্তা এবং বাস্তব ডিভাইসে পরীক্ষা করা উচিত। এই workflow-এর APK হলো debug build।
- GitHub-এ ZIP আপলোড করলেই GitHub নিজে থেকে repository তৈরি করে না; আগে repository তৈরি করে Extract করা ফাইলগুলো upload করতে হবে।
