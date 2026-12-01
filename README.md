# LoanWise Pro

Personal debt manager in a single static file (`index.html`). No build step, no server.

## Features
- Overview dashboard: outstanding debt, monthly and daily commitment, projected debt-free date, balance projection, debt mix, insights
- Loans: reducing EMI and interest-only (gold/bullet), payment recording with interest and principal split
- Purchase EMI: total cost, daily EMI commitment vs daily financed cost
- Fast Closure Simulator: extra monthly payment, lump sum, avalanche or snowball
- EMI Calculator: reducing, flat, interest-only
- Adviser: health score, true-cost payoff order, refinance candidates, emergency fund target
- Backup: JSON and CSV export, JSON import

## Run locally
Open `index.html` in a browser.

## Deploy on GitHub Pages
1. Create a repo and push `index.html` and `README.md` to `main`.
2. Settings > Pages > Deploy from branch > `main` / root.
3. Open `https://<your-user>.github.io/<repo>/`.

## Data and privacy
Data is stored in the browser (localStorage) only. Export a JSON backup regularly.

## Roadmap
Supabase auth and storage, EMI calendar, reminders, PDF/Excel reports, document vault.

Projections are estimates, not an official lender payoff quote.
