# Privacy Policy

**Effective Date:** April 10, 2026
**Last Updated:** April 10, 2026

This Privacy Policy describes how Clappercut Media ("we," "us," "our") collects, uses, and protects information when you use the Fang Free Gift App ("Fang," "the App"). By installing and using Fang, you consent to the practices described in this policy.

---

## 1. Information We Collect

### 1.1 Store Information

When you install Fang, we collect and store the following information from your Shopify store:

- **Store URL** (myshopify.com domain)
- **Store name**
- **Store timezone**
- **Store currency**

This information is necessary to operate the App and display accurate data in the dashboard and analytics.

### 1.2 Product Information

To create and manage free gift offers, we access:

- **Product titles, prices, images, and SKUs** for products you select as gifts
- **Collection information** for collection-based trigger conditions
- **Variant information** (sizes, colors, etc.) for gift products

We use this information to create shadow products and evaluate offer conditions. We do not modify your original products.

### 1.3 Order Information

To track offer performance and count usage against plan limits, we collect:

- **Order ID** (Shopify order number)
- **Order total**
- **Whether the order contains a free gift** (detected via line item properties or product tags)
- **Order creation date**

We do **not** collect:

- Customer names
- Customer email addresses
- Customer shipping or billing addresses
- Payment information
- Customer browsing behavior

### 1.4 App Configuration Data

We store your App settings and configurations:

- Offer configurations (trigger conditions, gift products, display settings)
- App settings (enable/disable, gift conditions, customization preferences)
- Billing plan information

### 1.5 Session Data

Shopify provides session tokens for authenticating your admin access. Session data is stored temporarily in a local database and is used solely for authentication purposes.

---

## 2. How We Use Your Information

We use the collected information for the following purposes:

| Purpose | Data Used |
|---|---|
| Operating the App | Store URL, product data, configuration |
| Creating shadow products | Product titles, prices, images, SKUs |
| Evaluating offer conditions | Cart data, product/collection membership |
| Analytics dashboard | Order IDs, order totals, gift status |
| Plan limit enforcement | Order counts per billing period |
| Customer support | Store URL, configuration data |

---

## 3. Data Storage and Security

### 3.1 Where Data Is Stored

App data is stored in a secure PostgreSQL database hosted on Neon (cloud PostgreSQL provider). Session data is stored in a local SQLite database on the application server.

### 3.2 Security Measures

We implement the following security measures:

- All data transmission is encrypted via HTTPS/TLS
- Database access is restricted to the application server
- Shopify OAuth 2.0 is used for authentication (we never see your Shopify password)
- Session tokens are validated on every API request
- Database credentials are stored as environment variables, not in code

### 3.3 Data Retention

- **Active stores:** Data is retained for the duration of your App installation.
- **Uninstalled stores:** Offer and configuration data is retained for 30 days after uninstallation to facilitate easy reinstallation. After 30 days, data is permanently deleted.
- **Analytics data:** Order usage records are retained for the lifetime of your installation.

---

## 4. Data Sharing

### 4.1 We Do Not Sell Your Data

We do not sell, rent, or trade your personal information or store data to any third parties.

### 4.2 Third-Party Services

We use the following third-party services:

| Service | Purpose | Data Shared |
|---|---|---|
| **Shopify** | Platform integration, billing, OAuth | Store data (as required by Shopify API) |
| **Neon** | Database hosting | App configuration and analytics data |

### 4.3 Legal Requirements

We may disclose your information if required to do so by law or if we believe in good faith that such action is necessary to:

- Comply with a legal obligation
- Protect and defend our rights or property
- Prevent fraud or abuse
- Protect the safety of users

---

## 5. Shopify Data Access

### 5.1 Shopify API Scopes

Fang requests the following Shopify API permissions:

- **Read/Write Products** -- To create and manage shadow gift products
- **Read Orders** -- To track gift orders for analytics and plan usage
- **Read Themes** -- To detect whether the Fang theme block is enabled
- **Read/Write Online Store Pages** -- To create URL redirects for shadow products
- **App subscription billing** -- To manage Pro plan subscriptions

### 5.2 Storefront API

Fang uses the Shopify Storefront API indirectly through the theme app block to check cart contents and manage gift items. No customer personal data is transmitted through the storefront integration.

---

## 6. Your Rights

### 6.1 Access and Portability

You may request a copy of all data we hold about your store by contacting us at clappercutmedia@gmail.com.

### 6.2 Deletion

You can delete your data by:

- Using the **Reset app data** feature in Settings (deletes shadow products and clears configurations)
- Uninstalling the App (data is deleted after 30 days)
- Contacting us to request immediate deletion

### 6.3 Correction

You can update your App configuration at any time through the Fang interface. If you believe any stored data is inaccurate, contact us and we will correct it.

---

## 7. Cookies and Tracking

Fang does not use cookies or tracking technologies on your storefront. The App uses localStorage in the Shopify admin interface only for storing onboarding guide progress (whether steps have been completed). No customer-facing cookies are set.

---

## 8. Children Privacy

Fang is a business-to-business application designed for Shopify merchants. We do not knowingly collect information from individuals under the age of 18.

---

## 9. International Data Transfers

Your data may be processed and stored in locations outside your country of residence. By using Fang, you consent to the transfer of your data to these locations. We ensure appropriate safeguards are in place for any international data transfers.

---

## 10. Changes to This Policy

We may update this Privacy Policy from time to time. Material changes will be communicated through the App or via the email associated with your Shopify store. The "Last Updated" date at the top of this page indicates when the policy was most recently revised.

---

## 11. GDPR Compliance

If you are located in the European Economic Area (EEA), you have additional rights under the General Data Protection Regulation (GDPR):

- **Right of access** -- Request a copy of your data
- **Right to rectification** -- Request correction of inaccurate data
- **Right to erasure** -- Request deletion of your data
- **Right to restrict processing** -- Request that we limit how we use your data
- **Right to data portability** -- Request your data in a machine-readable format
- **Right to object** -- Object to processing of your data

To exercise any of these rights, contact us at clappercutmedia@gmail.com.

---

## 12. CCPA Compliance

If you are a California resident, the California Consumer Privacy Act (CCPA) provides you with additional rights:

- **Right to know** what personal information we collect and how it is used
- **Right to delete** your personal information
- **Right to opt-out** of the sale of personal information (we do not sell personal information)
- **Right to non-discrimination** for exercising your CCPA rights

---

## 13. Contact Us

If you have questions about this Privacy Policy or our data practices, contact us at:

**Email:** clappercutmedia@gmail.com
