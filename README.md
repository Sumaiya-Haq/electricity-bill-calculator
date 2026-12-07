> Free, mobile-friendly electricity bill calculator for flats and rental buildings in Bangladesh.

## ⚡ All Flat Electricity Calculator

[Open the live calculator](https://sumaiya-haq.github.io/electricity-bill-calculator/) · [View source](https://github.com/Sumaiya-Haq/electricity-bill-calculator)

[![Deploy to GitHub Pages](https://github.com/Sumaiya-Haq/electricity-bill-calculator/actions/workflows/pages.yml/badge.svg)](https://github.com/Sumaiya-Haq/electricity-bill-calculator/actions/workflows/pages.yml)

## Features

- Manage multiple buildings, flats, tenants and monthly meter readings.
- Calculate bills using a custom unit price or estimated residential slabs.
- Add garbage fees, demand charges, meter rent, other charges and VAT.
- View building totals, save bill history, print bills or export them as PDF.
- Export and restore a JSON backup; install the app and use its cached shell offline after the first visit.

## ব্যবহার করুন

1. [ক্যালকুলেটর খুলুন](https://sumaiya-haq.github.io/electricity-bill-calculator/)।
2. মাস, ইউনিটের মূল্য, VAT ও অন্যান্য চার্জ নির্ধারণ করুন।
3. ফ্ল্যাটের আগের ও বর্তমান মিটার রিডিং লিখুন।
4. বিল হিসাব, সংরক্ষণ বা প্রিন্ট/PDF করুন।
5. অন্য ডিভাইসে নিতে **Download backup** দিয়ে JSON কপি রাখুন।

## Estimate and privacy

Units used equal the current reading minus the previous reading. The estimate adds electricity, selected charges and VAT. Tariffs can change; confirm current rates with your electricity provider before collecting payment.

Building, tenant, reading, charge and history data stay in the browser on the device in use. There is no account or server-side sync. Download a backup before clearing browser data or moving to another device.

## Languages and files

GitHub detects the repository's programming language proportions from its source files. This static app uses **HTML** for page content, **CSS** for layout and **JavaScript** for calculations, browser storage, backups and offline use. Python or a backend is not needed.

| File | Purpose |
| --- | --- |
| `index.html` | Calculator interface, form controls and search metadata |
| `styles.css` | Responsive layout and print formatting |
| `app.js` | Billing calculations, VAT, history and backup |
| `manifest.webmanifest`, `icon.svg` | Installable app metadata and icon |
| `sw.js` | Offline cache |
| `.github/workflows/pages.yml` | Automatic GitHub Pages deployment |
| `robots.txt`, `sitemap.xml` | Search crawler guidance and sitemap |

## Run and deploy

Open `index.html` for a basic preview. For install/offline features, serve the files over HTTPS. Every push to `main` deploys the static app through GitHub Actions.

**Live app:** https://sumaiya-haq.github.io/electricity-bill-calculator/
