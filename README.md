# Tri Murti Fast Food Centre — QR Table Ordering & POS System

A lightweight, real-time **QR-based Table Menu, Kitchen Display System (KDS), and Owner Admin Panel** built for **Tri Murti Fast Food Centre** (Malandighi, Durgapur - 713212).

Zero backend server required — powered by **HTML, Tailwind CSS, JavaScript**, and **Firebase Realtime Database**, deployed live on **Vercel**.

---

## Live Links

| Portal | URL | Purpose |
| --- | --- | --- |
| **Customer Menu** | [https://trimurti-eta.vercel.app/](https://trimurti-eta.vercel.app/) | QR-based ordering (`?table=1` to `?table=10`) |
| **Kitchen Display (KDS)** | [https://trimurti-eta.vercel.app/kitchen.html](https://trimurti-eta.vercel.app/kitchen.html) | Live orders, status updates, customer messages |
| **Owner Admin Panel** | [https://trimurti-eta.vercel.app/admin.html](https://trimurti-eta.vercel.app/admin.html) | Sales & day-end report, menu/price/stock control |

---

## Features

### 1. Customer Menu (`index.html`)
- **Auto Table Detection:** Reads `?table=1` to `?table=10` from the QR URL (manual dropdown also available).
- **Search & Category Filters:** Instant search across Tea, Roll, Starters, Noodles, Bread, Rice, Chinese, Indian, Tandoor, Combo, Momo, and Lunch Thali.
- **Veg / Non-Veg & Half/Full Pricing:** Clean indicators and size toggles.
- **Direct UPI Payment & Pay at Counter:** Dynamic UPI QR code (`Q986555533@ybl`), mobile UPI deep-link, copy button, and optional UTR/Reference entry.
- **Digital Bill Receipt:** Instant printable thermal-style bill and one-tap **WhatsApp receipt sharing**.
- **Live Order Tracker:** Real-time 4-step progress tracker (`Pending` → `Preparing` → `Ready` → `Served`) with live messages from the kitchen; auto-hides once marked `Completed`.

### 2. Kitchen Display System (`kitchen.html`)
- **Real-Time Order Sync:** New orders from customer phones appear automatically via Firebase.
- **Sound Alert:** Built-in Web Audio chime notification (with ON/OFF toggle).
- **One-Tap Status Progression:** `Start Preparing` → `Mark Ready` → `Complete Order`.
- **Message to Customer:** Send live notes (e.g., *"5 min left"*) directly to the customer's tracker.
- **Order Stats & Filters:** Live counts for Pending, Preparing, Ready, Today's Orders, and Revenue.

### 3. Owner Admin Panel (`admin.html`)
- **Sales & Day-End Report:** Real-time revenue split (Total, Online Paid, Pay at Counter/Cash), status/payment filters, **Print Report**, and **Export CSV**.
- **Menu & Price Manager:** Edit Full/Single and Half prices, toggle **In Stock / Out of Stock**, add new dishes, delete items, or reset to the default menu — all synced live to customer phones.

### 4. QR Code Generators (Local Utilities)
- **`qr-generator.html`:** Generates printable & downloadable high-resolution PNG cards for **Tables 1–10** with 3 themes (*Dark Gold*, *Royal Maroon*, *Clean White*).
- **`staff-qr.html`:** Generates downloadable PNG QR cards for **Kitchen Staff** and **Owner Admin** access.

---

## Tech Stack

- **Frontend:** HTML5, Tailwind CSS (CDN), Vanilla JavaScript
- **Realtime Sync & Database:** Firebase Realtime Database (`trimurti-pos`, Singapore region)
- **Local Fallback Cache:** Browser `localStorage`
- **QR & PNG Export:** `api.qrserver.com` & `html2canvas`
- **Hosting:** Vercel

---

## Project Structure

```text
trimurti/
├── index.html          # Customer QR table menu & live tracker
├── kitchen.html        # Kitchen Display System (KDS)
├── admin.html          # Owner Admin Panel (Sales + Menu Manager)
├── qr-generator.html   # Table 1–10 stylish PNG QR generator
├── staff-qr.html       # Kitchen & Admin QR access cards
└── README.md           # Project documentation
