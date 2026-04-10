# Trigger Conditions

Trigger conditions define when a free gift offer becomes active for a customer. Fang evaluates these conditions in real time as customers add items to their cart.

---

## Trigger Types

### Cart Value Threshold

The most common trigger type. The gift offer activates when the customer's cart subtotal reaches or exceeds a specified dollar amount.

**Configuration:**
- **Trigger type:** Cart value
- **Trigger value:** The minimum cart subtotal (e.g., $50.00)

**How it works:**
- Fang checks the cart subtotal (before shipping and taxes) against your threshold.
- Gift items added by Fang are excluded from the subtotal calculation so they do not inflate the cart value.
- If the customer removes items and the cart drops below the threshold, the gift offer is removed and any added gift items are automatically taken out of the cart.

**Example use cases:**
- "Spend $50, get a free tote bag"
- "Orders over $100 receive a free sample set"
- "Free shipping pouch on orders over $75"

---

### Specific Products

The gift offer activates when one or more specific products are present in the cart.

**Configuration:**
- **Trigger type:** Specific products
- **Trigger products:** Select one or more products from your catalog

**How it works:**
- Fang checks whether any of the specified trigger products are in the customer's cart.
- Any variant of the trigger product qualifies (e.g., if the trigger is "T-Shirt," any size or color of that T-shirt counts).
- The gift is offered as soon as a matching product is added to the cart.
- If all trigger products are removed from the cart, the gift offer is removed.

**Example use cases:**
- "Buy our signature perfume, get a travel-size free"
- "Purchase any laptop, get a free laptop sleeve"
- "Buy product X, get product Y free (BOGO)"

---

### Specific Collection

The gift offer activates when any product from a specific Shopify collection is in the cart.

**Configuration:**
- **Trigger type:** Specific collection
- **Condition applies to:** Select a collection

**How it works:**
- Fang checks the cart for any product that belongs to the specified collection.
- This is useful for broad promotions tied to a product category.
- Adding any single product from the collection triggers the offer.

**Example use cases:**
- "Buy any skincare product, get a free sample"
- "Purchase from our Winter Collection, receive a free scarf"
- "Any item from the Sale collection includes a bonus gift"

---

### Any Product

The gift offer activates when any product is added to the cart, regardless of what it is.

**Configuration:**
- **Trigger type:** Any product

**How it works:**
- The offer triggers as soon as the customer has at least one product in their cart.
- This is the simplest trigger type and is ideal for store-wide promotions.

**Example use cases:**
- "Free sticker with every order"
- "Complimentary gift wrap with any purchase"
- "Holiday bonus: every order gets a surprise gift"

---

## Extra Conditions

In addition to the primary trigger type, you can add extra conditions for more precise targeting:

| Extra Condition | Description |
|---|---|
| **Minimum quantity** | Require a minimum number of items in the cart |
| **Minimum value** | Require a minimum cart subtotal (combinable with product/collection triggers) |

These extra conditions are combined with the primary trigger using AND logic. Both the primary trigger and the extra condition must be met for the offer to activate.

---

## Real-Time Evaluation

Fang evaluates trigger conditions in real time using a multi-tier system for maximum speed:

1. **Prefetch on hover:** When a customer hovers over the "Add to Cart" button, Fang begins checking conditions in the background.
2. **Local cache check:** Trigger rules are cached locally so repeat checks are near-instant.
3. **Backend verification:** A server-side check confirms eligibility and returns the final result.

This means the gift offer appears almost instantly when conditions are met, providing a seamless customer experience.

---

## What Happens When Conditions Are No Longer Met

If a customer removes items from their cart and the trigger condition is no longer satisfied:

- The gift offer UI (cart block or modal) is immediately removed.
- Any gift items that were already added to the cart are automatically removed.
- The customer sees their cart update in real time without needing to refresh.

---

## Tips for Effective Triggers

1. **Cart value triggers** are great for increasing average order value. Set the threshold just above your current average.
2. **Specific product triggers** work well for promoting new products or clearing inventory.
3. **Collection triggers** are ideal for category-wide promotions without needing to select every product individually.
4. **Combine triggers with extra conditions** for precise targeting (e.g., "Buy from the Skincare collection AND spend at least $40").

---

## Next Steps

- [Gift Selection](gift-selection.md) — Configure how customers receive their gifts
- [Creating an Offer](creating-an-offer.md) — Full offer creation walkthrough
