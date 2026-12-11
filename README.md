# Color Sort Sortora — GitHub Pages (Google Play & AdMob Site)

This folder contains every static file needed to publish your official **Color Sort Sortora** website, **Privacy Policy**, **Terms of Use**, **Support page**, and **Google AdMob `app-ads.txt`** on GitHub Pages.

## Files Included

| File | Purpose |
| :--- | :--- |
| `index.html` | Official game landing page (Developer Website URL in Google Play Console) |
| `privacy.html` | Google Play & AdMob compliant Privacy Policy page |
| `terms.html` | Terms of Use page |
| `support.html` | Player Support, FAQ & Data Deletion instructions |
| `app-ads.txt` | Google AdMob authorized seller verification file |
| `site.json` | Easy-to-edit site metadata (developer name, email, Play Store link, URLs) |
| `config.json` | App modes, offline storage, and AdMob configuration metadata |
| `style.css` | Responsive offline stylesheet matching Color Sort Sortora's branding |

---

## راهنمای فارسی آپلود در GitHub و تنظیم در Google Play Console

### ۱) قبل از آپلود، این ۳ مورد را ویرایش کنید:
1. **`app-ads.txt`**: عبارت `pub-XXXXXXXXXXXXXXXX` را با **Publisher ID** واقعی حساب Google AdMob خودتان جایگزین کنید.
2. **`site.json`**:
   - مقدار `developerName` را به نام توسعه‌دهنده خودتان در Google Play تغییر دهید.
   - `YOUR_GITHUB_USERNAME` را با نام کاربری گیت‌هاب خود جایگزین کنید.
   - `playStoreUrl` را با `packageName` واقعی اپلیکیشن اندروید خود (مثلاً `com.yourname.sortora`) تنظیم کنید.
3. **`config.json`**: مقدار `packageName` را مطابق با `applicationId` برنامه اندرویدتان تغییر دهید.

### ۲) آپلود در GitHub Pages (توصیه مهم برای AdMob)
برای اینکه Google AdMob فایل `app-ads.txt` را بشناسد، بهتر است نام ریپازیتوری گیت‌هاب شما دقیقاً به این شکل باشد:
`YOUR_USERNAME.github.io`

1. یک ریپازیتوری جدید (Public) با نام `YOUR_USERNAME.github.io` در گیت‌هاب بسازید.
2. تمام فایل‌های داخل پوشه `github-pages` را مستقیماً در **ریشه (Root)** ریپازیتوری آپلود کنید.
3. به بخش **Settings → Pages** بروید، Source را روی **Deploy from a branch** بگذارید، شاخه `main` و پوشه `/ (root)` را انتخاب و ذخیره کنید.
4. بعد از ۱ تا ۲ دقیقه لینک‌های شما آماده است:
   - **Website (Developer Website):** `https://YOUR_USERNAME.github.io/`
   - **Privacy Policy URL:** `https://YOUR_USERNAME.github.io/privacy.html`
   - **Support URL:** `https://YOUR_USERNAME.github.io/support.html`
   - **AdMob app-ads.txt:** `https://YOUR_USERNAME.github.io/app-ads.txt`

### ۳) لینک‌ها را در کجای Google Play Console وارد کنید؟
- **App content → Privacy policy:** آدرس `https://YOUR_USERNAME.github.io/privacy.html` را وارد کنید.
- **Store settings → Store listing contact details → Website:** آدرس `https://YOUR_USERNAME.github.io/` را وارد کنید (این فیلد برای تایید `app-ads.txt` در AdMob ضروری است).
- در فایل `src/config.ts` بازی نیز مقدار `PRIVACY_URL` را به `https://YOUR_USERNAME.github.io/privacy.html` تغییر دهید تا دکمه Privacy Policy داخل بازی به صفحه واقعی شما باز شود.

### ۴) راهنمای فرم Data Safety در Google Play (برای نسخه AdMob)
- **Does your app collect or share any of the required user data types?** → **Yes** (به دلیل استفاده از Google AdMob SDK)
- **Data types:** `Device or other IDs` (Advertising ID) و در صورت استفاده از AdMob استاندارد: `Approximate location` و `App interactions / Diagnostics` برای **Advertising or marketing** و **Fraud prevention**.
- **Is all of the user data collected by your app encrypted in transit?** → **Yes**
- **Do you provide a way for users to request that their data is deleted?** → اپلیکیشن حساب کاربری ندارد (Account creation: **No**).
