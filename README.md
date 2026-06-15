# Google Sheets Email Finder — Tomba add-on

> Find anyone's verified business email right inside Google Sheets. The **Email Finder** of the official [Tomba add-on](https://tomba.io/sheets) takes a **full name + company domain** in your columns and fills in the most likely email with a confidence score — no formulas, no copy-paste.

[![Google Workspace Marketplace](https://img.shields.io/badge/Google%20Workspace-Marketplace-34A853?logo=google&logoColor=white)](https://workspace.google.com/marketplace/app/tomba_email_extractor_email_finder_plus/915979967841)
[![Tomba for Sheets](https://img.shields.io/badge/Tomba-Google%20Sheets-1853db?logo=googlesheets&logoColor=white)](https://tomba.io/sheets)
[![License: MIT](https://img.shields.io/badge/License-MIT-1853db.svg)](LICENSE)

![Google Sheets Email Finder — Tomba add-on](docs/social-preview.png)

## Why

Stop pasting names into a web tool one by one. Drop your full names and company domains into a sheet, run the Finder tab, and Tomba writes the email, score and sources into new columns for the whole list at once.

## ✨ Features

- **Name + domain → email** — point the add-on at your name and domain columns and it fills the email column.
- **Confidence score** — every row gets a `score` (0–100) so you can sort or filter low-confidence hits.
- **Sources column** — the public pages the pattern was found on, written next to each result.
- **Whole-column at once** — process an entire sheet, not one lookup at a time.
- **Stays in your spreadsheet** — no exports, no API code, results land in adjacent columns.

## 🆓 Free to get started

The Tomba add-on is **free to install** from the Google Workspace Marketplace, and a free Tomba account includes **25 searches + 50 verifications per month** — **no credit card required**.

1. Install the add-on from the **[Google Workspace Marketplace](https://workspace.google.com/marketplace/app/tomba_email_extractor_email_finder_plus/915979967841)**.
2. Create a free account at **[https://app.tomba.io](https://app.tomba.io/auth/register)** — no card needed.
3. Copy your **API Key** from the dashboard into the add-on settings.

## 🔌 Install the Tomba add-on

Two ways:

- **From the Marketplace:** [https://workspace.google.com/marketplace/app/tomba_email_extractor_email_finder_plus/915979967841](https://workspace.google.com/marketplace/app/tomba_email_extractor_email_finder_plus/915979967841) → **Install**.
- **From Google Sheets:** open any sheet → **Extensions → Add-ons → Get add-ons**, search **Tomba**, and install.

> Product page: **[https://tomba.io/sheets](https://tomba.io/sheets)** · Help center: **[https://help.tomba.io/en/extensions/google-sheets-add-on/](https://help.tomba.io/en/extensions/google-sheets-add-on/)**

## 🔑 Connect your Tomba account

Open **Extensions → Tomba → Open**, paste your **API Key** from the [dashboard](https://app.tomba.io), and you're connected. The add-on stores it securely per spreadsheet.

## 🧩 Use Email Finder in Google Sheets

1. Open **Extensions → Tomba → Open**, then go to the **Finder** tab.
2. Select your **Full Name** (or First/Last) and **Domain** columns.
3. Click **Find emails** — results populate new columns alongside your data.

## 📤 Columns you get back

| Field | Description |
|-------|-------------|
| `email` | the discovered email address |
| `score` | confidence 0–100 |
| `position / department` | role data when available |
| `sources` | public URLs the pattern was found on |

## 📷 Screenshots

![Tomba Email Finder running inside Google Sheets](docs/screenshot.png)

*The same Email Finder data you see in the [Tomba dashboard](https://app.tomba.io) — now inside your spreadsheet. See it live in the [add-on help center](https://help.tomba.io/en/extensions/google-sheets-add-on/).*

## 🔗 Links

- 🟩 Google Workspace Marketplace — [https://workspace.google.com/marketplace/app/tomba_email_extractor_email_finder_plus/915979967841](https://workspace.google.com/marketplace/app/tomba_email_extractor_email_finder_plus/915979967841)
- 📊 Tomba for Google Sheets — [https://tomba.io/sheets](https://tomba.io/sheets)
- 📖 Add-on help center — [https://help.tomba.io/en/extensions/google-sheets-add-on/](https://help.tomba.io/en/extensions/google-sheets-add-on/)
- 📚 Tomba API docs — [https://docs.tomba.io](https://docs.tomba.io)
- 💳 Pricing — [https://tomba.io/pricing](https://tomba.io/pricing)
- 🆓 Get a free API key — [https://app.tomba.io/auth/register](https://app.tomba.io/auth/register)
- 🌐 Tomba — [https://tomba.io](https://tomba.io)

<!-- keywords: google sheets email finder, find email in google sheets, email finder spreadsheet, tomba google sheets -->

## License

[MIT](LICENSE) © [Tomba Technology Web Service LLP](https://tomba.io)
