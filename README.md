# Free Sticky Add to Cart Section for Shopify (Dawn & any OS 2.0 theme)

A lightweight, **native Liquid section** that adds a sticky add-to-cart bar to your Shopify product pages. No app, no monthly fee, no jQuery, no external scripts. One file, copy and paste.

![Sticky add to cart bar on a Shopify product page](screenshot.png)

## What it does

- Slides in at the bottom of the product page **once the main "Add to cart" button scrolls out of view**
- Shows the product thumbnail, title, price, a **variant selector** and an add-to-cart button
- Adds to cart with AJAX (`/cart/add.js`), no page reload; updates Dawn's cart bubble
- Follows the variant picked in the main product form, and handles sold-out variants
- Fully editable in the theme editor: colours, font sizes, paddings (desktop and mobile), labels, corner radius, mobile-only / desktop-only
- All CSS is scoped to `#shopify-section-{{ section.id }}`, so it cannot break your theme's styles
- About 4 KB of markup, CSS and vanilla JS. Zero dependencies

Works with **Dawn** and any **Online Store 2.0** theme (Sense, Craft, Refresh, Studio, Ride, and most paid OS 2.0 themes).

## Install in 30 seconds

1. In your Shopify admin go to **Online Store → Themes → ⋯ → Edit code**.
2. Under **Sections**, click **Add a new section**, choose **Liquid**, and name it `aa-sticky-atc`.
3. Delete the sample code, paste the contents of [`sections/aa-sticky-atc.liquid`](sections/aa-sticky-atc.liquid), and **Save**.
4. Go to **Customize**, open your **product** template, click **Add section**, and pick **AA Sticky add to cart**.

That's it. Tweak colours and labels in the section settings.

> Tip: duplicate your theme first so you always have a backup.

## Settings

| Setting | What it controls |
| --- | --- |
| Show product thumbnail / price / variant selector | Toggle each part of the bar |
| Button label, "added" label, sold-out label | All text is editable and translatable |
| After adding to cart | Stay on the page or go to the cart |
| Show on | Mobile and desktop, mobile only, or desktop only |
| Colours | Background, text, price, borders, button background and text |
| Typography and layout | Font size and padding for desktop and mobile, max width, corner radius, stacking order |

## FAQ

**Does it slow down my store?**
No. There is no app script, no external request and no library. The section is plain Liquid, scoped CSS and a small vanilla JS IIFE.

**My cart icon does not update after adding.**
The section refreshes Dawn's `cart-icon-bubble`. On themes with a different cart icon, set **After adding to cart → Go to cart**, or listen for the `aa:cart:added` event the section dispatches on `document` and refresh your own cart drawer.

**Can I use it on client stores?**
Yes. It is MIT licensed.

**Does it work on vintage (pre-2.0) themes?**
No, it needs JSON templates (Online Store 2.0).

## License

[MIT](LICENSE). Free for personal and commercial use.

---

## Want to replace $120/month in apps?

This sticky bar is one of ten sections built the same way. The full **Shopify Anti-Apps Pack** adds a comparison table, before/after slider, UGC video carousel, free shipping progress bar, FAQ with SEO schema, countdown bar, trust badges, logo marquee and a 1-click inline upsell: **all 10 native sections for a one-time $19**.

**[Try all 10 live and get the pack → shopify-anti-apps-pack.vercel.app](https://shopify-anti-apps-pack.vercel.app)**
