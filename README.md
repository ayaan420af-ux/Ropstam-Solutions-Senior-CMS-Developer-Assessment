Ropstam Solutions – Senior CMS Developer Assessment
=====================================================

This repository is the combined submission for the Senior CMS Developer technical assessment. It contains two independent implementations: a custom WordPress plugin and a custom Shopify Online Store 2.0 bundle-builder section.

The purpose of this repository is to make the source code, installation instructions, technical decisions, and demonstration links available together for review.

PROJECT OVERVIEW
----------------

1. WordPress – Dynamic Services Add-on
2. Shopify – Custom 3-Product Bundle Builder

Both implementations are intended to use platform-native APIs and lightweight JavaScript rather than relying on large third-party libraries.

REPOSITORY STRUCTURE
--------------------

After uploading and extracting the two ZIP archives, arrange the files in the following structure. Keep each project's internal files and folders intact.

```text
Ropstam-Solutions-Senior-CMS-Developer-Assessment/
|
|-- wordpress/
|   |-- dynamic-services-addon/
|       |-- dynamic-services-addon.php
|       |-- assets/
|           |-- css/
|           |-- js/
|
|-- shopify/
|   |-- assets/
|   |   |-- bundle-builder.js
|   |   |-- bundle-builder.css
|   |
|   |-- sections/
|       |-- bundle-builder.liquid
|
|-- README.md
```

Note: The file names above illustrate the expected layout. If the ZIP archives contain additional required files or subfolders, include those as well. Do not upload the ZIP archives as substitutes for the extracted source files; the reviewer should be able to browse the implementation directly in GitHub.

WORDPRESS IMPLEMENTATION
-----------------------

Project: Dynamic Services Add-on

The WordPress implementation is provided as a custom plugin. Its intended features include:

- A custom post type for managing Services from the WordPress dashboard.
- Custom service metadata for the base price and estimated delivery time in days.
- A front-end shortcode that displays the three most recently updated services.
- An interactive add-on price calculator implemented with vanilla JavaScript.
- Dynamic price updates when an optional add-on is selected (for example, Priority Turnaround).
- WordPress-native post querying and asset enqueueing.
- Sanitization of submitted or saved values and escaping of output.
- A lightweight implementation without requiring a page-builder framework or a third-party calculator library.

Shortcode:
`[services_calculator]`

Installation instructions:

1. Extract the WordPress plugin ZIP archive on your computer.
2. Upload the plugin's source folder into this repository under `wordpress/dynamic-services-addon/`.
3. To install it on a WordPress website, copy the plugin folder into `wp-content/plugins/`.
4. Open the WordPress admin dashboard and activate the plugin.
5. Add or edit Services and enter the relevant base price and delivery-time values.
6. Create or edit a page and insert the shortcode `[services_calculator]`.
7. Open the page on the front end and verify that the services and calculator display correctly.

WordPress demo:
https://firebrick-rabbit-451376.hostingersite.com/services-page/

SHOPIFY IMPLEMENTATION
----------------------

Project: Custom 3-Product Bundle Builder

The Shopify implementation is a custom Online Store 2.0 section developed for a Dawn-based theme. It is designed to let a customer build a bundle by choosing one product from each of three product groups.

Main functionality:

- A configurable section with up to three product groups.
- Collection-based product selection configured through the Shopify theme editor.
- Product cards that display product images, titles, prices, and availability.
- A single selection allowed within each product group.
- A live bundle total calculated from the selected product variants.
- Sold-out products are identified and unavailable options are disabled.
- A single Ajax Cart API request adds all selected products to the cart together.
- Shared line-item properties identify the products as belonging to the same bundle.
- Loading feedback while the cart request is being processed.
- Success and error messages for the customer.
- No full-page reload is required for the add-to-cart operation.

Installation instructions:

1. Extract the Shopify theme ZIP archive on your computer.
2. Upload the custom section file into the repository under `shopify/sections/`.
3. Upload the related JavaScript and CSS assets into `shopify/assets/`.
4. Preserve any additional files required by the custom section.
5. In the Shopify theme code editor, copy the section and assets into the corresponding theme folders if they are not already present.
6. Open the Shopify theme editor.
7. Add the Bundle Builder section to the required page or template.
8. Select the collections for the product groups, configure the section settings, and save.
9. Preview the storefront and test product selection, price calculation, sold-out handling, and adding the bundle to the cart.

Shopify demo:
https://good-night-world-2-0.myshopify.com/

Storefront password:
`aongau`

TECHNOLOGIES
------------

WordPress:
- PHP
- WordPress Plugin API
- Custom Post Types and post metadata
- WP_Query
- WordPress script and style enqueueing
- HTML, CSS, and vanilla JavaScript

Shopify:
- Shopify Liquid
- Online Store 2.0 section schema and blocks
- Shopify theme architecture (Dawn)
- Shopify Ajax Cart API
- HTML, CSS, and vanilla JavaScript
- Shopify CLI for local theme development

DEPENDENCIES
------------

- WordPress implementation: a compatible WordPress installation. No separate JavaScript framework is required for the custom calculator.
- Shopify implementation: a Shopify store using an Online Store 2.0-compatible theme. The custom section is designed for Dawn. No separate JavaScript framework is required for the bundle interaction.
- Shopify product groups must be configured in the section settings for the bundle builder to display products.
- The Shopify cart endpoint and storefront configuration are provided by Shopify.

ASSUMPTIONS AND IMPLEMENTATION NOTES
------------------------------------

- The WordPress shortcode is intended to be placed on a page where the services calculator should appear.
- The WordPress service list is intended to show the three most recently updated service entries.
- The Shopify bundle is intended to contain one product from each of three groups.
- Shopify product variants are used for cart line items. Shopify performs the final validation of product availability and cart additions.
- The bundle identifier is stored as a line-item property so the selected items can be associated with the same bundle in the cart.
- The storefront demo may require the password shown above when opened by a reviewer.

LIMITATIONS AND REVIEW NOTES
----------------------------

- The demo links point to hosted environments; access and availability depend on the hosting and Shopify storefront settings.
- The Shopify section depends on the merchant configuring the intended product collections in the theme editor.
- The source code should be reviewed and tested in the target WordPress and Shopify environments before production use.
- Any additional plugin files, theme assets, or configuration files included in the supplied ZIP archives should be committed in their corresponding project folders.

SUBMISSION CHECKLIST
--------------------

- [ ] Upload the extracted WordPress plugin source into `wordpress/dynamic-services-addon/`.
- [ ] Upload the extracted Shopify implementation files into `shopify/`.
- [ ] Confirm that both implementations are visible and browsable in this single GitHub repository.
- [ ] Open the WordPress demo link and verify the services calculator.
- [ ] Open the Shopify demo link and verify the bundle builder.
- [ ] Confirm that the README paths match the final uploaded file structure.

Thank you for reviewing this submission.
