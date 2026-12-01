# VERIFIN

**VERIFIN** is a browser-based financial workspace that scans invoices, checks them for errors, and creates GST-ready bills. It runs entirely in the browser as a single HTML file, so there is no server or backend to set up.

## Features

### 1. Login / Sign Up
- Create an account with name, email, and password
- The session is remembered, so you stay logged in after a refresh
- Accounts are stored in the browser's `localStorage`

### 2. Dashboard Overview
- Cards for Documents Processed, Verified Documents, Issues Found, and Billing Total
- Charts for monthly activity (line) and document distribution (doughnut), drawn with Chart.js

### 3. Document Scanner
- Upload a **PDF, JPG, or PNG** (max 15 MB), by browsing or drag and drop
- Extracts text from images with **Tesseract.js (OCR)**
- Extracts text from PDFs with **PDF.js**, and falls back to OCR for scanned PDFs
- Validates the invoice automatically:
  - Invoice number, date, and GSTIN
  - Subtotal, GST amount, and total
  - **Arithmetic check:** Subtotal + GST should equal Total
- Suggests a corrected total if the numbers don't match, and lets you apply it to the preview
- Copy the extracted text with one click

### 4. Smart Billing
- Add items with name, price, quantity, GST rate (0 / 5 / 12 / 18 / 28%), and discount
- Live subtotal, discount, GST, and grand total in ₹ (Indian number format)
- Remove items, clear the invoice, or **print / save it as PDF**

### 5. Insights and Reports
- Insights page summarizing the checks VERIFIN performs
- Download a `.txt` report with stats, extracted text, validation results, and invoice items

## Tech Stack

| Part | Technology |
|------|-----------|
| Structure and logic | HTML, CSS, vanilla JavaScript |
| Charts | [Chart.js](https://www.chartjs.org/) |
| OCR | [Tesseract.js](https://tesseract.projectnaptha.com/) |
| PDF reading | [PDF.js](https://mozilla.github.io/pdf.js/) |
| Storage | Browser `localStorage` |

## How to Run

1. Download `VERIFIN.html`.
2. Open it in any modern browser (Chrome, Edge, Firefox).
3. Sign up for an account and start using it.

An **internet connection is needed** because the libraries load from CDNs.

## Project Structure

```
VERIFIN/
├── VERIFIN.html   # the whole app (HTML + CSS + JS)
└── README.md
```

## How the Validation Works

1. Text is extracted from the uploaded file.
2. Regex patterns look for the invoice label, date, GSTIN, subtotal, GST amount, and total.
3. If subtotal, GST, and total are all found, VERIFIN checks that `subtotal + GST = total` (within ₹1).
4. Each check is shown as a pass (✓) or a warning (⚠), with a suggested correction where possible.

## Limitations

- Accounts and passwords are stored in plain text in `localStorage`, which is fine for a demo or college project but **not secure for real use**. A real version needs a backend and hashed passwords.
- Dashboard charts show sample data. Only the counters update from real activity.
- OCR accuracy depends on the quality of the scan.
- For scanned PDFs, only the first page is read.
- Data is not shared between browsers or devices.

## Future Improvements

- Backend with a database and secure authentication
- Real activity charts based on processed documents
- Multi-page scanned PDF support
- Export reports as PDF or Excel
- Vendor and customer management

## License

Free to use for learning and personal projects.
