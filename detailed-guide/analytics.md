# Analytics

Fang includes a built-in analytics dashboard that helps you measure the impact of your free gift offers on revenue, orders, and conversions.

---

## Accessing Analytics

Navigate to **Analytics** from the Shopify admin sidebar under **Apps > Fang > Analytics**.

> **Note:** The Analytics page is a full-width page accessed via the Shopify navigation menu. It does not use the Fang sidebar layout.

---

## Dashboard Overview

The analytics dashboard provides several key components:

### Key Metrics

Four primary metrics are displayed at the top of the page:

| Metric | Description |
|---|---|
| **Revenue** | Total revenue from orders that included a free gift |
| **Orders** | Number of orders that included a free gift |
| **Average Order Value** | Average value of orders with free gifts |
| **Conversion Rate** | Percentage of gift-eligible sessions that resulted in a completed order |

Each metric includes a **percentage change** indicator comparing the selected period to the previous equivalent period (e.g., last 30 days vs. the 30 days before that). Positive changes show a green upward trend, and negative changes show a red downward trend.

### Date Range Picker

Select the time period for your analytics data:

- **Last 7 days**
- **Last 30 days**
- **Last 90 days**
- **Custom range**

The dashboard, charts, and tables all update based on your selected date range.

### Revenue Chart

A line chart showing daily revenue from gift-containing orders over the selected period. This helps you visualize revenue trends and the impact of specific promotions.

### Orders Chart

A bar chart showing the daily count of orders that included a free gift. Use this to identify peaks in gift usage, which often correlate with marketing campaigns or promotions.

### Recent Orders Table

A table listing the most recent orders that included a free gift, showing:

- Order number
- Date
- Order total
- Gift product(s) included
- Offer that triggered the gift

---

## How Orders Are Tracked

Fang tracks orders using Shopify's `ORDERS_PAID` webhook. An order is counted as a "gift order" when it meets either of these criteria:

1. The order contains a line item with the `_app_free_gift: 'true'` custom attribute (added by Fang when a gift is placed in the cart).
2. The order contains a product tagged with `fang_gift`.

### Deduplication

Each order is tracked only once, regardless of how many gift items it contains. A unique constraint on the order ID prevents double-counting.

### Test Orders

Orders flagged as test orders (`order.test === true`) are automatically excluded from analytics to ensure your data reflects real customer activity.

---

## Currency

Analytics displays values in your store's primary currency. The currency is fetched from your Shopify store settings automatically.

---

## CSV Export

You can export your analytics data as a CSV file for further analysis in spreadsheets or business intelligence tools.

Click the **Export CSV** button on the analytics page to download a file containing your order data for the selected date range.

---

## Understanding Your Data

### Revenue Attribution

Revenue is attributed to an offer when a completed order contains a gift from that offer. The full order value is counted (not just the gift value), since the free gift was a factor in the purchase decision.

### Conversion Rate

The conversion rate measures how effectively your gift offers drive purchases. A high conversion rate means customers who see the gift offer are likely to complete their purchase.

### Period Comparisons

The percentage change indicators help you understand trends:

- **Positive %** — Performance improved compared to the previous period
- **Negative %** — Performance declined compared to the previous period
- **No change** — Performance was consistent

---

## Tips for Using Analytics

1. **Compare periods after launching a new offer** to measure its impact on revenue and orders.
2. **Watch the conversion rate** to gauge whether your gift offers are compelling enough to drive purchases.
3. **Use the orders chart** to identify which days perform best, and schedule promotions accordingly.
4. **Export data regularly** if you need to include gift performance in broader business reports.
5. **Monitor the average order value** — effective gift offers should increase AOV by encouraging customers to add more to their cart to qualify.

---

## Next Steps

- [Pricing](pricing.md) — Understand your plan limits and usage
- [Creating an Offer](creating-an-offer.md) — Create new offers based on analytics insights
- [Settings](settings.md) — Adjust settings to optimize performance
