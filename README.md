# Ganga Maxx Pro | B2B Quotation Engine

A premium, interactive, single-page commercial quotation application built with React. Designed for institutional clients and B2B buyers to instantly configure orders, apply bulk and institutional discount tiers, and export official commercial quotations.

## 🚀 Key Features

* **Multi-Step Guided Flow**:
  1. **Customer Details**: Billing, delivery address, and GSTIN logging.
  2. **Institutional Profile**: Dynamic discounts automatically mapped to different sectors (e.g., Hospitals receive 10%, Schools receive 15%).
  3. **Line Items**: Seamless item entry (using a catalog or adding custom products), interactive quantities via steppers, and item-specific notes.
  4. **Official Quotation**: Generates a valid commercial invoice with watermark, automated GST (18%) computation, delivery fees, and terms & conditions.
* **Volume & Bulk Discounts**: Calculates 2% volume discounts for orders >20 units, and 5% bulk discounts for orders >50 units.
* **Interactive Sidebar Estimate**: Real-time pricing calculations update instantly as items or quantities change.
* **History Management**: Built-in save/load features to keep up to 50 previous estimates in local storage, along with quick delete controls.
* **Professional Export Formats**: Dedicated print styles, direct mailto email integration, and A4 PDF download using `html2canvas` and `jsPDF`.
* **Keyboard Shortcuts**: Hold `Ctrl + Enter` to advance through forms quickly.
* **Premium Styling**: Harmonious dark green color palette, soft gradients, responsive layout configurations, glassmorphic overlays, and clean micro-animations.

---

## 🛠️ Tech Stack

* **Frontend**: HTML5, Vanilla CSS3 (curated theme palettes, HSL colors, smooth transitions), React 18, Babel (Standalone parser for JSX).
* **Libraries**: `jsPDF` (A4 layout generation) & `html2canvas` (document rendering).
* **Dev Server**: Vite (fast static local serving).

---

## 💻 Local Setup & Execution

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) installed.

### 1. Install Dependencies
Install Vite to enable local serving:
```bash
npm install
```

### 2. Start the Development Server
Launch the development server:
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) (or the port shown in your terminal) in your browser.

### 3. Build for Production
Bundle the project into the `dist/` directory:
```bash
npm run build
```
