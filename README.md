# What List — Calm & Intelligent Household Grocery & Recipe App

[![Next.js](https://img.shields.io/badge/Next.js-16.2-black?logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.0-38bdf8?logo=tailwind-css)](https://tailwindcss.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**What List** is a modern, calm, and intelligent web application designed for family grocery shopping, AI recipe scraping, serving size scaling, step cooking timers, and weekly meal planning.

---

## ✨ Features

- 🛒 **Smart Grocery Lists & Store Aisle Auto-Sorting**: Items automatically categorize themselves into store sections (*Produce*, *Dairy & Eggs*, *Meat & Seafood*, *Bakery*, *Pantry & Canned*, *Frozen*, *Beverages*, etc.).
- ➕ **Dynamic List Creation**: Create unlimited custom lists (*Main Grocery List*, *Specialty Store*, *Wholesale Bulk Store*, *Hardware Store*, *Party Prep*).
- ✨ **AI Natural Language Quick-Add**: Type multiple items in plain English (e.g. `"2 lbs organic chicken breast, 1 gallon whole milk, 3 avocados"`) and watch them parse into store aisles automatically.
- 🍳 **AI Recipe Importer & Scraper**: Paste any recipe URL or dish name to extract structured ingredients, prep times, serving scalers, and step-by-step instructions.
- ⏱ **Step-Specific Culinary Countdown Timers**: Every recipe instruction with a cooking duration features a 1-tap live step timer (e.g. *Sear Chicken 6m*, *Boil Pasta 11m*, *Sauté Garlic 1m*).
- 📅 **Weekly Meal Planner Calendar**: Schedule meals Monday through Sunday, then click 1-button to compile all required ingredients across the week into your active grocery list.
- 🌙 **System Dark/Light Theme Sync**: Automatically respects your device's native operating system theme (`prefers-color-scheme`), with a manual toggle override.
- ⚖ **100% Legal & Trademark Compliance**: Independent application with nominative fair-use disclaimers, allergen warnings, and terms of service.

---

## 🚀 Quick Start Guide

### Prerequisites
- [Node.js](https://nodejs.org/) v18.0.0 or higher
- `npm` or `pnpm`

### Local Development Setup

```bash
# 1. Clone the repository
git clone https://github.com/your-username/what-list.git
cd what-list

# 2. Install dependencies
npm install

# 3. Start the Next.js development server
npm run dev

# 4. Open in browser
# Navigate to http://localhost:3000
```

### Production Build

```bash
# Build the production application
npm run build

# Start the production server
npm run start
```

---

## 🌐 Deploying to GitHub Pages or Vercel

### Deploying `index.html` to GitHub Pages
1. Push this repository to GitHub.
2. Go to **Repository Settings** → **Pages**.
3. Under **Source**, select `main` branch / root directory `/`.
4. Click **Save**. Your standalone app will be live instantly on GitHub Pages!

### Deploying Next.js to Vercel
1. Import your GitHub repository into [Vercel](https://vercel.com).
2. Vercel automatically detects Next.js build settings.
3. Click **Deploy**.

---

## 📁 Project Structure

```
what-list/
├── src/
│   ├── app/                # Next.js App Router pages & API routes
│   │   ├── api/ai/         # AI Quick-Add & Recipe Importer endpoints
│   │   ├── app/            # Main application tab views
│   │   ├── legal/          # 100% Legalese compliance page
│   │   ├── sitemap.ts      # Dynamic SEO sitemap
│   │   └── page.tsx        # Landing page
│   ├── components/         # Reusable React components (Header, Footer, Modals)
│   ├── lib/                # Auto-categorization engine & data models
│   └── types/              # TypeScript domain interfaces
├── public/                 # Static vector assets & icons
├── index.html              # Zero-dependency standalone HTML application
├── README.md               # GitHub repository documentation
└── LICENSE                 # MIT License
```

---

## ⚖ Legal & Trademark Notices

What List is an independent software application. What List is NOT affiliated, associated, authorized, endorsed by, or in any way officially connected with AnyList, Inc., Paprika, Bring! Labs AG, Mealime Meal Plans Inc., Doist Ltd. (Todoist), OurGroceries, Inc., Recipe Keeper, Cooklist Inc., or any of their subsidiaries or corporate entities. All third-party product names, trade names, and trademarks belong to their respective owners under 15 U.S.C. § 1125(c)(3)(A) nominative fair use.

---

## 📄 License

Distributed under the [MIT License](LICENSE).
