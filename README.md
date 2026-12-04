# [⚡ All Flat Electricity Calculator](https://sumaiya-haq.github.io/electricity-bill-calculator/)

A mobile-friendly monthly electricity billing app for rental buildings in Bangladesh. The complete app includes the page, JavaScript billing logic, responsive styles, offline cache, install metadata, and icon.

## Open the live app

### [⚡ All Flat Electricity Calculator](https://sumaiya-haq.github.io/electricity-bill-calculator/)

The app is public on GitHub Pages. Anyone with the link can open it from a phone or computer. You do not need to install anything.

## Included files

- `index.html` — the English app page and forms.
- `app.js` — flat, tenant, meter, electricity, garbage fee, VAT, history and backup logic.
- `styles.css` — responsive layout for desktop and mobile, plus print formatting.
- `manifest.webmanifest` — installable app name and settings.
- `sw.js` — offline cache for the app shell.
- `icon.svg` — app icon.
- `.github/workflows/pages.yml` — deploys the app to GitHub Pages after changes to `main`.

The repository contains these separate JavaScript, CSS, HTML, and app metadata files. GitHub's language bar may label this small project as HTML because the HTML page is its main entry point; it does not mean the JavaScript or CSS files are missing.

## Use the app

1. Open the [live app](https://sumaiya-haq.github.io/electricity-bill-calculator/).
2. The first building starts with four example flat numbers. Edit them with your actual flat and tenant details, or select **Add flat** to add more. You can also add more buildings.
3. Set the billing month, unit price, calculation method, garbage fee per flat and VAT.
4. For each flat, enter the previous and current meter readings. Units, electricity charge, garbage charge and VAT are calculated automatically.
5. Select **View bill** to review a tenant's individual bill, or **Print / PDF** for the monthly table and total.
6. Select **Save this month's totals** to store a dated snapshot in **Saved billing history**. Later saves create another version; earlier snapshots remain available.
7. Download a JSON backup regularly. Use **Restore backup** to bring it into another browser.

## Rates and garbage charges

The default is a custom flat rate of ৳12 per unit, which you can change in monthly settings. You can also select progressive Bangladesh residential slabs. Slab rates and VAT are estimates; confirm current rates and charges against the electricity provider's bill. The garbage fee is a fixed monthly amount per flat and is included in the flat bill and building total. Extra charges can also be added to individual flats for a selected month.

## Data and privacy

Building, tenant, reading and saved bill records are stored in the browser on the device being used. The app does not upload those records or sync them between people. Anyone can use the public app link, but each browser has its own private local records. Export and keep a JSON backup to move data to another device. Flats can be archived and restored; the app has no permanent-delete action.

Existing data from earlier Alo versions is migrated from this browser the first time the new version opens.

## Run or host the source code

Open `index.html` locally for a quick preview. For browser storage and offline use, host the files over HTTPS or a local web server. The public GitHub Pages site is deployed by the repository's Actions workflow. The same static files can also be hosted on Netlify, Vercel or another static host.
