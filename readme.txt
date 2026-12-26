=== HDWebmobile Age Verification ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: age verification, age gate, restricted products, adult content, alcohol
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.1
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Require age confirmation for chosen product categories, enforced on the server at add-to-cart and again at checkout, never trusted from a cookie.

== Description ==

HDWebmobile Age Verification requires a shopper to confirm their age before they can buy anything in the product categories you choose. Confirmation is remembered for the rest of their visit.

= Key Features =
* Restrict any number of product categories
* A simple, server-verified "Yes, I meet the minimum age" confirmation
* Works for guests and logged-in customers alike
* Enforced identically on classic and block-based checkout

= Technical & Security Highlights =
* **Checked on your server.** The confirmation is stored in the WooCommerce session on your server, not in a cookie a shopper could edit.
* **Checked again at checkout.** Restricted products are re-checked when added to the cart and again at checkout, on both the block-based and the classic Checkout.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* This confirms an age claim, not a verified identity -- it is not a substitute for ID verification where that is legally required
* Restriction is by product category, not per individual product

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-age-verification/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-age-verification/) first so it can be fixed.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-age-verification` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to **WooCommerce > HDWebmobile > Age Verification** to choose your restricted categories.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. The age check runs when a product is added to the cart and again at checkout, on both the block-based and the classic Checkout.

= Will it work with my theme? =
The confirmation prompt is added through WooCommerce's standard product-page hooks, so it works with classic themes and with block themes that use WooCommerce's product templates. If your theme or page builder replaces the product page with its own layout, it may not appear. Ask in the support forum and include your theme name.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Choose categories =
Select which product categories require age confirmation, and set the minimum age shown to shoppers.

= 2. Shoppers confirm once per visit =
Visiting a restricted product shows a confirmation prompt in place of the Add to Cart button until they confirm.

== Screenshots ==

1. The confirmation prompt on a restricted product's page.
2. The category selection in WooCommerce > HDWebmobile.

== Changelog ==

= 1.0.1 =
* Fix: on block themes the age notice now takes the place of the Add to cart section instead of appearing far down the page next to a working-looking button.

= 1.0.0 =
* Initial release: category-based age verification, stored server-side and re-checked at every checkout path.

== Upgrade Notice ==

= 1.0.1 =
The age notice now replaces Add to cart on block themes.
