# Ropstam Solutions – Senior CMS Developer Assessment

This repository contains the WordPress and Shopify implementations for the Senior CMS Developer technical assessment.

## Project structure

```text
.
├── wordpress/
│   └── dynamic-services-addon/
│       ├── dynamic-services-addon.php
│       └── assets/
│           ├── css/
│           └── js/
├── shopify/
│   ├── assets/
│   │   ├── bundle-builder.css
│   │   └── bundle-builder.js
│   └── sections/
│       └── bundle-builder.liquid
└── README.md
```

> The structure above describes the intended submission layout. Keep the WordPress plugin and Shopify theme files in their respective folders when adding the implementation.

## 1. WordPress – Dynamic Services Add-on

The WordPress implementation is designed as a lightweight custom plugin. Its planned functionality includes:

- A Services custom post type.
- Service metadata for base price and delivery time.
- A shortcode to display the three most recently updated services.
- A vanilla JavaScript add-on price calculator.
- WordPress-native querying, asset enqueueing, sanitization, and output escaping.

**Shortcode:** `[services_calculator]`

### Setup

1. Copy `wordpress/dynamic-services-addon/` into the WordPress site's `wp-content/plugins/` directory.
2. Activate the plugin from **Plugins** in the WordPress admin.
3. Add Services and configure their base price and delivery time.
4. Add `[services_calculator]` to a page.

## 2. Shopify – Custom 3-Product Bundle Builder

The Shopify implementation is a custom Online Store 2.0 section for a Dawn-based theme. It is designed to provide:

- Up to three configurable product groups.
- Product selection with product images and availability indicators.
- One selected product per group.
- A dynamically calculated bundle total.
- An Ajax Cart API request to add the selected products together.
- Shared bundle-identifying line item properties.
- Loading, validation, and error feedback without a page reload.

### Setup

1. Copy `shopify/sections/bundle-builder.liquid` into the theme's `sections/` directory.
2. Copy `shopify/assets/bundle-builder.js` and `shopify/assets/bundle-builder.css` into the theme's `assets/` directory.
3. In the Shopify theme editor, add the **Bundle Builder** section to a suitable page or template.
4. Configure the product collections for the available groups and save.

## Technologies

- WordPress, PHP, WordPress APIs
- Shopify Liquid and Online Store 2.0 sections
- Vanilla JavaScript
- CSS
- Shopify Ajax Cart API
- Shopify CLI

## Demo links

- **WordPress demo:** To be added
- **Shopify demo:** To be added
- **Shopify storefront password:** To be added if the storefront requires one

## Configuration, dependencies, assumptions, and limitations

- The Shopify section is intended for an Online Store 2.0 theme, using Dawn during development.
- The Shopify section expects up to three product groups to be configured in the theme editor.
- Product availability and price are based on the selected product variant rendered by Liquid. Shopify remains authoritative for final cart validation and pricing.
- No third-party JavaScript libraries are required for the custom calculator or bundle interaction.
- Demo URLs and any required storefront password will be added after deployment and verification.

## Submission status

Implementation files, setup instructions, and live demo links will be finalized and verified before submission.
