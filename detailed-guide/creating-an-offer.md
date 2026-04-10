# Creating an Offer

Offers are the core of Fang. Each offer defines a trigger condition, a set of gift products, how gifts are displayed, and how they are selected. This guide walks you through creating an offer from start to finish.

---

## Accessing the Offer Editor

There are two ways to create a new offer:

1. From the **Offers** page, click the **Create offer** button in the top-right corner.
2. From the **Home** dashboard, use Step 2 in the Start Guide.

Both routes open the same two-column offer editor.

---

## Offer Editor Layout

The offer editor is split into two columns:

- **Left column:** Offer configuration fields
- **Right column:** Contextual preview and summary

---

## Step-by-Step: Creating an Offer

### 1. Offer Name

Enter a descriptive name for your offer. This is for your internal reference only and is not shown to customers.

**Examples:**
- "Free mug on orders over $50"
- "Buy shampoo, get conditioner free"
- "Holiday gift with any purchase"

### 2. Trigger Condition

Choose what triggers the gift offer. See [Trigger Conditions](trigger-conditions.md) for full details.

| Trigger Type | Description |
|---|---|
| **Cart value** | Gift unlocked when cart total reaches a minimum amount |
| **Specific products** | Gift unlocked when specific product(s) are in the cart |
| **Specific collection** | Gift unlocked when any product from a collection is in the cart |
| **Any product** | Gift unlocked when any product is added to the cart |

### 3. Gift Products

Select one or more products from your Shopify catalog to offer as free gifts.

- Click **Select products** to open the Shopify product picker.
- Selected products will appear with their image, title, and price.
- You can set a **gift quantity** for each product using the quantity stepper (how many units of that gift to add).
- To remove a gift product, click the **X** button next to it.

> **How it works behind the scenes:** When you save an offer, Fang automatically creates "shadow" copies of your gift products in Shopify. These shadow products are priced at $0.00 with the original price shown as a compare-at price (strikethrough). This ensures the gift appears as a properly discounted line item in the cart and at checkout.

### 4. Gift Selection Mode

Choose how customers receive their gift. See [Gift Selection](gift-selection.md) for full details.

| Mode | Description |
|---|---|
| **Automatic (all gifts)** | All gift products are automatically added to the cart |
| **Customer choice** | Customer picks from available gifts, up to a maximum number you set |

### 5. Display Mode

Choose how the gift offer appears to customers. See [Display Modes](display-modes.md) for full details.

| Mode | Description |
|---|---|
| **Cart block** | Gift selection shown as a scrollable block inside the cart drawer |
| **Popup modal** | Gift selection shown in a popup overlay |

### 6. Priority

Set a priority number (lower = higher priority). This determines evaluation order when multiple offers exist. See [Priority and Multiple Offers](priority-and-multiple-offers.md).

### 7. Status

Toggle the offer **Active** or **Inactive**. Only active offers are evaluated on the storefront.

---

## Saving the Offer

Click **Save** to create your offer. Fang will:

1. Save the offer configuration to the database.
2. Create shadow products in Shopify for each gift product (if they do not already exist).
3. Set up URL redirects so shadow product URLs redirect to the original products.
4. Publish the shadow products to your Online Store sales channel.

This process takes a few seconds. You will see a success message when complete.

---

## Editing an Offer

From the **Offers** page, click the offer name or use the **Edit** action in the row's action menu. The same two-column editor opens with all fields pre-populated.

---

## Duplicating an Offer

From the **Offers** page, use the **Duplicate** action in the row's action menu. A copy is created with the status set to **Inactive** so you can modify it before activating.

---

## Deleting an Offer

From the **Offers** page, use the **Delete** action in the row's action menu. Confirm the deletion when prompted.

> **Note:** Deleting an offer does not delete its shadow products from your Shopify catalog. To clean up shadow products, use **Settings > Reset app data** or manually delete products tagged `fang_gift`.

---

## Next Steps

- [Trigger Conditions](trigger-conditions.md) — Detailed guide to all trigger types
- [Gift Selection](gift-selection.md) — Automatic vs. customer choice
- [Display Modes](display-modes.md) — Cart block vs. popup modal
