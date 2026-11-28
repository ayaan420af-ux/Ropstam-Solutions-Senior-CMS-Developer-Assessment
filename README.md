Ropstam Solutions – Senior CMS Developer Assessment
=====================================================

This repository contains both parts of the assessment:

1. WordPress – Dynamic Services Add-on Plugin
2. Shopify – Custom 3-Product Bundle Builder

PROJECT STRUCTURE
-----------------

wordpress/
  dynamic-services-addon/   WordPress plugin files

shopify/
  assets/                   Bundle builder CSS and JavaScript
  sections/                 Bundle builder Liquid section

WORDPRESS PLUGIN
----------------

Features:
- Services custom post type.
- Base price and delivery time fields.
- Displays the three most recently updated services.
- Add-on price calculator.

Installation:
1. Download the WordPress plugin folder (dynamic-services-addon) from this repository.
2. Compress the folder into a ZIP file if needed.
3. In WordPress, go to Plugins → Add New Plugin → Upload Plugin.
4. Select the ZIP file and click Install Now.
5. Activate the plugin.
6. Add the shortcode below to the page where you want the calculator to appear:

[services_calculator]

WordPress demo:
https://firebrick-rabbit-451376.hostingersite.com/services-page/

SHOPIFY BUNDLE BUILDER
----------------------

Features:
- Three configurable product groups.
- Product images, prices, and availability.
- One product selection from each group.
- Automatic bundle price calculation.
- Adds all three selected products to the cart using Shopify Ajax Cart API.
- Loading, success, and error messages without a page reload.

Installation:
1. Copy the Liquid section file from shopify/sections/ into your theme's sections folder.
2. Copy the JavaScript and CSS files from shopify/assets/ into your theme's assets folder.
3. Open the Shopify theme editor.
4. Add the Bundle Builder section to the required page.
5. Select the product collections for the three groups and save.

Shopify demo:
https://good-night-world-2-0.myshopify.com/

Storefront password:
aongau

TECHNOLOGIES
------------

WordPress, PHP, Shopify Liquid, JavaScript, CSS, WordPress APIs, Shopify Online Store 2.0, Shopify CLI and Shopify Ajax Cart API.

NOTES
-----

- The WordPress plugin can be installed through the WordPress admin panel as described above.
- The Shopify implementation is designed for an Online Store 2.0 theme (Dawn was used during development).
- Configure the Shopify product groups in the theme editor before testing the bundle builder.
- No additional JavaScript libraries are required for the custom functionality.

