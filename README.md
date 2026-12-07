# ⚡ All Flat Electricity Calculator

A free, mobile-friendly electricity bill calculator for flats and rental buildings in Bangladesh.

[**Open the live calculator**](https://sumaiya-haq.github.io/electricity-bill-calculator/) · [View source on GitHub](https://github.com/Sumaiya-Haq/electricity-bill-calculator)

The app includes **English and বাংলা** controls and a **light/dark theme**. Your choices are remembered in this browser.

## Quick start (English)

1. Open the [calculator](https://sumaiya-haq.github.io/electricity-bill-calculator/). Select **বাংলা** if you prefer Bangla, or **☾ Dark / ☀ Light** to change the appearance.
2. Choose **Add building**. Enter the building name and add or edit the flats and tenant details.
3. Select the billing month and set the unit price or residential slab method. Add the building's garbage fee, demand charge, meter rent and VAT if they apply.
4. For each flat, enter the **previous** and **current** meter readings. The units used and estimated bill update automatically.
5. Select **Calculate all bills** to review the total. Use **View bill** for a flat's breakdown, **Save this month's totals** for history, or **Print / PDF** to make a copy.
6. Select **Download backup** regularly. On another browser or device, use **Restore backup** to bring the saved buildings and history back.

## দ্রুত শুরু (বাংলা)

1. [ক্যালকুলেটরটি খুলুন](https://sumaiya-haq.github.io/electricity-bill-calculator/). বাংলা ইন্টারফেসের জন্য **বাংলা** চাপুন। রং বদলাতে **☾ Dark / ☀ Light** ব্যবহার করুন। আপনার পছন্দ এই ব্রাউজারে মনে রাখা হবে।
2. **ভবন যোগ করুন** চাপুন। ভবনের নাম দিন, এরপর ফ্ল্যাট ও ভাড়াটিয়ার তথ্য যোগ বা সম্পাদনা করুন।
3. বিলের মাস বাছুন এবং ইউনিট মূল্য অথবা আবাসিক স্ল্যাব ঠিক করুন। প্রযোজ্য হলে ময়লা ফি, ডিমান্ড চার্জ, মিটার ভাড়া ও ভ্যাট দিন।
4. প্রতিটি ফ্ল্যাটের **আগের** ও **বর্তমান** মিটার রিডিং লিখুন। ব্যবহৃত ইউনিট ও আনুমানিক বিল নিজে থেকেই হিসাব হবে।
5. **সব বিল হিসাব করুন** দিয়ে মোট দেখুন। আলাদা বিলের বিস্তারিত দেখতে **বিল দেখুন**, মাস সংরক্ষণে **এই মাসের হিসাব সংরক্ষণ করুন**, আর কপি রাখতে **প্রিন্ট / PDF** চাপুন।
6. নিয়মিত **ব্যাকআপ ডাউনলোড** করুন। অন্য ব্রাউজার বা ডিভাইসে **ব্যাকআপ ফিরিয়ে আনুন** দিয়ে ভবন ও হিসাবের ইতিহাস ফেরত নিন।

## Rates and estimates

Units used = current meter reading − previous meter reading. The app supports a custom price per unit and estimated progressive Bangladesh residential slabs. Selected fees and VAT are added to the bill. Tariffs can change, so compare the estimate with the current electricity provider bill before collecting payment.

## Privacy and storage

Building, tenant, meter, charge and history data are stored in the current browser on the device in use. There is no account or server-side synchronization. Language and theme preferences are stored separately from bill data. Keep a JSON backup before clearing browser data or moving to a new device.

## Languages and files

GitHub detects language proportions from the source files in this repository. The static app uses **HTML** for page structure, **CSS** for responsive and light/dark themes, and **JavaScript** for calculations, browser storage, language controls, backups and offline behavior. No backend or Python service is needed.

| File | Purpose |
| --- | --- |
| `index.html` | Calculator, quick start guide and search metadata |
| `styles.css` | Responsive layout, themes and print formatting |
| `app.js` | Billing, language/theme preferences, history and backup |
| `manifest.webmanifest`, `icon.svg` | Install metadata and app icon |
| `sw.js` | Offline app-shell cache |
| `.github/workflows/pages.yml` | GitHub Pages deployment |
| `robots.txt`, `sitemap.xml` | Search crawler guidance |

## Run locally

Open `index.html` for a basic preview. For install and offline features, serve the files over HTTPS or a local web server.

