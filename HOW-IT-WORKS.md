# How it works

## Live estimate
The tracker starts with rates saved on 31 Dec 2026. When the page opens, or when you tap **Update rates**, it gets:
- the world gold price from [gold-api.com](https://gold-api.com)
- currency exchange rates from [open.er-api.com](https://open.er-api.com)

It then moves the saved rates up or down by the same percentage as the world price in rupees (Mumbai) or Australian dollars (Sydney).

**Example:** if the world price in rupees rises 2%, a saved rate of ₹1,00,000 becomes ₹1,02,000.

## Your own rates
Rates you type in are used instead of the estimate. Clear the box to go back to the estimate.

## Coin total (24K)
(gold value + packing) + 3% GST on both

**Example at the saved rate, 10 g:** (₹1,25,290 + ₹500) + ₹3,774 = ₹1,29,564

## Value of your gold
- **Mumbai (selling):** grams × your jeweller's buyback rate, less any deduction. Without a typed rate it estimates the buyback by taking 5% off the market rate (you can change this), and shows a possible range of 80% to 95%
- **Sydney:** quantity × ABC rate. Grams use the 10 g bar rate and ounces use the 1 oz bar rate

## What does not update
Past rates and the news summary are fixed as of 31 Dec 2026.
