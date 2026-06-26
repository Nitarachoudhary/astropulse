# AstroPulse India 🔮

A free daily horoscope web app for the Indian market — built as a single-file, zero-backend application using Google Sheets as a content CMS and UPI for manual subscription payments.

**Live concept:** Pick your zodiac sign → get a daily reading, lucky number/color, and a personalized gemstone recommendation. Subscribe for daily remedies, WhatsApp delivery, and a personal birth chart (Kundli).

---

## ✨ Features

- **Zodiac wheel picker** — tap-to-select interface for all 12 signs, with persistent selection via `localStorage`
- **Daily readings** — pulled live from a Google Sheet (no backend, no database)
- **Gemstone recommendations** — Vedic ruling-planet gemstone mapped to each sign, with Amazon affiliate buy links
- **Subscription tiers**
  - **Free** — daily reading, lucky number/color, gemstone suggestion
  - **Personal (₹49/month)** — daily remedy (mantra/color/direction), WhatsApp delivery, ad-free extended reading, weekly forecast
  - **Kundli (₹399/quarter)** — real birth chart capture, monthly/yearly forecast, compatibility (Kundli Milan) request, everything in Personal
- **UPI payment flow** — QR code + deep link to pay via any UPI app, no payment gateway required
- **Self-service payment logging** — subscribers submit their name, WhatsApp number, and UPI transaction ID directly on the page; details are logged to a Google Sheet via Apps Script (with a WhatsApp fallback if not yet configured)
- **Manual unlock-code system** — after verifying payment, the owner issues a code; subscriber enters it in-app to unlock their tier (validated against a published Google Sheet, no backend database needed)

---

## 🛠 Tech Stack

- **Frontend:** Single HTML file — vanilla JS, no framework, no build step
- **Content CMS:** Google Sheets (published as CSV)
- **Payment logging backend:** Google Apps Script (Web App, deployed from the same Sheet)
- **Hosting:** Designed for Netlify / GitHub Pages (static hosting, zero cost)
- **QR generation:** [qrcode.js](https://github.com/davidshimjs/qrcodejs) via CDN

---

## 📁 Repository Structure

```
astropulse-india.html       Main application (single file — HTML/CSS/JS)
payment-receiver.gs          Apps Script backend — logs payment submissions to a Sheet
daily_readings_template.csv  Starter content for the DailyReadings tab
unlock_codes_template.csv    Starter rows for the UnlockCodes tab
pending_payments_template.csv Header template for the PendingPayments tab
```

---

## 🔧 Setup

### 1. Create your Google Sheet
Create one spreadsheet with three tabs:

| Tab | Purpose | Columns |
|---|---|---|
| `DailyReadings` | Daily horoscope content | `date, zodiac_sign, reading_text, lucky_number, lucky_color, mood` |
| `UnlockCodes` | Subscription unlock codes | `code, tier, status` |
| `PendingPayments` | Payment submissions (auto-filled) | `timestamp, name, phone, plan, amount, utr, status` |

Import the provided `.csv` templates into the first two tabs to get started (File → Import → Upload → Replace current sheet).

### 2. Publish the readable tabs
For **both** `DailyReadings` and `UnlockCodes`:
1. File → Share → **Publish to web**
2. Select the tab and format **CSV**
3. **Check "Automatically republish when changes are made"** — without this, edits won't go live until you manually republish
4. Copy the published link for each tab

### 3. Wire the links into the app
Open `astropulse-india.html` and update:

```js
const DAILY_READINGS_CSV_URL = "YOUR_PUBLISHED_DAILYREADINGS_CSV_LINK";
const UNLOCK_CODES_CSV_URL   = "YOUR_PUBLISHED_UNLOCKCODES_CSV_LINK";
const UPI_ID                 = "yourname@upi";
const UPI_PAYEE_NAME         = "Your Name";
const WHATSAPP_NUMBER        = "91XXXXXXXXXX";
const APPS_SCRIPT_URL        = "YOUR_DEPLOYED_APPS_SCRIPT_WEB_APP_URL"; // see step 4
```

### 4. Deploy the Apps Script backend
1. In your Sheet: Extensions → Apps Script
2. Paste in the contents of `payment-receiver.gs`
3. Deploy → New deployment → **Web app** (Execute as: Me, Who has access: Anyone)
4. Copy the `/exec` URL into `APPS_SCRIPT_URL` above

### 5. Deploy the site
Push to GitHub and connect to Netlify, or drag-and-drop deploy — it's a single static HTML file, no build step needed.

---

## 💸 How the subscription flow works

1. Subscriber taps **Subscribe** → sees a QR code + UPI deep link for the selected plan
2. They pay via any UPI app
3. They submit their name, WhatsApp number, and UPI transaction ID (UTR) directly on the page
4. This logs to the `PendingPayments` tab (via Apps Script) — or falls back to opening WhatsApp if the script isn't configured yet
5. Owner manually verifies the payment against their bank/UPI app
6. Owner adds a row to `UnlockCodes` (e.g. `APL-7F3K2, personal, unused`) and sends the code to the subscriber
7. Subscriber enters the code in-app → tier unlocks instantly, stored in `localStorage` with an expiry date

> This is intentionally manual at low volume. Once volume grows, this is the natural point to integrate a payment gateway (e.g. Razorpay) with a webhook to fully automate code issuance.

---

## 🧪 Testing

Use the fake codes in `unlock_codes_template.csv` (`TEST-PERSONAL-001`, `TEST-KUNDLI-001`) to test the unlock flow without real payments. To simulate an active or expired subscription directly, open the browser console on the deployed site:

```js
// Simulate an active Personal subscription
localStorage.setItem('astropulse_tier', JSON.stringify({
  tier: 'personal',
  unlockedAt: Date.now(),
  expiresAt: Date.now() + 30*24*60*60*1000
}));
location.reload();

// Reset everything
localStorage.clear();
location.reload();
```

---

## 🗺 Roadmap

- [ ] Automate payment verification via a payment gateway (Razorpay/Cashfree) + webhook
- [ ] Real Vedic birth chart calculation (currently manual, via WhatsApp request)
- [ ] Automated daily WhatsApp delivery for Personal+ subscribers
- [ ] Compatibility (Kundli Milan) score calculation

---

## 📄 License

Private project — not licensed for redistribution.
