# Alo — Flat Electricity Bill Calculator

A simple Bengali-language web app for preparing monthly electricity bills for apartments and tenants in Bangladesh. It calculates meter units, estimates residential slab charges, adds configurable fees and VAT, saves monthly bill history, and lets you print or save each flat's bill as a PDF.

## Live app

[Open Alo Electricity Bill Calculator](https://sumaiya-haq.github.io/electricity-bill-calculator/)

The first deployment may take a few minutes after GitHub Pages is enabled. If the link does not open yet, check the **Actions** tab for the Pages deployment, then refresh this page.

## Use the app

1. Open the live app link above in a browser.
2. Choose **Add flat** and enter the flat and tenant details. Mark the lifeline category only when the utility's bill classifies that connection as lifeline eligible.
3. Select the billing month and enter the previous and current meter readings. The app calculates units automatically.
4. Review the slab calculation, additional charges, and VAT. Update charge settings to match your utility bill and building's agreed method.
5. Open the flat's bill to print it or choose **Save as PDF** in the browser. Save the month's bills to compare them with previous months.
6. Export a JSON backup regularly. Import that backup on another browser or device when needed.

## Rates and charges

Initial residential rates are set from the BERC retail tariff revision effective June 2026. Lifeline pricing applies only to eligible utility-classified connections for up to 50 units. The app's default rates and charge values are estimates: verify them against the latest BERC notice and your electricity provider's bill, then adjust them in Settings.

For a shared building meter without individual flat sub-meters, per-flat bills are estimates. Allocate common-area usage and charges according to the actual master bill and the agreement with tenants.

## Privacy and storage

Flat details, readings, and bill history are saved in the browser's local storage on the device being used. They do not automatically sync to other phones or computers. Keep JSON backups in a safe place.

## Run locally

Download or clone this repository and open `index.html` in a modern browser. To use installable PWA and offline features, serve it over HTTPS or a local web server.

## Hosting

This repository includes a GitHub Actions workflow at `.github/workflows/pages.yml`. In the repository, open **Settings → Pages** and set the build and deployment source to **GitHub Actions**. Each push to `main` will deploy the app to the live link above.

The app is static and can also be hosted on Netlify, Vercel, or another static hosting provider without a build step.
