# Crypto Dashboard Template: Free Bootstrap 5 Admin Dashboard (HTML, CSS, JS)

A free, responsive **crypto dashboard template** built with Bootstrap 5, HTML, CSS, JavaScript and Chart.js: a ready-made admin dashboard UI for crypto, trading and finance projects.

**Live demo:** https://crypto-dashboard.fluxwright.co · **Dashboard page:** https://crypto-dashboard.fluxwright.co/pages/dashboard

[![Crypto Dashboard Bootstrap 5 admin template: stat cards and Chart.js charts](https://crypto-dashboard.fluxwright.co/assets/img/og-image.png)](https://crypto-dashboard.fluxwright.co/pages/dashboard)

Crypto Dashboard is a static front-end admin dashboard template. It gives developers and students a ready-made UI for crypto, trading and finance admin panels: stat cards, Chart.js charts, tables, billing and profile pages. It is based on Creative Tim's MIT-licensed [Material Dashboard 3](https://www.creative-tim.com/product/material-dashboard). Abdullah Malik at [Fluxwright](https://www.fluxwright.co) set it up, customised it and deployed it.

## Features

- **Dashboard**: four stat cards plus bar and line charts (Chart.js), a projects table and an orders timeline
- **Tables**: author and project tables with status badges, avatars and progress bars
- **Billing**: payment cards, invoices and transactions
- **Profile**, **notifications**, **sign-in** and **sign-up** pages
- **RTL** (right-to-left) layout, a virtual-reality layout, typography, icons and a map page
- Light/dark mode, sidebar colour and sidenav type switcher
- Fully responsive (Bootstrap 5 grid); no build step needed to run it

| Page | Live URL |
|---|---|
| Overview + FAQ | https://crypto-dashboard.fluxwright.co/ |
| Dashboard | https://crypto-dashboard.fluxwright.co/pages/dashboard |
| Tables | https://crypto-dashboard.fluxwright.co/pages/tables |
| Billing | https://crypto-dashboard.fluxwright.co/pages/billing |
| Profile | https://crypto-dashboard.fluxwright.co/pages/profile |
| Notifications | https://crypto-dashboard.fluxwright.co/pages/notifications |
| Sign in | https://crypto-dashboard.fluxwright.co/pages/sign-in |

## How it works

The template is plain static HTML pages under `pages/`, styled with the compiled `assets/css/material-dashboard.css` (source in `assets/scss/`). The charts are drawn in the browser with Chart.js (`assets/js/plugins/chartjs.min.js`) from sample data in each page's inline script. It has no back end and does **not** fetch live crypto prices. To show real market data, wire the cards and charts to a price API in your own JavaScript.

## Tech stack

- Bootstrap 5 + Sass/SCSS (Material Dashboard 3 v3.2.0)
- Vanilla JavaScript, Chart.js, Perfect Scrollbar, Smooth Scrollbar
- Material Symbols + Font Awesome icons, Inter font
- Hosting: Cloudflare Workers static assets (`wrangler.jsonc`)

## Getting started

```bash
git clone https://github.com/MalikAbdullahhh/Crypto-Dashboard.git
cd Crypto-Dashboard
# open index.html or pages/dashboard.html in a browser, or serve the folder:
npx serve .
# optional: recompile the SCSS after editing assets/scss
npm install && npm run compile-scss
```

Deploy to Cloudflare Workers with `npx wrangler deploy` (the `wrangler.jsonc` on the `cloudflare-revamp` branch serves the folder as static assets).

## FAQ

**What is the Crypto Dashboard template?**
Crypto Dashboard is a free, responsive admin dashboard UI built with Bootstrap 5, HTML, CSS and JavaScript. It is based on Creative Tim's open-source Material Dashboard 3 (MIT licence). Abdullah Malik at Fluxwright set it up, customised it and deployed it as a starting point for crypto, trading and finance admin panels.

**Which pages are included in this admin dashboard?**
Dashboard (stat cards and Chart.js charts), tables, billing, profile, notifications, sign-in, sign-up, virtual reality, RTL, typography, icons and map.

**Is the Crypto Dashboard source code free to use?**
Yes. The source is public, and the underlying Material Dashboard 3 template is MIT-licensed by Creative Tim. You can use and modify it in personal and commercial projects as long as you keep the licence notice.

**Does it show live cryptocurrency prices?**
No. It is a front-end template with sample data. Connect the cards and charts to a market-data API to show live prices.

**What tech stack does the dashboard use?**
Bootstrap 5, SCSS, vanilla JavaScript, Chart.js, Perfect Scrollbar, Material Symbols and Font Awesome. It is hosted on Cloudflare Workers.

**How do I run the dashboard locally?**
Clone the repo and open `index.html` or `pages/dashboard.html`, or serve the folder with any static server.

## Credits and licence

- Based on [Material Dashboard 3](https://www.creative-tim.com/product/material-dashboard) by [Creative Tim](https://www.creative-tim.com), released under the MIT licence (see `LICENSE.md`). Creative Tim's copyright notices are kept in the source.

---

Built by [Abdullah Malik](https://abdullahmalik.work) · [Fluxwright](https://www.fluxwright.co)
