# Troubleshooting FAQ

Solutions to common issues with the Fang Free Gift App.

---

## The gift block is not showing on my storefront

**Check these items in order:**

1. **Is the app enabled?** Go to **Settings** and make sure the **App Enable/Disable** toggle is turned on. If it is off, Fang will not display any offers on the storefront.

2. **Is the theme block added?** Go to your theme editor and verify that the **Fang Free Gift Selector** block is added to the **Header** section. If it is missing, add it and click Save.

3. **Is the block added only once?** The Fang block should be in the **Header** section only. If it appears in multiple sections (Header, Footer, Cart Drawer), remove the duplicates and keep only the Header one.

4. **Is the offer active?** Go to the **Offers** page and check that your offer is toggled on (active).

5. **Are the trigger conditions being met?** Test by adding products to your cart that meet the offer's trigger conditions. For cart value triggers, ensure your cart total (excluding gift items) reaches the threshold.

6. **Are you using an OS 2.0 theme?** Fang requires an Online Store 2.0 theme. Vintage themes do not support app blocks.

---

## Multiple gifts are being added to the cart

This typically happens when the Fang theme block is added to more than one section in your theme.

**Fix:** Open your theme editor and ensure the **Fang Free Gift Selector** block appears in the **Header** section only. Remove it from Footer, Cart Drawer, or any other section where it may have been duplicated.

---

## The gift does not appear as free ($0.00) in the cart

Fang uses shadow products priced at $0.00. If the gift shows a non-zero price:

1. **Check the shadow product.** In your Shopify admin, search for products tagged `fang_gift`. Find the shadow product for the gift in question and verify its price is $0.00.

2. **Re-save the offer.** Editing and re-saving the offer will recreate the shadow product with the correct pricing.

3. **Check for discount code conflicts.** Some discount codes may interact unexpectedly with $0.00 items. Test without any active discount codes.

---

## The gift block appears but has no products

This can happen if:

1. **Shadow products were not published.** Shadow products must be published to the Online Store sales channel. Fang does this automatically, but if you unpublished them manually, they will not be available for cart addition.

2. **The Exclude Cart Gifts setting is filtering them out.** If all gift options are already in the customer's cart as regular purchases and the **Exclude Cart Gifts** setting is enabled, no gifts will be shown. Check **Settings > Gift Conditions > Exclude Cart Gifts**.

3. **Gift products were deleted from Shopify.** If you deleted the original gift products or their shadow copies, Fang cannot display them. Re-save the offer to regenerate shadow products.

---

## Gift items can be modified (quantity changed) in the cart

Fang monitors cart changes and automatically reverts unauthorized quantity changes to gift items. If a customer changes the quantity of a gift item, Fang detects the mismatch and restores the original quantity.

If this is not working as expected, verify that the Fang theme block is properly installed in the Header section.

---

## The popup modal appears every time I add a product

The popup modal appears when a trigger condition is newly met. If it appears on every product addition:

1. **Check your trigger type.** If you are using "Any product" as the trigger, the offer activates on every cart addition. Consider using a cart value threshold or specific product trigger instead.

2. **Check the Auto-add gift setting.** For single-gift offers, enable **Auto-add gift** in **Settings > Gift Conditions** to skip the modal and add the gift automatically.

---

## Shadow products appear in my store's product catalog

Shadow products created by Fang are real Shopify products (required for the cart system to accept them). They are tagged with `fang_gift` and `fang_auto_generated`.

**To hide them from your storefront collections:**

1. Create an automated collection in Shopify that excludes products tagged `fang_gift`.
2. Alternatively, manually remove shadow products from collections they appear in.
3. Shadow products have URL redirects that send customers to the original product page, so even if a customer finds a shadow product URL, they will be redirected.

---

## Settings changes are not taking effect

After making changes in Settings:

1. **Wait a few seconds.** Settings take effect immediately, but it may take a moment for the storefront cache to refresh.
2. **Hard refresh the storefront page** (Ctrl+Shift+R or Cmd+Shift+R) to clear the browser cache.
3. **Test in an incognito/private window** to rule out browser caching issues.

---

## The "Save" button is not working / shows an error

If saving an offer or settings fails:

1. **Refresh the Shopify admin page** (F5) and try again. Session tokens can expire, especially after extended idle periods.
2. **Check your internet connection.** A poor connection can cause save operations to time out.
3. **Try again in a new browser tab.** Open your Shopify admin fresh and navigate to Fang.

---

## Analytics show no data

Analytics data comes from Shopify's order webhooks. If you are not seeing data:

1. **Have any gift orders been completed?** Analytics only show data for paid orders that contain a free gift.
2. **Are you looking at the right date range?** Use the date range picker to adjust the period.
3. **Are you using a development/test store?** Test orders (flagged as `order.test === true`) are excluded from analytics.

---

## I accidentally reset my app data

The reset action cannot be undone. If you have reset your app data:

- **Offers** are preserved but deactivated. Go to the Offers page and reactivate the ones you want.
- **Shadow products** have been deleted. Re-save your offers to regenerate them.
- **Customization** settings have been cleared. Visit the Customize page to restore your preferred styling.
- **App settings** (gift conditions) have been reset to defaults. Visit Settings to reconfigure them.

---

## Still need help?

If your issue is not covered here, contact our support team at **clappercutmedia@gmail.com** with:

- Your store URL
- A description of the issue
- Screenshots if possible
- The browser and device you are using

We aim to respond within 24 hours on business days.
