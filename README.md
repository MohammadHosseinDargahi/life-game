# Life Game | بازی زندگی

A complete visual, host-led life simulator that starts at **age 18** — where the important decisions begin.

شبیه‌ساز گرافیکی و کامل زندگی با **گرداننده**، شروع از **۱۸ سالگی**؛ جایی که تصمیم‌های مهم زندگی آغاز می‌شوند.

## Play online | بازی آنلاین

- **Landing page / صفحه انتخاب زبان:** https://mohammadhosseindargahi.github.io/life-game/
- **Persian version / نسخه فارسی:** https://mohammadhosseindargahi.github.io/life-game/fa/
- **English version / نسخه انگلیسی:** https://mohammadhosseindargahi.github.io/life-game/en/
- **Single-file bilingual game / نسخه تک‌فایل دوزبانه:** [`life-game.html`](./life-game.html)

The in-game **Settings** button switches between Persian (RTL) and English (LTR) at any time.

دکمه **تنظیمات** داخل بازی، در هر لحظه زبان را بین فارسی (راست‌به‌راست) و انگلیسی (چپ‌به‌راست) تغییر می‌دهد.

---

## English

### How it works

1. The **host** creates 1–5 characters/teams. Each character has a **separate tab**.
2. Characters start at **18 years old with a diploma** and choose a future path: university, a technical course, direct work, or a gap year.
3. The host visits characters **one by one**:
   - optionally triggers a **sudden event before the decision** (death of a loved one, illness, accident, inheritance, a good opportunity, and more),
   - hears and records that character's yearly decision,
   - then moves to the next character.
4. Allocate 10 time units each year between work, education, sport, family, fun, business/investing, and rest.

### Features

- **Host-led multiplayer** with separate tabs per character/team, turn order, round tracking, team summary/leaderboard, and the ability to add characters mid-game.
- **Sudden pre-decision events**, including news of a loved one's death: happiness drops, stress rises, and parents/spouses leave inheritance.
- **Death risk for every person** — you, parents, spouse/partner, children, and close friend — based on age, health, diseases, smoking, stress, and accident risk.
- **Education & careers:** medicine, engineering, humanities, art, and more; jobs from courier to physician and software developer.
- **Named homes and cars:** Pegah Studio, Orkideh Apartment, Khorshid Penthouse; Pride “Hamrah”, Peugeot 207 “Tondro”, Tesla “Future”, Mercedes “Negin”, and more — buy, sell, rent out, or buy with a loan.
- **Travel:** domestic destinations such as Kish and Qeshm, plus Tbilisi, Istanbul, Dubai, Europe, Japan, and the USA.
- **Family:** meet someone, date, marry, divorce, have and raise children, and continue the story through an adult child after death.
- **Money:** salaries, living costs, inflation, loans and debt, insurance, investments (gold, dollar, stocks, crypto…), businesses, promotion, retirement, and pensions.
- **Settings:** Persian/English, 6 appearance themes, density, text size, card corners, glass panels, reduced motion, host hints, automatic-event frequency, confirmations, sound effects, autosave, and reset.
- **Autosave** in the browser, achievements, a life-memoir timeline, and a net-worth chart.

### Run locally

No build step and no dependencies (except an optional Google Font with system-font fallback):

```bash
# Option 1: just open the file
open index.html        # landing page
open life-game.html    # single-file bilingual game

# Option 2: serve the folder
python -m http.server 8000
# then visit http://localhost:8000/
```

---

## فارسی

### روش بازی

1. **گرداننده** ۱ تا ۵ شخصیت/تیم می‌سازد؛ هر شخصیت یک **تب جدا** دارد.
2. شخصیت‌ها از **۱۸ سالگی با دیپلم** شروع می‌کنند و مسیر آینده را انتخاب می‌کنند: دانشگاه، دوره فنی، ورود مستقیم به کار یا پشت کنکور.
3. گرداننده **یکی‌یکی** سراغ هر شخص می‌رود:
   - در صورت نیاز، قبل از تصمیم یک **رویداد ناگهانی** می‌سازد؛ مثل خبر فوت یکی از عزیزان، بیماری، حادثه، ارث یا یک فرصت خوب،
   - تصمیم همان سال شخص را می‌شنود و ثبت می‌کند،
   - بعد نوبت شخص بعد شروع می‌شود.
4. هر سال ۱۰ واحد زمان بین کار، آموزش، ورزش، خانواده، تفریح، کسب‌وکار/سرمایه‌گذاری و استراحت تقسیم می‌شود.

### امکانات

- **چندنفره با گرداننده:** تب جدا برای هر شخص، ترتیب نوبت، شمارش دور، خلاصه تیم‌ها و افزودن شخصیت وسط بازی.
- **رویداد قبل از تصمیم:** خبر فوت عزیزان با کاهش شادی، افزایش استرس و پرداخت ارث؛ به‌علاوه بیماری، حادثه و خبرهای خوب.
- **خطر مرگ برای هر شخص:** خودت، پدر و مادر، همسر، فرزندان و دوست صمیمی؛ بر اساس سن، سلامت، بیماری، سیگار، استرس و ریسک حادثه.
- **تحصیل و شغل:** پزشکی، مهندسی، علوم انسانی، هنر و...؛ از پیک موتوری تا پزشک و توسعه‌دهنده نرم‌افزار.
- **خانه و ماشین‌های نام‌دار:** سوئیت «پگاه»، آپارتمان «ارکیده»، پنت‌هاوس «برج خورشید»؛ پراید «همراه»، پژو ۲۰۷ «تندرو»، تسلا «آینده»، مرسدس «نگین» و... با امکان خرید نقدی، وام، فروش و اجاره دادن.
- **سفر:** کیش و قشم تا تفلیس، استانبول، دبی، اروپا، ژاپن و آمریکا.
- **خانواده:** آشنایی، قرار، نامزدی، ازدواج، طلاق، فرزند و ادامه زندگی با فرزند بزرگسال بعد از مرگ شخصیت اصلی.
- **اقتصاد بازی:** حقوق، هزینه زندگی، تورم، وام و بدهی، بیمه، سرمایه‌گذاری در طلا/دلار/بورس/رمزارز، کسب‌وکار، ترفیع، بازنشستگی و مستمری.
- **تنظیمات کامل:** فارسی/انگلیسی، ۶ تم ظاهری، تراکم صفحه، اندازه متن، گوشه کارت‌ها، پنل شیشه‌ای، کاهش حرکت، راهنمای گرداننده، تکرار رویداد خودکار، تأییدها، افکت صدا، ذخیره خودکار و بازنشانی.
- **ذخیره خودکار** در مرورگر، افتخارات، روایت خاطرات زندگی و نمودار روند دارایی.

### اجرای محلی

بدون نیاز به نصب یا بیلد (فقط یک فونت گوگل اختیاری با جایگزین سیستمی):

```bash
# گزینه ۱: باز کردن مستقیم فایل
open index.html        # صفحه انتخاب زبان
open life-game.html    # نسخه تک‌فایل دوزبانه

# گزینه ۲: اجرای روی سرور محلی
python -m http.server 8000
# سپس: http://localhost:8000/
```

---

## Repository structure | ساختار ریپو

```text
.
├── index.html          # Bilingual landing page | صفحه انتخاب زبان
├── life-game.html      # Single-file bilingual game | نسخه تک‌فایل دوزبانه
├── fa/
│   └── index.html      # Persian preset entry | ورودی پیش‌فرض فارسی
├── en/
│   └── index.html      # English preset entry | ورودی پیش‌فرض انگلیسی
├── README.md
└── LICENSE
```

The `fa/` and `en/` entries are preset-language copies of the same game; the language can still be switched anytime from the in-game Settings. The canonical single-file source is `life-game.html` in the workspace root of this repository folder.

ورودی‌های `fa/` و `en/` نسخه‌های پیش‌فرضِ همان بازی هستند و زبان را همچنان می‌توان از تنظیمات داخل بازی تغییر داد.

## Tech | فناوری

Single-file HTML/CSS/JavaScript. No build step, no backend, no dependencies.

## License | لایسنس

MIT — see [LICENSE](./LICENSE).
