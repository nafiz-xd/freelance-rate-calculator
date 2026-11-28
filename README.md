# Freelance Rate Calculator — ফ্রিল্যান্স রেট ক্যালকুলেটর

A single-page calculator for Bangladeshi freelancers: find a fair hourly and project rate in Taka (৳) and US dollars, with the maths shown — nothing hidden.

**Live demo:** enable GitHub Pages on this repo (Settings → Pages → Deploy from branch) and open the site URL. No build step, no server, no keys.

## What it does

- **Hourly + project rate** from desired monthly income, monthly expenses, billable hours/month and a tax estimate.
- **Formula shown live:** Revenue needed = (Income + Expenses) ÷ (1 − Tax), then Hourly = Revenue ÷ Billable hours. A check line proves the result: hourly × hours − tax − expenses = your target income.
- **Live BDT/USD rate** from the free keyless API `https://api.exchangerate-api.com/v4/latest/USD`, fetched client-side. If the fetch fails, the app says so clearly and switches to a labelled manual rate input — it never silently uses a stale or hidden rate.
- **Scenario chart:** CSS bars compare the hourly rate needed at low (70%), current, and high (130%) billable hours.
- **Saved calculations:** save a calculation to `localStorage`, load it back, delete one, or clear all. Data never leaves the browser.
- **EN + বাংলা UI** toggle, responsive layout, smooth animations.

## The maths (hand-checked)

Example: income ৳100,000 + expenses ৳20,000, 100 billable hours, 10% tax.

- Revenue needed = (100,000 + 20,000) ÷ (1 − 0.10) = 120,000 ÷ 0.9 = **৳133,333 / month**
- Hourly rate = 133,333 ÷ 100 = **৳1,333 / hour**
- Check: ৳1,333 × 100 = ৳133,333 − ৳13,333 tax − ৳20,000 expenses = **৳100,000** ✓

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Files

- `index.html` — the whole app (HTML + CSS + JS, no dependencies)
