# ProxyNest - One-Click Proxy & V2Ray Config Finder

<p align="center">
  <img src="preview.png" alt="ProxyNest extension icon" width="42">
</p>

<p align="center">
  <a href="#browser-extension">Browser extension</a> · <a href="#local-web-app">Local web app</a>
  <br>
  <a href="#افزونه-مرورگر">افزونهٔ مرورگر</a> · <a href="#نسخه-وب-محلی">نسخهٔ وب محلی</a>
</p>

<div dir="ltr" lang="en">

## 🌍 English

ProxyNest lets you find V2Ray configurations and HTTP(S), SOCKS4 and SOCKS5 proxies, then copy an entry into your preferred client. Use the **browser extension** for quick access from the toolbar or run the **local web app** to search, filter and save entries on your device.

### Browser extension

The lightweight extension opens a dark popup with one-click copying. It fetches updated lists from GitHub when you open it or select a protocol. It includes no ads or tracking.

#### Firefox

[![Get on Firefox](https://img.shields.io/badge/Firefox-Add_on-FF7139?logo=firefox-browser&logoColor=white)](https://addons.mozilla.org/en-US/firefox/addon/proxynest-by-aliilapro/)

#### Chrome and Edge

1. Download the extension ZIP from [Releases](https://github.com/ALIILAPRO/ProxyNest/releases) and extract it.
2. Open `chrome://extensions` in Chrome or `edge://extensions` in Edge.
3. Enable **Developer mode**, choose **Load unpacked**, then select the folder containing `manifest.json`.

#### Using the extension

Click the ProxyNest toolbar icon, choose a protocol and select **Copy** beside an entry. Paste it into your client.

### Local web app

The Python edition runs on Windows, macOS and Linux. It opens a local page in your browser and listens only on `127.0.0.1`. The interface, Vazirmatn font and server are bundled in [ProxyNest.py](ProxyNest.py). You need **Python 3.8 or newer** with SQLite support and a modern browser. The app uses only the Python standard library.

![ProxyNest in English showing the V2Ray filter, search field, favorite stars and copy buttons](screenshots/proxynest-en.png)

*English interface with sample entries. Use the language button in the header to switch between English and Persian.*

#### Run the app

Open [ProxyNest.py](ProxyNest.py) on GitHub, select **Download raw file**, then open a terminal in the folder where you saved it.

**Windows**

```powershell
python ProxyNest.py
```

**macOS and Linux**

```sh
python3 ProxyNest.py
```

Your browser opens automatically. The default address is `http://127.0.0.1:8765/`. If that port is busy, ProxyNest selects a free one. The terminal prints the exact address. Keep the terminal open while using the app and press `Ctrl+C` to stop it.

#### Search, save and use lists offline

- **Search and filter.** Choose a protocol and search by name or address. In V2Ray, choose a **Config type** such as VLESS or VMess to filter the entire list. **Copy** copies the full entry, even when the preview is shortened.
- **Favorites.** Select the star beside an entry to save a local copy. You can still find it in **Favorites** after the source removes it. Select the star again to remove your copy.
- **Offline access.** Each protocol needs one successful fetch from GitHub. If a later fetch fails, the app shows the last saved list with its original fetch time. You can search and copy entries after restarting the app offline.
- **Refresh.** The active list refreshes automatically after about five minutes while the page is visible. Select **Refresh** to request an update immediately.

#### Launch options and local data

ProxyNest stores the last successful fetch for each protocol and your favorites in `proxynest.sqlite3`. The browser remembers your language choice.

| Option | Effect |
| --- | --- |
| `--port 9000` | Use port 9000. Use `--port 0` to select a free port. |
| `--no-browser` | Print the local URL for you to open manually. |
| `--data-dir ./data` | Store the database in the specified folder. |

| System | Default data directory |
| --- | --- |
| Windows | `%LOCALAPPDATA%\ProxyNest` |
| macOS | `~/Library/Application Support/ProxyNest` |
| Linux | `$XDG_DATA_HOME/ProxyNest`, or `~/.local/share/ProxyNest` when unset |

### Sources and license

The two editions use [v2rayNG-Config](https://github.com/ALIILAPRO/v2rayNG-Config) for V2Ray configurations and [Proxy](https://github.com/ALIILAPRO/Proxy) for HTTP(S), SOCKS4 and SOCKS5 lists.

[GNU General Public License v3.0](LICENSE) © [ALIILAPRO](https://github.com/ALIILAPRO) · [Telegram](https://t.me/aliilapro)

The web app includes [Vazirmatn](https://github.com/rastikerdar/vazirmatn) under the SIL Open Font License 1.1. The font license is included in `ProxyNest.py`.

</div>

---

<div dir="rtl" lang="fa" align="right">

## فارسی

با **پروکسی‌نست** می‌توانید کانفیگ‌های V2Ray و پراکسی‌های HTTP(S)، SOCKS4 و SOCKS5 را پیدا کنید و آدرس دلخواهتان را با یک کلیک کپی کنید. **افزونهٔ مرورگر** فهرست‌ها را از نوار ابزار در دسترس می‌گذارد. **نسخهٔ وب محلی** امکان جست‌وجو، فیلتر و ذخیرهٔ موارد دلخواه روی دستگاه را هم دارد.

### افزونه مرورگر

این افزونهٔ سبک با باز کردن پنجرهٔ افزونه یا انتخاب یک پروتکل، فهرست تازه را از گیت‌هاب می‌گیرد. رابط آن تیره است و بدون تبلیغات و ردیابی کار می‌کند.

#### فایرفاکس

[![دریافت برای فایرفاکس](https://img.shields.io/badge/Firefox-دانلود-FF7139?logo=firefox-browser&logoColor=white)](https://addons.mozilla.org/en-US/firefox/addon/proxynest-by-aliilapro/)

#### کروم و اج

1. فایل ZIP افزونه را از [صفحهٔ انتشارها](https://github.com/ALIILAPRO/ProxyNest/releases) دانلود و از حالت فشرده خارج کنید.
2. در کروم `chrome://extensions` و در اج `edge://extensions` را باز کنید.
3. گزینهٔ **Developer mode** را فعال کنید. سپس **Load unpacked** را بزنید و پوشه‌ای را انتخاب کنید که فایل `manifest.json` در آن قرار دارد.

#### استفاده از افزونه

روی آیکون ProxyNest در نوار ابزار مرورگر کلیک کنید، پروتکل را انتخاب کنید و کنار مورد دلخواه **Copy** را بزنید. سپس آدرس کپی‌شده را در کلاینت خود وارد کنید.

### نسخه وب محلی

نسخهٔ پایتون روی ویندوز، macOS و لینوکس اجرا می‌شود. برنامه صفحه‌ای محلی در مرورگر باز می‌کند و فقط روی نشانی `127.0.0.1` به درخواست‌ها پاسخ می‌دهد. رابط وب، فونت وزیرمتن و سرور همگی داخل فایل [ProxyNest.py](ProxyNest.py) قرار دارند. برای اجرا به **پایتون ۳.۸ یا جدیدتر** با پشتیبانی از SQLite و یک مرورگر به‌روز نیاز دارید. برنامه فقط از کتابخانهٔ استاندارد پایتون استفاده می‌کند.

![نمای فارسی پروکسی‌نست با فیلتر نوع کانفیگ، کادر جست‌وجو، ستاره‌ها و دکمه‌های کپی](screenshots/proxynest-fa.png)

*نمای فارسی با داده‌های نمونه. با دکمهٔ بالای صفحه می‌توانید بین فارسی و انگلیسی جابه‌جا شوید.*

#### راه‌اندازی

فایل [ProxyNest.py](ProxyNest.py) را در گیت‌هاب باز کنید و **Download raw file** را بزنید. در پوشه‌ای که فایل را ذخیره کرده‌اید، ترمینال را باز کنید و دستور مربوط به سیستم‌عامل خود را اجرا کنید.

**ویندوز**

<div dir="ltr" align="left">

```powershell
python ProxyNest.py
```

</div>

**لینوکس و macOS**

<div dir="ltr" align="left">

```sh
python3 ProxyNest.py
```

</div>

مرورگر خودکار باز می‌شود. نشانی پیش‌فرض `http://127.0.0.1:8765/` است. اگر این درگاه مشغول باشد، برنامه یک درگاه آزاد انتخاب می‌کند. نشانی دقیق در ترمینال نمایش داده می‌شود. هنگام استفاده، ترمینال را باز نگه دارید و برای توقف برنامه در همان پنجره `Ctrl+C` بزنید.

#### جست‌وجو، علاقه‌مندی‌ها و استفادهٔ آفلاین

- **جست‌وجو و فیلتر.** پروتکل را انتخاب کنید و نام یا بخشی از آدرس را جست‌وجو کنید. در بخش V2Ray می‌توانید با فیلتر «نوع کانفیگ» فقط مواردی مثل VLESS یا VMess را ببینید. دکمهٔ «کپی» آدرس کامل را کپی می‌کند، حتی اگر روی صفحه کوتاه نمایش داده شود.
- **علاقه‌مندی‌ها.** ستارهٔ کنار هر مورد را بزنید تا یک نسخه روی دستگاه ذخیره شود. اگر منبع آن را حذف کند، همچنان از بخش «علاقه‌مندی‌ها» به آن دسترسی دارید. برای حذف نسخهٔ ذخیره‌شده دوباره ستاره را بزنید.
- **دسترسی آفلاین.** فهرست هر پروتکل را یک بار با موفقیت از گیت‌هاب دریافت کنید. اگر دریافت بعدی ناموفق باشد، برنامه آخرین فهرست ذخیره‌شده را با زمان دریافت آن نشان می‌دهد. حتی اگر برنامه را در حالت آفلاین دوباره اجرا کنید، می‌توانید در آن فهرست جست‌وجو کنید و آدرس‌ها را کپی کنید.
- **تازه‌سازی.** وقتی صفحه در حال نمایش است، فهرست فعال تقریباً هر پنج دقیقه به‌روز می‌شود. برای دریافت فوری فهرست، «تازه‌سازی» را بزنید.

#### تنظیمات اجرا و محل ذخیره

برنامه آخرین فهرست هر پروتکل و علاقه‌مندی‌ها را در فایل `proxynest.sqlite3` ذخیره می‌کند. مرورگر هم زبان انتخابی شما را به خاطر می‌سپارد.

| گزینه | کاربرد |
| --- | --- |
| `--port 9000` | اجرا روی درگاه ۹۰۰۰. برای انتخاب خودکار یک درگاه آزاد از `--port 0` استفاده کنید. |
| `--no-browser` | نمایش نشانی در ترمینال برای باز کردن دستی صفحه |
| `--data-dir ./data` | ذخیرهٔ پایگاه داده در پوشهٔ دلخواه |

| سیستم‌عامل | پوشهٔ پیش‌فرض داده‌ها |
| --- | --- |
| ویندوز | `%LOCALAPPDATA%\ProxyNest` |
| macOS | `~/Library/Application Support/ProxyNest` |
| لینوکس | `$XDG_DATA_HOME/ProxyNest` یا در صورت تنظیم‌نشدن این متغیر، `~/.local/share/ProxyNest` |

### منابع و مجوز

هر دو نسخه کانفیگ‌های V2Ray را از [v2rayNG-Config](https://github.com/ALIILAPRO/v2rayNG-Config) و فهرست‌های HTTP(S)، SOCKS4 و SOCKS5 را از [Proxy](https://github.com/ALIILAPRO/Proxy) می‌گیرند.

[مجوز عمومی گنو نسخهٔ ۳](LICENSE) © [ALIILAPRO](https://github.com/ALIILAPRO) · [تلگرام](https://t.me/aliilapro)

نسخهٔ وب از فونت [وزیرمتن](https://github.com/rastikerdar/vazirmatn) با مجوز SIL Open Font License 1.1 استفاده می‌کند. متن مجوز فونت در فایل `ProxyNest.py` قرار دارد.

</div>
