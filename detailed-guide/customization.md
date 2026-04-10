# Customization

Fang's Customize page gives you full control over the appearance of the gift selection block on your storefront. Every visual element — colors, text, layout, and display options — can be tailored to match your store's branding.

---

## Accessing the Customize Page

Navigate to **Customize** in the Fang sidebar (or from the Shopify admin nav under **Apps > Fang > Customize**).

The Customize page uses a two-column layout:

- **Left column:** Accordion settings panels
- **Right column:** Sticky live preview that updates in real time as you make changes

---

## Settings Sections

The left column contains four accordion sections. Only one section is open at a time.

### Text

Customize the text content displayed in the gift block.

| Field | Description | Default |
|---|---|---|
| **Block title** | The heading displayed above the gift cards (e.g., "Pick your free gift!") | "Pick your free gift!" |
| **Button text** | The text on the add-to-cart button for each gift card (e.g., "ADD FREE GIFT") | "ADD FREE GIFT" |
| **Badge text** | The text shown on the gift count badge (e.g., "Pick") | "Pick" |

### Display

Control which elements are visible in the gift block.

| Field | Description | Default |
|---|---|---|
| **Show product title** | Toggle whether the gift product's title is displayed on each card | Enabled |
| **Show gift count badge** | Toggle whether the badge showing the number of gifts available is displayed | Enabled |

### Layout

Configure the grid layout for gift cards.

| Field | Description | Default |
|---|---|---|
| **Desktop cards per row** | Number of gift cards visible per row on desktop screens | 3 |
| **Mobile cards per row** | Number of gift cards visible per row on mobile screens | 1 |

When there are more gift cards than the per-row setting, the block becomes horizontally scrollable.

### Colors

Customize every color in the gift block to match your brand.

| Field | Description | Default |
|---|---|---|
| **Title color** | Color of the block title text | Theme default |
| **Product title color** | Color of the gift product name text | Theme default |
| **Free price color** | Color of the "$0.00" free price text | Green |
| **Original price color** | Color of the strikethrough original price | Gray |
| **Button background** | Background color of the "Add Free Gift" button | Theme primary |
| **Button text color** | Text color of the "Add Free Gift" button | White |
| **Badge background** | Background color of the gift count badge | Theme accent |
| **Badge text color** | Text color of the gift count badge | White |

---

## Live Preview

The right column displays a real-time preview of the gift block as it would appear in a cart drawer. The preview includes:

- A mock cart drawer with sample products
- The gift selection block with your current customization applied
- Gift cards with product images, titles, prices, and buttons

Every change you make in the settings is immediately reflected in the preview — there is no need to save first to see changes.

---

## Saving Customizations

Click the **Save** button at the top of the page to save your customization settings.

Customization settings are saved to your store's app settings and are applied globally to all offers. Individual offers do not have separate customization settings; the same styling applies to every gift block and modal on your store.

---

## How Customization Works on the Storefront

When your storefront loads, Fang reads the saved customization settings from the backend and applies them as CSS custom properties. This means:

- Colors are injected as CSS variables on the page's root element.
- Layout settings (cards per row) are applied via responsive CSS rules.
- Text settings are applied when the gift block renders.

This approach ensures your customizations work with any theme and do not conflict with your theme's existing styles.

---

## Resetting Customization

To reset all customization settings to their defaults:

1. Navigate to **Settings**.
2. Scroll to the **Reset app data** section.
3. Click **Reset** and confirm.

> **Warning:** This resets all Fang settings, not just customization. It also deactivates all campaigns and deletes shadow products. Use this only if you want to start fresh.

---

## Tips for Effective Customization

1. **Match your brand colors:** Use your store's primary and accent colors for the button and badge to maintain visual consistency.
2. **Keep text short:** Button text like "ADD FREE GIFT" or "GET YOURS" works better than long phrases.
3. **Test on mobile:** Make sure the mobile cards-per-row setting provides a good experience on small screens. A value of 1 works well for most stores.
4. **Use high contrast:** Ensure button text is readable against the button background. Light text on dark backgrounds (or vice versa) works best.
5. **Preview before saving:** Use the live preview to check your changes across different configurations before saving.

---

## Next Steps

- [Display Modes](display-modes.md) — Understand the cart block and popup modal
- [Settings](settings.md) — Configure global app behavior
- [Creating an Offer](creating-an-offer.md) — Set up offers that use your customized gift block
