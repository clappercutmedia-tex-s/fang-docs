# Gift Selection

Gift selection mode determines how customers receive their free gift. Fang offers two primary modes: automatic gift addition and customer choice.

---

## Gift Selection Modes

### Automatic (All Gifts)

All selected gift products are automatically added to the customer's cart when the trigger condition is met.

**How it works:**
- When the trigger condition is met, Fang adds all configured gift products to the cart automatically.
- Each gift product is added at the quantity specified in the offer (set via the quantity stepper in the offer editor).
- The customer sees the gift(s) appear in their cart without any interaction required.
- The `max_gifts_per_order` is automatically set to match the total number of gift products.

**Best for:**
- Simple, single-gift offers (e.g., "Free tote bag with orders over $50")
- Offers where every customer should receive the same gift(s)
- Surprise-and-delight promotions where you want the gift to appear automatically

**Configuration:**
1. In the offer editor, under **Gift Selection**, choose **Automatic (all gifts)**.
2. Select your gift product(s).
3. Set the quantity for each gift using the quantity stepper.

---

### Customer Choice

The customer chooses which gift(s) they want from the available options, up to a maximum number you define.

**How it works:**
- When the trigger condition is met, Fang displays the available gift options to the customer (via a cart block or popup modal).
- The customer clicks **Add Free Gift** on their preferred gift(s).
- The number of gifts the customer can select is limited by the **maximum gifts per order** setting.
- If the maximum is reached and the customer selects a different gift, the previous gift is swapped out.

**Best for:**
- Offers with multiple gift options where you want the customer to choose
- "Pick your free gift" promotions
- Offers where different customers may prefer different gifts

**Configuration:**
1. In the offer editor, under **Gift Selection**, choose **Customer choice**.
2. Select multiple gift products.
3. Set the **Number of gifts** the customer can choose (e.g., "Pick 1 of 3").

---

## Gift Quantity Per Product

For each gift product in your offer, you can specify how many units of that product should be given as a gift using the **quantity stepper** in the offer editor.

- Default: 1 unit per gift product
- Example: Set quantity to 2 to give two units of the same product as a gift

This applies to both automatic and customer-choice modes.

---

## Auto-Add Gift Setting

In **Settings > Gift Conditions**, there is a global **Auto-add gift** toggle:

- **Enabled:** When an offer has only one gift variant and uses popup modal display mode, the gift is added to the cart automatically without showing the modal.
- **Disabled:** The modal always appears for the customer to confirm their gift selection.

This setting works in conjunction with the gift selection mode. It is most useful for single-gift offers using the popup modal display mode, where showing a modal for a single option adds unnecessary friction.

---

## How Gift Products Appear in the Cart

When a gift is added to the cart, it appears as a separate line item with:

- The product title followed by a gift indicator
- A price of **$0.00**
- A strikethrough showing the original price (compare-at price)
- A **FREE** badge (customizable via the Customize page)

This is achieved through Fang's shadow product system, which creates a $0.00 copy of each gift product in your Shopify catalog. The shadow product retains the original product's image, title, and SKU.

---

## Swap Behavior

When a customer has already added the maximum number of gifts and selects a different gift:

1. The previously added gift is removed from the cart.
2. The newly selected gift is added in its place.
3. The cart updates in real time.

This ensures customers can change their mind without exceeding the gift limit.

---

## Related Settings

These settings in **Settings > Gift Conditions** affect gift selection behavior:

| Setting | Effect |
|---|---|
| **Auto-add gift** | Auto-adds single-variant gifts without showing the modal |
| **Limit one per slider** | Prevents customers from deselecting and re-adding the same gift |
| **Exclude cart gifts** | Hides a gift option if the same product is already in the cart as a regular purchase |
| **Gift discount by** | Controls whether the strikethrough price shows the current price or compare-at price |

See [Settings](settings.md) for full details on each option.

---

## Next Steps

- [Display Modes](display-modes.md) — Choose how gift options are presented
- [Customization](customization.md) — Style the gift selection UI
- [Settings](settings.md) — Configure global gift behavior
