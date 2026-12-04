# Alo — Building Electricity Manager

A mobile-friendly, English-language tool for managing multiple rental buildings, flats, tenants, meter readings, rents and monthly electricity bills in Bangladesh.

## Live app

[Open Alo Electricity Bill Manager](https://sumaiya-haq.github.io/electricity-bill-calculator/)

## Features

- Create and manage multiple buildings. Select a building to see its flats, total monthly rent and calculated electricity bills.
- Add or update flat numbers, tenant names, phone numbers, monthly rent, connected load and utility lifeline eligibility.
- Enter previous and current meter readings; units are calculated automatically.
- Choose progressive residential slab rates or enter a custom per-unit price for each building.
- Configure demand charge, meter rent and VAT per building. Add monthly flat-specific extra charges such as generator or lift costs.
- View and print tenant-specific electricity statements. Rent is shown separately from electricity payable.
- Save monthly bills and compare them with earlier saved bills.
- Archive buildings and flats without deleting them, then restore them from **Archived items**.
- Download a JSON data backup and restore it in another browser or device.
- Install as a home-screen app on supported phones. The interface adjusts to phone and desktop screens.

## Getting started

1. Open the [live app](https://sumaiya-haq.github.io/electricity-bill-calculator/).
2. Select **Add building**, enter its name, and choose the residential slab or custom per-unit pricing method. Enter the applicable demand charge, meter rent and VAT.
3. Open the building and choose **Add flat**. Enter the flat number, tenant name and monthly rent.
4. Select the billing month and enter each flat's previous and current meter readings. The app calculates usage and the electricity amount automatically.
5. Choose **Add extra charge** to include a monthly flat-specific item such as generator or lift costs.
6. Select **View bill** to review or print a tenant statement. Choose **Save bill** to add it to the history.
7. Use **Download data backup** regularly. Choose **Restore backup** to restore data from a saved JSON file.

## Rates and shared meters

Default progressive rates are estimates based on published Bangladesh residential rates. They may change. Verify the latest rates and applicable charges against the electricity provider's bill. Lifeline pricing is available only for utility-classified lifeline connections with usage within the applicable limit. A custom per-unit price can be set per building.

For a shared master meter without individual sub-meters, per-flat calculations are estimates. Allocate common-area consumption and charges using the actual provider bill and your agreement with tenants.

## Data storage

Records are saved automatically in the browser storage on the device in use. The app does not upload tenant records to a server or automatically sync them across devices. Clearing browser data or changing devices can make the local copy unavailable, so download and keep JSON backups. Archived records remain in the app and are not permanently deleted. Restoring a backup replaces the records in the current browser after confirmation.

Existing records from the earlier Alo flat-billing app are migrated into a default building when the updated app is first opened in that browser.

## Run or host elsewhere

Open `index.html` locally, or publish the static files to GitHub Pages, Netlify, Vercel, or another static host. No build step is required. GitHub Pages deploys from the repository's Actions workflow.
