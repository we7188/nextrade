# 🚀 NexTrade — 4-Day Build Sprint

## 📁 Project Structure
```
nextrade/
│
├── index.html          ← DAY 1: Landing page (START HERE)
├── README.md           ← This file
│
├── pages/
│   ├── auth.html       ← DAY 2: Login, Register, KYC wizard
│   ├── dashboard.html  ← DAY 2-3: Trading dashboard
│   ├── markets.html    ← DAY 3: Charts + live prices (API!)
│   ├── funds.html      ← DAY 4: Deposit / withdraw
│   ├── research.html   ← DAY 4: News + economic calendar
│   ├── compliance.html ← DAY 4: Security settings
│   └── admin.html      ← DAY 4: Admin panel
│
├── css/
│   └── shared.css      ← Shared styles (navbar, footer, vars)
│
├── js/
│   ├── shared.js       ← Shared JS (navbar, toast, etc.)
│   └── api.js          ← DAY 3: CoinGecko API calls
│
└── assets/
    └── (images, icons if needed)
```

---

## 📅 DAY-BY-DAY PLAN

### ✅ DAY 1 — Landing Page (index.html)
**What you build:** The public homepage
**Skills learned:**
- HTML semantic structure
- CSS variables & design systems
- Flexbox & CSS Grid layouts
- CSS animations & keyframes
- JavaScript DOM manipulation
- Scroll reveal animations
- Mobile responsive design

**Files to work on:** `index.html`

**Checklist:**
- [ ] Risk warning bar
- [ ] Fixed navbar with scroll effect
- [ ] Mobile hamburger menu
- [ ] Hero section with gradient text
- [ ] Animated ticker tape
- [ ] Features grid
- [ ] How it works steps
- [ ] Pricing cards
- [ ] Trust/regulatory section
- [ ] FAQ accordion
- [ ] CTA section
- [ ] Footer
- [ ] Toast notifications

---

### 🔲 DAY 2 — Auth + KYC + Dashboard Shell (pages/auth.html + pages/dashboard.html)
**What you build:** Login/register forms, KYC wizard, dashboard layout
**Skills learned:**
- HTML forms & validation
- CSS Grid for 2-column layouts
- Multi-step wizard with JS
- localStorage to save "login" state
- Sidebar navigation
- CSS transitions for step animations

**Files to work on:** `pages/auth.html`, `pages/dashboard.html`

**Checklist:**
- [ ] Login form
- [ ] Register form
- [ ] 2FA OTP input
- [ ] KYC wizard (5 steps)
- [ ] Account type selection
- [ ] File upload zones
- [ ] Risk questionnaire
- [ ] Dashboard sidebar
- [ ] Stats cards
- [ ] Positions table
- [ ] Order form
- [ ] Watchlist

---

### 🔲 DAY 3 — Live Data + Charts (pages/markets.html)
**What you build:** Charts, live crypto prices from free API
**Skills learned:**
- fetch() API calls (async/await)
- JSON data parsing
- Chart.js library for charts
- Updating DOM with live data
- Error handling (try/catch)
- setInterval for polling

**Free APIs to use (no key needed!):**
- CoinGecko: `https://api.coingecko.com/api/v3/simple/price?ids=bitcoin,ethereum&vs_currencies=usd`
- ExchangeRate: `https://open.er-api.com/v6/latest/USD`

**Files to work on:** `pages/markets.html`, `js/api.js`

**Checklist:**
- [ ] Fetch BTC/ETH prices from CoinGecko
- [ ] Display live prices in ticker + cards
- [ ] Chart.js candlestick chart
- [ ] RSI + MACD sub-charts
- [ ] Market screener table
- [ ] Price alert form
- [ ] Auto-refresh every 30 seconds

---

### 🔲 DAY 4 — Remaining Pages + Deploy
**What you build:** Funds, Research, Admin + live deployment
**Skills learned:**
- Complex table layouts
- File/form interactions
- Git basics (init, add, commit, push)
- GitHub Pages deployment

**Files to work on:** `pages/funds.html`, `pages/research.html`, `pages/admin.html`

**Checklist:**
- [ ] Deposit/withdrawal forms
- [ ] Portfolio allocation bars
- [ ] Transaction history table
- [ ] News cards grid
- [ ] Economic calendar
- [ ] Admin KYC queue
- [ ] Revenue bar chart
- [ ] User management table
- [ ] Git init & first commit
- [ ] Push to GitHub
- [ ] Enable GitHub Pages
- [ ] Share your live URL! 🎉

---

## 🛠️ SETUP INSTRUCTIONS

### 1. Install VS Code
Download from: https://code.visualstudio.com

### 2. Install Live Server extension
In VS Code: Extensions (Ctrl+Shift+X) → Search "Live Server" → Install

### 3. Open project
File → Open Folder → Select your nextrade folder

### 4. Start Live Server
Right-click `index.html` → "Open with Live Server"
Your site opens at: http://127.0.0.1:5500

### 5. Any change you save → browser auto-refreshes! ✨

---

## 📚 LEARNING TIPS

1. **Read every comment** — all CSS and JS is heavily commented
2. **Break things** — change values and see what happens
3. **Use DevTools** — F12 in browser, inspect elements, edit CSS live
4. **Google everything** — "css flexbox tutorial", "js addEventListener" etc.
5. **Ask Claude** — paste any code you don't understand

---

## 🆓 FREE RESOURCES

- **MDN Web Docs**: developer.mozilla.org (best HTML/CSS/JS reference)
- **CSS Tricks**: css-tricks.com (flexbox & grid guides)  
- **JavaScript.info**: javascript.info (best JS tutorial)
- **Chart.js**: chartjs.org/docs (for charts on Day 3)
- **CoinGecko API**: coingecko.com/api (free crypto prices)

---

## 🚀 DEPLOYMENT (Day 4)

```bash
# Install Git from git-scm.com first, then:

git init
git add .
git commit -m "Initial commit - NexTrade brokerage site"

# Create repo on github.com, then:
git remote add origin https://github.com/YOURUSERNAME/nextrade.git
git push -u origin main

# On GitHub: Settings → Pages → Source: main branch → Save
# Your site goes live at: https://YOURUSERNAME.github.io/nextrade
```

---

Good luck! You've got this. 💪
