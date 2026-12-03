=== Unstoppable Product Add-Ons for WooCommerce ===
Contributors: paramedic192
Tags: woocommerce, product options, custom fields, addons, product addons
Requires at least: 6.5
Tested up to: 7.1
Stable tag: 2.0.9
Requires PHP: 7.4
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Create custom product options for WooCommerce. Add text fields, dropdowns, checkboxes, file uploads, date pickers, and more to any product.

== Description ==

**Unstoppable Product Add-Ons for WooCommerce** lets you add custom options and fields to any WooCommerce product. Whether you need text personalization, dropdown selections, file uploads, or date picking, this plugin provides the tools to create truly customizable products.

= Key Features =

* **10 Field Types** - Multiple choice (dropdown/radio/images), checkboxes, short text, long text, file upload, customer-defined price, quantity, heading, date picker, and color picker.
* **Global Add-ons** - Create add-on groups that apply to all products or specific categories.
* **Per-Product Add-ons** - Add custom options to individual products.
* **Flexible Pricing** - Flat fees, percentage-based, or quantity-multiplied pricing.
* **File Upload Security** - Control allowed file types, sizes, and image dimensions.
* **Variable Product Support** - Apply add-ons to specific variations.
* **Inventory Tracking** - Track stock for add-on options.
* **Import/Export** - Easily migrate add-ons between products.
* **Migration Tool** - Import from other popular add-on plugins.

= Perfect For =

* Personalized products (engraving, monograms)
* Gift options (gift wrapping, messages)
* Custom sizing or dimensions
* Appointment/delivery date selection
* File upload for print-on-demand
* Rush processing fees
* Donations and tips

= Easy to Use =

The intuitive admin interface makes it simple to create and manage add-ons. Drag and drop to reorder, duplicate add-ons with one click, and preview how they will look to customers.

= Developer Friendly =

Extend the plugin with filters and actions. Register custom add-on types, modify pricing calculations, or integrate with your own systems.

== Installation ==

1. Upload the plugin files to `/wp-content/plugins/unstoppable-product-addons`, or install directly through the WordPress plugins screen.
2. Activate the plugin through the 'Plugins' screen in WordPress.
3. Navigate to Options Studio → Product Addons to configure global add-ons.
4. Or edit any product and look for the "Product Add-ons" panel.

== Frequently Asked Questions ==

= Does this work with variable products? =

Yes! You can apply add-ons to all variations or select specific variations.

= Can I migrate from another add-ons plugin? =

Yes, the plugin includes a migration tool that supports importing from several popular alternatives.

= How does pricing work? =

Each add-on option can have its own price. Pricing can be a flat fee, a percentage of the product price, or multiplied by quantity.

= Are file uploads secure? =

Yes. Files are validated for type, size, and MIME type. Image dimensions can also be restricted. Files are stored in a protected uploads directory.

= Can I use this with my theme? =

The plugin uses semantic HTML and minimal styling, so it works with most themes. CSS classes are provided for easy customization.

== Screenshots ==

1. Global add-ons management screen
2. Add-on editor modal
3. Multiple choice options
4. File upload on product page
5. Date picker on product page

== Changelog ==

= 2.0.9 =
* Added product status check to AJAX endpoint - only published products accessible to non-editors
* Added password protection check to AJAX endpoint matching REST API security

= 2.0.8 =
* Added sanitize_text_field() to nonce verification for pluggable wp_verify_nonce() compliance

= 2.0.7 =
* Auto-create database tables if missing (fixes manual upgrade issues)

= 2.0.6 =
* Improved error messages to show actual database errors when saving fails

= 2.0.5 =
* Modal no longer closes when clicking outside - must use Cancel, Save, or X button

= 2.0.4 =
* Fixed database insert failing when group_id or product_id is null

= 2.0.3 =
* Fixed AJAX action name mismatch preventing add-ons from saving
* Fixed JavaScript to use correct upad_ prefix for all AJAX calls

= 2.0.2 =
* Fixed Add-ons tab not appearing in WooCommerce Product Data panel
* Fixed addon type pre-selection when clicking Add button in modal
* Added conditional logic UI to addon edit modals
* Improved styling for conditional logic dropdowns

= 1.0.13 =
* Removed external update check service - plugin updates are now handled entirely through WordPress.org
* Fixed REST API to block access to password-protected product add-ons without proper authentication
* Fixed settings save to only update current section fields, preventing other sections from being reset
* Added nonce verification for add-to-cart addon form submissions

= 1.0.12 =
* Fixed uninstall.php calling wrong class name (WCOS_Install → UPAD_Install)
* Fixed max file size settings field step validation to allow whole numbers

= 1.0.11 =
* Fixed temporary upload directory cleanup to only remove directories containing index.php, protecting customer uploads
* Fixed uninstall cleanup to skip symbolic links and verify paths resolve within the plugin upload directory
* Improved import validation: require string input, use strict Base64 decoding, validate JSON parsing, check field types for addons and options, verify database insert results

= 1.0.10 =
* Fixed early translation loading by moving class initialization from plugins_loaded to init hook
* Added full external service endpoint URL to External Services documentation
* Replaced phpcs:ignore escaping comments with proper wp_kses_post() wrapping for all HTML output
* Improved $_FILES handling with proper field-by-field sanitization
* Improved $_POST['categories'] handling with wp_unslash() and array_map()
* Enhanced docblocks for WooCommerce filter hooks explaining nonce verification context

= 1.0.9 =
* Fixed early translation loading by deferring __() calls until after init hook
* Added proper nonce verification to all frontend AJAX handlers
* Moved cron scheduling to init hook to prevent early wp_schedule_event() calls
* Fixed JavaScript variable name mismatch (wcos_params to upad_params)
* Added phpcs:ignore with rationale for settings navigation $_GET access

= 1.0.8 =
* Replaced inline script tags with wp_add_inline_script() for WordPress.org compliance
* Added recursive sanitization for import data settings
* Added proper REST API permission callback to verify product visibility
* Documented external update check service in readme

= 1.0.7 =
* Fixed InterpolatedNotPrepared warnings with inline phpcs:ignore on SQL strings
* Consolidated phpcs:ignore comments to single lines where needed

= 1.0.6 =
* Fixed PluginCheck.Security.DirectDB.UnescapedDBParameter warnings
* Fixed NonceVerification.Recommended warnings for $_GET parameters
* Fixed ValidatedSanitizedInput warnings for inline-sanitized values

= 1.0.5 =
* Full PHPCS cleanup: added phpcs:ignore annotations for all WARNINGS
* Added wp_unslash() before sanitization for all $_POST/$_GET values
* Added phpcs:ignore for direct database queries on custom plugin tables
* Added phpcs:ignore for nonce verification false positives in WooCommerce hooks
* Added file-level phpcs:disable in view templates for non-prefixed variables
* Fixed interpolated SQL warnings with proper annotations
* Fixed $_FILES handling annotations for file upload class

= 1.0.4 =
* Fixed all escaping issues for WordPress.org Plugin Check compliance
* Added absint() wrapping for printf() integer arguments
* Added proper phpcs:ignore annotations for safe outputs
* Wrapped wc_price() outputs with wp_kses_post() where appropriate

= 1.0.3 =
* Fixed all escaping issues in frontend display class for WordPress.org compliance
* Added proper phpcs:ignore annotations for safe outputs (checked(), selected(), wc_price(), hardcoded attributes)
* Wrapped wc_price() outputs with wp_kses_post() where appropriate
* Fixed unescaped currency symbol output
* Fixed stock badge escaping in get_stock_badge() method
* Fixed order item name escaping in class-upad-order.php

= 1.0.2 =
* Removed "Tested up to" from PHP header (now only in readme.txt per WordPress.org requirements)
* Simplified plugin name to match text domain slug
* Fixed escaping on wp_die() messages
* Fixed integer escaping in migration preview

= 1.0.1 =
* Fixed translators comment positioning for WordPress.org compliance
* Added proper phpcs:ignore annotations for custom database queries
* Fixed register_setting() calls with sanitize_callback parameter
* Replaced date() with wp_date()/gmdate() for proper timezone handling
* Replaced unlink() with wp_delete_file() for safer file deletion
* Code quality improvements for Plugin Check CI

= 1.0.0 =
* Initial release
* 10 field types: multiple choice, checkboxes, short text, long text, file upload, customer price, quantity, heading, date picker, color picker
* Global add-ons with category restrictions
* Per-product add-ons
* Variable product variation targeting
* File upload with security controls
* Inventory tracking for options
* Import/export functionality
* Migration tool for other plugins
* Options Studio integration

== Upgrade Notice ==

= 1.0.0 =
Initial release.
