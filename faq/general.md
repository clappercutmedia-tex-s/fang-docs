# General FAQ

Frequently asked questions about the Fang Free Gift App.

---

## What is Fang?

Fang is a Shopify app that lets you create free gift promotions for your online store. When customers meet conditions you define (such as spending a minimum amount or purchasing specific products), they receive a free gift automatically or get to choose from a selection of gifts.

---

## What types of offers can I create?

Fang supports four trigger types:

- **Cart value threshold** — Gift offered when the cart reaches a minimum dollar amount
- **Specific products** — Gift offered when certain products are in the cart
- **Specific collection** — Gift offered when any product from a collection is in the cart
- **Any product** — Gift offered on any purchase

You can combine these with extra conditions like minimum quantity or minimum cart value for more precise targeting.

---

## How do customers receive their free gift?

There are two gift selection modes:

- **Automatic** — All configured gifts are added to the cart automatically
- **Customer choice** — Customers pick from available gifts (up to a maximum number you set)

And two display modes:

- **Cart block** — A scrollable gift selection block inside the cart drawer
- **Popup modal** — A popup overlay showing available gifts

---

## Does the gift actually appear as free in checkout?

Yes. Fang creates a "shadow" copy of each gift product priced at $0.00 with the original price shown as a compare-at (strikethrough) price. The customer sees the gift as a $0.00 line item in their cart and at checkout. No discount codes are required.

---

## Which Shopify themes does Fang work with?

Fang works with all Online Store 2.0 themes that support app blocks. It is optimized for the Dawn theme and Dawn-based themes, but works with any OS 2.0 theme.

Vintage (non-OS 2.0) themes are not supported as they do not support app blocks.

---

## Can I run multiple offers at the same time?

Yes. You can create as many offers as you need. Fang uses a priority system to determine which offer applies when a cart matches multiple offers. The offer with the highest priority (lowest number) is applied first. See [Priority and Multiple Offers](../detailed-guide/priority-and-multiple-offers.md) for details.

---

## Will Fang slow down my store?

No. Fang is designed for performance. It uses a multi-tier caching system with hover-based prefetching and local eligibility checking. Most gift blocks appear within a few milliseconds of the trigger condition being met. The backend check runs in parallel with local checks to ensure accuracy without adding latency.

---

## Can I customize how the gift block looks?

Yes. The Customize page gives you full control over colors, text, layout, and which elements are displayed. A live preview shows your changes in real time. See [Customization](../detailed-guide/customization.md) for the full guide.

---

## Does Fang work with Shopify POS?

Fang is designed for online stores only. It does not integrate with Shopify POS (Point of Sale).

---

## Does Fang work with draft orders?

Fang triggers on the live storefront cart. It does not apply to draft orders created in the Shopify admin.

---

## Can I offer percentage discounts instead of free gifts?

Fang is specifically designed for 100% free gifts (priced at $0.00). It does not support partial discounts or percentage-off offers. If you need percentage discounts, consider using Shopify's built-in discount features.

---

## Is there a limit to how many gift products I can add to an offer?

There is no hard limit on the number of gift products per offer. However, for the best customer experience, we recommend offering between 1 and 6 gift options. Too many options can lead to decision fatigue.

---

## What happens to gift products when I delete an offer?

When you delete an offer, the shadow products created for that offer remain in your Shopify catalog. You can:

- Manually delete products tagged `fang_gift` and `fang_auto_generated`
- Use **Settings > Reset app data** to delete all shadow products at once

Shadow products have a URL redirect to the original product, so customers who encounter them will be redirected.

---

## How do I contact support?

Email us at **clappercutmedia@gmail.com**. We aim to respond within 24 hours on business days.

---

## More Questions?

- [Troubleshooting FAQ](troubleshooting.md) — Solutions to common issues
- [Billing FAQ](billing.md) — Questions about plans and payments
