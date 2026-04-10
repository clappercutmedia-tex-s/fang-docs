# Priority and Multiple Offers

Fang allows you to run multiple gift offers simultaneously. The priority system determines which offer takes effect when a customer's cart meets the conditions of more than one offer.

---

## How Priority Works

Each offer has a **priority** number. Lower numbers represent higher priority.

- Priority **1** is evaluated first.
- Priority **2** is evaluated second.
- And so on.

When a customer's cart is checked against your offers, Fang evaluates them in priority order and applies the **first matching offer**.

---

## Setting Priority

When creating or editing an offer, you will find the **Priority** field in the offer editor. Enter a number to set the offer's priority.

**Default:** New offers are assigned the next available priority number.

---

## Multiple Offer Scenarios

### Scenario 1: Tiered Cart Value Offers

You want to offer different gifts at different spending levels.

| Offer | Trigger | Priority |
|---|---|---|
| Premium gift set | Cart value >= $150 | 1 |
| Standard gift | Cart value >= $75 | 2 |
| Small sample | Cart value >= $25 | 3 |

**Result:** A customer with a $200 cart receives the premium gift set (priority 1 matches first). A customer with an $80 cart receives the standard gift (priority 2 matches). A customer with a $30 cart receives the small sample.

> **Important:** Place higher-value thresholds at higher priority (lower number). If the $25 offer were at priority 1, it would match first for all customers, and the $75 and $150 offers would never trigger.

### Scenario 2: Product-Specific and Store-Wide Offers

You want a specific product to trigger a special gift, with a fallback offer for everyone else.

| Offer | Trigger | Priority |
|---|---|---|
| Buy perfume, get travel size | Specific product: Signature Perfume | 1 |
| Free sticker with any order | Any product | 2 |

**Result:** Customers who buy the Signature Perfume get the travel-size gift. All other customers get the free sticker.

### Scenario 3: Collection and Cart Value Combined

| Offer | Trigger | Priority |
|---|---|---|
| Skincare bundle bonus | Collection: Skincare + Cart value >= $100 | 1 |
| General free shipping pouch | Cart value >= $50 | 2 |

**Result:** Skincare shoppers who spend $100+ get the bundle bonus. Everyone else who spends $50+ gets the shipping pouch.

---

## Managing Multiple Offers

### Viewing All Offers

The **Offers** page displays all your offers in a table with columns for title, type, status, and more. Use the filter tabs to view:

- **All** offers
- **Active** offers only
- **Deactivated** offers
- **Scheduled** offers (set to activate at a future date)
- **Expired** offers

### Activating and Deactivating Offers

Each offer has an **on/off toggle** in the Offers table. Toggle an offer off to deactivate it without deleting it. Only active offers are evaluated on the storefront.

### Reordering Priority

To change offer priority, edit the offer and update its priority number. There is no drag-and-drop reordering; priorities are set numerically.

If two offers have the same priority number, the evaluation order is not guaranteed. Always use distinct priority numbers.

---

## Best Practices

1. **Plan your priority hierarchy before creating offers.** Sketch out which offers should take precedence.
2. **Use distinct priority numbers.** Avoid ties to ensure predictable behavior.
3. **Put the most specific or highest-value offers at the top** (lowest priority number).
4. **Use a catch-all offer at the lowest priority** for store-wide promotions that should apply when no other offer matches.
5. **Test with different cart configurations** to verify the correct offer triggers at each level.
6. **Deactivate rather than delete** offers you may want to reuse. Duplicating and modifying is also a quick way to create variations.

---

## Limits

- There is no hard limit on the number of offers you can create.
- Only one offer is applied per cart evaluation cycle (the first matching offer by priority).
- Each offer can contain multiple gift products, but a customer can only receive gifts from one offer at a time.

---

## Next Steps

- [Creating an Offer](creating-an-offer.md) — Learn how to create and configure offers
- [Trigger Conditions](trigger-conditions.md) — Set up the right trigger for each offer
- [Analytics](analytics.md) — Track which offers perform best
