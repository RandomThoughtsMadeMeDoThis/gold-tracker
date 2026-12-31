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
- **Mumbai:** grams × rate per gram for your purity
- **Sydney:** quantity × ABC rate. Grams use the 10 g bar rate and ounces use the 1 oz bar rate

## News and market signal
When the page opens, or when you tap **Update rates**, it gets headlines from the last 3 days from [GDELT](https://www.gdeltproject.org). It counts headlines with words like "rises" or "falls".

**Example:** 8 headlines say up and 2 say down, so the signal is "Headlines lean up".

This is a simple word count, not expert analysis or a forecast.

## What does not update
Past rates, the "News that moves gold" summaries and the small bar price gap are fixed as of 31 Dec 2026.
