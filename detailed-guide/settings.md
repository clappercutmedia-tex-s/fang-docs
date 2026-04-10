# Settings

The Settings page provides global configuration options that affect how Fang behaves across all offers. Access it from the sidebar under **Settings**.

---

## Page Layout

The Settings page is organized into three sections, each displayed in a two-column layout with a label sidebar on the left and the setting controls on the right.

---

## Section 1: General

### App Enable/Disable

The master switch for Fang on your storefront.

- **Enabled:** Fang evaluates offers and displays gifts to customers.
- **Disabled:** Fang stops all gift activity on the storefront. No offers are evaluated, no gift blocks or modals are shown, and no gifts are added to carts.

This toggle **auto-saves immediately** when changed. You do not need to click a separate save button.

When the app is disabled, the **Offers** page displays a yellow warning banner reminding you that Fang is turned off, with a link back to Settings to re-enable it.

> **Use case:** Temporarily disable Fang during site maintenance, theme changes, or when you want to pause all promotions without deactivating individual offers.

### Store Timezone

Displays your store's timezone as configured in Shopify. This is a read-only field for your reference.

---

## Section 2: Gift Conditions

These settings control how gifts behave on the storefront. Changes are saved together using the **Save** button.

### Auto-Add Gift

| Setting | Description |
|---|---|
| **Enabled** | When an offer uses popup modal display mode and has only one gift variant, the gift is added to the cart automatically without showing the modal. |
| **Disabled** | The popup modal always appears for the customer to confirm or select their gift. |

This is useful for single-gift offers where the modal adds unnecessary friction. It has no effect on cart block display mode or multi-gift offers.

### Gift Discount By

Controls how the strikethrough price is calculated for gift items in the cart.

| Option | Behavior |
|---|---|
| **Current price** | The strikethrough shows the product's current selling price. |
| **Compare-at price** | The strikethrough shows the product's compare-at price (if set). This is useful if your gift products are already on sale — the strikethrough shows the higher original price, making the "free" value feel greater. |

### Gift Price Limit

When enabled, sets a maximum price for products eligible to be shown as gifts. Gift products priced above this limit will be filtered out.

> **Note:** This setting is saved and returned by the backend but enforcement on the storefront is pending in a future update.

### Limit One Per Slider

| Setting | Description |
|---|---|
| **Enabled** | Once a gift is added from the cart block or modal, the customer cannot deselect it and re-add the same gift. This prevents repetitive interactions. |
| **Disabled** | The customer can freely add and remove the same gift. |

### Exclude Cart Gifts

| Setting | Description |
|---|---|
| **Enabled** | If a product offered as a gift is already in the customer's cart as a regular (paid) purchase, that gift option is hidden from the gift selection. This avoids confusion when the customer already has the product. |
| **Disabled** | All gift options are shown regardless of what is in the cart. |

---

## Section 3: Reset App Data

This section provides a way to completely reset Fang to its initial state.

### What Reset Does

1. **Deletes all shadow products** from your Shopify catalog (products tagged `fang_gift` and `fang_auto_generated`).
2. **Deactivates all campaigns** (sets all offers to inactive).
3. **Clears all app settings** (customization, gift conditions, etc.).

### How to Reset

The reset uses a 4-step confirmation process to prevent accidental data loss:

1. Click the **Reset** button.
2. A confirmation prompt appears. Confirm that you want to proceed.
3. The reset process runs (deleting shadow products, deactivating campaigns, clearing settings).
4. A success or error message is displayed.

> **Warning:** This action cannot be undone. All shadow products will be permanently deleted from your Shopify catalog, and all settings will be cleared. Your offer configurations will be preserved but set to inactive.

---

## Settings and the Storefront

All gift condition settings are enforced through a chain that ensures consistency:

1. Settings are saved to the database.
2. When a storefront check occurs (customer adds to cart), the backend reads these settings.
3. The settings are returned to the storefront as part of the campaign check response.
4. The storefront JavaScript enforces the settings in real time.

This means changes take effect immediately — there is no cache delay or need to wait for propagation.

---

## Next Steps

- [Customization](customization.md) — Style the gift block appearance
- [Creating an Offer](creating-an-offer.md) — Set up offers that respect these settings
- [Analytics](analytics.md) — Monitor how your settings affect performance
