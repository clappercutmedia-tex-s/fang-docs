# Display Modes

Display mode controls how the free gift offer is presented to customers on your storefront. Fang offers two display modes: **Cart Block** and **Popup Modal**.

---

## Cart Block

The cart block display mode shows gift options directly inside the cart drawer as a scrollable horizontal block.

### How It Works

1. When the trigger condition is met, a gift selection block appears at the top of the cart drawer.
2. Gift products are displayed as cards in a horizontal scrollable row.
3. Each card shows the product image, title, original price (struck through), free price, and an **Add Free Gift** button.
4. A badge in the corner indicates how many gifts the customer can select (e.g., "Pick 1").
5. When a gift is added, the cart updates immediately without a page reload.

### Advantages

- **Non-intrusive:** The gift block is part of the cart flow, so it does not interrupt the shopping experience.
- **Persistent visibility:** The block remains visible while the cart drawer is open, reminding customers of the offer.
- **Mobile-friendly:** The horizontal scroll works well on small screens.

### Layout Options

You can control how many gift cards appear per row:
- **Desktop:** Configure the number of cards visible per row on desktop screens.
- **Mobile:** Configure the number of cards visible per row on mobile screens.

These settings are available on the **Customize** page under the **Layout** section.

### Cart Block Behavior

- The block automatically appears when the trigger condition is met and disappears when it is no longer met.
- If the customer has reached the maximum number of gifts, selecting a new gift will swap it with the previously added one.
- After adding or swapping a gift, the cart block re-renders itself to reflect the current state.
- Gift items added via the cart block show a **FREE** badge on the cart line item.

---

## Popup Modal

The popup modal display mode shows gift options in an overlay that appears on top of the page.

### How It Works

1. When the trigger condition is met, a popup modal appears with the available gift options.
2. Gift products are displayed as cards within the modal.
3. The customer selects their gift(s) and the modal closes.
4. The selected gift is added to the cart.

### Advantages

- **High visibility:** The modal demands attention, making sure customers do not miss the offer.
- **Focused experience:** The customer makes their gift selection before continuing to shop or checkout.
- **Good for high-value gifts:** The prominent display suits offers you want to highlight.

### Modal Behavior

- The modal appears once per trigger event (e.g., once when the cart value first crosses the threshold).
- If the customer dismisses the modal, they can still see and interact with gifts if a cart block is also configured.
- For single-gift offers, the **Auto-add gift** setting (in Settings) can skip the modal entirely and add the gift automatically.

---

## Choosing the Right Display Mode

| Consideration | Cart Block | Popup Modal |
|---|---|---|
| Customer interruption | Low (inline) | High (overlay) |
| Visibility | Seen when cart is open | Immediately visible |
| Best for | Subtle, always-available offers | High-impact, attention-grabbing offers |
| Multiple gifts | Excellent (scrollable cards) | Good (scrollable within modal) |
| Single gift | Works well | Consider auto-add setting |
| Mobile experience | Horizontal scroll | Full-screen overlay |

---

## Display Mode and Customization

Both display modes can be fully customized on the **Customize** page:

- **Colors:** Title text, product title, free price, original price, button background, button text, badge background, badge text
- **Text:** Block title, button text, badge text
- **Layout:** Cards per row on desktop and mobile
- **Display options:** Show/hide product titles, show/hide gift count badge

Changes are previewed in real time using the live preview panel on the Customize page.

See [Customization](customization.md) for the full guide.

---

## Technical Notes

- The cart block is prepended inside the cart drawer's item list, so it appears above the regular cart items.
- Both display modes use Fang's shadow product system to add gifts as properly discounted $0.00 line items.
- Cart updates are applied instantly using section rendering (no page reload required).
- On Shopify themes based on Dawn, Fang uses Dawn-specific DOM selectors for optimal integration.

---

## Next Steps

- [Customization](customization.md) — Style both display modes to match your brand
- [Gift Selection](gift-selection.md) — Configure automatic vs. customer-choice selection
- [Creating an Offer](creating-an-offer.md) — Full offer setup walkthrough
